# counter-mvr-test

A throwaway Sui Move package used to rehearse end-to-end Move Registry (MVR)
registration against a SuiNS domain on Sui mainnet. The MVR name registered
by this repo is **`@tokenfactory/hello`**.

> **Not a production project.** This package vendors the canonical Counter
> example from
> [`MystenLabs/sui:examples/move/basics/sources/counter.move`](https://github.com/MystenLabs/sui/blob/main/examples/move/basics/sources/counter.move)
> verbatim and exists solely to exercise the publish → `PackageInfo` → MVR
> `register` → `set_metadata` → `assign_package` pipeline.

## What's in here

```
.
├── counter/                  # The Move package
│   ├── Move.toml             # Pinned to framework/mainnet
│   └── sources/
│       └── counter.move      # Counter + counter_test (verbatim)
├── config.json               # Resolved values for the rehearsal
└── .gitignore
```

## Build and test locally

```sh
cd counter
sui move build
sui move test
```

Expected output: one passing test (`counter_test::test_counter`).

## Deployment

The deployment + MVR registration is driven by the scripts described in the
`sui-mvr-linking-playbook.md` (separate document). See `RUNBOOK.md` in this
repo for the rehearsal-specific execution order.

## License

Apache-2.0, matching the upstream Mysten Labs source.
