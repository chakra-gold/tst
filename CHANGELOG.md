# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no git tags; the
version comes from `mix.exs`.

## [0.1.0] - 2022-04-10

### Added
- Mix project `tst` (Elixir ~> 1.13) with `.formatter.exs` and `.gitignore`.
- `Tst` module: `build/1` and `read/1` turn a comma-separated file into a list of integers, and `another/2`
  prints an upper-case greeting.
- `numbers.txt` sample input and the generated ExUnit test files.
