# LocalCloud

Clouds on your machine, served as **cloud packs**: signed plugins that run a cloud's emulated services in a
kind cluster or in docker, for tests and local development.

| Repository | What it is |
|---|---|
| [localcloud](https://github.com/localcloud-io/localcloud) | The `localcloud` CLI (`localaws` is an alias), its core, and the pack contract with its conformance suite |
| [localcloud-aws](https://github.com/localcloud-io/localcloud-aws) | The AWS pack: AWS APIs on one port |

LocalCloud is a test tool: never expose it to the internet or put real credentials in it.
