# 朝夕·光色 (SolarSync) Wiki

> 根据日出日落时间自动切换 Windows 浅色/深色模式。

## 快速导航

| 页面 | 说明 |
|------|------|
| [[Home]] | 首页 — 项目概览 |
| [[Getting-Started\|快速开始]] | 安装、构建、使用指南 |
| [[Technical-Architecture\|技术架构]] | 项目架构、模块说明、技术选型 |
| [[API-Reference\|API 参考]] | 各服务模块接口说明 |

---

## 项目概览

**朝夕·光色** (SolarSync) 是一个轻量级的 Windows 桌面工具，可**根据当地日出日落时间自动切换系统的浅色/深色模式**。

### 核心流程

```
公网 IP → 城市定位 → 经纬度匹配 → NOAA 算法计算日出日落 → 定时器自动切换主题
```

| 步骤 | 数据源 | 说明 |
|------|--------|------|
| 获取公网 IP | `myip.ipip.net`（国内 API） | 获取当前公网 IP 地址及地理位置 |
| 城市坐标匹配 | 内置 350+ 城市数据库 | 将省份/城市名映射为经纬度 |
| 日出日落计算 | NOAA 太阳位置算法 | 纯数学计算，无需网络 |
| 主题切换 | Windows 注册表 + DWM API | 原生接口，零依赖 |

### 技术特点

- **零第三方 NuGet 包** — 全部功能仅依赖 .NET BCL + Windows Forms
- **零外部 API Key** — 所有服务均为免费、无需注册
- **超低资源占用** — 常驻内存 < 20MB，CPU 占用趋近于 0
- **纯原生实现** — 主题切换效果与 Windows 系统设置完全一致

### 开发者

- **开发者**：[JinkaiNiu](https://kaneniu.com)
- **邮箱**：niujinkai1997@qq.com
- **开源协议**：[MIT](https://github.com/JinkaiNiu/SolarSync/blob/master/LICENSE)
- **GitHub**：[https://github.com/JinkaiNiu/SolarSync](https://github.com/JinkaiNiu/SolarSync)
