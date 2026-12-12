# MagicCenterHub 使用手册

MagicCenterHub 是一个 Windows 桌面监控悬浮窗，显示 CPU、GPU、内存、电池、磁盘和网络指标。左侧三色灯可随 Claude Code 等工具的 Hook 事件切换灯效。悬浮窗可放在 Lenovo MagicBay HUD 或普通显示器上。

[项目主页](../README.md) · [下载程序](https://github.com/Chendaqian/MagicCenterHub/releases) · [版本日志](../CHANGELOG.md) · [中文介绍](../README.zh-CN.md)

本文以 1.1.0 的界面和功能为准。截图中的硬件数值取自一次采样，位置预设使用示例数据。

## 下载与启动

从 [GitHub Releases](https://github.com/Chendaqian/MagicCenterHub/releases) 选择 Windows x64 压缩包，完整解压后运行 `MagicCenterHub.exe`。

| 发布包 | 适用情况 |
| --- | --- |
| `self-contained` | 内含 .NET 运行时，解压后可直接启动 |
| `framework` | 体积较小，需预先安装 .NET 8 Desktop Runtime |

当前版本启动时请求管理员权限。安装 [PawnIO](https://pawnio.eu/) 后，程序可通过自带的 LibreHardwareMonitor 读取受支持的 CPU 和核显温度。1.1.0 起，硬件采集已移除 HWiNFO64 共享内存依赖。

首次打开后，程序会在任务栏通知区域显示图标。窗口找不到时，可在托盘菜单展开主窗口，再用「窗口位置 → Default」移回主屏中央。

## 悬浮窗与托盘

![MagicCenterHub 悬浮窗，显示三色灯、CPU、GPU、内存、电池、磁盘和网络](https://raw.githubusercontent.com/Chendaqian/MagicCenterHub/master/wiki/Images/main-window.png)

| 区域 | 显示内容 |
| --- | --- |
| CPU | 总使用率、封装温度、当前最高核心频率 |
| GPU | 使用率、核心温度、核心频率。识别到 Intel 核显时优先显示该核显 |
| RAM/POW | 内存已用量和占比、电池功耗 |
| Disk | 磁盘读取和写入速度 |
| Network | 网络上传和下载速度 |

温度及 GPU 核心频率可用时，左下角显示 `LHM`。其中部分指标缺失时显示「部分缺失」，读不到的单项显示 `N/A`。系统从睡眠唤醒后，程序会在下一轮采集时重新初始化传感器。

![MagicCenterHub 托盘右键菜单](https://raw.githubusercontent.com/Chendaqian/MagicCenterHub/master/wiki/Images/tray-menu.png)

| 操作 | 效果 |
| --- | --- |
| 双击托盘图标，或选择「显隐主窗口」 | 切换悬浮窗的显示状态 |
| 右键托盘图标或悬浮窗 | 打开菜单，可进入设置、调整位置、重启或退出 |
| 左键拖动悬浮窗 | 移动悬浮窗 |
| 悬浮窗获得焦点后按方向键 | 每次移动 1 个 WPF 逻辑单位，按住 Shift 时每次移动 10 个单位 |
| 关闭悬浮窗 | 隐藏至托盘，继续运行 |
| 托盘菜单选择「退出程序」 | 结束应用及硬件采集 |

## 通用设置

在托盘菜单中选择「设置」。窗口左侧可以切换「通用」「窗口位置」「硬件监控」「LED 灯效」和「关于」。

![通用设置，包含开机自启动和窗口置顶](https://raw.githubusercontent.com/Chendaqian/MagicCenterHub/master/wiki/Images/settings-general.png)

- **开机自启动**在当前 Windows 用户下配置登录启动项。更换程序解压目录后，可在新版里重新保存此项。
- **窗口置顶**让监控悬浮窗保持在其他窗口上方。

| 按钮 | 行为 |
| --- | --- |
| 应用 | 保存设置并保持窗口打开 |
| 保存 | 保存设置后关闭窗口 |
| 恢复默认 | 确认后立即保存默认配置，并清空位置预设 |
| 关闭按钮或 Esc | 关闭设置窗口 |

## 窗口位置与多显示器

程序启动时优先识别 Lenovo MagicBay HUD。未识别到 HUD 时，使用已保存的坐标。未提供有效坐标时，选择尺寸最接近悬浮窗的屏幕。

![窗口坐标和两条示例位置预设](https://raw.githubusercontent.com/Chendaqian/MagicCenterHub/master/wiki/Images/settings-position.png)

- **窗口坐标**记录悬浮窗的位置。点击「读取当前位置」可将当前 X、Y 填入设置表单。
- **保存当前位置**把主窗口的位置存为命名预设。可拖动列表调整顺序，点击「跳转」或「删除」管理预设。
