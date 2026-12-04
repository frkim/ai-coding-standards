# Package feeds (PyPI, NuGet and npm)

Microsoft-managed devices block direct access to public package registries to reduce software supply-chain risk.
The following endpoints are **not reachable** from a managed device:

- `pypi.org/simple`
- `files.pythonhosted.org`
- `api.nuget.org`
- `nuget.org/api/v2`
- `registry.npmjs.org`
- `registry.yarnpkg.com`
- `registry.npmmirror.com`

On managed devices, packages are served through Microsoft-protected feeds backed by Central Feed Services (CFS),
which screen packages before they reach developer machines and build agents.

| Ecosystem | Approved feed |
| --- | --- |
| PyPI | `https://packagefeedproxy.microsoft.io/pypi/simple` |
| NuGet | `https://packagefeedproxy.microsoft.io/nuget/v3/index.json` |
| npm | `https://packagefeedproxy.microsoft.io/npm/` |

Projects already configured against a dedicated Azure Artifacts feed keep working unchanged — do not migrate them.

## Choose the feed for the environment

- **Microsoft-managed laptops:** use the approved CFS feed for each ecosystem. Never bypass corporate blocks or the
  npm hold, including when a package or registry is unavailable.
- **GitHub-hosted Actions and Copilot cloud coding agents:** prefer the same approved feed if IT makes it accessible
  to the runner. If CFS is unreachable, use a public registry only when the organization authorizes it and its
  network and security policies allow it. Otherwise ask IT for an approved feed or runner; do not bypass blocks.
- Public registry access is **not equivalent to CFS protection**: in particular, it does not enforce the CFS npm
  7-day hold or its screening. Apply the additional safeguards below and obtain any required approval before use.

For a repository that must run in both environments, do not commit hardcoded CFS URLs in repository-level npm, pip,
Poetry, uv or NuGet configuration. Configure the managed laptop at user or machine level and the cloud runner at
runner level. Check for project configuration, scoped registries, explicit sources, direct URLs and inherited settings
that override these defaults. Do not silently fall back to a public registry on a managed device.

## Python

On a managed laptop, configure pip at user level (`~/.config/pip/pip.conf`, or `%APPDATA%\pip\pip.ini` on Windows):

```ini
[global]
index-url = https://packagefeedproxy.microsoft.io/pypi/simple
```

For uv, set this in the managed user's shell environment; it is not a pip configuration setting:

```bash
export UV_INDEX_URL=https://packagefeedproxy.microsoft.io/pypi/simple
```

For an authorized cloud runner with no CFS access, set the indexes in the runner environment instead:

```bash
export PIP_INDEX_URL=https://pypi.org/simple
export UV_INDEX_URL=https://pypi.org/simple
```

Use the project's pinned dependencies and hashes, for example
`python -m pip install --require-hashes -r requirements.txt` for a fully pinned and hashed requirements file, or
`uv sync --locked` for a uv project. Avoid extra indexes or unreviewed direct URLs that could change the source of a
package.

Poetry package sources are project configuration, not pip settings; `poetry config repositories` configures publishing
repositories, not the install source. If the project uses Poetry's implicit PyPI source, an authorized cloud runner
can use `poetry install --sync` with the committed lockfile. On a managed laptop, a CFS source can be configured in a
local, **uncommitted** project working copy, for example:

```bash
poetry source add --priority=primary cfs https://packagefeedproxy.microsoft.io/pypi/simple
```

This changes `pyproject.toml` and may require updating `poetry.lock`; do not commit CFS-specific changes in a
dual-environment repository. Poetry and uv locks may record source or artifact URLs that are not portable between
feeds. Test locked installs in both environments; if a common lock cannot work, ask IT for an accessible approved
feed or an approved, reviewed environment-specific locking strategy. Do not assume changing an index rewrites a lock.

## .NET

