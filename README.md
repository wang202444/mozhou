# 墨舟 Mozhou

![Build APK](https://github.com/wang202444/mozhou/actions/workflows/build-apk.yml/badge.svg)

墨舟是一款面向 Android 手机的第三方 AI 助手构建：以公开的 [DSH Go](https://github.com/ccch1mneyyy/dsh-Go) 为底座，换用独立的包名、图标和应用名，并通过 GitHub Actions 公开构建 APK。

**当前版本：0.1.0（arm64-v8a，Android 8.0+）**

> 墨舟不是 DeepSeek 官方应用，也与 DSH Go 原作者没有隶属或背书关系。

## 下载与安装

- 正式 APK 见本仓库的 [Releases](https://github.com/wang202444/mozhou/releases) 页面。
- 每次构建的临时产物见 [Actions](https://github.com/wang202444/mozhou/actions/workflows/build-apk.yml) 中最新一次成功运行，登录 GitHub 后可下载 `Mozhou-0.1.0-arm64` artifact。
- 下载后校验同目录的 `SHA256SUMS`。
- 把 APK 传到 Android 手机，允许「安装未知应用」后安装。
- 墨舟使用独立包名 `io.github.wang202444.mozhou`，可以与 DSH Go 同时安装。

发布 APK 使用固定的 Mozhou 自签名发布密钥，后续版本可以直接覆盖安装。证书主题为 `CN=Mozhou, OU=Community Build, O=Mozhou Project, C=CN`，SHA-256 指纹为：

```text
04:91:02:45:73:69:2F:8A:F2:35:E9:F4:A2:28:C2:28:31:BE:F6:68:54:5C:4B:45:70:8E:DF:3F:79:6B:A3:24
```

签名密钥不提交到仓库，构建时由本仓库的 GitHub Actions Secrets 提供。自签名 APK 不用于应用商店分发，安装时需要允许未知来源。

## v0.1.0 做了什么

- 应用名改为 **墨舟**，启动器图标和应用内品牌图形换成墨色纸船与朱红圆日。
- 新包名 `io.github.wang202444.mozhou`，内部 namespace 仍保留上游原名，以保证原生代码和资源 ID 正常编译。
- 启动时显示静态图标，不再播放上游的鲸鱼启动动画。
- 关闭应用内从上游检查/下载更新的渠道（`DSH_UPDATE_CHANNEL=run` 且不配置任何更新源），不下载官方 APK。
- 构建时去掉需要单独授权的 companion 资源包，并关闭 star 提示。
- 应用版本号改为 `0.1.0`。
- 构建脚本改用官方 Ubuntu、Node.js、npm 与 Gradle 下载源，便于 GitHub 托管 Runner 稳定构建。

尚未彻底替换的部分：应用内部分文案、默认助手人格与少量素材仍沿用 DSH Go。它们不代表墨舟是官方版本，后续版本会继续清理。

## 构建来源与可复现性

- 上游仓库：<https://github.com/ccch1mneyyy/dsh-Go>
- 固定上游提交：`8d197d8a9f0f77bdcaf953cc5c05e514425a1032`
- 墨舟全部源码修改位于 [`patches/mozhou.patch`](patches/mozhou.patch)。
- 工作流 [`build-apk.yml`](.github/workflows/build-apk.yml) 每次都会从上述固定提交检出 `app`、`packages`、`runtime`、`tooling`，应用补丁后现场构建运行时与 APK。

这意味着：公开仓库中的补丁 + 固定上游提交 + 工作流，就是 APK 对应的完整源码。没有把构建产物、用户数据或私有签名文件提交进仓库。

## 从源码构建

在 GitHub 仓库页面打开 **Actions → Build APK → Run workflow** 即可。

本地构建需要 JDK 17、Flutter 3.47.7、Android SDK（API 36、build-tools 36.0.0、NDK 28.2.13676358、CMake 3.22.1），然后执行：

```bash
git clone https://github.com/ccch1mneyyy/dsh-Go.git upstream
cd upstream
git checkout 8d197d8a9f0f77bdcaf953cc5c05e514425a1032
git apply --binary ../patches/mozhou.patch

cd app
flutter pub get --enforce-lockfile

cd ..
bash runtime/build-runtime.sh arm64-v8a
DSH_MAVEN_MIRRORS=0 tooling/build-apk.sh \
  --release \
  --no-companion \
  --no-star \
  --build-name 0.1.0 \
  -- \
  --dart-define=DSH_UPDATE_CHANNEL=run \
  --dart-define=DSH_UPDATE_MIRROR= \
  --dart-define=DSH_UPDATE_FEED= \
  --dart-define=DSH_UPDATE_MIRRORS=
```

产物在 `app/build/app/outputs/flutter-apk/app-arm64-release.apk`。

## 许可

墨舟是 DSH Go 的衍生作品，沿用 **GNU Affero General Public License v3.0 (AGPL-3.0)**。详见 [LICENSE](LICENSE)、上游的 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 和 [ASSETS.md](ASSETS.md)，以及 [NOTICE.md](NOTICE.md) 中对修改的说明。

分发墨舟的 APK 时，请同时提供本仓库及固定上游提交对应的源码。上游名称、商标与原始素材的权利归其权利人所有；墨舟仅在自己的构建中替换应用名称、包名和部分视觉标识。
