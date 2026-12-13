# CI/CD Tools and Practices Final Project

**Project name:** ci-cd-final-project — Counter microservice CI/CD pipeline

This repository contains my Final Project for the Coursera course **CI/CD Tools and Practices** (IBM Skills Network).
It is a Python Flask RESTful microservice that lets users create, read, update, delete and list counters,
together with:

- a **GitHub Actions** CI workflow (`.github/workflows/workflow.yml`) that checks out the code, installs dependencies, lints with **flake8** and runs the unit tests with **nose**;
- **Tekton** tasks (`.tekton/tasks.yml`): `cleanup` (empties the pipeline workspace) and `nose` (runs the unit tests);
- an **OpenShift Pipeline** (cleanup → git-clone → flake8 → nose → buildah → deploy) that builds the image and deploys the app to the OpenShift cluster.

## Usage

This repository is to be used as a template to create your own repository in your own GitHub account. No need to Fork it as it has been set up as a Template. This will avoid confusion when making Pull Requests in the future.

From the GitHub **Code** page, press the green **Use this template** button to create your own repository from this template.

Name your repo: `ci-cd-final-project`.

## Setup

After entering the lab environment you will need to run the `setup.sh` script in the `./bin` folder to install the prerequisite software.

```bash
bash bin/setup.sh
```

Then you must exit the shell and start a new one for the Python virtual environment to be activated.

```bash
exit
```

## Tasks

1. Create the CI workflow with GitHub Actions (checkout, install dependencies, lint with flake8, run unit tests with nose).
2. Create the `cleanup` and `nose` Tekton tasks.
3. Create the CD pipeline in OpenShift Pipelines: cleanup, git-clone, flake8, nose, buildah and openshift-client deploy.

## License

Licensed under the Apache License. See [LICENSE](/LICENSE)

## Author

Skills Network

## <h3 align="center"> © IBM Corporation 2023. All rights reserved. <h3/>
