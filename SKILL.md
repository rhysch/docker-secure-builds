---
name: docker-secure-builds
description: Write, update, or review Dockerfiles with explicit, compatible base images and security defaults for container builds.
---

# Build Docker images with secure defaults

## Choose and explain the base images

- Inspect the project's runtime and toolchain versions, dependency files, existing Dockerfiles, CI configuration, and target architecture as applicable. Follow any project requirements for registries or approved images.
- For each external `FROM` image, use a maintained image from a trusted publisher or the project's approved registry. Use an explicit version tag and avoid `latest`. Keep an existing compatible base unless there is a concrete reason to change it.
- Choose the smallest runtime image that supports the app's dependencies. Check native library and libc compatibility before switching to Alpine, and check requirements such as CA certificates or a shell before using distroless or `scratch`.
- Use a multi-stage build when the app needs tools or development dependencies at build time only. For production builds, prefer a version tag plus a verified digest when the registry and target platforms can be checked. If a digest cannot be verified, keep the explicit tag and report that it is unpinned.

## Apply build and runtime defaults

- Run the app as a non-root user where supported. Check ownership and permissions for paths the app needs to write. Explain any requirement to run as root.
- Keep secrets out of the build context and image layers. Review `.dockerignore` for local secrets and irrelevant files. Use BuildKit secret mounts for build credentials and inject runtime credentials at deployment.
- Use the project's lockfile or equivalent for dependency installation, and include only what the app needs in the final image.

## Verify and report

Build for the project's target platform when Docker and the required inputs are available. Smoke-test the expected startup when feasible. For security reviews, use an available image scanner and summarize actionable findings. Report each external base image, why it was selected, and which checks actually ran.

References: [Docker build best practices](https://docs.docker.com/build/building/best-practices/) and [Docker build secrets](https://docs.docker.com/build/building/secrets/).
