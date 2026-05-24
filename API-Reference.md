# API 参考

本文档说明各服务模块的公开接口。

---

## Models

### `IpInfo`

IP 地址信息模型。

| 属性 | 类型 | 说明 |
|------|------|------|
| `Ip` | `string?` | 公网 IP 地址 |
| `Province` | `string?` | 省份/直辖市名称 |
| `City` | `string?` | 城市名称 |
| `Address` | `string?` | 完整地址描述 |
| `Latitude` | `double` | 纬度（从城市坐标库匹配，`[JsonIgnore]`） |
| `Longitude` | `double` | 经度（从城市坐标库匹配，`[JsonIgnore]`） |
| `FromCache` | `bool` | 是否来自本地缓存（`[JsonIgnore]`） |
| `DisplayName` | `string` | 格式化显示的城市名称（格式：`省份 · 城市`） |

### `SolarInfo`

日出日落信息模型。

| 属性/方法 | 类型 | 说明 |
|-----------|------|------|
| `Sunrise` | `DateTime` | 当天日出时间（本地时间） |
| `Sunset` | `DateTime` | 当天日落时间（本地时间） |
| `Date` | `DateOnly` | 计算日期 |
| `Latitude` | `double` | 计算所用的纬度 |
| `Longitude` | `double` | 计算所用的经度 |
| `IsDaytime(now)` | `bool` | 判断指定时间是否为白昼 |
| `TimeUntilSunrise(now)` | `TimeSpan` | 距离下次日出时间 |
| `TimeUntilSunset(now)` | `TimeSpan` | 距离下次日落时间 |

### `CityCoordEntry`

城市坐标条目（JSON 数据库中的一条记录）。

| 属性 | 类型 | 说明 |
|------|------|------|
| `Province` | `string` | 省份/直辖市/自治区名称 |
| `City` | `string` | 城市名称 |
| `Latitude` | `double` | 纬度（WGS84） |
| `Longitude` | `double` | 经度（WGS84） |

### `CityCoordDb`

城市坐标数据库容器。

| 属性 | 类型 | 说明 |
|------|------|------|
| `Cities` | `List<CityCoordEntry>` | 城市坐标列表 |

---

## Services

### `IpLocationService`

IP 定位服务。通过 `myip.ipip.net` 获取地理位置，匹配内置城市坐标库。

| 方法 | 返回 | 说明 |
|------|------|------|
| `GetLocationAsync()` | `Task<IpInfo?>` | 获取 IP 地理位置信息，失败返回 `null` |

**数据流**：
```
HTTP Get("myip.ipip.net") → 解析文本 → 提取 IP/省份/城市 → 匹配坐标库 → 返回 IpInfo
                                                                    ↓
                                                             写入本地缓存
                                                                    ↓
                                                         断网时 ← 读取缓存
```

### `SolarCalculator`

日出日落计算器（静态类）。实现 NOAA 太阳位置算法。

| 方法 | 返回 | 说明 |
|------|------|------|
| `Calculate(lat, lng, date, timeZone=8)` | `SolarInfo` | 计算指定日期和地点的日出日落 |

**参数**：
- `latitude` — 纬度（WGS84，北正南负）
- `longitude` — 经度（WGS84，东正西负）
- `date` — 计算日期
- `timeZone` — 时区偏移（中国为 8）

### `ThemeService`

Windows 主题切换服务。通过注册表 + DWM API 实现。

| 方法 | 返回 | 说明 |
|------|------|------|
| `GetCurrentTheme()` | `ThemeMode` | 获取当前 Windows 主题模式 |
| `SetTheme(mode, windowHandle?)` | `void` | 设置主题模式（注册表 + DWM + 广播） |

**枚举**：

| 值 | 说明 |
|------|------|
| `ThemeMode.Light` | 浅色模式 |
| `ThemeMode.Dark` | 深色模式 |

**底层调用**：
1. `Registry.SetValue(HKCU\...\Personalize, "AppsUseLightTheme")` — 应用主题
2. `Registry.SetValue(HKCU\...\Personalize, "SystemUsesLightTheme")` — 系统 UI 主题
3. `DwmSetWindowAttribute(hwnd, 20, ...)` — 窗口标题栏主题
4. `SendMessageTimeout(HWND_BROADCAST, WM_SETTINGCHANGE, "ImmersiveColorSet")` — 广播通知

### `AppStateManager`

全局状态管理器。协调各服务模块。

| 属性/方法 | 返回 | 说明 |
|-----------|------|------|
| `CurrentIpInfo` | `IpInfo?` | 当前 IP 信息 |
| `CurrentSolarInfo` | `SolarInfo?` | 当前日出日落信息 |
| `CurrentTheme` | `ThemeMode` | 当前主题模式 |
| `IsAutoMode` | `bool` | 是否自动切换模式 |
| `IsInitialized` | `bool` | 是否已完成初始化 |
| `InitializeAsync()` | `Task` | 初始化：刷新数据 + 设置定时器 |
| `RefreshAsync()` | `Task` | 刷新所有数据 |
| `SetAutoMode(enabled)` | `void` | 设置自动切换模式 |
| `SetThemeManuallyAsync(mode, hWnd)` | `Task` | 手动切换主题（异步） |
| `ApplyThemeAsync(mode, hWnd?)` | `Task` | 应用主题（异步，后台线程广播） |

**事件**：

| 事件 | 说明 |
|------|------|
| `OnDataRefreshed` | 数据刷新完成（IP、城市、日出日落更新时触发） |
| `OnThemeChanged(mode)` | 主题切换完成 |
| `OnThemeSwitching` | 主题切换开始（用于 UI 显示"切换中"） |

---

## Program 入口

`Program.cs` 是程序入口点。

**单实例机制**：使用 `Mutex`（`"SolarSync-SingleInstance-Mutex"`）确保只有一个实例运行。

**启动参数**：

| 参数 | 说明 |
|------|------|
| `--hidden` | 启动后直接隐藏到系统托盘 |

---

## 注册表与文件路径

### 注册表

| 用途 | 路径 |
|------|------|
| 主题设置 | `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize` |
| 开机自启 | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` |

### 缓存文件

```
%LOCALAPPDATA%\SolarSync\ip_cache.json
```
