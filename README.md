# FH6LoadTelemetry

ETS2 Volvo FH6 Load view telemetry plugin. Works with the Volvo FH6 拟真仪表盘 mod v0.1 or newer.

Dashboard mod on Steam Workshop: [Volvo FH6 Dashboard](https://steamcommunity.com/sharedfiles/filedetails/?id=3865714614)  
Required DLC: Volvo FH Series 6.

## Download

- [FH6LoadTelemetry.dll](https://github.com/CRH380AJJ/FH6LoadTelemetry/releases/latest/download/FH6LoadTelemetry.dll)
- [FH6LoadTelemetry_v0.3.7.zip](https://github.com/CRH380AJJ/FH6LoadTelemetry/releases/latest/download/FH6LoadTelemetry_v0.3.7.zip)

## English

### What it does

The plugin reads the game's truck suspension and weight data and writes the axle loads, total weight, actual weight, and cargo weight to the dashboard's Load view. It covers 4x2 and 6x4 tractors with 3-axle trailers; 6x2 is not included.

It also drives the dashboard's ACC / driver-assist indicators: front-vehicle icon, emergency braking warning, lane-keeping status, and lane-departure warning.

The front-vehicle gap reader is compatible with the front-vehicle hooks used by Realistic Scania Smart Dash.

It also shows/hides the Load view's engine-brake and retarder icons through private UI ids, aligned with the Load gear row.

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

插件还驱动 Load 页发动机制动/缓速器图标的显示和隐藏，位置对齐 Load 挡位条。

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

- v0.3.7：在 Load 页增加插件驱动的发动机制动/缓速器图标（读取 truck.brake.motor / truck.brake.retarder，通过私有 UI ID 显示，位置对齐挡位条）；Focus、Analogue、Navigation 保留原生图标；需要包含新 Load 图标布局的仪表 mod 包。
- v0.3.6：修复前车速度预测不显示的问题；轮询线程在两次游戏帧之间读到空 latch 时不再提前清空目标速度采样历史，只有前车距离消失超过 600ms 才重置。
- v0.3.5：修复同时安装 Realistic Scania Smart Dash 插件时前车检测不工作的问题；通过链到已有的 AHEAD 前车距离 hook 捕获距离，没有其他插件时安装自己的 hook；仪表 mod 文件没有改动。
- v0.3.4：恢复 0.3 版本线并保留旧版本的自动更新链；包含设置窗口/按键窗口中英双语、启动时自动更新检测、退出崩溃修复和 Load 页遥测。
- v0.1.0：短期的 0.1 版本号重置，已被 v0.3.4 取代；功能相同。
- 更早的 v0.3.3、v0.3.2、v0.3.1、v0.3 构建仍可在 Releases 中查看。

## Version

- v0.3.7: Adds plugin-driven engine-brake and retarder icons on the Load view. The plugin reads `truck.brake.motor` / `truck.brake.retarder` and toggles private UI ids aligned with the Load gear row; Focus, Analogue and Navigation keep the native icons. Requires the updated dashboard mod package with the new Load icon units.
- v0.3.6: Fixes target-vehicle speed prediction not updating. Empty polls between game frames no longer clear the target-speed sample history while the front gap is still fresh; the history is reset only after the gap has been gone for more than 600 ms.
- v0.3.5: Fixes front-vehicle detection when Realistic Scania Smart Dash is installed by chaining onto the existing AHEAD gap hook and reading a latched gap; installs its own AHEAD hook when no other plugin has patched it. No dashboard-mod files changed.
- v0.3.4: Restores the 0.3 version line and keeps the automatic update chain for older builds; includes the bilingual (Chinese/English) settings and key-binding windows, automatic update detection, the exit-crash fix, and Load view telemetry.
- v0.1.0: A short-lived 0.1 renumbering, superseded by v0.3.4 with the same functionality.
- Older v0.3.3, v0.3.2, v0.3.1 and v0.3 builds remain available under Releases.
