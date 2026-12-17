# 易店助手 iOS（未签名 IPA）

WKWebView 壳，打开 `http://123.207.237.42/yidian-mobile/`。

- 登录态：WKWebView 默认持久化 cookie（`yd_sid` 365 天，滑动续期），登录一次长期有效
- 设置 → 退出账号 可切换账号
- 桌面图标：白底蓝「易」 180×180

## 构建

GitHub Actions（macOS runner）编译，无需本机 Xcode：

- `.github/workflows/build.yml` 用 `xcrun --sdk iphoneos clang` 直接编译 `Yidian/main.m`（arm64，iOS 14+），打包 `Payload/Yidian.app` → `Yidian-unsigned.ipa`
- 触发方式：仓库 Actions → build-ipa → Run workflow；或 `gh workflow run build.yml -R linbei520/yidian-ios`
- 构建完成后在该次 run 的 Artifacts 里下载 `Yidian-unsigned-ipa`（zip 内含 `Yidian-unsigned.ipa`）

## 自己签名

- 用爱思助手 / Sideloadly / ESign / AltStore 等签名工具导入 `Yidian-unsigned.ipa`，填自己的 Apple ID 签名安装
- Bundle ID：`com.linbei.yidian`，最低 iOS 14.0，仅 arm64，仅 iPhone 竖屏

## 文件

- `Yidian/main.m` — AppDelegate + WebViewController（WKWebView）
- `Yidian/Info.plist` — 显示名「易店助手」、ATS 允许 http、图标
- `Yidian/icons/Icon-60@2x.png` / `Icon-60@3x.png` — 120 / 180 图标
