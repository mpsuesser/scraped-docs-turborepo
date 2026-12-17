---
url: https://turborepo.dev/docs/getting-started/installation
title: "Installation"
description: "Learn how to get started with Turborepo."
access_date: 2026-12-17T03:58:48.749Z
current_date: 2026-12-17T03:58:48.749Z
---

> For an index of all documentation, see [/llms.txt](https://turborepo.dev/llms.txt).

Get started with Turborepo in a few moments using:

#### pnpm

```bash title="Terminal"
pnpm dlx create-turbo@latest
```

#### yarn

```bash title="Terminal"
yarn dlx create-turbo@latest
```

#### npm

```bash title="Terminal"
npx create-turbo@latest
```

#### bun

```bash title="Terminal"
bunx create-turbo@latest
```

#### nub

```bash title="Terminal"
nubx create-turbo@latest
```

#### aube

```bash title="Terminal"
aubx create-turbo@latest
```

The starter repository will have:

- Two deployable applications
- Three shared libraries for use in the rest of the monorepo

For more details on the starter, [visit the README for the basic starter on GitHub](https://github.com/vercel/turborepo/tree/main/examples/basic). You can also [use an example](examples.md) that more closely fits your tooling interests.

## Installing `turbo`

You can install `turbo` globally and pin a version in your repository. When a local binary is installed, the global binary defers to it.

### Global installation

A global install of `turbo` brings flexibility and speed to your local workflows.

#### macOS and Linux

```sh title="Terminal"
curl -fsSL https://turborepo.dev/install | sh
```

#### Windows x64

```powershell title="PowerShell"
irm https://turborepo.dev/install.ps1 | iex
```

On Windows arm64, the installer stops instead of installing the x64 build to run under emulation. Use `turbo` in WSL, or install it with your package manager.

> See the [support policy](../support-policy.md#platforms) for supported platforms.

On macOS and Linux, the installer adds `turbo` to `PATH` in your shell profile. Pass `--no-modify-path` (or set `TURBO_NO_MODIFY_PATH=1`) to leave your shell profiles untouched.

On Windows, the installer adds `turbo` to your user `PATH`. Pass `-NoModifyPath` to leave `PATH` unchanged.

The installer doesn't add the [shell hook](../reference/hook.md), which puts a repository's [managed toolchains](../core-concepts/managed-toolchains.md) on `PATH` at your prompt. To use it, add it to your shell profile yourself.

> The binaries are also available directly in the [GitHub release assets](https://github.com/vercel/turborepo/releases), starting with 2.11.5. To install an older version, use your package manager.

After installing `turbo`, you can run commands from your terminal. For example:

- `turbo build`: Run `build` scripts following your repository's dependency graph
- `turbo build --filter=docs --dry`: Quickly print an outline of the `build` task for your `docs` package (without running it)
- `turbo generate`: Run [Generators](../guides/generating-code.md) to add new code to your repository
- `cd apps/docs && turbo build`: Run the `build` script in the `docs` package and its dependencies. For more, visit the [Automatic Package Scoping section](../crafting-your-repository/running-tasks.md#automatic-package-scoping).

> `turbo` is an alias for [`turbo run`](../reference/run.md). For example,
> `turbo build` and `turbo run build` will both run your `build` task.

#### Using global `turbo` in CI

To use the global binary in CI, see [Constructing CI](../crafting-your-repository/constructing-ci.md#global-turbo-in-ci).

#### Uninstalling global `turbo`

On macOS and Linux, run the installer with `--uninstall` (or set `TURBO_UNINSTALL=1`). If you installed with `--install-dir` or `TURBO_INSTALL_DIR`, pass the same directory.

```sh title="Terminal"
curl -fsSL https://turborepo.dev/install | sh -s -- --uninstall
```

Uninstalling removes only what the installer added: the `turbo` binary in the install directory, plus the lines it marked in your shell profiles with `# Turborepo standalone installer PATH`, and the `# Turborepo standalone installer shell hook` lines that older installers added. If you haven't edited those lines, your profiles return to what they contained before you installed. Other `turbo` installations, symlinks, and lines you wrote yourself stay in place, and the installer reports what it removed and what it left.

The Windows installer has no uninstall option. To uninstall on Windows, delete `turbo.exe` from the install directory and remove that directory from your user `PATH`.

### Repository installation

To pin the `turbo` version used in a repository, add it as a `devDependency` at the root:

#### pnpm

```bash title="Terminal"
pnpm add turbo --save-dev --ignore-workspace-root-check
```

#### yarn

```bash title="Terminal"
yarn add turbo --dev --ignore-workspace-root-check
```

#### npm

```bash title="Terminal"
npm install turbo --save-dev
```

#### bun

```bash title="Terminal"
bun install turbo --dev
```

#### nub

```bash title="Terminal"
nub add turbo --save-dev
```

#### aube

```bash title="Terminal"
aube add turbo --save-dev
```

When you invoke the global binary from this repository, it uses the installed local version instead.

On macOS and Linux, the global `turbo` replaces itself with the local `turbo`, so signals, Ctrl+C, and the exit code, including `128` plus the signal number when a signal stops it, are the local `turbo`'s. On Windows, the local `turbo` runs in a job object, so terminating the global `turbo` also terminates the local one and every process it started.

> On macOS and Linux, `turbo run` starts each task in its own process group.
> `SIGTERM` and Ctrl+C stop tasks, but killing `turbo` with `SIGKILL` leaves
> them running, with or without a local `turbo`. If your global `turbo` comes
> from the npm package, killing its Node.js launcher with `SIGKILL` also
> leaves the native `turbo` running.

In a repository with [managed toolchains](../core-concepts/managed-toolchains.md), the global `turbo` hands off only to a local version that supports the repository's managed tools. See [Repository-local `turbo`](../core-concepts/managed-toolchains.md#repository-local-turbo).

---

For a semantic overview of all documentation, see [/sitemap.md](https://turborepo.dev/sitemap.md)

For an index of all available documentation, see [/llms.txt](https://turborepo.dev/llms.txt)

For agent-facing discovery, including API and MCP surfaces, see [/agents.md](https://turborepo.dev/agents.md)
