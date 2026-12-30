# FH6LoadTelemetry

ETS2 Volvo FH6 Load view telemetry plugin. Works with the Volvo FH6 拟真仪表盘 mod v0.1 or newer.

Dashboard mod on Steam Workshop: [Volvo FH6 Dashboard](https://steamcommunity.com/sharedfiles/filedetails/?id=3865714614)  
Required DLC: Volvo FH Series 6.

## Download

- [FH6LoadTelemetry.dll](https://github.com/CRH380AJJ/FH6LoadTelemetry/releases/latest/download/FH6LoadTelemetry.dll)
- [FH6LoadTelemetry_v0.3.3.zip](https://github.com/CRH380AJJ/FH6LoadTelemetry/releases/latest/download/FH6LoadTelemetry_v0.3.3.zip)

## English

### What it does

The plugin reads the game's truck suspension and weight data and writes the axle loads, total weight, actual weight, and cargo weight to the dashboard's Load view. It covers 4x2 and 6x4 tractors with 3-axle trailers; 6x2 is not included.

It also drives the dashboard's ACC / driver-assist indicators: front-vehicle icon, emergency braking warning, lane-keeping status, and lane-departure warning.

### Installation

1. Exit the game.
2. Copy `FH6LoadTelemetry.dll` to:

   ```text
   <ETS2 install directory>\bin\win_x64\plugins\
   ```

   Create the `plugins` folder if it does not exist.
3. Restart the game and check the Load view.

### Requirements

- Windows x64
- Euro Truck Simulator 2 1.62.*
- Volvo FH6 拟真仪表盘 mod v0.1 or newer

### Notes

- **Steam Workshop cannot install this DLL automatically.** It must be placed in the `plugins` folder manually.
- Without the plugin, the Load view axle and weight fields will not show real data.
- The plugin checks the latest GitHub release on startup. If a newer version exists, it shows a notice in the settings window (Shift + F8) and game log; it does not download or replace the DLL automatically.
- The settings and key-binding windows follow the Windows display language automatically: Chinese Windows gets Chinese controls, other languages get English controls.
- If Windows blocks the downloaded DLL, unblock it in the file properties.
- Plugin state and logs are written to:

  ```text
  Documents\Euro Truck Simulator 2\FH6LoadTelemetry\
  ```

## 中文

Dashboard mod 的 Steam 创意工坊页面：[Volvo FH6 Dashboard](https://steamcommunity.com/sharedfiles/filedetails/?id=3865714614)  
需要 Volvo FH Series 6 DLC。

### 功能

插件读取游戏里的车辆悬挂/重量数据，并把 Load 页需要的轴重、总重、实际重量和货物重量写入仪表。覆盖 4×2/6×4 牵引车配三轴挂车，暂不包含 6×2。

同时驱动仪表上的 ACC / 驾驶辅助提示：前车图标、紧急制动预警、车道保持状态和车道偏离提醒。

### 安装

1. 退出游戏。
2. 把 `FH6LoadTelemetry.dll` 放进：

   ```text
   <ETS2 安装目录>\bin\win_x64\plugins\
   ```

   没有 `plugins` 文件夹就新建一个。
3. 重新启动游戏，进入 Load 页查看数据。

### 系统要求

- Windows x64
- Euro Truck Simulator 2 1.62.*
- 已安装 Volvo FH6 拟真仪表盘 mod v0.1 或更新版本

### 注意

- **Steam 创意工坊不能自动安装这个 DLL**，必须手动放进 `plugins` 目录。
- 不安装插件时，Load 页的轴重和重量字段不会显示真实数据。
- 插件启动时会检查 GitHub 最新 Release；发现新版本后会在设置窗口（Shift + F8）和游戏日志中提示，不会自动下载或替换 DLL。
- 设置窗口和按键设置窗口会自动跟随 Windows 显示语言：中文系统显示中文，其他语言显示英文。
- 如果 Windows 阻止了下载的 DLL，请在文件属性中解除阻止。
- 插件状态和日志位于：

  ```text
  Documents\Euro Truck Simulator 2\FH6LoadTelemetry\
  ```

### 版本

- v0.3.3：设置窗口和按键设置窗口改为中/英双语，自动跟随 Windows 显示语言。
- v0.3.2：增加启动时自动检测插件更新；在设置窗口和游戏日志提示新版本，不自动替换 DLL。
- v0.3.1：修复退出游戏时插件卸载崩溃、可能导致 Steam 卡在“正在停止”的问题；退出前停止并等待后台线程、销毁设置窗口，并注销全部 SCS 事件和通道回调。
- v0.3：Load 页轴重、总重和货物重量遥测插件。

## Version

- v0.3.3: The settings window and key-binding window are now bilingual (Chinese/English) and follow the Windows display language.
- v0.3.2: Added an automatic plugin update check on startup; newer releases are shown in the settings window and game log. The DLL is not replaced automatically.
- v0.3.1: Fixed the DLL-unload crash during game exit that could leave Steam stuck on "Stopping"; worker threads are now stopped and joined, settings windows are destroyed, and all SCS event/channel callbacks are unregistered before unload.
- v0.3: Load view axle, total weight, and cargo weight telemetry plugin
