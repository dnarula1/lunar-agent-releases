# lunar-agent-releases

Sidecar release artifacts for the [Lunar Agent](https://github.com/dnarula1/backoffice/tree/main/apps/agent). Source code lives in the private `backoffice` repo; this public repo carries only the built installer (`LunarAgent-Setup-*.exe`) and the updater manifest (`latest.json`).

The agent self-updates via the `releases/latest/download/latest.json` convention — see `apps/agent/src/lib/updater.ts` for the consumer.