On a managed laptop, configure the user-level `NuGet.Config` (for example `~/.nuget/NuGet/NuGet.Config` on Linux or
`%AppData%\NuGet\NuGet.Config` on Windows):

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="cfs" value="https://packagefeedproxy.microsoft.io/nuget/v3/index.json" />
  </packageSources>
</configuration>
```

`<clear />` removes inherited sources at that configuration level. Do not commit this CFS-only `NuGet.Config`
with `<clear />` to a dual-environment repository: cloud runners cannot reach it. Repository-level configuration
can override user-level settings, so check the effective sources and package source mapping as well.

For an authorized cloud runner, create a runner-local config with only the approved public source and use it
explicitly. This example assumes a project with a committed `packages.lock.json` and no private packages:

```bash
cat > "$RUNNER_TEMP/NuGet.Config" <<'EOF'
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
EOF
dotnet restore --configfile "$RUNNER_TEMP/NuGet.Config" --locked-mode
```

An explicit config replaces the normal configuration hierarchy for that restore. Projects with private packages
need approved reachable sources and appropriate package source mapping; do not remove their mapping or credentials.

## npm (npm, pnpm, Yarn)

Following the earlier rollout that pointed the global npm defaults on Microsoft-managed devices at a Central Feed
Services (CFS)-protected internal feed, a new policy blocks **direct** access to the public npm registry.

### TL;DR

- Company-managed devices cannot directly access the `npmjs.org` package registry using `npm`, `pnpm`, or `yarn`.
- Your client tools should already be configured to pull from a CFS-protected feed, so you should see no impact on
  your package-management workflow.

### What is changing

Company-managed devices receive a policy update that adds `registry.npmjs.org`, `registry.yarnpkg.com`, and
`registry.npmmirror.com` to the machine's internal block list. Once deployed, you cannot browse, download content
from, or otherwise connect directly to these registries from a Microsoft-managed device. Access is blocked based on
the destination domain.

### Why

Supply-chain attacks on npm are no longer rare events. They are automated, fast-moving, and highly scalable. In the
past year, attackers have compromised hundreds of packages at once, stolen developer credentials, and spread malware
across dependency trees in minutes to hours. Public npm offers no inline blocking: the moment a version is published,
it is live and installable worldwide, malicious or not.

Most npm supply-chain attacks are detected and pulled within days of publication. After observing recent attack
patterns in the public registry, a **7-day hold** gives the ecosystem (and us) time to catch and remove bad packages
before they reach your machine. By requiring all npm packages to be pulled through CFS-protected feeds, each package
has either followed the quarantine process, been properly published by Microsoft, or been manually vetted.

This is not a theoretical risk. Recent attacks against widely used npm packages and related build pipelines have
shown how quickly malicious code can spread through software supply chains before organizations have time to respond.
Because these attacks can execute on installation and propagate through dependency ecosystems, direct access to newly
published public packages creates risk for Microsoft developers and environments.

### What you need to do

- **No action is needed at this time**; most developers should not experience any impact.
- If a tool fails or warns because it cannot access npm, follow the tool's documentation to configure it to use
  `https://packagefeedproxy.microsoft.io/npm/` as its upstream feed.
- If you have an urgent business need for a newly published package version (for example, a critical security or
  production hotfix), **do not attempt to bypass or work around the npm Minimum Release control**. As outlined in the
  Microsoft Security Policy, employees are required to follow security controls and use approved exception processes
  when additional access is needed.

On a managed laptop, set the user-level registries, not a repository `.npmrc`:

```bash
npm config set registry https://packagefeedproxy.microsoft.io/npm/ --location=user
pnpm config set registry https://packagefeedproxy.microsoft.io/npm/ --global
```

For Yarn Berry, set `npmRegistryServer: "https://packagefeedproxy.microsoft.io/npm/"` in the user's `~/.yarnrc.yml`;
Yarn Classic can use `yarn config set registry https://packagefeedproxy.microsoft.io/npm/`. Check the Yarn version,
scoped registry settings and effective configuration.

On an authorized cloud runner, use runner-level configuration, for example:

