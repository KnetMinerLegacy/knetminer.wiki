This page is dedicated to Knetminer developers, willing to work with Docker for deploying and testing the application.

This might also be useful to address Knetminer running issues (see the troubleshooting section).

[Here][INTRO.10] you find more documentation on the internal software organisation for Knetminer.

[INTRO.10]: https://github.com/Rothamsted/knetminer/wiki/1.-KnetMiner-web-server-overview

### Building Docker images

We recommend that you use the [docker-build-image.sh script][DK.5] to build and test a new Docker image for KnetMiner. This requires that you first download (`git clone`) our codebase. The script runs `docker build` commands, after having prepared the local environment (eg, Maven build with the right profile).

So, to build from scratch and from the master branch in our repository you should perform the following:

```bash
git clone https://github.com/Rothamsted/knetminer # Or another fork/branch
cd knetminer/docker
# Most of the time, you don't need to rebuild the bare image, so you can omit --bare
./docker-build-image.sh [--bare]
# The script doesn't push to github
```

This requires Bash and *NIX environment (tested on Linux and macOS). Windows WSL should work with it too.  

If you rebuild the main image without touching the bare one, the latter is taken from [our GitHub packages][DK.15]. As mentioned above, we auto-update our GH packages images automatically, upon changes on our github code base, although the corresponding rebuild might be delayed up to 24 hours.  

Note that our image build script only builds images locally, it doesn't push them on GH packages. See our [continuous integration scripts][DK.20] for an example of how to do that (you'll need proper GitHub credentials and authorisations).

[DK.5]: https://github.com/Rothamsted/knetminer/blob/master/docker/docker-build-image.sh
[DK.10]: https://github.com/Rothamsted/knetminer/pkgs/container/knetminer
[DK.15]: https://github.com/orgs/Rothamsted/packages
[DK.20]: https://github.com/Rothamsted/knetminer/blob/master/ci-build/build-after.sh


### Building with different image tags/versions

You can interact with the Docker tagging (i.e., versioning) mechanism to build different versions of KnetMiner images. For instance, the following builds the image with a 'mytag' version (instead of 'latest', which is the implied tag when nothing is specified), and also builds and uses the bare image with the 'mytage-bare' (if not specified, is the same as the image tag, 'latest' when none is given):

```bash
# Build the base image and assign it to the 'mytag' tag/version
./docker-build-image.sh --bare --tag mytag --tag-bare mytag-bare
```


### Build and test KnetMiner out of Docker

As long as you install the necessary requirements (TODO), KnetMiner can be built on your working computer, without involving Docker at all.  

A simple way to do so is to build and play with the already-mentioned [Aratiny application][DK.25]. This is mainly useful to develop new application features (which apply to any dataset), test them and even adding unit tests that verify them (`aratiny-ws` already [contains a few of them][DK.30]). Changes to this existing application can happen directly into its Maven modules, or on its dependencies (e.g `client-base`), depending on the type of change you're introducing.  

**WARNING**: always consider that Aratiny is a **reference** application, anything you change here is reflected on the dataset-specific instances that Docker builds based on Aratiny.  

Another useful thing is the [manual-test scripts][DK.40] within the Aratiny application, which can be used to quickly launch a working server running the Aratiny applications and accessible from your browser. See the files on GitHub for details.  

A third option is to build and run the WAR files in your system, using the same scripts that are used to build the Docker image, and to run the corresponding container. These are [`build-helper.sh`][DK.50] and [`runtime-helper.sh`][DK.60]. Indeed, these scripts are designed to work both with Docker and out of it. See their content for comments on how to use them. Moreover, have a look at [this example in the codebase][DK.70].  

**Warning**: if you are a KnetMiner developer putting your hands on those scripts, always **ensure** the above portability isn't broken.  

[DK.25]: https://github.com/Rothamsted/knetminer/tree/master/aratiny
[DK.30]: https://github.com/Rothamsted/knetminer/tree/master/aratiny/aratiny-ws/src/test
[DK.40]: https://github.com/Rothamsted/knetminer/tree/master/aratiny/manual-test
[DK.50]: https://github.com/Rothamsted/knetminer/blob/master/docker/build-helper.sh
[DK.60]: https://github.com/Rothamsted/knetminer/blob/master/docker/runtime-helper.sh
[DK.70]: https://github.com/Rothamsted/knetminer/tree/master/aratiny/aratiny-standalone