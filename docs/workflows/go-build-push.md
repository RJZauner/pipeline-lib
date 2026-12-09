# Go Build and Push Workflow

A configurable workflow that builds a container image and pushes it to the GitHub registry. Currently only Go-based projects are supported.

---- 

## Release Notes v1

* Allows user to set the ubuntu version of the runner using input variable
* Allows user to set the registry using input variable
* Allows user to set the target platform of the build using input variable
* Allows user to set the cacheing strategy of the pipeline using `cache_to` and `cache_from` input variables
* Allows user to set the whether or not the image should be pushed to the registry using input variable
* Allows user to configure the build context and build target using input variables
* Defines defaults for each input variable for quick prototyping
* Sets image tag during build based on git information
* Passes build arguments to the docker build for `VERSION` and `COMMIT`
