# Editor support

`jolt lsp` is a language server (Language Server Protocol 3.17, over stdin
and stdout) for `jolt.workspace`, `jolt.build`, `*.rules` and `*.classes`
files. Any editor with an LSP client can use it; Jolt's VS Code extension
does so out of the box.

## What it does

- **Diagnostics** for the open file, as you type: syntax errors,
  formatting that isn't canonical, and evaluation errors of the tasks,
  rules and classes the file defines (unknown names, type errors, unknown
  rules, tasks and classes, values no rule declares, ...). They use the
  open editors' contents, not only the files on disk, and the workspace's
  default configuration. An error in another file that stops this one from
  evaluating is shown on this file's first line, naming the other file.
  The tasks of included workspaces are known, as in a build; a file of an
  included workspace is checked in that workspace, as if it were built on
  its own.
- **Completion** of task names in `requires`, rule names after
  `use rule.`, class names after `use class.`, the params of the rules a
  task uses (by task-scope address in the task body, as `cxx.defines`, also
  after a family such as `cxx.` on the right side of a use block; by short
  name in a use block and in its `inherit` list), the fields of a result
  after `pp.`, the fields of primitive jobs, configuration names after
  `config =` and `@`, and attributes after `config.`.
- **Hover**: over a task, its documentation (the `#` comments above it)
  and where it is defined; over a param, its type, allowed values, default
  and documentation, also by its short name in a use block; over a rule or
  class, its params; over a result, its rule and its fields.
- **Go to definition** of a task, rule, class, host program or system
  library, and from a path in a recipe to that file.
- **Formatting**, exactly as `jolt fmt` formats. A document with a syntax
  error isn't formatted; the error is reported instead. The code of a
  `python { ... }` block is left as written
  ([Python jobs](rules/python.md)).

The server never runs a job, a host program or anything else, and never
changes `.jolt` or the cache.

## VS Code

The extension is in `editors/vscode` of the Jolt repository. It doesn't
include Jolt: it runs the `jolt` on your `PATH`, or the one the
`jolt.path` setting names, as `jolt lsp`. Syntax highlighting works even
without Jolt; everything else needs it, and the extension shows one error
naming `jolt.path` if it can't run it. The code of a `python { ... }` block
is highlighted as Python, with VS Code's Python grammar.

```sh
cd editors/vscode
npm install
npx @vscode/vsce package
code --install-extension jolt-0.1.0.vsix
```

The extension formats these files with `jolt fmt` every time they are saved,
so recipes stay canonical. To turn that off, set `editor.formatOnSave` to
`false` for the `[jolt]` language in your settings.
