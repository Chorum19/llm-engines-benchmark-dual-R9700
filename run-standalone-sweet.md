# Run Qwen4-35B-A3B sweet without the runbooks

This is the serving setup of runbook option 2.1.3 (`qwen4-35b-a3b/radiance/sweet`, serving overlay) written out as plain `docker run` commands, so it can run on another machine without `scripts/runbook.sh` or benchkit. It is two containers: the Radiance engine and the LiteLLM gateway. The database and the Valkey response cache are optional.

The values come from `python3 -m benchkit launch qwen4-35b-a3b/radiance/sweet --profiles configs/profiles.json --serving --print`, `python3 -m benchkit runbooks yaml 2.1.3` and the gateway command in `scripts/runbook.sh`. On the benchmark host, `bash scripts/runbook.sh print 2.1.3` prints the exact plan with the real device nodes and group ids.

## What the other machine needs

- 2 AMD GPUs with 32 GB each (R9700, gfx1201), the ROCm kernel driver (`/dev/kfd`), Docker.
- About 22 GiB of free host RAM beyond the OS: the n-gram table (19 GiB, pinned), the prefix tier (8 GiB) and the checkpoint slots (2 GiB). On a smaller machine, lower `prefix-cache-mib` and `checkpoint-slots` in the engine config.
- The model file at the same path: `/srv/rcom/models/hf/StillDeadcode/qwen4-35b-a3b-iq8r-rtn/qwen4-35b-a3b-iq8r-df2.rad`.
- The seccomp profile `/etc/rcom/seccomp/radiance-2.5.0.json` (this file name is the one used with the 2.6.0 engine too).

Copy both from the benchmark host. Set `NEWHOST` to the other machine's ssh name or address first:

```bash
NEWHOST=other-machine
rsync -a --mkpath /srv/rcom/models/hf/StillDeadcode/qwen4-35b-a3b-iq8r-rtn/ $NEWHOST:/srv/rcom/models/hf/StillDeadcode/qwen4-35b-a3b-iq8r-rtn/
scp /etc/rcom/seccomp/radiance-2.5.0.json $NEWHOST:/tmp/
ssh -t $NEWHOST sudo install -D -m 644 /tmp/radiance-2.5.0.json /etc/rcom/seccomp/radiance-2.5.0.json
```

## 1. Engine config

```bash
mkdir -p ~/rcom-run
cat > ~/rcom-run/radiance.yaml <<\EOF
server:
  host: 0.0.0.0
  port: 8000
memory:
  gpu-headroom-mib: 160
scheduler:
  load-timeout: 900s
models:
  qwen4-35b-a3b:
    model: /models/hf/StillDeadcode/qwen4-35b-a3b-iq8r-rtn/qwen4-35b-a3b-iq8r-df2.rad
    tp: 2
    cards: [0,1]
    kv-cache-dtype: i8
    tp-wire: exact
    max-num-batched-tokens: 2048
    num-speculative-tokens: 3
    max-num-seqs: 4
    max-model-len: 200000
    checkpoint-slots: 32
    prefix-cache-mib: 8192
EOF
chmod 644 ~/rcom-run/radiance.yaml
```

| Setting | Meaning |
|---|---|
| `tp: 2`, `cards: [0,1]` | one model split across both cards |
| `max-num-seqs: 4`, `max-model-len: 200000` | 4 requests at once, 200K context each |
| `kv-cache-dtype: i8` | 8-bit KV cache |
| `num-speculative-tokens: 3` | speculative decoding |
| `checkpoint-slots: 32` | linear-state snapshots in pinned host RAM (63.22 MiB each, 1.98 GiB) |
| `prefix-cache-mib: 8192` | finished conversations' KV kept in host RAM (8 GiB in total, about 740K tokens), so a returning conversation restores instead of re-prefilling |

## 2. Engine container

