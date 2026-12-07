# JS2

**An adaptive scheduler for language model serving.** JS2 proxies OpenAI-compatible requests, tracks program state, and can adjust speculative decoding (SD) as backend load changes.

JS2 jointly schedules agent tasks using their estimated remaining steps and adapts speculative decoding to serving load. This coordination addresses both queueing and decoding bottlenecks in agentic LLM inference.

> Zijian Wen et al., “JS²: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference,” arXiv:2611.38629, 2026. [arXiv:2611.38629](https://arxiv.org/abs/2611.38629).

![Figure 1](docs/system-overview.png)

*Figure 1: System overview of JS², combining remaining-step-aware agent scheduling with load-adaptive speculative decoding.*

[Open the figure as a PDF](https://github.com/Wenz0101/JS2/blob/main/docs/system-overview.pdf).

This repository contains the JS2 scheduler. The modified inference engines are maintained separately:

- [vLLM SD Switching](https://github.com/Wenz0101/vllm-sd-switching)
- [SGLang SD Switching](https://github.com/Wenz0101/sglang-sd-switching)

SD means speculative decoding. The scheduler connects to an SD-capable backend over HTTP; install and launch the backend by following its repository's instructions.

## Install the scheduler

Requires Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -e ./scheduler
js2 --help
```

## Run JS2

Start an SD-capable vLLM or SGLang backend first. Then point JS2 at its HTTP endpoint:

```bash
js2 \
  --host 0.0.0.0 \
  --port 9001 \
  --backends http://127.0.0.1:8001 \
  --backend-type vllm \
  --metrics \
  --dynamic-sd \
  --sd-switch-threshold 64
```

Set `--backend-type sglang` when using SGLang.

Send OpenAI-compatible requests to the JS2 proxy. For example:

```bash
curl http://127.0.0.1:9001/health
curl http://127.0.0.1:9001/v1/models
```

With `--dynamic-sd` enabled, JS2 disables SD when the projected next running batch reaches `--sd-switch-threshold`. It enables SD again when load falls to 75% of the threshold or lower. To run without automatic SD switching, omit `--dynamic-sd` and `--sd-switch-threshold`.

## Repository layout

- `scheduler/` — JS2 proxy, program state tracking, backend metrics, and request scheduling.
- `traces/` — agent execution traces collected by us, with the input and output recorded for every step.
- `docs/index.html` — a standalone website introducing JS2, its traces, and the backend projects.

The traces show agent runs step by step, including what went into each step and what it produced.

Open `docs/index.html` in a browser to view the site. It can also be served as a static website through GitHub Pages using the `docs/` folder as the publishing source.
