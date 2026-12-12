# Python Flask Demo Application

A lightweight Flask application that displays system information and live monitoring data, including CPU, memory, disk, network, and process details.

## Repository

Source code: <https://github.com/azigani/python_pipeline_cicd>

[![CI](https://github.com/azigani/python_pipeline_cicd/actions/workflows/ci-build.yaml/badge.svg?branch=master)](https://github.com/azigani/python_pipeline_cicd/actions/workflows/ci-build.yaml)

## Run locally

Requirements: Python 3.12. GNU Make is used by the project commands on Linux, WSL, and macOS.

Clone the repository:

```bash
git clone https://github.com/azigani/python_pipeline_cicd.git
cd python_pipeline_cicd
```

Run the unit tests and start the application:

```bash
make test
make run
```

The application listens on <http://localhost:5000>.

On Windows without WSL, the tests can be run directly from Command Prompt:

```cmd
py -3.12 -m venv src\.venv312
src\.venv312\Scripts\python.exe -m pip install -r src\requirements.txt
src\.venv312\Scripts\python.exe -m pytest -v
```

## Container

Build and run the image locally:

```bash
docker build -f build/Dockerfile -t python_pipeline_cicd .
docker run --rm -it -p 5000:5000 python_pipeline_cicd
```

GitHub Actions runs linting and tests on pushes and pull requests. Pushes to `master` build and publish the image to GitHub Container Registry; GitHub releases publish versioned image tags.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
