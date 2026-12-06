# Yueby Package Template

A template for creating Yueby VPM tool packages with a standard layout and an automated release workflow.

## Features

- Standard Unity package layout (`Runtime/`, `Editor/`, `Documentation~/`)
- `yueby.tools.*` naming for packages and assembly definitions
- Release workflow that builds a `.unitypackage` and `.zip` and publishes a GitHub Release
- Release workflow can trigger the [vpm-listing](https://github.com/Yueby/vpm-listing) workflow after a release
- Bilingual README (English and Chinese)

## Directory structure

```
yueby.tools.your-tool/
├── Runtime/              # Runtime code (delete if the package is editor-only)
│   └── yueby.tools.your-tool.Runtime.asmdef
├── Editor/               # Editor-only code
│   └── yueby.tools.your-tool.Editor.asmdef
├── Documentation~/       # Optional longer documentation
├── .github/workflows/    # release.yml and cleanup.yml
├── package.json          # Package manifest
├── README.md             # English readme
├── README_CN.md          # Chinese readme
└── LICENSE               # MIT license
```

## Create a package from this template

1. Click **Use this template** on GitHub, or copy this folder into `Packages/`.
2. Rename every `yueby.tools.template-package` and `template-package` to your package id, for example `yueby.tools.your-tool`. This covers the folder, `package.json`, both `.asmdef` files and their `references`.
3. Update `package.json`:
   ```json
   {
     "name": "yueby.tools.your-tool",
     "displayName": "◆ Your Tool",
     "version": "1.0.0",
     "unity": "2022.3",
     "description": "What the tool does.",
     "keywords": ["yueby", "tool", "your-tool", "yueby tools"],
     "vpmDependencies": {}
   }
   ```
   Add `"yueby.tools.editor-core": ">=1.0.0"` to `vpmDependencies` only if you use Editor Core.
4. Put code in `Editor/` (and `Runtime/` if needed). Use the `Yueby.YourTool` namespace and place menu items under `Tools/YuebyTools/`.
5. Replace this README and add a `README_CN.md`.

If the package is editor-only, delete `Runtime/` and remove the `references` entry from the Editor asmdef.

## GitHub setup

1. In the repository, open **Settings → Secrets and variables → Actions → Variables** and add `PACKAGE_NAME` = `yueby.tools.your-tool`.
2. Optional: to trigger the vpm-listing build after a release, add a `PAT` secret:
   - Create a classic personal access token with only the `workflow` scope.
   - Add a secret named `PAT` with this JSON value:
     ```json
     {
       "token": "your_pat_token",
       "targets": [
         { "repo": "vpm-listing", "workflow": "build-listing.yml" }
       ]
     }
     ```
   Without `PAT`, the release still succeeds and the trigger step is skipped.
3. Add the repository to `githubRepos` in `source.json` of [vpm-listing](https://github.com/Yueby/vpm-listing).

## Release process

1. Commit your changes with clear messages. The commit subjects become the release notes.
2. Update `version` in `package.json`.
3. Run **Build Release** from the Actions tab. It creates the `.unitypackage` and `.zip` and a GitHub Release.
4. The release notes list every commit since the previous version tag that changed files in the package. Merge commits and commits that only touch `.github/` are skipped. The first release lists all commits.
5. The listing at <https://yueby.github.io/vpm-listing/> updates after its workflow runs.

There is no CHANGELOG file to maintain. Write commit subjects in the `type(scope): description` format, as short user-facing sentences:

```
fix(window): avoid duplicate callbacks when the window is recreated
feat(scan): add project-wide reference scan
```

The release notes group commits by type:

| Type | Section |
|------|---------|
| `feat` | Features |
| `fix` | Bug Fixes |
| `perf` | Performance |
| `refactor` | Refactoring |
| `docs` | Documentation |
| anything else (`chore`, `style`, no prefix, …) | Other Changes |

`(scope)` is optional and is shown in bold before the description. Add `!` after the type or scope (`feat(scan)!: …`) to mark a breaking change.

`cleanup.yml` deletes every tag and release in the repository. Use it only while setting up.

## Requirements

- Unity 2022.3 or higher

## License

MIT, see [LICENSE](LICENSE).
