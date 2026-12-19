# lest

lest is a test framework for [lucash](https://github.com/cardmagic/lucash), in the style of vitest. lucash is a regular old bash shell with modern progressive typing. lest is a lucash package: you get it from GitHub with `import`, and lucash runs it.

> **Status: early.** No code is in this repo yet. lest needs lucash features that are not in a lucash release yet: blocks on calls, the `block` type, and JSON values. They are on the lucash branch `feat/blocks-on-calls`.

## A test file

```bash
# typed: strong
import { describe, it, expect, run } from "gh:cardmagic/lest@^0"
import { add } from "./math.lsh"

describe "add" do
  it "adds two numbers" do
    expect "$(add 2 3)" to-be 5
  done

  it "rejects text" do
    run -2 add 2 x
    expect "$stderr" to-contain "must be a number"
  done

  it "adds negatives" { expect "$(add -1 -2)" to-be -3 }
done
```

```console
$ lest
```

- `describe` and `it` take a block. Each test runs in its own subshell, so a test cannot change the variables, the functions, or the folder of the next test.
- `expect ACTUAL MATCHER EXPECTED` checks a value. A failure shows the file, the line, and a diff.
- `run` runs a command and keeps its status, stdout, and stderr.
- A test file is a lucash file, so `lsc` checks its types before it runs.

## Goals

1. **Typed from end to end.** Each file of lest is `# typed: strong`. A strong test file can import lest, and `lsc` checks each call to lest.
2. **One process per test file, and one subshell per test.** A test that calls `exit 0` fails. It does not pass.
3. **Familiar.** The names come from vitest and Jest: `describe`, `it`, `before-each`, `after-each`, `expect`, `-t`, `-u`, and `it-only`.
4. **Made for shell scripts.** Mocks of commands with files on `PATH`, temporary folders, snapshots of command output, and transcript tests in Markdown.
5. **Output for people and for tools.** A readable report, and also TAP, JUnit, JSON, GitHub annotations, and a short report for AI agents.

## Install

Until lucash can import `gh:` packages, put a copy of lest in your project, for example as a git submodule in `vendor/lest`, and import `./vendor/lest/mod.lsh`.

## License

MIT. See [LICENSE](LICENSE).
