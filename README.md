# 桌芽 · DeskSprout

在桌面，种一只小伙伴。小芽会挥手、散步，也能和铃铛一起分清单。日常陪伴和创作工坊都可以离线使用，无需注册。

## [下载桌芽 1.0 · Windows x64 安装包（未签名）](https://github.com/YuXiXiYu55/DeskSprout/releases/latest/download/DeskSprout-Windows-x64-Setup-unsigned.exe)

[查看最新版说明](https://github.com/YuXiXiYu55/DeskSprout/releases/latest) · [下载 SHA-256 校验文件](https://github.com/YuXiXiYu55/DeskSprout/releases/latest/download/SHA256SUMS.txt)

> **本版未签名。** Windows 可能显示「未知发布者」或安全提醒。建议先核对下方的 SHA-256。若文件来源不明、校验失败或系统阻止运行，请暂停安装。无需导入证书或关闭安全防护。

已在 Windows 11 x64 测试。安装向导可选简体中文和英语，应用界面为简体中文。

## 从下载到第一次见面

1. 点击上方下载链接，保存 **DeskSprout-Windows-x64-Setup-unsigned.exe**。在 Releases 页面也可以展开 **Assets**，选同名文件。无需下载 GitHub 自动生成的 Source code 压缩包。
2. 在下载目录打开 PowerShell，运行下方的命令，与同一版本校验文件中的值逐字核对。SHA-256 只能核对文件内容，无法验证发布者身份。
3. 如果用过桌芽，先在任务栏右下角的托盘菜单选择「退出」。双击安装包，按向导选择安装目录。如果缺少 WebView2，向导会联网下载微软引导程序。
4. 想在桌面留下入口，就在完成页勾选「创建桌面快捷方式」。也可直接从开始菜单搜索 **DeskSprout**。
5. 启动后，右键小芽试试「挥挥手」。在托盘找到绿色小猫，点击「召回第二位伙伴」让铃铛加入。

### 核对安装包

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\DeskSprout-Windows-x64-Setup-unsigned.exe').Hash
```

## 常用操作

| 想做的事 | 操作 |
| --- | --- |
| 移动和缩放 | 按住角色拖动，按住 Ctrl 滚动鼠标滚轮调整大小。 |
| 找回隐藏的伙伴 | 打开托盘绿色小猫，选择「召回伙伴」。 |
| 试用角色和插件 | 在「伙伴管理 → 角色包」试试薄荷和琥珀，或在「伙伴小组 → 小插件」试试下午茶。安装目录内的 `START-HERE.md` 有详细步骤。 |
| 使用模型 | 单击小芽，在「模型」自行配置。第三方服务可能收费。历史、长期记忆和本机接口默认关闭。 |
| 升级或卸载 | 先从托盘退出。升级时运行新安装包。卸载时在 Windows「已安装的应用」中选择 DeskSprout。要保留档案，请保持「删除应用程序数据」未勾选。 |

退出后可以备份整个 `%APPDATA%\app.zhuocho.pets`。请勿公开档案、密钥、配对令牌或私人聊天记录。

本仓库提供安装包和使用说明。桌芽保留原创程序、源码、品牌与素材的权利。第三方许可和来源见安装目录里的 `LICENSES.md` 和 `THIRD_PARTY_NOTICES.txt`。
