# Acknowledgements-rs

`acknowledge` is a CLI tool for generating list of acknowledgements based on your `Cargo.toml` file.

It works with github and gitlab APIs. Only public repos are supported.

## Install

```
cargo install acknowledgements-rs
```

## Usage

```
acknowledge is a simple CLI tool to analyze dependencies of a Cargo (rust) project and produce an ACKNOWLEDGEMENTS.md file listing (major) contributors of your dependencies

Usage: acknowledge [OPTIONS] [COMMAND]

Commands:
  clear-cache      Clears cache
  create-rc        Writes a default .acknowledgementsrc file
  create-template  Writes a starter template for the selected format
  help             Print this message or the help of the given subcommand(s)

Options:
  -p, --path <PATH>...
          Path(s) to project root(s) for analysis: a Cargo or npm project. Repeatable,
          so several projects can be merged into a single output file, and may also be
          set in a `.acknowledgementsrc`
  -g, --gh-token <GH_TOKEN>
          Running Acknowledgements on any project of reasonable size you're likely to face rate limits. Please provide a personal access token
      --mailto <MAILTO>
          Email address for the ecosyste.ms polite pool, which avoids rate limits
  -o, --output <OUTPUT>
          Output file path, defaults to project path if not provided
  -m, --mention
          Whether to include @ (at) symbol in front of a github user's name
  -f, --format <FORMAT>
          Format of the output file [default: NameAndCount]
  -b, --breadth <BREADTH>
          Breadth of scan, whether to include optional, build and dev deps contributors [default: NonOpt]
  -c, --contributions-threshold <CONTRIBUTIONS_THRESHOLD>
          Min number of contributions to be included in the list, doesn't apply to sole contributors [default: 2]
  -s, --sources <SOURCES>
          List other sources, not specified in Cargo.toml
  -t, --template <TEMPLATE>
          Use your own template. See https://github.com/anvlkv/acknowledgements/blob/main/src/template.md?plain=1 for reference
  -h, --help
          Print help
  -V, --version
          Print version
```

### Options

#### Paths

`-p/--path` can be given more than once (or with several space-separated values), so several
projects are merged into a single acknowledgements file:

```
acknowledge -p ./backend -p ./frontend
```

Each path is analysed independently; the ecosystem (Cargo or npm) is detected from the
manifest present in it. The default output is written next to the first path.

#### Scaffolding config and templates

`create-rc` writes a default `.acknowledgementsrc`, and `create-template` writes a starter
Handlebars template. Both accept `-p/--path` (file or directory, defaulting to the current
directory) and `-f/--format` to pick the format:

```
acknowledge create-rc --path . --format DepAndNames
acknowledge create-template --path ./my-template.md --format NameAndDeps
```

Existing files are not overwritten.

#### Config file

Instead of passing every option on the command line, put defaults in a `.acknowledgementsrc`
(TOML) file. It is looked up in the current directory and its ancestors, then in your home
directory; the `ACKNOWLEDGEMENTS_RC` environment variable overrides that search with an
explicit path. Options passed on the command line always take precedence.

```toml
paths = ["backend", "frontend"]
sources = ["https://github.com/foo/bar"]
format = "dep-and-names"
breadth = "all"
mention = true
contributions-threshold = 3
output = "ACKNOWLEDGEMENTS.md"
template = "my-template.md"
mailto = "you@example.com"
```

Keys and enum values are kebab-case (e.g. `build-and-dev`, `name-and-count`); on the command
line the same options use the variant names shown below (e.g. `-b BuildAndDev`).

#### Github access token

Be sure to provide one if you're waiting for limit reset for too long or too often. No permissions are needed for this token.

#### ecosyste.ms polite pool

Provide `--mailto you@example.com` (or set `mailto` in `.acknowledgementsrc`) so ecosyste.ms can place your requests in their priority polite pool and avoid rate limits. The address is remembered in the cache like the GitHub token.

#### Sources

Links any repos not discoverable via `Cargo.toml`

#### Breadth

- `NonOpt` - Non-optional dependencies
- `All` - All dependencies
- `BuildAndDev` - All dependencies including `[build-dependencies]` and `[dev-dependencies]`

#### Format

- `NameAndCount` - Name of the contributor and count of contributions
- `DepAndNames` - Name of the dependency, names of contributors
- `NameAndDeps` - Name of the contributor, names of dependencies where they contributed


## Examples

- [`NameAndCount`](https://github.com/anvlkv/acknowledgements/blob/main/ACKNOWLEDGEMENTS.md) - `acknowledge -p .`
- [`DepAndNames`](https://github.com/anvlkv/acknowledgements/blob/main/ACKNOWLEDGEMENTS-DepAndNames.md) - `acknowledge -p . -f DepAndNames`
- [`NameAndDeps` ](https://github.com/anvlkv/acknowledgements/blob/main/ACKNOWLEDGEMENTS-NameAndDeps.md) - `acknowledge -p . -f NameAndDeps`
- [`BuildAndDev`](https://github.com/anvlkv/acknowledgements/blob/main/ACKNOWLEDGEMENTS-BuildAndDev.md) - `acknowledge -p . -b BuildAndDev`