```bash
export NPM_CONFIG_REGISTRY=https://registry.npmjs.org/
export YARN_NPM_REGISTRY_SERVER=https://registry.npmjs.org/ # Yarn Berry
pnpm config set registry https://registry.npmjs.org/ --global
```

For Yarn Classic, use `yarn config set registry https://registry.npmjs.org/` in the runner's user configuration.
Use the project's pinned package-manager version and locked install (`npm ci`, `pnpm install --frozen-lockfile`, or
`yarn install --immutable` for Yarn Berry; Yarn Classic uses `yarn install --frozen-lockfile`).

Lockfiles can embed resolved tarball URLs. npm treats its default registry specially in locks, but URLs resolved from
a custom registry can remain bound to that registry; pnpm and Yarn behavior also depends on version and lock format.
Setting a registry is not proof that all downloads use it. Review lockfile URLs and integrity hashes, then test clean
locked installs on both a managed laptop and the intended runner. Do not blindly rewrite URLs, drop integrity
checks, or regenerate a lock to evade the hold; resolve incompatibilities with IT and review any lock changes.

## Cloud safeguards and examples

For authorized public access, pin toolchain and dependency versions, commit and review lockfiles, use locked installs
and integrity/hash verification where supported, and review dependency and lockfile changes before merging. Enable
dependency review and vulnerability/secret scanning under organizational policy; investigate findings and monitor
dependencies after installation. Restrict workflow token permissions and runner network access, and pin third-party
actions to reviewed full commit SHAs. Treat install scripts as code: disable them where practical, otherwise review
and limit their execution. Never commit credentials or secrets; use approved GitHub Actions secrets or the `copilot`
environment's secrets when needed.

For a public-only npm project with a committed `package-lock.json`, an authorized GitHub-hosted workflow can use:

```yaml
name: CI
on: [push, pull_request]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    env:
      NPM_CONFIG_REGISTRY: https://registry.npmjs.org/
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
        with:
          node-version: "22.14.0"
      - run: npm ci
      - run: npm test
```

For Copilot cloud coding agent, the equivalent setup workflow is
`.github/workflows/copilot-setup-steps.yml`. It must be on the default branch and the job must be named
`copilot-setup-steps`. This example persists the registry in the ephemeral runner's user config, including for later
agent commands; use it only under the authorization above:

```yaml
name: Copilot Setup Steps
on: [workflow_dispatch]
permissions:
  contents: read
jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          persist-credentials: false
      - uses: actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020 # v4.4.0
        with:
          node-version: "22.14.0"
      - run: npm config set registry https://registry.npmjs.org/ --location=user
      - run: npm ci
```

Adapt the install and test commands to the repository. Copilot setup failures skip the remaining setup steps and the
agent starts with the environment available so far; investigate failures rather than assuming dependencies installed.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `pip install` hangs or times out on `files.pythonhosted.org` | Public index still configured | Set `PIP_INDEX_URL` / `pip.conf` as above |
| `dotnet restore` fails with `Unable to load the service index for source https://api.nuget.org/v3/index.json` on a managed device | Public source inherited from machine-level config | Configure the user-level `NuGet.Config` with `<clear />` and CFS; check higher-priority sources |
| `npm install` / `pnpm install` / `yarn` fails or warns on `registry.npmjs.org`, `registry.yarnpkg.com` or `registry.npmmirror.com` | Public registry still configured | Set the registry/upstream to `https://packagefeedproxy.microsoft.io/npm/` as above |
| A required package is missing from the feed | Not yet mirrored or blocked by review | Request it through the Central Feed Services exception process |
| A locked install on either environment tries an unreachable registry | Lockfile or project source contains an environment-specific URL | Review sources and test a portable lock in both environments; consult IT if none is possible |

## Rules

- Never work around the block with a proxy, VPN, or vendored wheel/`.nupkg`/npm tarball from an unverified source.
- Keep reviewed lockfiles committed and verify reproducible locked restores in both environments.
- Reference this document from the README of any repository whose setup steps install Python, .NET or npm packages.
