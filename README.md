# CRPropa Apptainer Image

This repository contains a recipe to build an [Apptainer](https://apptainer.org/user-guide/introduction.html) image for [CRPropa](https://github.com/CRPropa/CRPropa3) - the Cosmic Ray Propagation Framework.

## Using the Container

GitHub Actions publishes the verified `crpropa.sif` image and its SHA-256 checksum in Releases.

To run our example Python app (`example.py`), use the following command:

```bash
apptainer exec crpropa.sif python ./example.py
CosmicRay at z = 0
  source:  Particle 1000010010, E = 200 EeV, x = 100 0 0 Mpc, p = -1 0 0
  current: Particle 1000010010, E = 0.998292 EeV, x = -13173.3 0 0 Mpc, p = -1 0 0
Propagated distance 13273.263588242868 Mpc
```

## Advanced: Building the container locally

### Create SIF File

To build the SIF file for production, run:

```bash
sudo apptainer build ./Apptainer.sif ./crpropa.def
```

### Development: Build in Sandbox

To build the container in a sandbox environment for development, run:

```bash
apptainer build --fakeroot --sandbox sandbox ./crpropa.def
```

## Technical Information

### Installing Apptainer on Ubuntu

Follow the [installation guide](https://apptainer.org/docs/admin/main/installation.html) for Apptainer, which works well on recent Ubuntu versions (24.04).

## Additional Notes

The container builds CRPropa 3.3.1 on Rocky Linux 10. Run the **Build and Run Apptainer** workflow to build, test, and publish an image.
