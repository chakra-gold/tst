# Tst Elixir

**Another day**

A small Elixir practice project (Mix, Elixir ~> 1.13). The `Tst` module reads a file of comma-separated numbers
(`numbers.txt`) and turns it into a list of integers, and prints an upper-case greeting.

## Recap (2022)

- **10 Apr 2022:** the only commit: the Mix project, `lib/tst.ex`, `numbers.txt` and the generated test files.

**Status:** inactive, no commits since 10 Apr 2022. History in [`CHANGELOG.md`](CHANGELOG.md).

## What is in `lib/tst.ex`

| Function | What it does |
| --- | --- |
| `Tst.build(path)` | reads the file and passes the result to `read/1` |
| `Tst.read({:ok, content})` | splits the content on `,` and converts each part with `evo/1` |
| `Tst.read({:error, reason})` | returns the string `"Erro : <reason>"` |
| `Tst.evo(elem)` | `String.to_integer/1` |
| `Tst.another(p1, p2)` | prints `SHALOM <P1> <P2>` |

## Running

```bash
iex -S mix
iex> Tst.build("numbers.txt")
```

`test/tst_test.exs` is still the Mix template: it calls `Tst.hello/0`, which `lib/tst.ex` does not define.

## Installation

If [available in Hex](https://hex.pm/docs/publish), the package can be installed
by adding `tst` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:tst, "~> 0.1.0"}
  ]
end
```

Documentation can be generated with [ExDoc](https://github.com/elixir-lang/ex_doc)
and published on [HexDocs](https://hexdocs.pm). Once published, the docs can
be found at <https://hexdocs.pm/tst>.
