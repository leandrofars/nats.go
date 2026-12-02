# About this fork

This is a fork of [nats-io/nats.go](https://github.com/nats-io/nats.go). It contains only the upstream code plus a small set of patches on top of it.

## Patches carried

| Commit subject | Change |
| --- | --- |
| `fix: kv regex key validation` | `kv.go`: KV keys may also contain `$` and `:` |
| `fix: kv key regex counter slash` | `kv.go`: removes the unneeded `\/` escape from that regex |
| `fix: jestream also include kv key validation` | `jetstream/kv.go`: same key regex for the `jetstream` package |

The resulting key regex in both files is `` ^[-/_=\.a-zA-Z0-9$:]+$ ``.

The module path stays `github.com/nats-io/nats.go`. Consumers use the fork through a `replace` directive:

```
replace github.com/nats-io/nats.go => github.com/leandrofars/nats.go <fork-tag>
```

## Updating to a new upstream release

1. Add the upstream remote (once) and fetch:

   ```sh
   git remote add upstream https://github.com/nats-io/nats.go.git
   git fetch upstream --tags
   ```

2. Rebase the fork patches onto the latest upstream **release tag** (not `upstream/main`):

   ```sh
   git checkout main
   git rebase vX.Y.Z
   ```

   - If upstream changed the key regex lines, keep upstream's version and re-add `$:` to `validKeyRe` in both `kv.go` and `jetstream/kv.go`.
   - If upstream now accepts `$` and `:` in keys on its own, drop the patch commits (`git rebase --skip`).
   - Never keep fork changes to `go.mod` or `go.sum`: always take upstream's versions. Test dependencies live in `go_test.mod`.

3. Verify:

   ```sh
   go build . ./jetstream ./micro
   go test -modfile=go_test.mod -run TestKeyValue -count=1 ./test ./jetstream/test
   ```

4. Publish. A force push is required because the rebase rewrites history:

   ```sh
   git push --force-with-lease origin main
   git tag vX.Y.Z-oktopus.1
   git push origin vX.Y.Z-oktopus.1
   ```

   Use the `vX.Y.Z-oktopus.N` tag format. A plain `vX.Y.(Z+1)` would collide with upstream's next tag on `git fetch upstream --tags`.

   Do not delete old fork tags (e.g. `v1.39.5`) while consumers still pin them. Each tag keeps its old commit reachable after the force push.

## Updating consumers

In each consumer module, point the `replace` directive at the new tag and tidy the module:

```sh
go mod edit -replace github.com/nats-io/nats.go=github.com/leandrofars/nats.go@vX.Y.Z-oktopus.1
go mod tidy
go build ./... && go test ./...
```

Check the `go` directive in the fork's `go.mod`. Consumers need at least that Go version locally, in CI and in their Dockerfiles.
