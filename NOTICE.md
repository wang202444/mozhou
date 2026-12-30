# NOTICE

墨舟（Mozhou）是基于 DSH Go 修改的第三方构建。

- 上游项目：DSH Go
- 上游仓库：<https://github.com/ccch1mneyyy/dsh-Go>
- 固定上游提交：`8d197d8a9f0f77bdcaf953cc5c05e514425a1032`
- 上游许可证：GNU Affero General Public License v3.0
- 上游名称、商标、原始代码与原始素材的权利归其各自权利人所有。

## 墨舟的修改

本仓库以补丁形式公开全部源码修改，主要包含：

1. 将 Android 应用名改为「墨舟」，版本号改为 `0.1.0`。
2. 将 applicationId 改为 `io.github.wang202444.mozhou`，上游 namespace 保持不变。
3. 新增原创的墨色纸船 / 朱红圆日启动器图标、通知栏图标和应用内品牌图形。
4. 关闭启动时的鲸鱼动画，改为静态品牌图标。
5. 在构建参数中使用 `DSH_UPDATE_CHANNEL=run` 并清空镜像和订阅源，从而禁用应用内从上游更新渠道下载 APK 的能力。上游仓库地址本身没有修改，所以社区、项目链接等仍指向原项目。
6. 构建时使用 `--no-companion` 和 `--no-star`，不打包需要单独授权的 companion 资源包，也不显示 star 提示。
7. 构建脚本的依赖下载地址从中国镜像改为 Ubuntu、Node.js、npm 和 Gradle 官方源，以便在 GitHub 托管 Runner 上稳定构建。

应用内仍有部分上游文案、默认助手人格和素材尚未替换；这不是 DeepSeek 或 DSH Go 作者发布的官方版本。

## 署名与免责声明

墨舟与 DeepSeek、DSH Go 原作者不存在隶属、合作或背书关系。DSH Go 作者及上游贡献者不对墨舟的修改、构建或 APK 背书。

本仓库的源代码（包括补丁、构建脚本修改和品牌替换）按 AGPL-3.0 提供，不附带任何担保。随 APK 分发的第三方组件适用其各自的许可证，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 与 [ASSETS.md](ASSETS.md)。

墨舟的启动器图标与纸船品牌图形为本仓库新增创作，不由上游 WHALE 素材派生。
