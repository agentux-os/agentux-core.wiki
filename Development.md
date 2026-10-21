## Building

agentuxd is Linux-only (Unix sockets, PTYs). With Rust on Fedora or any Linux:

```sh
cargo build
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --all --check
```

`aux daemon --fake-agents` runs a daemon with scripted agents, for the cockpit and demos without real harnesses. Integration tests drive the engine with `FakeExecutor`, and the ACP executor with `agentux-fake-agent`.

## CI

`.github/workflows/ci.yml` runs fmt, clippy (`-D warnings`) and the tests (`--locked`) on x86_64 and aarch64. Every change goes through a pull request.

## Releases

1. A pull request bumps the workspace version in `Cargo.toml` and `Cargo.lock`.
2. A `vX.Y.Z` tag matching it runs `release.yml`: it builds `aux` and `agentuxd` on Fedora 44 for x86_64 and aarch64, packages the `agentux` RPM (with the `agentuxd` and `agentux-gateway` user units), install-checks it and attaches it to the GitHub release.
3. agentux-os picks it up with `.github/scripts/bump-agentux.sh`, which pins the RPMs' checksums in its `Containerfile`.