```bash
docker run -d --name qwen4-sweet -p 127.0.0.1:8100:8000 \
  --device /dev/kfd --device /dev/dri \
  --group-add $(getent group render | cut -d: -f3) --group-add $(getent group video | cut -d: -f3) \
  --user $(id -u):$(id -g) \
  --security-opt seccomp=/etc/rcom/seccomp/radiance-2.5.0.json \
  --init --ulimit memlock=-1:-1 \
  -e HIP_VISIBLE_DEVICES=0,1 -e HOME=/tmp \
  -v /srv/rcom/models:/models:ro \
  -v $HOME/rcom-run/radiance.yaml:/etc/radiance/radiance.yaml:ro \
  stilldeadcode/radiance:2.6.0@sha256:b613c28243102b0f748582cd52a9bdac086789f50e0d5ff370016fd152a39c4e \
  --config /etc/radiance/radiance.yaml
```

This passes all of `/dev/dri`; the generated plan passes only the render and card nodes of GPU 0 and 1, which matters on a machine with more GPUs. For the plan's preflight check, run the same command with `--rm` instead of `-d --name qwen4-sweet -p 127.0.0.1:8100:8000` and `--check` added at the end.

Loading takes a few minutes. Watch it and test:

```bash
docker logs -f qwen4-sweet 2>&1 | grep -i -E kv.tiers\|checkpoint.slots\|listening\|error
curl -s http://127.0.0.1:8100/v1/models
```

The `kv tiers:` line should report the 8.00 GiB host tier and `checkpoint slots:` 32 snapshots.

## 3. Gateway config

Two model names on the same engine: `qwen4-35b-a3b` (thinking off) and `qwen4-35b-a3b-think` (thinking on).

```bash
cat > ~/rcom-run/litellm.yaml <<\EOF
model_list:
  - model_name: qwen4-35b-a3b
    litellm_params:
      model: openai/qwen4-35b-a3b
      api_base: http://127.0.0.1:8100/v1
      api_key: os.environ/BENCH_API_KEY
      timeout: 900
      stream_timeout: 900
      extra_body:
        chat_template_kwargs:
          enable_thinking: false
  - model_name: qwen4-35b-a3b-think
    litellm_params:
      model: openai/qwen4-35b-a3b
      api_base: http://127.0.0.1:8100/v1
      api_key: os.environ/BENCH_API_KEY
      timeout: 3600
      stream_timeout: 3600
      extra_body:
        chat_template_kwargs:
          enable_thinking: true
router_settings:
  routing_strategy: simple-shuffle
  num_retries: 0
litellm_settings:
  request_timeout: 3600
  callbacks:
    - prometheus
  require_auth_for_metrics_endpoint: true
  prometheus_exclude_labels:
    - client_ip
    - user_agent
    - user_email
general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
EOF
chmod 644 ~/rcom-run/litellm.yaml
```

## 4. Gateway container

Use the existing key (copy `~/.config/rcom/gateway.env` to the other machine with mode 600 and load it), or create a new one:

```bash
export LITELLM_MASTER_KEY=sk-$(openssl rand -hex 24)
export BENCH_API_KEY=unused
docker run -d --name litellm --network host \
  -v $HOME/rcom-run/litellm.yaml:/app/config.yaml:ro \
  -e LITELLM_MASTER_KEY -e BENCH_API_KEY -e LITELLM_LOCAL_MODEL_COST_MAP=True \
  ghcr.io/berriai/litellm:main-stable@sha256:316c6ca078b508527a05db43293262aef49b13b1e018259c7628bfc9f5c25799 \
  --config /app/config.yaml --host 0.0.0.0 --port 4000
echo $LITELLM_MASTER_KEY
```

`BENCH_API_KEY` can be any value here because this engine config sets no API key. `--host 0.0.0.0` makes the gateway reachable on the LAN, protected only by the master key; use `--host 127.0.0.1` to keep it local.

Test:

```bash
curl -s http://127.0.0.1:4000/v1/models -H Authorization:\ Bearer\ $LITELLM_MASTER_KEY
curl -s http://127.0.0.1:4000/metrics/ -H Authorization:\ Bearer\ $LITELLM_MASTER_KEY | grep -c ^litellm
```

The metrics URL needs the trailing slash: `/metrics` answers with a 307 redirect and an empty body.

## Optional: database and response cache

The PostgreSQL database (Admin UI, virtual keys, spend) and the Valkey response cache are separate containers plus extra gateway environment variables; see [runbooks-db.md](runbooks-db.md) and [runbooks-cache.md](runbooks-cache.md). Without them the gateway serves requests, but there is no Admin UI and no response caching.

## Stop

```bash
docker rm -f litellm qwen4-sweet
```
