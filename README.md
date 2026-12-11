# Pipeline Library

The Pipeline Library is a collection of GitHub Action (GHA) workflows and actions that can be used to build out CI/CD pipelines.

## Motivation

The core motivation behind this project is to have a modular set of building blocks that can then be arranged to build out different pipelines, depending on what the individual team currently needs. With the advent of LLMs increasing the amount of code being pushed into production, scaling security efforts using standardised templates will be key. Having a modular pipeline setup teams can use to deploy their software with, can help combat some of the challenges. 

## Goal/Scope

The goal with this library was first to build out a proof-of-concept to test how pipeline templates could work and how a consuming service would configure its own pipeline using the templates. The secondary goal is to have an initial version of this library that can be referenced and built upon with additional steps, evolving with the projects the library is servicing.

## Usage

Use the following as a guide for using the templates.

### go-setup/action.yaml 

```yaml
- uses: RJZauner/pipeline-lib/.github/actions/go-setup@v1.0.1
  with: 
    # Go version to install and configure.
    # Default is set to "1.27"
    go_version: "1.27"

    # Whether to enable dependency caching for Go modules.
    # Default is set to "true"
    cache: "true"
```

### go-lint.yaml

```yaml
- uses: RJZauner/pipeline-lib/.github/workflows/go-lint.yaml@v1.0.1
  with: 
    # Go Version setup used for runner 
    # Default is set to "1.27"
    go_version: "1.27"

    # golangci version to use for Linting
    # Default is set to "v2.15"
    golangci_lint_version: "v2.15"

    # Runner image used to execute the lint job.
    # Default is set to "ubuntu-26.04"
    ubuntu_version: "ubuntu-26.04"

```

### go-test.yaml

```yaml
- uses: RJZauner/pipeline-lib/.github/workflows/go-test.yaml@v1.0.1
  with:
    # Go version to set up for running tests.
    # Default is set to "1.27"
    go_version: "1.27"

    # Coverage mode passed to Go test coverage tooling.
    # Default is set to "atomic"
    cover_mode: "atomic"

    # Extra arguments passed to the test command.
    # Default is set to "--race ./..."
    test_args: --race ./...

    # Runner image used to execute the test job.
    # Default is set to "ubuntu-26.04"
    ubuntu_version: "ubuntu-26.04"

    # Artifact or output name for the generated coverage data.
    # Default is set to "coverage"
    output_name: "coverage"

    # File path where coverage output is written.
    # Default is set to "coverage.out"
    output_path: "coverage.out"
```

### go-build-push.yaml

```yaml
- uses: RJZauner/pipeline-lib/.github/workflows/go-build-push.yaml@v1.0.1
  with:
    # Runner image used to execute the build job.
    # Default is set to "ubuntu-26.04"
    ubuntu_version: "ubuntu-26.04"

    # Container registry hostname.
    # Default is set to ghcr.io
    registry: ghcr.io

    # Target platform for the container build.
    # Default is set to linux/amd64
    platform: linux/amd64

    # Whether to push the built image to the registry.
    # Default is set to false
    push_to_registry: false

    # Build cache import configuration.
    # Default is set to "type=gha"
    cache_from: "type=gha"

    # Build cache export configuration.
    # Default is set to "type=gha,mode=max"
    cache_to: "type=gha,mode=max"

    # Build context path passed to the container builder.
    # Default is set to "."
    build_context: "."

    # Target build stage inside the Dockerfile.
    # Default is set to "prod"
    build_target: "prod"
```

### go-vulncheck.yaml

```yaml
- uses: RJZauner/pipeline-lib/.github/workflows/go-vulncheck.yaml@v1.0.1
  with:
    # Runner image used to execute the workflow job.
    # Default is set to "ubuntu-26.04"
    ubuntu_version: "ubuntu-26.04"

    # Path to the Go module or version file.
    # Default is set to "go.mod"
    go_version_file: "go.mod"

    # Go package pattern targeted by the workflow.
    # Default is set to "./..."
    go_package: "./..."
```
