# AGENTS.md

Instructions for any agent working in this repository. Humans should read it too.

confluence-dl is a Rust command line that exports Confluence pages, with their children and attachments, to Markdown.
`README.md` says what a user can do with it.

## Commands

**Never use `cargo test`.** Only [cargo-nextest](https://nexte.st/) is supported, through `make test` or
`cargo nextest run`. Install it with `cargo install cargo-nextest --locked`.

```sh
make all                                   # fmt, lint and test: the check before every commit
make fmt                                   # rustfmt and clippy's fixes: run it after any change to Rust code
make lint                                  # clippy, every warning an error
make test                                  # build, then every test
cargo nextest run <part of a test's name>  # one test
make update-snapshots                      # run the tests and accept what they print as the new insta snapshots
make insta-review                          # review changed snapshots one by one (needs cargo-insta)
make build                                 # the debug binary
cargo run -- <args>                        # run it; `cargo run -- --help` lists the options
```

The toolchain is nightly (`rust-toolchain.toml`), because `.rustfmt.toml` needs it. CI also runs `make fmt` and fails
if that changes a file. The oldest Rust supported is 1.90.0 (`msrv` in `.clippy.toml`), which CI does not check.

## How to work

- Work on a branch and open a pull request; never push to `main`. One concern per pull request, kept small.
- Pull requests are squash-merged, and the title (or a single commit's subject) becomes the commit on `main`: give
  both the same words, ones a person can read, with a conventional commit prefix (`feat:`, `fix:`, `docs:`).
- Run `make all` before every commit, and before you say that a change is complete. Say in the pull request what
  changed, how you checked it and what you could not check, under the headings of `.github/pull_request_template.md`.
- Open it as a draft. A fresh reviewer (an agent that did not write it) reads the diff, and its findings are settled,
  before it merges. Leave merging to Eddie unless he says otherwise.
- Record in the repository what a future session needs (a decision, a trap, a measurement): nothing else is kept.
- A new feature comes with tests: unit tests in a `#[cfg(test)]` module beside the code, end-to-end ones in
  `tests/e2e_tests.rs`.
- Never create, move or delete a `v*` tag: the Tag workflow does that, for the version in `Cargo.toml`.

## Conventions

- Tests never reach a real Confluence and mock no HTTP. Code that needs the API takes the `ConfluenceApi` trait
  (`src/confluence/api.rs`), and a test gives it the `FakeConfluenceClient` and the fixtures in `tests/common/`.
- A changed snapshot in `tests/snapshots/` is a change in what users get. Read its diff before you accept it.
- Color the terminal's output with the methods of `ColorScheme` (`src/color.rs`), never with raw ANSI codes, so that
  `--color` is respected. Never rely on color alone: put an icon or a word beside it.
- When the converter meets something it does not know, it keeps the text and drops the styling. Invalid XML is an
  error, not a guess.
- Keep a function under 100 lines and a cognitive complexity of 25. `.clippy.toml` holds the limits, but `make lint`
  does not check these two.
- Document every non-trivial function, method and public type with Rustdoc: a full sentence that starts with a verb,
  the why as well as the what, with `# Arguments`, `# Returns`, `# Errors` and `# Panics` sections where they help, and
  a short example or the invariants where those do.

## Where to look

- `docs/PARSING_ARCHITECTURE.md`: before you change `src/markdown/`, or add a macro or an element.
- `docs/CLI_DESIGN.md`: before you add or change an option, an exit code, a message or a color.
