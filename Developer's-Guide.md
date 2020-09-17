## Requirements
- Python 3.6 or above
- [lxml](https://pypi.org/project/lxml/)
- [zope.interface](https://pypi.org/project/zope.interface/)

## Setting up project

```bash
# 1. Create a fork of this repository
# 2. Clone your fork
git clone https://github.com/<your-username>/cp-cli.git

# 3. Change directory to the cloned directory in your local system
cd cp-cli

# 4. Set up a virtual environment
python -m venv venv
source venv/bin/activate # Activate the virtual environment

# 5. Install a project in editable mode
pip install --editable .

# You're good to go! 🥳 
```

## Testing

Running the tests requires [tox](https://tox.readthedocs.io/en/latest/index.html)

### Running Tests
- To run all the tests:
```bash
tox
```

- To run the tests on a specific tox environment, use `-e <name>` with an environment name from [`tox.ini`](https://github.com/adityaa30/cp-cli/blob/master/tox.ini). For example:

```bash
# Run only the `typing` tests
tox -e typing

# Run multiple tests
tox -e typing,py,flake8
```

- To pass command-line options to pytest, add them after `--` in your call to [tox](https://tox.readthedocs.io/en/latest/index.html). Using `--` overrides the default positional arguments defined in [`tox.ini`](https://github.com/adityaa30/cp-cli/blob/master/tox.ini), so you must include those default positional arguments after `--` as well:

```bash
tox -e py -- tests/test_<some-test-file>.py
```


