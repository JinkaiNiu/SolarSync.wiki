# 技术架构

## 项目结构

```
SolarSync/
├── Program.cs                  # 程序入口
├── MainForm.cs                 # 主窗口 + 系统托盘
├── SolarSync.csproj            # 项目配置
│
├── Models/                     # 数据模型
│   ├── IpInfo.cs               # IP 信息模型
│   ├── SolarInfo.cs            # 日出日落信息模型
│   ├── CityCoordEntry.cs       # 城市坐标条目
│   └── CityCoordDb.cs          # 城市坐标数据库容器
│
├── Services/                   # 业务服务
│   ├── IpLocationService.cs    # IP 定位服务
│   ├── SolarCalculator.cs      # 日出日落计算
│   ├── ThemeService.cs         # 主题切换服务
│   └── AppStateManager.cs      # 全局状态管理器
│
└── Resources/                  # 资源文件
    ├── app.ico                 # 应用图标
    └── city_coords.json        # 350+ 中国城市经纬度数据库
```

## 数据流

```
┌──────────────┐     ┌────────────────┐     ┌─────────────────┐
│  myip.ipip.net│ ──→ │ IpLocationService│ ──→ │  城市坐标数据库   │
│  (HTTP API)  │     │ (解析 + 缓存)   │     │ (350+ 城市)      │
└──────────────┘     └───────┬────────┘     └────────┬────────┘
                             │ 省份 + 城市            │ 经纬度
                             ▼                        ▼
                      ┌──────────────────────────────────┐
                      │         SolarCalculator          │
                      │    (NOAA 太阳位置算法)            │
                      │    输入: 经纬度 + 日期            │
                      │    输出: 日出时间 + 日落时间       │
                      └──────────────┬───────────────────┘
                                     │ 日出/日落时间
                                     ▼
                      ┌──────────────────────────────────┐
                      │       AppStateManager            │
                      │  ┌──────────────────────────┐    │
                      │  │  定时器调度 (Timer)       │    │
                      │  │  日出 → 浅色 / 日落 → 深色│    │
                      │  └──────────────────────────┘    │
                      └──────────────┬───────────────────┘
                                     │ 切换指令
                                     ▼
                      ┌──────────────────────────────────┐
                      │         ThemeService             │
                      │  ┌──────────────────────────┐    │
                      │  │  Registry (AppsUseLight..)│    │
                      │  │  DWM API (DwmSetWindow..)│    │
                      │  │  Broadcast (WM_SETTING..) │    │
                      │  └──────────────────────────┘    │
                      └──────────────────────────────────┘
```

## 模块详解

### 1. IP 定位 (IpLocationService)

**API**：`myip.ipip.net`

响应格式：
```
当前 IP：222.90.87.119  来自于：中国 陕西 西安  电信
```

**解析逻辑**：
1. 提取 `当前 IP` 后的第一个词为 IP 地址
2. 提取 `来自于` 后的完整文本
3. 过滤掉"中国"和运营商关键词（电信/联通/移动等）
4. 剩余部分按 `province city` 格式解析

**缓存机制**：
- 成功获取后写入 `%LOCALAPPDATA%/SolarSync/ip_cache.json`
- 网络异常时自动使用缓存数据（标记为"缓存"）

### 2. 日出日落计算 (SolarCalculator)

**算法**：NOAA (National Oceanic and Atmospheric Administration) 太阳位置算法

**计算步骤**：

| 步骤 | 说明 | 公式 |
|------|------|------|
| 儒略日 | 计算 Julian Day | `367Y - 7(Y+(M+9)/12)/4 + 275M/9 + D + 1721013.5` |
| 太阳几何平均经度 | 太阳在黄道上的平均位置 | `280.46646 + JC*(36000.76983 + JC*0.0003032)` |
| 太阳几何平均异常 | 地球轨道位置 | `357.52911 + JC*(35999.05029 - 0.0001537*JC)` |
| 太阳赤纬 | 太阳在赤道坐标系中的纬度 | `arcsin(sin(ε) * sin(λ))` |
| 均时差 | 真太阳时与平太阳时的差值 | 综合公式 |
| 日出时角 | 太阳在地平线上的时角 | `arccos((cos(90.833°) - sin(φ)*sin(δ)) / (cos(φ)*cos(δ)))` |
| 本地时间 | 最终日出/日落时间 | `12 - HA/15 - EOT/60 + 时区修正` |

**精度**：理论误差 < 1 分钟，满足主题切换需求。

### 3. 主题切换 (ThemeService)

**技术原理**：

1. **注册表写入**（控制应用和系统 UI）：
   - `HKCU\...\Personalize\AppsUseLightTheme` — 控制应用程序主题
   - `HKCU\...\Personalize\SystemUsesLightTheme` — 控制任务栏等系统 UI

2. **DWM API**（控制窗口标题栏）：
   - `DwmSetWindowAttribute(hwnd, DWMWA_USE_IMMERSIVE_DARK_MODE, ...)` — 设置窗口深色标题栏

3. **广播通知**（通知其他窗口）：
   - `SendMessageTimeout(HWND_BROADCAST, WM_SETTINGCHANGE, "ImmersiveColorSet")` — 广播主题变更

### 4. 全局状态管理 (AppStateManager)

**调度逻辑**：

```
启动 → 获取 IP → 计算日出日落 → 设置定时器
                                    │
               ┌────────────────────┼────────────────────┐
               ▼                    ▼                    ▼
         日出时刻触发          日落时刻触发          每日 00:05
               │                    │                    │
               ▼                    ▼                    ▼
          切换浅色模式          切换深色模式          重新计算当天数据
               │                    │
               ▼                    ▼
          设置日落定时器        设置次日日出定时器
```

## 技术选型

| 组件 | 选型 | 理由 |
|------|------|------|
| 语言 | C# 12 | .NET 平台，Windows 原生支持最佳 |
| 运行时 | .NET 8 LTS | 长期支持，性能优异 |
| UI 框架 | Windows Forms | 原生 Win32 封装，最轻量级 |
| IP 查询 | myip.ipip.net | 国内 API，免费免 Key |
| 日出日落 | NOAA 算法自实现 | 纯数学计算，零外部依赖 |
| 主题切换 | Registry + DWM | 纯原生接口，无需第三方库 |
| 后台运行 | NotifyIcon + Timer | 系统托盘常驻，资源极低 |
| 打包 | 单文件自包含 | 用户无需安装 .NET 运行时 |

## 设计原则

1. **零第三方依赖** — 全部功能仅依赖 .NET BCL + Windows Forms
2. **零 API Key** — 所有服务免费、无需注册
3. **原生优先** — 涉及系统操作一律使用 Windows 原生接口
4. **超低资源** — 常驻内存 < 20MB，CPU 占用 ≈ 0%
5. **离线可用** — 核心功能（计算 + 切换）完全离线，仅 IP 定位需要网络
