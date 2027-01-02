# acmpy

Python implementation of the Algebraic Collective Model (ACM). Package code is in `src/acmpy`; tests are in `tests/` at the project root
(outside the package, so they aren't shipped in the wheel). Developer scripts that aren't part of the library are in
`scripts/`: `scripts/debug/` (throwaway experiments) and `scripts/performance/` (profiling). They import `acmpy`,
so running them needs the editable install.

## Environment
- Always use the project venv: `venv/bin/python`, `venv/bin/pytest`. Don't install packages without asking.
- Package metadata, dependencies and build backend (setuptools): `pyproject.toml` in the project root.
  Runtime dependencies are only `numpy`, `scipy` and `sympy`; add any new runtime import to `dependencies` there.
- The editable install (`pip install -e .` from the project root) is only needed to import `acmpy` from
  notebooks or scripts outside `src/`. Tests and mypy don't need it.
- SO(5) Clebsch-Gordan data must be at `~/so5cg-data/` (see README "Data Files").
- Pinned versions: `requirements.txt` in the project root. After changing the venv, regenerate it with
  `venv/bin/python -m pip freeze --exclude-editable > requirements.txt` (the editable `acmpy` is installed separately).

## Commands
Run all commands from the project root.
- Tests: `venv/bin/python -m pytest -q` (config in `[tool.pytest.ini_options]` in `pyproject.toml`)
- Doctests: `venv/bin/python -m pytest -q --doctest-modules src/acmpy` (only the docstring examples; currently 2)
- Type check: `venv/bin/mypy` (config in `[tool.mypy]` in `pyproject.toml`)
- Run an example: `venv/bin/python -c "from acmpy.examples.section_3 import Example_3_3_a; Example_3_3_a.run()"`
- Docs: `cd doc && make html`

Expected baseline: all tests and doctests pass with no warnings, and mypy reports no issues.
Treat any new failure, warning or mypy error as something to fix, not ignore.

## mypy
- Config is `[tool.mypy]` in `pyproject.toml`: `files = ["src/acmpy", "tests", "scripts/performance"]`,
  `mypy_path = "src"`, `ignore_missing_imports` and `check_untyped_defs`. Paths are relative to the project root,
  so run mypy from there.
- `check_untyped_defs` means test function bodies are type-checked too, so test code must type-check.
- `scripts/debug/` holds throwaway experiments and is not type-checked.
- Don't add the `numpy.typing.mypy_plugin`; it is deprecated since NumPy 2.3.
- Use `# type: ignore[<code>]` only for deliberate misuse, such as tests that check a `TypeError`.

## Conventions
- Type hints on all functions; code must pass mypy.
- Docstrings in numpydoc style (Sphinx builds the docs from them).
- Test files: `tests/test_<module>.py`.
- Compare arrays in tests with `np.testing.assert_allclose(actual, expected, rtol=1e-5, atol=1e-8)`
  for approximate equality, or `np.array_equal` for exact equality. Don't use the `pytest-allclose` plugin.
- Library functions annotated `-> float` must return a Python/NumPy float, not a SymPy expression:
  use `math.sqrt`, not SymPy's `sqrt`, in numeric code.
- Convert NumPy scalars with `float(...)` before passing them to SymPy.
- IDE is PyCharm; don't edit files in `.idea/`.
