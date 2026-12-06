<p align="center">
  <img src="source/icon-blackgold.png" width="160" alt="无忧签">
</p>

<h1 align="center">无忧签</h1>

<p align="center">用自己的 Apple ID，在 iPhone 上签名、安装、续签应用</p>

<p align="center">
  <a href="https://github.com/CISSIOS/WuyouSign/releases/latest">下载</a> ·
  <a href="https://github.com/CISSIOS/WuyouSign/issues/new/choose">反馈问题</a> ·
  <a href="https://wuyouqian.top">官网</a>
</p>

---

## 这是什么

一个跑在 iPhone 上的签名工具。你用免费的 Apple ID 登录，导入一个 IPA，它在设备本机完成重签和安装，中间不需要电脑一直连着。

免费个人账号签出来的应用 7 天失效，无忧签会在到期前用当初签名的那一个账号续上，不用重新登录、不用重新找包。

它不提供应用，也不附带证书。证书是你自己的，应用是你自己要装的。

## 装之前先确认三件事

**系统版本。** iOS 15.0 及以上。iOS 17 开始可以用「免电脑配对」，iOS 16 及更早必须先用电脑导出一次配对文件，再在「配对」页导入。没有这个文件，签名能走完，装不进去。

**隧道。** 安装通道要走设备本机的 VPN 隧道，需要装一个外部隧道 App（StosVPN、LocalDevVPN 这类）。免费个人开发者证书拿不到 Network Extensions 权限，所以无忧签不会内置隧道，这是苹果的限制，不是没做。

**先别卸载。** 覆盖安装不要先删掉旧版。配对文件、Apple ID 登录态、已装应用记录都存在应用内，卸载会一起清空，重装之后要重新配对、重新登录。

## 下载

最新安装包在 [Releases](https://github.com/CISSIOS/WuyouSign/releases/latest)，文件名是 `WuyouSign_版本号.ipa`，版本号和[官网](https://wuyouqian.top)上的保持一致。

包是**未签名**的，拿你自己的 Apple ID 重签。这也是它不含任何他人证书的原因——里面没有可以用来冒用别人身份的东西。

第一次装进手机，需要借助一个已经能签名的工具（AltStore、SideStore，或者先用电脑版无忧签装一次），之后就能在手机上自己给自己装。

## 官方源

无忧签认 AltStore / SideStore 的标准源格式，一份 JSON 就是全部。下面几个地址指向同一份内容，按你网络能打开的顺序试：

| 用途 | 地址 |
| --- | --- |
| 主地址，跟随线上版本 | `https://wuyouqian.top/apps.json` |
| 国内 CDN 镜像 | `https://fastly.jsdelivr.net/gh/CISSIOS/WuyouSign@main/source/apps.json` |
| 备用镜像 | `https://gcore.jsdelivr.net/gh/CISSIOS/WuyouSign@main/source/apps.json` |
| 仓库原始文件 | `https://raw.githubusercontent.com/CISSIOS/WuyouSign/main/source/apps.json` |

主地址是后端按当前上线版本实时生成的，发版当天源里就是新版。两个 jsdelivr 镜像有缓存，通常慢半天到一天。

在「源 → 添加源」里填地址即可。源包本身也放在 [`source/apps.json`](source/apps.json)。

### 地址打不开的时候

把 [`source/apps.json`](source/apps.json) 下载到「文件」App，走「源 → 添加源 → 从文件导入」。导入后和网络源一样能刷新、能删，同名文件重复导入等于更新。

手动导入的源里，每个应用的下载地址必须是完整的 http(s) 地址。源包自己不带 ipa，写相对路径会装不上，导入时会直接提示。

## 源里没有的应用

照装。「我的应用」右上角 `+`，选手机里的 `.ipa` 文件。

App 会读出包里的 Bundle ID、名称、版本，存进应用自己的目录（`LocalIPAs/`），用你的 Apple ID 重签后直接安装。存下来的包同样参与 7 天续签，不用每次重新找文件。

本地导入的包不上传，只留在这一台设备上。

有一种包签不了：从 App Store 下载的原包。它的代码是苹果加密过的，重签能过、也能装上，但一打开就闪退。无忧签现在会在签名前先认出来，直接告诉你换一个已脱壳的版本，不会白装一次。

## 常见问题

**到期了会怎样**

应用打不开。回到无忧签，在「我的应用」里点续签，它会用原来的账号重新签一次。正在用的数据不会丢——续签用的是同一个应用身份。

**换 Apple ID 重签**

可以，但换账号会生成新的应用身份，原来那个应用里的数据读不到了。能续就续，尽量别换。

**一直卡在「正在连接设备」**

先看隧道 App 是不是开着、是不是连上了。iOS 有时会把隧道在后台掐掉，切回去看一眼，重连之后再装。诊断日志里能看到它连的是哪个地址。

**源里的图标一直转圈**

有些源站的图标放在很慢的图床上，单张要十几二十秒。无忧签会先用首字母占位，同时让服务器在后台把图拉下来，下次进来就是现成的。国内几个主流源（奇心、全能签、远梦）都做了适配。

**能装多少个**

免费个人账号有名额限制：同一时间最多 3 个应用、10 个 App ID。满了要先删掉不用的。这个限制在苹果那边，绕不过去。

## 遇到问题

[提交 Issue](https://github.com/CISSIOS/WuyouSign/issues/new/choose)，选对应模板。

Bug 模板里那几项请一定填，缺了很难定位：

1. App 版本（「设置 → 关于」里能直接看到，形如 `9.9.39 (9939)`）
2. iOS 版本和机型
3. 出问题的是哪一步：配对、装应用、续签、连接通道
4. 「设置 → 诊断日志」里相关的几行，Apple ID 记得打码
5. 报错弹窗或界面异常的截图

## 仓库里有什么

```
source/apps.json          官方源包，可以直接手动导入
source/icon-blackgold.png  源图标
.github/ISSUE_TEMPLATE/   问题反馈模板
.github/workflows/        推 tag 时自动把上线版本挂到 Release
tools/gen-source.py       早期生成源包的脚本，现在由官网动态生成
```

这个仓库是分发和反馈用的，**不含应用源码**。

## 边界

无忧签只是一个签名工具，和苹果没有关系，也没有分发任何应用。

拿它装什么由你自己决定，请只用于你拥有的应用或你有权使用的副本，并遵守所在地法律。使用免费开发者证书有一定的账号风险，这一点苹果的开发者协议里写得很清楚，用之前自己判断。
