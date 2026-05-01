# SigPlay

中文 | [English](./README.en.md)

SigPlay 是一个基于 MQTT 的任意信号绘制上位机桌面工具，面向实时观察信号曲线、切换显示布局和做联调排查的场景。它帮助用户把 MQTT 主题中的原始数值快速转成可读信号曲线，适合上位机联调、设备监控和趋势分析。

![SigPlay 界面预览](./demo.png)

## 功能特性

- 基于 MQTT 接入任意信号数据
- 自动发现信号元数据，并补齐名称、单位、颜色和曲线样式
- 支持 `Split` 和 `Overlay` 两种显示模式
- 左侧信号面板支持显示与隐藏控制
- 暂停后可对当前曲线进行观察与交互
- 适合作为桌面端信号查看器，也可与其他 MQTT 发布端配合使用

## 使用场景

- 观察设备运行中的关键时序信号
- 将测试平台、仿真器或脚本产生的 MQTT 数据直接可视化
- 在联调过程中快速查看多个信号的同步变化
- 通过暂停模式检查局部波形、游标时间和值

## 界面说明

SigPlay 当前提供两个核心视图区域：

- `Signal Panel`：显示可见信号列表、颜色、当前值和单位
- `Plot Area`：显示实时曲线，支持 `Split` 和 `Overlay` 两种布局

顶部菜单主要包含以下入口：

- `Live -> Connect MQTT...`：配置并连接 MQTT Broker
- `Live -> Pause` / `Resume`：暂停或恢复实时流
- `View -> Split Mode` / `Overlay Mode`：切换曲线布局
- `Help -> Export Diagnostics...`：导出诊断信息

## 使用方法

### 1. 启动应用

- 直接运行打包后的 `SigPlay` 二进制程序
- 打开后进入主界面，通过菜单进行 MQTT 连接和曲线查看

### 2. 连接 MQTT Broker

1. 启动本地或网络可达的 MQTT Broker
2. 打开 SigPlay
3. 进入菜单 `Live -> Connect MQTT...`
4. 填写 Broker 的 `Host` 和 `Port`
5. 点击 `OK` 连接

默认 Broker 配置为：

- `127.0.0.1`
- `1883`

### 3. 观察与交互

- 连接成功后，SigPlay 会订阅信号元数据和信号数据主题
- 新信号出现时会自动加入信号面板
- 实时运行时曲线持续刷新，信号面板默认处于只读状态
- 点击 `Live -> Pause` 后，可在当前时间窗内进行观察和切换显示
- 再次点击 `Resume` 可恢复实时刷新

### 4. 切换显示模式

- `Split Mode`：每个可见信号单独占用一个子图
- `Overlay Mode`：多个可见信号绘制在同一个图中

显示模式只影响展示方式，不改变底层信号历史数据。

## MQTT Topic 接口定义

SigPlay 在当前版本中是一个 MQTT 订阅端，负责接收信号元数据和信号点数据。
它不定义控制类 topic，也不要求上位机发送命令/应答消息。

### Topic 一览

- `sigplay/meta/#`：信号元数据主题前缀
- `sigplay/data`：信号数据主题

### 订阅规则

SigPlay 启动 MQTT 连接后会自动订阅：

- `sigplay/meta/#`
- `sigplay/data`

### 信号元数据

元数据通过 `sigplay/meta/<signal_name>` 发布，消息体为 JSON 对象。

示例：

```json
{
  "source": "demo",
  "name": "motor_speed",
  "displayName": "Motor Speed",
  "unit": "rpm",
  "min": 800,
  "max": 2200,
  "lineMode": "smooth",
  "color": "#d14b3d"
}
```

字段说明：

- `source`：信号来源，默认值通常为 `mqtt`
- `name`：信号内部名称
- `displayName`：显示名称
- `display_name`：`displayName` 的兼容写法
- `unit`：单位
- `min`：建议最小值
- `max`：建议最大值
- `lineMode`：曲线样式
- `line_mode`：`lineMode` 的兼容写法
- `render.lineMode`：嵌套渲染配置中的兼容写法
- `render.line_mode`：嵌套渲染配置中的兼容写法
- `color`：曲线颜色，支持 Qt 识别的颜色字符串

支持的 `lineMode` 值：

- `linear`
- `step`
- `smooth`
- `points`

如果某些字段缺失，SigPlay 会使用默认值补齐。

### 信号数据

`sigplay/data` 支持两种消息格式，SigPlay 会优先识别 `points`，其次识别 `b` + `p`。

#### 格式 A：`points`

示例：

```json
{
  "source": "mqtt",
  "points": [
    [1713752130123, "motor_speed", 1520.5],
    [1713752130323, "bus_voltage", 24.1]
  ]
}
```

字段说明：

- `source`：信号来源，缺省时按 `mqtt` 处理
- `points`：点数据数组
- 每个点的格式为 `[time_ms, signal_name, value]`
- `time_ms`：时间戳，单位毫秒
- `signal_name`：信号名称
- `value`：数值

#### 格式 B：`b` + `p`

示例：

```json
{
  "source": "mqtt",
  "b": 1713752130123000,
  "p": [
    [0, "motor_speed", 1520.5],
    [2000, "bus_voltage", 24.1]
  ]
}
```

字段说明：

- `b`：批次基准时间戳，单位微秒
- `p`：点数据数组
- 每个点的格式为 `[delta_us, signal_name, value]`
- `delta_us`：相对 `b` 的时间偏移，单位微秒
- `signal_name`：信号名称
- `value`：数值

### 行为说明

- 当数据中出现未声明的信号时，SigPlay 会自动创建默认元数据
- 默认元数据会使用信号名作为显示名，并为曲线分配默认颜色
- 实时接入过程中，信号面板会自动补充新信号
- 曲线时间会被转换为秒后进入绘图层

## 项目定位

SigPlay 专注于基于 MQTT 的任意信号绘制，强调以下几点：

- 面向终端用户的桌面信号查看工具
- 优先解决实时曲线查看、布局切换和诊断导出
- MQTT 协议保持轻量，数据结构尽量直接，便于上位机、脚本和测试平台接入
