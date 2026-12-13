# Docker Secure Builds

A Codex skill that turns recurring Dockerfile decisions into reusable defaults. It checks the project's runtime, dependencies, and target architecture before selecting a maintained base image, and explains the choice so a reviewer can evaluate it.

- **Image selection.** Use explicit version tags and prefer verified digests for production builds. Check compatibility before switching to a smaller base.
- **Build and runtime.** Keep build tools and credentials out of the final image, and run the app as a non-root user where supported.
- **Verification.** Report which build, startup, and image scanning checks actually ran.

## Try it

Add [`SKILL.md`](SKILL.md) to your Codex skills, then ask from a project directory:

```text
$docker-secure-builds Review this Dockerfile for base-image compatibility and security.
```
