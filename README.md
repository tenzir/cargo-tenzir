# tenzir

This repository reserves the `tenzir` crate name on crates.io for Tenzir.

The crate intentionally has no public API. It exists to keep the unscoped
`tenzir` crate name under Tenzir's control and to prevent confusing unofficial
crates from occupying it.

Don't use this crate to install Tenzir.

## Install Tenzir

Use the official installation instructions in the
[Tenzir documentation](https://docs.tenzir.com/).

Useful links:

- [Tenzir website](https://tenzir.com/)
- [Tenzir documentation](https://docs.tenzir.com/)
- [Tenzir on GitHub](https://github.com/tenzir)

## Crate behavior

The crate compiles cleanly and exposes no public API. This keeps accidental
dependency resolution visible in metadata without adding executable behavior.

## Publish

Publish this crate only from an official Tenzir crates.io account.

```bash
cargo publish
```

Before publishing, verify the crate contents:

```bash
cargo test
cargo package --list
cargo package
```

## Security

Report suspected crates.io account compromise, unexpected releases, or
crate-name abuse to [security@tenzir.com](mailto:security@tenzir.com).

## License

[Apache-2.0](LICENSE)
