# acmpy: Algebraic Collective Model in Python
*Arthur Ryman, last updated 2027-01-01*

## Project Structure

The code for this project is stored in a GitHub repository named
[`agryman/acmpy`](https://github.com/agryman/acmpy).

The code is developed using PyCharm. 
The `.idea` directory contains PyCharm files.

The Python code is contained in the `src/acmpy` directory.
The tests are in the `tests` directory.
Developer scripts that are not part of the package are in the `scripts` directory:
`scripts/debug` contains throwaway experiments and `scripts/performance` contains profiling scripts.
The scripts import `acmpy`, so they need the editable install (see below).
The package metadata and dependencies are defined in `pyproject.toml` in the project root directory.

## Virtual Environment

This project runs in a Python 3 virtual environment
named `venv` that is created using the `venv` module.
See <https://docs.python.org/3/tutorial/venv.html> for information
about using virtual environments.

Create the virtual environment as follows.
Open a terminal window and change the current directory to the root directory of the `acmpy` project.
Then run the following command.

```shell script
python3 -m venv venv
```

This creates the `venv` directory and copies a set of files and directories into it.
The `venv` directory will not be checked in to git because it is excluded by the `.gitignore` file.

Activate the `venv` virtual environment:

```shell script
source venv/bin/activate
```

Alternatively, the `acmpy` project `bin` directory contains the `activate.sh`
shell script for activating the `venv` virtual environment:

```shell script
. bin/activate.sh
```

Install the required Python packages using `pip` as follows.
First install the latest version of `pip`.

```shell script
pip install -U pip
```

Next install the Python packages required to run, test, type check, and document the code:

```shell script
pip install numpy pandas matplotlib jupyter mypy pytest pytest-mypy
pip install Sphinx sphinx-math-dollar numpydoc
pip install sympy scipy
pip install setuptools build twine
```

The package is built with `setuptools`, as specified in `pyproject.toml`.
Note that since Python 3.12, `venv` no longer installs `setuptools` by default.

To import `acmpy` from Jupyter notebooks or from scripts outside the `src` directory,
install the source code as an editable package.
Run this command in the project root directory:

```shell
pip install -e .
```

The tests and type checks do not need the editable install.

Finally, save the exact version information, so you can reliably reproduce the environment.
Run this command in the project root directory:

```shell script
pip freeze --exclude-editable > requirements.txt
```

The `--exclude-editable` option omits the editable `acmpy` package,
which is installed separately as shown above.

The virtual environment is now set up.
If you are using an integrated development environment like IntelliJ or PyCharm, configure
the project to use the Python interpreter in the virtual environment.
Its path relative to the project root is `venv/bin/python`.

To install the packages listed in `requirements.txt` into a new virtual environment:

```shell script
pip install -r requirements.txt
```

To list the installed modules:

```shell script
pip list
```

To launch the Python interpreter:

```shell script
python
```

To launch the Jupyter notebook server:

```shell script
jupyter notebook
```

To use `tikzmagic` in a Jupyter notebook, install it as follows:

```shell script
pip install git+https://github.com/mkrphys/ipython-tikzmagic.git
```

To deactivate the virtual environment:

```shell script
deactivate
```

## Building and Publishing

The package metadata is defined in `pyproject.toml`.
This `README.md` file is used as the package description on PyPI.
To build the source distribution and wheel, run this command in the project root directory:

```shell script
python -m build
```

The distribution files are written to the `dist` directory.
To upload them to PyPI:

```shell script
twine upload dist/*
```

Remember to increment `version` in `pyproject.toml` before each upload,
because PyPI won't accept a version that has already been uploaded.

## Documentation

This project uses `Sphinx` for documentation.

The documentation is contained in the `doc` directory.
The documentation is generated from docstrings embedded in the Python source code.
To build the HTML documentation, do the following:

```shell script
cd doc
make html
```

The HTML documentation will be generated in the `doc/_build/html` directory.
Open the `index.html` file in a Web browser.

## Tests

This project uses `pytest` for testing.

Tests are placed in the `tests` directory in the project root
and are named using the prefix `test_`. For example, the tests for `src/acmpy/so5cg.py`
are defined in the file `tests/test_so5cg.py`.
Some tests read test data from CSV files in the `generated` directory.

The `pytest` settings are in the `[tool.pytest.ini_options]` section of `pyproject.toml`.
To run all the tests, run the following command in the project root directory:

```shell script
pytest
```

Tests are also included in the docstrings of the Python source files.
To run the docstring tests, run the following command in the project root directory:

```shell script
pytest --doctest-modules src/acmpy
```

## Type Checking

This project uses `mypy` for type checking.
The `mypy` settings are in the `[tool.mypy]` section of `pyproject.toml`.
To type check the code, run the following command in the project root directory:

```shell script
mypy
```

## Data Files

This project requires precomputed SO(5) > SO(3) Clebsch-Gordan coefficients.
They were computed by T.A. Welsh and distributed with the Maple ACM code
described in [WR2015](https://doi.org/10.1016/j.cpc.2015.10.017)
(CPC Program Library catalogue identifier AEYO_v1_0).

The coefficients are supplied in three zip files, which are stored in the
`data/so5cg` directory:

| File | Contents |
|------|----------|
| `so5cg-data13.zip` | coefficients for v2 = 1 and v2 = 3 |
| `so5cg-data24.zip` | coefficients for v2 = 2 and v2 = 4 |
| `so5cg-data56.zip` | coefficients for v2 = 5 and v2 = 6 |

Each zip file extracts into a top-level `so5cg-data/` directory.
To install the data in the default location `~/so5cg-data/`,
run the following commands in the project root directory:

```shell script
for z in data/so5cg/*.zip; do unzip -n "$z" -d ~; done
```

This creates the subdirectories `v2=1` through `v2=6`
(about 2,400 files, 244 MB).

To use a different location, extract the files there and configure
the base directory before computing any coefficients:

```python
from acmpy.so5_so3_cg import SO5CGConfig
SO5CGConfig.set_base_directory('/path/to/so5cg-data/')
```

Note that the tests in `tests/test_so5cg.py` always read from `~/so5cg-data/`.
