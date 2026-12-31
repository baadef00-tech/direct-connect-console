[下载 DMG / Download DMG](https://github.com/baadef00-tech/direct-connect-console/raw/refs/heads/main/Direct-Connect-Console.dmg)

[中文](#直连控制台) | [English](#direct-connect-console-english) | [日本語](#direct-connect-console日本語) | [한국어](#direct-connect-console한국어)

| 项目 / Item / 項目 / 항목 | 信息 / Details / 情報 / 정보 |
| --- | --- |
| 版本 / Version / バージョン / 버전 | 2.1.0 (build 3) |
| 系统 / OS / 対応 OS / 운영체제 | macOS 13.0+ |
| 芯片 / Chip / チップ / 칩 | Apple Silicon |

# 直连控制台

直连控制台是一款 macOS 应用，可让指定软件使用本地物理网络，其余流量保持走 VPN。

## 主要功能

支持自动识别、Tailscale 和 OpenVPN 隧道。

自动识别 Wi-Fi、有线、热点及 PPPoE 的物理出口，也可手动指定网卡。

内置向日葵直连和自定义软件预设，可通过“添加软件”或“常用预设”选择走本地网络的软件。

关闭窗口后进入菜单栏，可重新打开、同步路由或退出。

关闭总服务前二次确认，同步路由时保持网络连接，切换网络时自动适配。

## 安装与使用

打开仓库中的“Direct-Connect-Console.dmg”，将“直连控制台.app”拖入 Applications 文件夹或桌面。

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

Open “Direct-Connect-Console.dmg” from this repository and drag “直连控制台.app” to Applications or the desktop.

The core routing engine is bundled in the app, which can run independently after being copied out. Use “Add Software” or “Common Presets” to select apps for direct connection.

# Direct Connect Console（日本語）

Direct Connect Console は、指定したアプリをローカルの物理ネットワークに接続し、その他の通信は VPN を維持する macOS アプリです。

## 主な機能

Tailscale と OpenVPN のトンネルの自動検出に対応します。

Wi-Fi、有線、ホットスポット、PPPoE の物理出口を自動検出し、ネットワークインターフェースを手動で指定することもできます。

Sunlogin（向日葵）の直接接続プリセットとアプリのカスタム選択を備えています。「添加软件」または「常用预设」からローカルネットワークを使うアプリを選択できます。

ウィンドウを閉じるとアプリはメニューバーに移り、再表示、ルートの同期、終了ができます。

サービスの停止前に再確認します。ルートの同期中もネットワーク接続を維持し、ネットワークの切り替えに自動対応します。

## インストールと使い方

このリポジトリの「Direct-Connect-Console.dmg」を開き、「直连控制台.app」を Applications フォルダまたはデスクトップへドラッグします。

コアのルーティングエンジンはアプリに内蔵されており、コピー後は単体で実行できます。起動後、「添加软件」または「常用预设」から直接接続するアプリを選択します。

# Direct Connect Console（한국어）

Direct Connect Console은 지정한 앱은 로컬 물리 네트워크로 연결하고 나머지 트래픽은 VPN을 유지하는 macOS 앱입니다.

## 주요 기능

Tailscale 및 OpenVPN 터널의 자동 감지를 지원합니다.

Wi-Fi, 유선, 핫스팟 및 PPPoE의 물리 네트워크 출구를 자동으로 감지하며 네트워크 인터페이스를 직접 지정할 수도 있습니다.

Sunlogin(向日葵) 직접 연결 프리셋과 사용자 지정 앱 선택을 제공합니다. 「添加软件」 또는 「常用预设」에서 로컬 네트워크를 사용할 앱을 선택할 수 있습니다.

창을 닫으면 앱이 메뉴 막대로 이동하며, 다시 열거나 경로를 동기화하거나 종료할 수 있습니다.

서비스를 중지하기 전에 다시 확인합니다. 경로 동기화 중에도 네트워크 연결을 유지하며 네트워크 변경에 자동으로 대응합니다.

## 설치 및 사용

이 저장소의 「Direct-Connect-Console.dmg」를 열고 「直连控制台.app」을 Applications 폴더 또는 데스크톱으로 드래그합니다.

핵심 라우팅 엔진이 앱에 포함되어 있어 복사 후 독립적으로 실행할 수 있습니다. 실행 후 「添加软件」 또는 「常用预设」에서 직접 연결할 앱을 선택합니다.
