<p align="center">
  <img src="https://raw.githubusercontent.com/DevToolMill/.github/main/profile/valley.jpg" width="100%" alt="DevToolMill — a pixel-art windmill overlooking a river valley">
</p>

**DevToolMill builds and maintains a family of local-first developer tools.** Each tool tackles one job, lives in its own repository and can be used independently.

## Our first tool

### [Migration Checker](https://github.com/DevToolMill/migration-checker)

Two branches add the same column. One expects text, the other an integer. Both pass review on their own. What happens when they merge?

Migration Checker compares PostgreSQL migrations across branches and points to the statements that collide. Run the CLI locally or add it to a pull request workflow. Your SQL stays on your machine.

[Try the example](https://github.com/DevToolMill/migration-checker#try-it-with-nodejs-24) · [Contribute](https://github.com/DevToolMill/migration-checker/blob/main/CONTRIBUTING.md)
