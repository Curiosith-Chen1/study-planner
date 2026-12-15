# 每日学习规划 · iOS App（免 Mac 安装）

这是一个「原生 iOS App 壳」：里面装的是你的学习规划网页，但以原生 App 形式运行，支持**锁屏 / 后台也准时弹提醒**（这是网页版做不到的）。

不用 Mac、不用发布 App Store。全程免费，用「云端 Mac 构建 + 免费 Apple ID 签名」装到你自己的 iPhone。

---

## 一、你需要准备 3 样东西

1. **一个 GitHub 账号**（免费，github.com 注册）
2. **一个 Apple ID**（就是你的苹果账号，免费即可）
3. **电脑装一个签名工具 Sideloadly**（免费，sideloadly.io 下载 Windows 版）

---

## 二、第一步：把项目上传到 GitHub

1. 登录 GitHub，点右上角 **+** → **New repository**（新建仓库）
2. 仓库名随便填，比如 `study-planner`
3. 可见性选 **Public**（公开，构建免费无限额度）
4. 点 **Create repository**
5. 进入仓库后，点 **uploading an existing file**（上传已有文件）
6. **把 `ios-app` 文件夹里的所有内容**（`package.json`、`capacitor.config.json`、`www` 文件夹、`.github` 文件夹）**拖拽上传**，不要拖 `ios-app` 这个外层文件夹本身
7. 点 **Commit changes** 提交

> 上传时会自动触发云端构建（因为代码推到了 main 分支）。

---

## 三、第二步：下载构建好的 IPA

1. 在仓库页面点顶部 **Actions** 标签
2. 左侧会看到正在运行的 **Build iOS App**，点进去
3. 等它跑完（约 10~20 分钟），状态变绿 ✓
4. 页面底部 **Artifacts** 里有个 **StudyPlanner-unsigned-ipa**，点它下载（得到一个 zip）
5. 解压 zip，里面就是 `StudyPlanner-unsigned.ipa`

---

## 四、第三步：签名并装到 iPhone

1. 用数据线把 iPhone 连到电脑（或同一 WiFi）
2. 打开 **Sideloadly**，登录你的 **Apple ID**（免费账号即可）
3. 把 `StudyPlanner-unsigned.ipa` 拖进 Sideloadly
4. 点 **Start**，等待签名并安装到手机
5. 手机上打开 **设置 → 通用 → VPN与设备管理**，点你的 Apple ID，点 **信任**

装好后，桌面出现「学习规划」图标，点开即用。

---

## 五、关于 7 天续签

免费 Apple ID 签名的 App **每 7 天失效一次**（过期图标点开会闪退）。

续签很简单：到期前把手机连电脑，重新打开 Sideloadly 再拖一次 IPA 点 Start 即可。

Sideloadly 也支持 **Auto-refresh（自动续签）**：只要手机和电脑在同一网络、电脑开着 Sideloadly，它会在过期前自动帮你重新签名，不用手动管。

---

## 六、首次使用时

打开 App 后，先到「成绩」页录入各科成绩，系统会按成绩自动安排每天的学习任务。

到了学习时间（默认 20:45 开始），即使 App 关着、手机锁屏，也会弹出系统提醒。

---

## 常见问题

- **构建失败 / 红叉**：进 Actions 点那次失败的构建，把日志截图发给我，我来改。
- **Sideloadly 签名报错**：确认 Apple ID 密码正确（开了两步验证的话用「App 专用密码」）。
- **图标点开闪退**：说明 7 天签名过期了，按第五步重新签名。
