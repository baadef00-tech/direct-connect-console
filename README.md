# 直连控制台

直连控制台是一款 macOS 应用，可让指定软件使用本地物理网络，其余流量保持走 VPN。

## 主要功能

支持自动识别、Tailscale 和 OpenVPN 隧道。

自动识别 Wi-Fi、有线、热点及 PPPoE 的物理出口，也可手动指定网卡。

内置向日葵直连和自定义软件预设，可通过“添加软件”或“常用预设”选择走本地网络的软件。

关闭窗口后进入菜单栏，可重新打开、同步路由或退出。

关闭总服务前二次确认，同步路由时保持网络连接，切换网络时自动适配。

## 安装与使用

打开仓库中的“直连控制台.dmg”，将“直连控制台.app”拖入 Applications 文件夹或桌面。

应用内置核心路由引擎，拖出后即可独立运行。打开应用后，可通过“添加软件”或“常用预设”选择需要直连的软件。

# Direct Connect Console (English)

Direct Connect Console is a macOS app that routes selected apps through the local physical network while other traffic remains on the VPN.

## Features

Supports automatic detection, Tailscale and OpenVPN tunnels.

Automatically detects physical network exits for Wi-Fi, Ethernet, hotspots and PPPoE; a network interface can also be selected manually.

Includes a Sunlogin direct-connection preset and custom app selection. Use “Add Software” or “Common Presets” to select apps for the local network.

Closing the window sends the app to the menu bar, where it can be reopened, routes can be synchronized, or the app can be quit.

Stopping the service requires a second confirmation. Routes can be synchronized without disconnecting, and network changes are handled automatically.

## Installation and use

Open “直连控制台.dmg” from this repository and drag “直连控制台.app” to Applications or the desktop.

The core routing engine is bundled in the app, which can run independently after being copied out. Use “Add Software” or “Common Presets” to select apps for direct connection.
