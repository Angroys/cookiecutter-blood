# cookiecutter-blood: a Cookiecutter alternative in Blood for local project templates

cookiecutter-blood is a rewrite in [Blood](https://github.com/anomalyco/blood) of the core part of [Cookiecutter](https://github.com/cookiecutter/cookiecutter) that creates projects from local template folders as one program of about 1 MB with no Python. It stops with a file and line message on anything unsupported instead of guessing, and it is not a full copy of Cookiecutter yet. Blood is pre-alpha, this version was written for Blood 0.0.23 so later versions may not build it, and the project is not affiliated with Cookiecutter or its authors.

Anything it does not support stops the run with a message that names the file and line. It does not
print a guess.

> Blood is pre-alpha. This was written for Blood 0.0.23 and later versions may not build it.
> This project is not affiliated with Cookiecutter or its authors.

> **Not a full copy yet.** This first version does part of what Cookiecutter does. The goal is an exact copy, and the missing parts
> are listed below.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build and test

```sh
blood build cutter.main -o cookiecutter-blood
blood test
```

## Use

```sh
cookiecutter-blood path/to/template                          # asks for each variable
cookiecutter-blood --no-input -o out path/to/template        # uses the defaults
cookiecutter-blood --no-input path/to/template name="My App" license=MIT
```

`cookiecutter-blood --help` lists the options.

What works:

- `cookiecutter.json`: texts, choices, yes/no, dictionaries, `_private` and `__rendered` variables,
  `__prompts__`, `_copy_without_render`, `_new_lines`, `trim_blocks` and `lstrip_blocks` in
  `_jinja2_env_vars`, and templates that offer several templates.
- Rendered folder names, file names and contents. Binary files are copied. Line endings and
  permissions are kept.
- Jinja2 tags: `if`, `for` (with `if`, `else` and `loop`), `set`, `include`, `raw`, comments, `now`
  with `'utc'` or `'local'`, and whitespace control.
- Jinja2 expressions: whole-number arithmetic, comparisons, `and`, `or`, `not`, `in`, `~`,
  `a if b else c`, lists, tuples, dictionaries, indexing, slices and `range()`.
- Filters: `capitalize`, `count`, `default` (`d`), `dictsort`, `first`, `indent`, `int`, `join`,
  `jsonify`, `last`, `length`, `list`, `lower`, `replace`, `reverse`, `slugify`, `sort`, `string`,
  `title`, `trim`, `upper`.
- The common tests (`is defined`, `is none`, `is odd` and so on) and Python text and dictionary
  methods such as `.lower()`, `.replace()`, `.split()`, `.startswith()`, `.items()` and `.get()`.

## What differs on purpose

- **Hooks are off.** Cookiecutter runs a template's scripts by default. Here they run only with
  `--accept-hooks=yes`, or after a yes with `--accept-hooks=ask`. A hook is a program with all your
  rights, and nothing confines it.
- **Nothing is written outside the output folder.** Absolute paths, `..` and links inside an existing
  project are refused. The original follows them.
- **Links in a template must stay inside the template.**
- An unsupported tag, filter, test or function is refused even in a branch that would not run.
- A file that is not UTF-8 and has no template tags is copied; the original stops.
- `~/.cookiecutterrc` is not read and no replay file is written.

## What is missing

- Templates from Git, URLs or zip files, and the options `--checkout`, `--replay`, `--replay-file`,
  `--config-file`, `--debug-file`, `--verbose` and `--list-installed`.
- `extends`, `block`, `macro`, `import`, `call`, `filter`, `with`, `do`, custom extensions, `uuid4()`
  and `random_ascii_string()`.
- Other filters and tests, `/`, `**`, `%` formatting, `.format()`, decimal arithmetic, slices with a
  step, and numbers beyond 64 bits.
- `slugify` on non-ASCII text, and time zones other than `utc` and `local`.
- `pre_prompt` hooks, and input for hooks: their standard input is empty.
- Printing the whole `cookiecutter` variable; `{{ cookiecutter|jsonify }}` works.
- Windows and Linux are untested.

## Measured

Compared with Cookiecutter 2.7.1 on Python 3.12, on an Apple silicon Mac. The machine was busy with
other work, so treat the times as approximate. Middle value of five runs; memory is the peak.

| Task | Cookiecutter | cookiecutter-blood |
| --- | --- | --- |
| Start (`--version`) | 0.30 s, 45.8 MB | under 0.01 s, 2.2 MB |
| Small template | 0.31 s, 48.2 MB | under 0.01 s, 2.7 MB |
| 300 files, 20-step loop in each | 1.93 s, 51.4 MB | 0.05 s, 2.8 MB |

Both wrote the same files for the last task.

About 11,800 random and hand-written snippets were also rendered by both programs. Nearly half of them
are wrong on purpose and fail in both. Wherever both printed something, the text was identical. In
3 to 4% this program refused what the original prints. In 2 the original stopped on an error in a part
that never runs, and this program did not.

## Credit and licence

Cookiecutter is by Audrey M. Roy Greenfeld and contributors, under the BSD 3-Clause licence, which
this rewrite also uses. The list of binary file types comes from
[binaryornot](https://github.com/binaryornot/binaryornot) (MIT). Both texts are in
[LICENSE](LICENSE). The template language follows the behaviour of
[Jinja2](https://github.com/pallets/jinja) and the `slugify` filter that of
[python-slugify](https://github.com/un33k/python-slugify); no code was copied from them.

## Questions

### Can cookiecutter-blood replace Cookiecutter?

Only for local template folders that stay within the supported Jinja2 subset, and note that it is a first version built for pre-alpha Blood 0.0.23 with Windows and Linux untested. It does not support templates from Git, URLs, or zip files, config or replay files, `pre_prompt` hooks, or Jinja2 features like `extends`, `block`, `macro`, `import`, `uuid4()`, and decimal arithmetic. Hooks are also off by default unless `--accept-hooks=yes` or `--accept-hooks=ask` is passed.

### How does cookiecutter-blood compare to Cookiecutter in speed and memory?

In approximate 5-run medians measured by this project on an Apple silicon Mac against Cookiecutter 2.7.1 on Python 3.12, rendering a small template took under 0.01 s and 2.7 MB of peak memory versus 0.31 s and 48.2 MB. Rendering 300 files with a 20-step loop in each took 0.05 s and 2.8 MB versus 1.93 s and 51.4 MB, producing the same files.

### How does cookiecutter-blood handle Cookiecutter hooks and output paths?

Unlike Cookiecutter, it leaves template hooks off by default and only runs them with `--accept-hooks=yes` or after confirmation with `--accept-hooks=ask`, with empty standard input. It also refuses to write outside the output folder via absolute paths, `..`, or links inside an existing project, and requires links in a template to stay inside the template.
