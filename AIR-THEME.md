# AIR 主题改版说明（Modification notice）

本项目是 [Aevella/polaris-local-first](https://github.com/Aevella/polaris-local-first) 的二改，
按原项目许可证 **AGPL-3.0-only** 继续发布。

- 上游原仓库：https://github.com/Aevella/polaris-local-first
- 上游基准提交：8047e84f10479a496c4845501df36e2d45114d40（main，2026-11-15）
- 改版分支：`air-theme`
- 修改日期：2026-12-20
- 修改内容：仅视觉层，不改任何业务逻辑。
  - 新增 `src/styles/air-theme.css`：极简主义「极淡 · 胶囊」设计令牌覆盖层（颜色 / 圆角 / 字号 / 行距 / 阴影 / 动效 / 气泡 / 输入框）。
  - `src/styles/base.css` 末尾追加 `@import './air-theme.css';`。
  - 新增 `.github/workflows/air-web.yml`、`.github/workflows/air-android.yml`：构建网页产物与 debug APK。
- 许可证：本仓库整体仍为 AGPL-3.0-only，见 [LICENSE](./LICENSE)。原项目的所有版权声明、LICENSE 文件与作者署名均原样保留。

> 这是个人改版，不是 Polaris 官方版本。
