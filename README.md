# Element Web · Recipkg

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1438167618.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872252972&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

**Matrix 即时通讯网页客户端：房间、消息、加密和自托管配置。**

[Recipkg 标准库](https://github.com/recipkg/standard-library) · [上游 v1.12.33](https://github.com/element-hq/element-web/releases/tag/v1.12.33) · [配方](RECIPE.md) · [构建要求](BUILD_PROMPT.md) · [验收计划](ACCEPTANCE.md) · [覆盖状态](COVERAGE.md)

![从软件与依赖整理配方，再交给 Agent 重建](https://raw.githubusercontent.com/recipkg/recipkg/main/assets/recipkg-cover.png)

> 当前状态：提取中。固定来源与已知缺口见 [`COVERAGE.md`](COVERAGE.md)；验收计划尚未执行。

## 系统边界

```mermaid
flowchart LR
    U[用户浏览器] --> E[Element Web 客户端]
    E --> SDK[monorepo 内的 Matrix SDK 与 UI 包]
    SDK --> H[可替换的 Matrix homeserver]
    H --> P[同步事件与房间数据]
    SDK --> K[客户端端到端加密与设备密钥]
    K --> E
    E --> C[部署者提供的客户端配置]
```

Matrix homeserver 是可替换的外部运行服务。此配方记录客户端边界，不把 homeserver、数据库或推送服务混进 Element Web 的实现范围。

## 文件

- [`RECIPE.md`](RECIPE.md)：目标范围和递归依赖。
- [`BUILD_PROMPT.md`](BUILD_PROMPT.md)：交给实现 Agent 的重建要求。
- [`ACCEPTANCE.md`](ACCEPTANCE.md)：未来运行时验收计划。
- [`SOURCES.md`](SOURCES.md)：固定上游版本、许可和查阅文件。
- [`COVERAGE.md`](COVERAGE.md)：观察证据、未知范围和当前阶段。

配方归档只含 UTF-8 Markdown；打包会固定并递归包含质量、设计依赖。它不包含 Element Web 源码，也不声称已经重建出兼容客户端。
