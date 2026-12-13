# Generative Menu — deployment target

This public repository is reserved for **compiled static assets and safe project status information only**. Application source code, private development history, secrets and restaurant data remain in the private repository.

## See what is happening

Start with the [development status board](./STATUS.md). It links to the latest automated checks and explains what currently works, what is still missing, and how to inspect the latest compiled build.

## Deployment status

The production build is generated and tested in the private repository's GitHub Actions workflow. The compiled artifact is ready, but it has **not** been published here and no public application URL is being advertised yet.

When deployment is enabled, this repository will contain only the contents of the build output directory (dist/). It must never contain the private application source, secrets, environment files, or restaurant data.
