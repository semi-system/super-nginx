# Contributing to super-nginx

Bug reports, fixes and ideas are welcome, in Vietnamese or English. Please read the
[code of conduct](https://github.com/semi-system/.github/blob/main/CODE_OF_CONDUCT.md) first. Security problems do **not** go into an issue: see [SECURITY.md](SECURITY.md).

## Reporting a bug

Use the [issue form](https://github.com/semi-system/super-nginx/issues/new/choose). The exact image tag or digest and a way to reproduce the problem
help most. Everybody can read an issue: remove passwords, keys, addresses and hostnames first.

## Building and testing

```sh
cd web && npm ci && npm run build && cd ..   # go:embed needs web/dist
go test ./...
docker build -t super-nginx .                # runs the tests as well
```

`npm run dev` in `web` starts the Vite server and passes `/api` on to port 8181.

## What is easy to miss

- **`web/src/dnsProviders.ts` is generated.** Run `go run web/gen/providers.go` after a new version of lego.
- **Every change of configuration goes through render, `nginx -t`, reload.** Nothing may skip the check or the rollback.
- **There is no shell in the image,** and the root filesystem is read-only: only `/data` and `/tmp` can be written.
- **Version bumps are automatic.** Renovate updates the pinned versions every week, so a pull request
  for one is only needed when it takes a code change as well.

## Pull requests

1. One focused change, from a branch of `main`.
2. Commit messages follow Conventional Commits (`fix:`, `feat:`, `ci:`, `docs:`).
3. The checks of the pull request pass. They build and scan, and publish nothing.
4. The description says what changes for whoever uses super-nginx, and how it was tested.

What you contribute is under the [Apache License 2.0](LICENSE), like the rest.
