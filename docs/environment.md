# Development environment

Last inspected: 2026-12-04  
Workspace: `C:\Sofof_tech_2026\shopify-performance-engineering`  
Status: local tooling ready; live store preview blocked pending authorized store access.

## Machine

| Item | Verified value |
| --- | --- |
| OS | Microsoft Windows 11 Pro, version 10.0.26200, build 26200, 64-bit |
| CPU | AMD Ryzen 5 3400G, 4 cores / 8 logical processors |
| RAM | 15.9 GB |
| GPU | NVIDIA GeForce GTX 1660 SUPER, driver 32.0.16.1692 |
| Free space on C: at inspection | 18.3 GB |
| Browser | Google Chrome 158.0.8127.89 |

This is ample for theme development and Lighthouse laboratory runs. It is not a controlled performance-testing lab, so local results will be compared only under the protocol in [measurement-protocol.md](measurement-protocol.md).

## Toolchain

| Tool | Version | Location | Status |
| --- | --- | --- | --- |
| Node.js | 26.8.1 | `C:\Program Files\nodejs\node.exe` | Ready |
| npm | 11.10.0 | bundled with Node | Ready |
| pnpm | 12.4.2 | `C:\Users\RAKIB\AppData\Roaming\npm\pnpm.ps1` | Ready |
| Git | 2.50.1 | `C:\Program Files\Git\cmd\git.exe` | Ready |
| VS Code | 1.149.0 | `C:\Users\RAKIB\AppData\Local\Programs\Microsoft VS Code` | Ready |
| Shopify CLI | 5.2.1 | project-local `devDependencies` | Ready |
| Shopify Liquid VS Code extension | 3.12.1 | VS Code | Ready |
| Python | 3.13.17 | `C:\Users\RAKIB\AppData\Local\Programs\Python\Python313` | Optional |
| Ruby / gems | not installed | — | Not required |

### Why Ruby is absent

Shopify CLI 2.x used Ruby gems. Current Shopify CLI is a Node package and requires Node.js 22.12 or newer. Ruby is not needed. This matters because many older tutorials still tell Windows users to install RubyInstaller and run `gem install shopify-cli`; that is legacy guidance.

## Shopify CLI setup

The CLI is pinned to an exact version in `package.json`:

```json
{
  "devDependencies": {
    "@shopify/cli": "5.2.1"
  }
}
```

It is installed locally rather than globally for three reasons:

1. The project remains reproducible on another machine or in CI.
2. A command run today does not silently auto-upgrade.
3. The version is visible in Git and can be reviewed deliberately.

Commands:

```powershell
pnpm cli:version
pnpm theme:check
pnpm theme:dev
```

The `theme:*` scripts already point at `theme/dawn-learning`.

### Verify the CLI

Verified output on 2026-12-04:

```text
5.2.1
```

Official requirements: Node.js 22.12+, Git 2.28.0+, and npm, Yarn 1.x, or pnpm. Node 26.8.1 meets the documented minimum. Shopify's CLI default at the time of research was Node 24; if a future CLI release has a regression on Node 26, use an active LTS release rather than patching the CLI.

### pnpm build-script policy

pnpm 12 blocks dependency install scripts by default. The only allowed build in this workspace is esbuild, which Shopify CLI depends on:

```yaml
allowBuilds:
  esbuild: true
```

Do not broaden this allowlist without reviewing the dependency and its postinstall script.

## Dawn baseline

| Item | Value |
| --- | --- |
| Source | `https://github.com/Shopify/dawn.git` |
| Tag | `v16.2.0` |
| Commit | `5b0862a30e0f4dd4663d685815b02192263d2efe` |
| Release date | 2026-11-16 |
| Theme path | `theme/dawn-learning` |
| Theme version in `settings_schema.json` | 16.2.0 |

The CLI command `shopify theme init ... --latest` resolved Dawn 15.5.0 despite v16.2.0 being the latest release. The workspace was explicitly checked out at tag `v16.2.0` and verified from `config/settings_schema.json`. This is a tooling observation, not a claim that the CLI is broken in every environment.

Theme Check on the pristine theme produced:

- 198 files inspected.
- 0 errors.
- 27 warnings.
- 0 informational findings.

The machine-readable baseline is [evidence/baseline/theme-check-pristine-dawn-16.2.0.json](../evidence/baseline/theme-check-pristine-dawn-16.2.0.json).

Those warnings are inherited from Dawn, not created by this project. New work is expected to add no errors and no warnings in its own files. Fixing upstream warnings is a separate, evidence-backed task and should not be mixed into feature work.

## Store access

No Shopify store domain, login, theme ID, or Theme Access token is present in this workspace.

Consequences:

- `shopify theme dev` cannot be completed.
- Theme Check, package validation, Liquid static analysis, and source study are available.
- Browser rendering, Lighthouse, screen-reader checks, and Core Web Vitals measurements are unavailable.
- No theme has been pushed or published.

Required to continue:

- A Shopify development store that you own, or explicit authorization to use a store where you have Themes permission.
- The `.myshopify.com` domain.
- A browser login, or a Theme Access password stored outside version control.

Recommended safety rules:

```powershell
# Preview only; first run authenticates in a browser
pnpm exec shopify theme dev --path theme/dawn-learning --store your-store.myshopify.com

# If uploading later, create an unpublished theme; never target live implicitly
pnpm exec shopify theme push --path theme/dawn-learning --store your-store.myshopify.com --unpublished --theme "Learning - your-name"
```

Do not run `theme push --live` or `theme publish` in this learning project without explicit review.

## Local verification log

| Date | Check | Result |
| --- | --- | --- |
| 2026-12-04 | `pnpm install` | pass after explicitly allowing esbuild |
| 2026-12-04 | `pnpm exec shopify version` | 5.2.1 |
| 2026-12-04 | Dawn checkout | v16.2.0, commit verified |
| 2026-12-04 | `shopify theme check` on pristine Dawn | 198 files, 0 errors, 27 warnings |
| 2026-12-04 | `shopify theme check` after lab 01 | 200 files, 0 errors, 27 warnings; 0 issues in lab files |
| 2026-12-04 | Shopify Liquid VS Code extension | 3.12.1 installed |
| 2026-12-04 | Live store preview | not run — no authorization |

## Known limitations

- Node 26 is newer than the CLI's documented minimum; broad compatibility is verified for local static commands only.
- The installed Chrome is used for future lab tests, but no storefront has been measured yet.
- No screen reader (NVDA/VoiceOver) has been configured or tested.
- No WebPageTest account has been configured.
- Theme Check is static analysis. A clean Theme Check result is not proof that a section renders or behaves correctly.
