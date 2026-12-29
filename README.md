# FH6LoadTelemetry

Euro Truck Simulator 2 的 Volvo FH6 Load 页数据插件，配合
FH6 Volvo 仪表盘 mod v0.3 使用。

## 下载

- [下载 FH6LoadTelemetry.dll](https://github.com/CRH380AJJ/FH6LoadTelemetry/releases/latest/download/FH6LoadTelemetry.dll)
- [下载完整压缩包](https://github.com/CRH380AJJ/FH6LoadTelemetry/releases/latest/download/FH6LoadTelemetry_v0.3.zip)

## 功能

插件读取游戏里的车辆悬挂/重量数据，并把 Load 页需要的轴重、总重、
实际重量和货物重量写入仪表。覆盖 4×2/6×4 牵引车配三轴挂车，暂不包含 6×2。

## 安装

1. 退出游戏。
2. 把 `FH6LoadTelemetry.dll` 放进：

   ```text
   <ETS2 安装目录>\bin\win_x64\plugins\
   ```

   没有 `plugins` 文件夹就新建一个。
3. 重新启动游戏，进入 Load 页查看数据。

## 系统要求

- Windows x64
- Euro Truck Simulator 2 1.62.*
- 已安装 FH6 Volvo 仪表盘 mod v0.3 或更新版本

## 注意

- **Steam 创意工坊不能自动安装这个 DLL**，必须手动放进 `plugins` 目录。
- 不安装插件时，Load 页的轴重和重量字段不会显示真实数据。
- 如果 Windows 阻止了下载的 DLL，请在文件属性中解除阻止。
- 插件状态和日志位于：

  ```text
  Documents\Euro Truck Simulator 2\FH6LoadTelemetry\
  ```

## 版本

- v0.3：Load 页轴重、总重和货物重量数据插件
