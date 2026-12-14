<p align="center">
  <img src="https://opsonduty.github.io/social.png" alt="onduty: a senior sysadmin on call for every Linux box" width="720">
</p>

## [onduty](https://github.com/opsonduty/onduty)

**A senior sysadmin on call for every Linux box.** Run one command on a misbehaving server and get **what's wrong**, **the evidence**, and **what to do next**.

- One static binary. No agents, no Prometheus, no Kubernetes required.
- Read-only. It looks, it never touches.
- Every finding cites the command or log line behind it.
- AI summary is optional, with any model: Claude, any OpenAI-compatible API, or a local one on Ollama. Secrets are masked first; `--offline` sends nothing anywhere.
- Tested against 39 servers that break themselves on Ubuntu, Debian, AlmaLinux and Rocky, plus blind holdout sets whose misses are published.

```sh
curl -fsSL https://raw.githubusercontent.com/opsonduty/onduty/main/install.sh | sudo sh
sudo onduty diagnose
```

**[Website](https://opsonduty.github.io)** · **[Examples](https://opsonduty.github.io/#examples)** · **[Contributing](https://github.com/opsonduty/onduty/blob/main/CONTRIBUTING.md)**
