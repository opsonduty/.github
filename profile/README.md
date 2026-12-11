<p align="center">
  <img src="https://opsonduty.github.io/social.png" alt="onduty: a senior sysadmin on call for every Linux box" width="720">
</p>

## Ops on Duty

We build tools for the people who keep Linux servers running, and for the nights when something breaks.

### [onduty](https://github.com/opsonduty/onduty)

A senior sysadmin on call for every Linux box. Run one command on a misbehaving server and get **what's wrong**, **the evidence**, and **what to do next**.

- One static binary. No agents, no Prometheus, no Kubernetes required.
- Read-only. It looks, it never touches.
- Every finding cites the command or log line behind it.
- AI summary is optional. Secrets are masked first; `--offline` sends nothing anywhere.
- Tested against servers that break themselves on Ubuntu, Debian, AlmaLinux and Rocky, plus a blind holdout set.

```sh
curl -fsSL https://raw.githubusercontent.com/opsonduty/onduty/main/install.sh | sudo sh
sudo onduty diagnose
```

**[Website](https://opsonduty.github.io)** · **[Examples](https://opsonduty.github.io/#examples)** · **[Contributing](https://github.com/opsonduty/onduty/blob/main/CONTRIBUTING.md)**

### Want a human on call too?

onduty is free and always will be. Ops on Duty pairs it with a senior Linux and cloud engineer who is on call for your servers: nights, weekends and holidays. [Get in touch](mailto:ricardo@martins.id?subject=Ops%20on%20Duty).
