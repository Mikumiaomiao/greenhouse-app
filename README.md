# 智慧大棚 · 安卓 APK（GitHub 自动打包）

这个仓库不用在电脑上装 Android Studio：**把文件传上来，点一下按钮，GitHub 的服务器帮你编译出 APK**。

产物：`app-debug.apk`，可直接安装到安卓手机（调试签名，自己用没问题，不能上架应用商店）。

---

## 一、创建仓库（约 2 分钟）

1. 打开 https://github.com ，注册/登录。
2. 右上角 **+** → **New repository**。
3. Repository name 填 `greenhouse-app`。
4. 选 **Public**（Private 也能用 Actions，但每月免费分钟数有限，Public 不限）。
5. **不要**勾选 "Add a README file"（我们自带）。
6. 点 **Create repository**。

## 二、上传文件

### 方式 A：网页拖拽（最快）

1. 进入刚建好的仓库，页面上有一个蓝色链接 **uploading an existing file**。
2. 把本地文件夹 `greenhouse-apk` 里的**所有内容**拖进去：
   ```
   package.json
   capacitor.config.json
   .gitignore
   www/                  （里面有 index.html）
   .github/              （里面有 workflows/build-apk.yml）
   ```
3. 下方点 **Commit changes**。

> Windows 资源管理器默认不显示以 `.` 开头的文件夹。如果 `.github` 拖不进去：
> 在文件夹窗口点"查看"→ 勾选"隐藏的项目"，再拖。

### 方式 B：`.github` 拖不进去时，手动建这个文件

1. 仓库主页 → **Add file** → **Create new file**。
2. 文件名处输入 `.github/workflows/build-apk.yml`（输入 `/` 会自动建目录）。
3. 把本地 `build-apk.yml` 的内容粘进去 → **Commit changes**。

## 三、开始编译

1. 仓库顶部点 **Actions** 标签。
2. 左边选 **Build APK**。
3. 右边点 **Run workflow** → 绿色按钮 **Run workflow**。
4. 刷新页面，会出现一条黄色转圈的任务，点进去看日志。
5. 大约 **3–6 分钟**，全部变绿即成功。

常见中间步骤：`Install dependencies`（装 npm 包）、`Add Android platform`（生成安卓工程）、`Build debug APK`（Gradle 编译）。

## 四、下载并安装

1. 点进那次成功的运行记录。
2. 页面最下方 **Artifacts** → 点 **greenhouse-debug-apk** 下载（得到 zip）。
3. 解压出 `app-debug.apk`。
4. 传到手机：微信文件传输 / QQ / 数据线 / 网盘都行。
5. 手机上点开 APK → 允许"安装未知应用" → 安装。

打开后就是那个界面：四个数据卡 + 三路开关 + 阈值 + 语音按钮。

## 五、连设备

- 手机先连 ESP32 的热点 `Greenhouse`（密码 `12345678`）；
- App 里"设备地址"填 `192.168.4.1`，点 **连接设备**；
- 注意安卓会提示"此 WLAN 无法访问互联网"，选**保持连接**。

## 六、想改名字 / 包名

编辑 `capacitor.config.json`：

```json
{
  "appId": "com.example.greenhouse",   // 包名，改成你的，例如 com.zhangsan.greenhouse
  "appName": "智慧大棚",                // 手机桌面上显示的名字
  "webDir": "www"
}
```

改完重新点一次 Run workflow 即可。

---

## 常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| Actions 里报 `Gradle build failed`，日志里有 `SDK location not found` | 缺 Android SDK | 确认 workflow 里 `android-actions/setup-android@v3` 步骤存在且没删 |
| `Could not resolve all dependencies` | 访问 Maven 慢/超时 | 重新 Run workflow 一次，通常是网络抖动 |
| `Unsupported class file major version` | JDK 版本不对 | workflow 里固定 `java-version: '17'`，别改 |
| APK 装不上，提示"应用未安装" | 之前装过同包名不同签名的版本 | 先卸载旧版再装 |
| 打开后白屏 | `www/index.html` 没传上去 | 检查仓库里 `www/index.html` 是否存在 |
| 数据连不上 | 手机没连设备热点 / 地址填错 | 先用手机浏览器打开 `http://192.168.4.1/api/state` 验证 |

## 关于语音

安卓 WebView **不支持**浏览器的 `SpeechRecognition`，所以在 APK 里点麦克风会提示"此浏览器不支持"。
两条路：

1. **推荐**：ESP32 接一个离线语音模块（SU-03T 约 15 元），APK 只做显示和控制；
2. 想坚持在 App 里说：需要加原生语音识别插件（`@capacitor-community/speech-recognition`），并且国内识别服务不一定可用。

网页版（Chrome 打开）是可以语音的，APK 里不行——这是平台限制，不是代码问题。
