# Package Documentation

Use this folder for documentation that is too long for the README. The folder name ends with `~`, so Unity does not import it.

Delete this folder if the README is enough.

## Conventions

- Package id: `yueby.tools.<name>`, display name `◆ <Name>`
- Assembly definitions: `yueby.tools.<name>.Editor` and, if needed, `yueby.tools.<name>.Runtime`
- Namespace: `Yueby.<Name>`
- Menu items: `Tools/YuebyTools/...`, `GameObject/YuebyTools/...`, `Assets/YuebyTools/...`
- Depend on `yueby.tools.editor-core` only when you actually use it

See the [README](../README.md) for setup and release steps.
