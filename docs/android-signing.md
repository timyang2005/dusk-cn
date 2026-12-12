# Android APK 签名说明

本工作流支持两种 Android 签名方式：

1. **Release 签名**：配置 GitHub Actions Secrets 后，生成 `app-arm64-v8a-release-signed.apk`。
2. **Debug 兜底签名**：未配置 Release Secrets 时，自动使用临时 Debug Keystore 生成 `app-arm64-v8a-debug-signed.apk`，可用于个人安装测试，但不能作为正式发布签名，也不能覆盖安装使用其他签名的版本。

## Release 签名所需 Secrets

在 Fork 仓库的 **Settings → Secrets and variables → Actions → New repository secret** 中添加：

| Secret 名称 | 内容 |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | `keystore` 文件的 Base64 编码 |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore 密码 |
| `ANDROID_KEY_ALIAS` | 密钥别名 |
| `ANDROID_KEY_PASSWORD` | Key 密码 |

## 生成 Release Keystore

```bash
keytool -genkeypair -v \
  -keystore dusklight-release.keystore \
  -alias dusklight \
  -keyalg RSA -keysize 2048 -validity 10000
```

编码：

```bash
base64 -w0 dusklight-release.keystore > keystore.base64.txt
```

## 运行

1. 推送 `android-signed-ci` 分支，或在 Actions 页面手动运行 **Build**。
2. 已配置 Secrets：Android artifact 中包含 `app-arm64-v8a-release-signed.apk`。
3. 未配置 Secrets：自动生成 Debug 签名 APK；勾选 `require_android_signing` 可让构建在缺少 Release Secrets 时失败。
4. 手动发布 Release 时，Android APK 会作为独立资产上传，不再只打包成 `.tar.gz`。

Keystore 与密码不要提交到仓库，也不要发送给他人。
