# 月白包模板（Yueby Package Template）

用来创建月白 VPM 工具包的模板，带标准目录结构和自动发布流程。

## 特性

- 标准的 Unity 包目录（`Runtime/`、`Editor/`、`Documentation~/`）
- 包名和 asmdef 统一使用 `yueby.tools.*` 命名
- 发布流程会构建 `.unitypackage` 和 `.zip`，并发布 GitHub Release
- 发布后可以触发 [vpm-listing](https://github.com/Yueby/vpm-listing) 的构建
- 中英文双语 README

## 目录结构

```
yueby.tools.your-tool/
├── Runtime/              # 运行时代码（纯编辑器包可以删除）
│   └── yueby.tools.your-tool.Runtime.asmdef
├── Editor/               # 仅编辑器代码
│   └── yueby.tools.your-tool.Editor.asmdef
├── Documentation~/       # 可选的详细文档
├── .github/workflows/    # release.yml 与 cleanup.yml
├── package.json          # 包清单
├── README.md             # 英文说明
├── README_CN.md          # 中文说明
└── LICENSE               # MIT 许可证
```

## 用模板创建新包

1. 在 GitHub 上点 **Use this template**，或把这个目录复制到 `Packages/` 下。
2. 把所有的 `yueby.tools.template-package` 和 `template-package` 改成你的包名，例如 `yueby.tools.your-tool`。涉及目录名、`package.json`、两个 `.asmdef` 文件以及它们的 `references`。
3. 修改 `package.json`：
   ```json
   {
     "name": "yueby.tools.your-tool",
     "displayName": "◆ Your Tool",
     "version": "1.0.0",
     "unity": "2022.3",
     "description": "工具的简短描述。",
     "keywords": ["yueby", "tool", "your-tool", "yueby tools"],
     "vpmDependencies": {}
   }
   ```
   只有用到 Editor Core 时，才在 `vpmDependencies` 里加 `"yueby.tools.editor-core": ">=1.0.0"`。
4. 代码放进 `Editor/`（需要时再用 `Runtime/`），命名空间用 `Yueby.YourTool`，菜单放在 `Tools/YuebyTools/` 下。
5. 替换这份 README，并补一份 `README_CN.md`。

纯编辑器的包，删除 `Runtime/`，并去掉 Editor asmdef 里的 `references` 项。

## GitHub 配置

1. 在仓库的 **Settings → Secrets and variables → Actions → Variables** 里添加 `PACKAGE_NAME` = `yueby.tools.your-tool`。
2. 可选：想在发布后自动触发 vpm-listing 构建，需要添加 `PAT` secret：
   - 创建一个只勾选 `workflow` 权限的经典个人访问令牌。
   - 新建名为 `PAT` 的 secret，值为下面的 JSON：
     ```json
     {
       "token": "your_pat_token",
       "targets": [
         { "repo": "vpm-listing", "workflow": "build-listing.yml" }
       ]
     }
     ```
   没有配置 `PAT` 时，发布照常成功，只是跳过触发那一步。
3. 把仓库名加到 [vpm-listing](https://github.com/Yueby/vpm-listing) 的 `source.json` 的 `githubRepos` 里。

## 发布流程

1. 用清晰的提交信息提交改动，提交标题会直接变成发布说明。
2. 修改 `package.json` 里的 `version`。
3. 在 Actions 页面运行 **Build Release**，它会生成 `.unitypackage`、`.zip`，并创建 GitHub Release。
4. 发布说明会列出自上一个版本 tag 以来、改动过包内文件的所有提交。合并提交，以及只改了 `.github/` 的提交会被跳过。第一次发布会列出全部提交。
5. vpm-listing 的流程运行后，<https://yueby.github.io/vpm-listing/> 会更新。

不再需要维护 CHANGELOG 文件。提交标题统一写成 `type(scope): description` 格式，描述用面向使用者的简短句子：

```
fix(window): avoid duplicate callbacks when the window is recreated
feat(scan): add project-wide reference scan
```

发布说明会按类型分组：

| 类型 | 分组标题 |
|------|---------|
| `feat` | Features |
| `fix` | Bug Fixes |
| `perf` | Performance |
| `refactor` | Refactoring |
| `docs` | Documentation |
| 其他（`chore`、`style`、没有前缀等） | Other Changes |

`(scope)` 可省略，写了会以粗体显示在描述前面。在类型或 scope 后加 `!`（如 `feat(scan)!: …`）表示破坏性变更。

`cleanup.yml` 会删除仓库里所有的 tag 和 release，只在初始化阶段使用。

## 环境要求

- Unity 2022.3 及以上

## 许可证

MIT，见 [LICENSE](LICENSE)。
