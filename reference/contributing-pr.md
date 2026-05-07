# Contributing to ParFlow via Pull Request

ParFlow uses a standard GitHub fork-branch-pull workflow. The project is
hosted at https://github.com/parflow/parflow under the LGPL v2.1 license.
This page covers the contribution process from clone to merged PR, with
emphasis on the points where ParFlow diverges from generic OSS practice.

Authoritative source: `CONTRIBUTING.md` in the repository root.

---

## Step 1: Decide whether to open a PR

If your change is one of:

- A bug fix with a clear reproduction
- A new physics option, gated by a key with a default that preserves prior behavior
- A new key, output, file format, or coupling layer
- Documentation improvements

Open a PR. For larger refactors or design questions, file an issue first or
post to the [parflow-users mailing list](https://groups.google.com/g/parflow)
to get the maintainers' input before sinking time into the code.

For "I have a question," use the mailing list, **not** the issue tracker.

---

## Step 2: Fork and clone

On GitHub, click Fork on https://github.com/parflow/parflow. Then:

```bash
git clone https://github.com/<you>/parflow.git
cd parflow
git remote add upstream https://github.com/parflow/parflow.git
git fetch upstream
git checkout -b my-feature upstream/master
```

ParFlow does not have a separate `develop` branch. All work branches off
`master`.

---

## Step 3: Make your changes

The two pieces of ParFlow you will most often touch:

| Where | What you might change |
|-------|----------------------|
| `pfsimulator/parflow_lib/*.c` | Solver, BC, IO, geometry C code |
| `pfsimulator/clm/*.F90` | CLM physics |
| `pftools/python/parflow/` | Python pftools |
| `pftools/*.c`, `*.tcl` | TCL pftools and standalone utilities |
| `pf-keys/definitions/*.yaml` | Add a new input key (then regenerate docs) |
| `test/tcl/`, `test/python/` | Add or update a regression test |
| `docs/user_manual/*.rst` | User manual |
| `examples/*.tcl`, `*.py` | Example decks |

Follow the existing module pattern (see `architecture.md`). New keys go
through `pf-keys/definitions/` so the Python interface, the validator, and
the documentation are regenerated together.

---

## Step 4: Add Doxygen documentation

Reviewers reject submissions without Doxygen headers on every user-visible
function, structure, and macro. Format:

```c
/** @brief brief single line description of function.
 *
 * Longer description of function.
 *
 * @param arg1 description of arg1
 * @param arg2 description of arg2
 *
 * @return description of return value
 */
```

Structures:

```c
/**
 * @brief brief single line description of the structure.
 *
 * Longer description.
 */
typedef struct mystruct {
    /** Field1 description */
    unsigned char field1;
    /** Faces description */
    unsigned char faces;
} MyStruct;
```

For Python use Google-style docstrings:

```python
def my_function(arg):
    """One line summary.

    Longer description.

    Args:
        arg: description.

    Returns:
        description of return.
    """
```

---

## Step 5: Add or extend a regression test

Untested features will not be accepted. Two test directories:

- `test/tcl/` for TCL tests, executed by `ctest` via `tclsh`
- `test/python/` for Python tests, executed by `ctest` via `python`
- `test/correct_output/` for golden output files (`.pfb`, `.silo`, `.nc`)

Pattern:

```tcl
# In test/tcl/my_test.tcl
source pftest.tcl
# ... build run ...
pfrun my_test
pfundist my_test
set passed 1
set sig_digits 4
if ![pftestFile my_test.out.press.00000.pfb \
                "Max diff in pressure" $sig_digits ../../correct_output/my_test_output] {
    set passed 0
}
if $passed { puts "PASSED" } else { puts "FAILED" }
```

Then register the test in `test/tcl/CMakeLists.txt`. Run locally:

```bash
cd build
make check
```

`make check` passes is mandatory. GitHub Actions CI (in `.github/workflows/linux.yml`
and `macos.yml`) reruns the suite plus build matrix on every PR.

---

## Step 6: Format the code

ParFlow uses automated formatters. PRs failing format checks are not merged.

```bash
cd parflow
./bin/pfformat            # apply formatting
./bin/pfformat --check    # check only (no modifications)
```

Required tool versions:

| Tool | Pinned version | What it formats |
|------|----------------|-----------------|
| **Uncrustify** | 0.79.0 | C and C++ source |
| **Black** | 25.12.0 | Python source |

These versions are checked in CI. Local versions older or newer will produce
spurious diffs that fail the CI check. Use a venv for Black:

```bash
python -m venv ~/.venvs/parflow-fmt
source ~/.venvs/parflow-fmt/bin/activate
pip install black==25.12.0
```

The Uncrustify config is in `bin/parflow.cfg`.

---

## Step 7: License and copyright header

Every new C file requires the LGPL header:

```c
/**********************************************************************
 *
 *  Your Copyright statement if needed.
 *
 *  Please read the LICENSE file for the GNU Lesser General Public License.
 *
 *  This program is free software; you can redistribute it and/or modify
 *  it under the terms of the GNU General Public License (as published
 *  by the Free Software Foundation) version 2.1 dated February 1999.
 *
 *  This program is distributed in the hope that it will be useful, but
 *  WITHOUT ANY WARRANTY; without even the IMPLIED WARRANTY OF
 *  MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the terms
 *  and conditions of the GNU General Public License for more details.
 *
 *  You should have received a copy of the GNU Lesser General Public
 *  License along with this program; if not, write to the Free Software
 *  Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA 02111-1307
 *  USA
 ***********************************************************************/
```

ParFlow is governed by the GNU LGPL v2.1. Contributions must be
LGPL-compatible. If your employer requires a different license, contact the
maintainers before opening the PR.

For Fortran files use the same content with `!` comment markers; for Python
use a triple-string at the top of the file.

---

## Step 8: Commit with atomic, granular commits

ParFlow follows the convention "one logical change per commit." A six-file
edit that implements a single new key is one commit, not six. Conversely,
do not bundle an unrelated whitespace cleanup into the same commit as a
solver fix.

```bash
git status
git diff
git add pfsimulator/parflow_lib/my_module.c pf-keys/definitions/my_module.yaml
git commit -m "Add MyModule.NewKey to control X behavior"
```

Commit message style in the repo is "imperative summary; one line; optional
body explaining why." Look at recent merged PRs for examples.

---

## Step 9: Push and open the PR

```bash
git push origin my-feature
```

On GitHub, "Compare & pull request" appears at the top of your fork. Set
base: `parflow/parflow:master`, compare: `<you>/parflow:my-feature`. Title
and description should:

- Summarize what changed and why (link the issue if any)
- Note any new keys or behavior
- Note any backward-incompatible behavior (rare; gate behind opt-in keys)
- Mention test coverage added

The PR template (if present) walks you through these. If absent, write the
description manually.

---

## Step 10: Iterate during review

GitHub Actions CI will:

- Build with several CMake configurations (Hypre, Silo, NetCDF, CLM, GPU)
- Run the regression suite (`make check`)
- Check format (`pfformat --check`)
- Build documentation
- Run optionally on a self-hosted Princeton GPU runner (CUDA, 3.14.1+)

Reviewers will then comment on physics, code style, edge cases, and test
coverage. Push additional commits to your branch; they automatically attach
to the open PR. When approved, a maintainer merges into `master`.

---

## Step 11: Tag a release (maintainers only)

ParFlow follows semantic versioning. Releases are tagged on `master`. The
release notes (`RELEASE-NOTES.md`) are updated by collating PR titles and
descriptions since the prior tag. A Zenodo DOI is generated automatically by
the integrated GitHub-Zenodo hook (occasionally fails; 3.14.1 was issued
specifically because the 3.14.0 Zenodo DOI generation failed).

---

## Common contribution pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| `pfformat --check` fails on otherwise unrelated lines | Wrong Uncrustify or Black version | Pin to 0.79.0 / 25.12.0 |
| `make check` passes locally, CI fails | Local build is missing a CMake option (Hypre, Silo) covered in CI | Reproduce CI matrix locally; build with each option |
| GitHub asks for password and rejects | GitHub deprecated password auth | Use a personal access token (PAT) as the password |
| Reviewer asks for Doxygen | Missed `@brief`, `@param`, `@return` on new function | Add them; reviewers will not waive this |
| New key appears in code but not docs | Edited C only, did not update `pf-keys/definitions/` | Add the YAML entry; rebuild with `-DPARFLOW_ENABLE_KEYS_DOC=ON` and `make ParFlowKeyDoc` |
| Test fails only on macOS CI | Apple Clang miscompilation | Reproduce locally with Apple Clang; consider GCC-only annotation |
| CI cache miss on every commit | Workflow file change invalidates cache hash | Expected (3.14.1 changed cache strategy from manual variable to file hash) |

---

## License and contributor expectations

ParFlow is licensed under the GNU LGPL v2.1
(https://github.com/parflow/parflow/blob/master/LICENSE.txt).

Maintainer expectations for contributions:

- LGPL-compatible code only.
- All new files carry the standard header.
- New physics options are off by default to preserve bit-identical
  reproduction of prior runs.
- Feature additions ship with regression tests.
- Bug fixes ship with a regression test or before/after comparison.
- New keys are documented in the user manual (auto-generated from
  `pf-keys/definitions/`).
- Code passes `pfformat --check` and `make check`.

---

## Where to next

- Repository layout map: `architecture.md`
- Build flags reference: `getting-started.md`
- Add a CLM-specific feature: `coupling-with-clm.md`
- Diagnose a CI failure: `debugging.md`
