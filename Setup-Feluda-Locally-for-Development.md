With the release of [Feluda v0.0.9](https://github.com/tattle-made/feluda/releases/tag/feluda-0.9.0), it is now available as a Python package, and some operators have been separated into standalone Python packages. This update simplifies Feluda's use for developers and researchers. This documentation provides instructions on setting up Feluda for contributing to the python packages.

> [!IMPORTANT]  
> If you are looking to setup an older version of Feluda i.e. `v0.0.8` and before, follow [this page](https://github.com/tattle-made/feluda/wiki/Setup-Feluda-Locally-for-Development-(v0.0.8-and-before)) for the detailed documentation.

## Step 0 - Prerequisites
- Python and Git
- Ensure `uv` is installed - download [uv](https://github.com/astral-sh/uv) by following its [official installation documentation](https://docs.astral.sh/uv/). Feluda uses `uv` to manage and develop the python packages. [(more information on uv)](https://astral.sh/blog/uv) 

## Step 1 - Cloning the Repository
First step is to clone the repo. You can also [fork](https://github.com/tattle-made/feluda/fork) and clone the repo

```sh
git clone https://github.com/tattle-made/feluda.git
cd feluda/
```

> [!NOTE]  
> We merge all our code to the `development` branch first, so if you are interested in contributing to `feluda`, please make a copy of the `development` branch and raise a PR against it.

## Step 2 - Installing Feluda Package and Other Development Dependencies
1. Create a virtual environment
`uv` recommendeds that all python packages be installed in a virtual environment. Generally, it is considered a good practice not to modify a Python system installation's environment.

```sh
uv venv
source .venv/bin/activate
``` 

2. Install `feluda` and other `dev` dependencies
```sh
uv pip install .
uv pip install ".[dev]"
```

3. Install `pre-commit` hooks
```
pre-commit install
pre-commit install --hook-type commit-msg
```
This sets up the feluda package, making it ready for development. 

## Step 3 - Installing Dependencies for Operator's
- To use the python packages of the operators install the required dependencies for them.
- You will need to install the dependencies separately for each operator you wish to use/develop.

Below is an example of installing dependencies for a single operator. Let's say we wish to install dependencies for the `image-vec-rep-resnet` operator. Each operator folder has its own `pyproject.toml` files. (Make sure that virtual environment is actiavted)

```sh
uv pip install -r operators/image_vec_rep_resnet/pyproject.toml
```

### Running the Test for the Operator
To properly check if the operator has been installed and working properly, you can run the test for the operator.
```sh
uv run -m unittest operators/image_vec_rep_resnet/test.py
```

More information about Operators can be found [here](https://github.com/tattle-made/feluda/wiki/Operators)

-------
#### :computer: Feluda and its Operators are now successfully setup locally for development.
-------

## Step 4 - Running Integration Tests
This is an optional test, but if you wish to see `feluda` and its `operators` in action, then an integration test is an ideal way to do that. 
Below is an example on running the integration test for `feluda` and the `image_vec_rep_resnet` operator. All integration tests can be found in [`tests/feluda_integration_tests`](https://github.com/tattle-made/feluda/tree/main/tests/feluda_integration_tests)

1. Build the `image_vec_rep_resnet` as a binary distribution
```sh
uv build --wheel operators/image_vec_rep_resnet/
```
This will create a build `.whl` file in the `dist/` folder in root of the codebase.

2. Install the built package
```
uv pip install dist/<file_name>.whl
```   
3. Run the integration test
```sh
uv run -m unittest tests/feluda_integration_tests/test_01_feluda_and_image_vec_rep_resnet.py
```

## Running Unit Tests
All the unit tests can be found in [`tests/feluda_unit_tests`](https://github.com/tattle-made/feluda/tree/main/tests/feluda_unit_tests)
```sh
uv run -m unittest discover -s tests/feluda_unit_tests -p 'test_*.py'
```

## Updating Dependencies for Feluda and its Operators
To update the dependencies we have written a custom script that automatically updates each dependency version for all python packages.

```sh
# update lock file
uv lock --upgrade
# run the script from root
uv run -m scripts.toml_dependencies_update_script
```

To upgrade a single package to the latest version, while retaining the locked versions of all other packages:
```sh
uv lock --upgrade-package <package>
# OR
uv lock --upgrade-package <package>==<version>

# then run the script from root
uv run -m scripts.toml_dependencies_update_script
```