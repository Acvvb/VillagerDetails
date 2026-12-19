# VillagerDetails 发版流程

本文档说明如何发布一个新版本。发版由 **推送 `v*` 标签** 触发 GitHub Actions 自动完成：构建 → 创建 GitHub Release → 发布到 Modrinth / CurseForge。

## 一页速查

```powershell
# 1. 改版本号：gradle.properties 里的 modVersion
# 2. 写更新日志：changelogs/v<版本号>.md
# 3. 本地构建验证
.\gradlew.bat build
#    产物在 lib/<版本号>/，共 2 个 MC 版本 × 4 种包 = 8 个 jar

# 4. 提交代码
git add .
git commit -m "发布 v1.1.3"
git push origin main

# 5. 打标签并推送（这一步会触发自动发版）
#    -F：把 changelogs/v1.1.3.md 的内容作为 tag 的注释（即更新日志）
git tag -a v1.1.3 -F changelogs/v1.1.3.md
git push origin v1.1.3
```

> 当前仓库状态：`modVersion` 已是 `1.1.3`，`changelogs/v1.1.3.md` 已存在，`v1.1.2` 之后还有 6 个未发版提交。如果确认要以 1.1.3 发版，完成下面检查后直接执行第 4、5 步即可。

---

## 0. 前置条件

| 项目 | 说明 |
|------|------|
| JDK | **25**（`gradle.properties` 中 `java_version=25`，CI 也用 JDK 25） |
| 构建工具 | 仓库自带 Gradle Wrapper（Gradle 9.5.1），无需另装 Gradle |
| 推送权限 | 对 `github.com/Acvvb/VillagerDetails` 有推送 tag 的权限 |
| GitHub Secrets | `MODRINTH_PROJECT_ID`、`MODRINTH_TOKEN`、`CURSEFORGE_PROJECT_ID`、`CURSEFORGE_TOKEN`（用于自动发布到 Modrinth / CurseForge；`GITHUB_TOKEN` 由 Actions 自动提供） |

Secret 在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中配置。缺少 Modrinth / CurseForge 的 secret 时，GitHub Release 仍会创建，但第二个 job 会失败。

---

## 1. 修改版本号

编辑根目录 `gradle.properties`：

```properties
modVersion=1.1.3
```

只改 `modVersion` 即可，其他版本字段会自动推导：

- 子项目版本：`<modVersion>+<minecraft_version>`，如 `1.1.3+26.2`、`1.1.3+26.3`
- 产物文件名：`villagerdetails-<modVersion>+fabric-<loader_version>+api-<fabric-api 版本>+<MC 版本>-<classifier>.jar`

