# Blood Lang Iran

This repository brings together the [blood-lang.ir](https://blood-lang.ir) website, social media content, and courses for learning the Blood programming language.

| Area | Purpose |
| --- | --- |
| [Website](website/README.md) | Introduce Blood, list courses, and publish blog posts. |
| [Social media](social-media/README.md) | Plan educational posts, course announcements, and campaigns for Instagram and other channels. |
| [Courses](courses/README.md) | Define the learning sequence and develop lessons, exercises, and runnable examples. |

## Development

Use Blood for application code, repository automation, and executable teaching examples. Write content and documentation in Markdown and use each tool's native configuration format.

Install [Blood v0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) and a supported native toolchain. On macOS, install the Xcode Command Line Tools. On Linux, use Clang 16 or newer. With the standard macOS or Linux installer, add `$HOME/.blood/bin` to your `PATH` if needed.

Run these commands from the repository root to check the workspace and run the first course example.

```sh
blood --version
blood check
blood lint
blood run hello.main
```

The example prints `Hello, Blood!`. The [workspace manifest](workspace.blood) pins the compiler. The [local Blood skill](.agents/skills/blood/README.md) comes from the same release. See [AGENTS.md](AGENTS.md) for contribution and verification guidance.

## Docker

The repository root is the intended build context for the website so the build can include course metadata when needed. The [.dockerignore](.dockerignore) file excludes Git metadata, agent resources, local environment files, `secrets/` directories, and generated build output. [Docker build context documentation](https://docs.docker.com/build/concepts/context)

When the site has a runnable Blood entry point, use a multistage Dockerfile with the pinned Blood toolchain in the build stage and a non-root user in the runtime stage. Copy the site binary and its required assets into the runtime image. Add Compose configuration if local development needs supporting services.