**版本号选择**：遵循 [SemVer](https://semver.org/lang/zh-CN/)，新功能升次版本号（`1.2.0`），修复升修订号（`1.1.4`）。

**如果本次改了网络线格式**：同时把 `common/src/main/java/com/villagerdetails/network/channel/NetworkConstants.java` 中的 `MIN_COMPATIBLE_VERSION` 抬到本版本，让旧客户端在握手阶段被拒绝，而不是静默缺功能。

**如果本次改了配置结构**：按 README 的说明新增 `ConfigMigration` 实现并抬 `MigrationManager.CURRENT_CONFIG_VERSION`。

**如果需要新增/移除 Minecraft 版本**：除新增 `v<MC 版本>/` 子目录外，还要改 `settings.gradle` 的 `include` 以及 `.github/workflows/build.yml` 里 `publish-modrinth` job 的 `matrix.mc-version`。普通的模组版本发版不需要动这些。

> 注意：CI **不会**校验 tag 与 `modVersion` 是否一致，二者必须人工保持一致。

## 2. 编写更新日志

新建 `changelogs/v<版本号>.md`，**文件名必须与 tag 完全一致**（带 `v` 前缀）。

- GitHub Release 的正文：`body_path: changelogs/${{ github.ref_name }}.md`
- Modrinth / CurseForge 的更新日志：`changelog-file: changelogs/${{ github.ref_name }}.md`

文件不存在会直接导致发布步骤失败。格式参考 `changelogs/v1.1.3.md`（中英双语、`English / 中文` 锚点），或 `changelogs/v1.1.2.md`（简短修复版）。

## 3. 本地构建

在仓库根目录执行（PowerShell）：

```powershell
.\gradlew.bat build
```

Linux / macOS / Git Bash 使用：

```bash
./gradlew build
```

根项目的 `build` 等价于 `collectJars`：构建所有子版本（`settings.gradle` 里 `include` 的每个 MC 版本），并把产物收集到 `lib/<modVersion>/`。

以 `1.1.3` 为例，产出 8 个文件（**2 个 MC 版本 × 4 种包**）：

```
lib/1.1.3/
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.160.0+26.2-all.jar
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.160.0+26.2-client.jar
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.160.0+26.2-server.jar
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.160.0+26.2-sources.jar
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.162.0+26.3-all.jar
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.162.0+26.3-client.jar
├── villagerdetails-1.1.3+fabric-0.19.3+api-0.162.0+26.3-server.jar
└── villagerdetails-1.1.3+fabric-0.19.3+api-0.162.0+26.3-sources.jar
```

| 产物 | 源集 | `environment` | 用途 |
|------|------|---------------|------|
| `-client.jar` | main + client | `client` | 客户端（单人集成服也能跑） |
| `-server.jar` | main + server | `server` | 专用服务端 |
| `-all.jar` | main + client + server | `*` | 两端通用，**Modrinth / CurseForge 的主文件** |
| `-sources.jar` | 全部源码 | — | 调试 / 审阅用 |

只构建某个版本或某个包（可选）：

```powershell
.\gradlew.bat :v26.2:buildClientJar
.\gradlew.bat :v26.2:buildServerJar
.\gradlew.bat :v26.2:buildAllJar
```

注意：

- 子项目的 `build` 只编译 + 跑检查，**默认 `jar` 任务是关闭的**，不会产出上表里的包；出包请用根项目 `build` / `collectJars` 或上面的 `build*Jar`。
- `lib/` 在 `.gitignore` 中，是本地/CI 产物目录，**不要提交**，也无需手动上传，CI 会重新构建。
- `collectJars` 按版本号过滤 `build/libs` 里的旧包，不会把上一版的 jar 混进新版本目录。

## 4. 本地冒烟验证

发版前建议至少跑一遍开发环境：

```powershell
# 26.2 客户端（单人）；服务端；双客户端（需要两个真玩家的功能）
.\gradlew.bat :v26.2:runClient
.\gradlew.bat :v26.2:runServer
.\gradlew.bat :v26.2:runClient2
```

并抽查打出来的包里的 `fabric.mod.json`（Windows 自带 `tar` 可读 zip）：

```powershell
tar -xOf "lib\1.1.3\villagerdetails-1.1.3+fabric-0.19.3+api-0.160.0+26.2-all.jar" fabric.mod.json
```

确认：

- `version` 是本版本号 + MC 版本（如 `1.1.3+26.2`）
- `environment`：client 包为 `client`、server 包为 `server`、all 包为 `*`
- `entrypoints` 与 `mixins` 只包含该端应有的内容
- `depends` 里的 loader / minecraft / java / fabric-api 版本正确

如果条件允许，用 `-all.jar` 在真实客户端 / 专用服务端各启动一次，确认无崩溃。

## 5. 提交代码

```powershell
git status
git add .
git commit -m "发布 v1.1.3"
git push origin main
```

提交应包含：`gradle.properties` 的版本号、`changelogs/v<版本号>.md`，以及本次功能/修复对应的代码、文档改动。

## 6. 打标签并推送（触发发版）

```powershell
git tag -a v1.1.3 -F changelogs/v1.1.3.md
git push origin v1.1.3
```

- `-F changelogs/v1.1.3.md`：把更新日志文件内容作为 tag 的注释（`-F` 表示从文件读取注释，等价于 `-m` 但支持多行）。这样 `git show v1.1.3` 看到的就是更新日志，而不是一句 `Release v1.1.3`。
- GitHub Release 正文同样来自这份文件：工作流里 `body_path: changelogs/${{ github.ref_name }}.md`，Modrinth / CurseForge 的 `changelog-file` 也是它，三处共用 `changelogs/v1.1.3.md`，只需维护这一个文件。
- tag 必须以 **`v` 开头**（工作流用 `startsWith(github.ref, 'refs/tags/v')` 判断是否发版）。
- tag 应打在包含版本号提交和 changelog 的那个提交上。
- **只推这一个 tag**；不要 `git push --tags` 把历史 tag 一起推，避免意外触发其他发布。
- 推送 tag 后不需要再手动创建 Release，CI 会创建；手动提前建同名 Release 可能冲突。

## 7. CI 自动做了什么

`.github/workflows/build.yml`：

1. **build job**（`ubuntu-24.04`，JDK 25）
   - checkout、校验 Gradle Wrapper、`chmod +x gradlew`、`./gradlew build`
   - 上传四类构建产物（`client` / `server` / `all` / `sources`，来源为 `lib/**/*.jar`）
   - 若 ref 是 `refs/tags/v*`：用 `softprops/action-gh-release@v2` 创建 GitHub Release，上传 `lib/**/*.jar`，正文取 `changelogs/<tag>.md`
2. **publish-modrinth job**（`needs: build`，仅 `v*` tag 触发，`max-parallel: 1`）
   - matrix 遍历 `26.2`、`26.3`
   - 用 `Kir-Antipov/mc-publish@v3.3` 同时发布到 Modrinth 与 CurseForge
   - 版本名 `VillagerDetails <版本> for MC <MC 版本>`，版本号 `<版本>+<MC 版本>`
   - 每个 MC 版本上传 `-all.jar`、`-client.jar`、`-server.jar`，主文件为 `-all.jar`
   - `loaders: fabric`，`environment: client, server`

## 8. 发布后检查

- [ ] GitHub Actions 的 `build` 和 `publish-modrinth` 两个 job 均为绿色
- [ ] GitHub Release 页面附件为 8 个 jar（2 个 MC 版本 × all/client/server/sources）
- [ ] Release 正文与 `changelogs/v<版本号>.md` 一致
- [ ] Modrinth 上有 2 个新版本（26.2 / 26.3），每个版本 3 个文件，主文件为 all 包
- [ ] CurseForge 上同样有 2 个新版本
- [ ] 下载其中一个 `-all.jar` 起服/起客户端做最终验证

## 常见问题

**Release 步骤失败**：多为 `changelogs/<tag>.md` 不存在或文件名与 tag 不一致（这是最常踩的坑，文件名必须带 `v`）。也可能是 tag 不以 `v` 开头，或 tag 没推上去。修正后重新推 tag（见下文「重打 tag」）。

**Modrinth / CurseForge job 失败**：通常是 secrets 缺失/失效，或某个 MC 版本矩阵里的包没有产出。到 Actions 页面查看日志，修复后在 Actions 里 **Re-run failed jobs**（不要重新推一个相同的 tag，除非要重打）。

**只想本地出包、不发布**：执行 `.\gradlew.bat build`，从 `lib/<版本号>/` 取用即可，不要推 tag。

**重打 tag**（例如 tag 打错提交、或 changelog 漏改）：

```powershell
git tag -d v1.1.3
git push origin :refs/tags/v1.1.3
# 修正提交后重新打 tag 并推送
git tag -a v1.1.3 -F changelogs/v1.1.3.md
git push origin v1.1.3
```

注意：如果上一次推送已经把版本发布到了 Modrinth / CurseForge，重打 tag 会产生同一版本号的重复发布，可能需要先到对应平台删除旧版本，或直接改用新版本号。

**CI 不可用时手动发 GitHub Release**（仅作为兜底，正常流程不要手动建，以免和自动创建的 Release 冲突）：

```powershell
gh release create v1.1.3 (Get-ChildItem lib\1.1.3\*.jar).FullName `
  --title "VillagerDetails v1.1.3" `
  --notes-file changelogs\v1.1.3.md
```

手动发布到 Modrinth / CurseForge 时，每个 MC 版本上传 `changelogs/v1.1.3.md` 作为更新日志，上传 `-all.jar` / `-client.jar` / `-server.jar` 三个文件，并以 `-all.jar` 为主文件。
