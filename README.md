# PVDesignHelper (Windows 11 / AutoCAD 2020 专版 v4.2)

面向 **Windows 11 + AutoCAD 2020（简体中文版）** 深度优化的光伏组件排布、智能组串接线、逆变器配型、直流电缆算量压降校核与图纸自检全流程 AutoLISP 插件。

## 核心特性

- **四重防乱码保障**：
  - `.lsp` 与 `.dcl` 严格采用 **GBK (CP936, 无 BOM) + CRLF**；
  - 双保险全中文面板：优先加载同目录 `PVDesignHelper_Win_GBK_v4.dcl`，缺失时自动在 `%TEMP%` 写出内置 100% 全中文 GBK 面板（含全部 10 个对话框），单文件即可 `APPLOAD` 运行；
  - 智能中文字体引擎：优先沿用图纸健康中文字体，空白模板自动通过 ActiveX 创建 `PV_ZH`（微软雅黑 / 黑体 / 宋体，兜底本机 `gbcbig/hztxt/china.shx`），彻底避免 `???`；
  - 导出的 `.csv` 汇总表与 `.txt` 电缆计算书均为全中文 GBK，Windows 11 Excel / 记事本双击直开零乱码并支持一键打开。
- **ActiveX + VLISP 极速底座（含纯 AutoLISP 安全兜底）**：
  - ActiveX `StartUndoMark`/`EndUndoMark` 静默事务、`SortentsTable.MoveToTop` 毫秒级置顶（支持多布局空间）、`GetBoundingBox` 原生识别动态块/嵌套块、C 级稳定排序；
  - 自动解锁锁定的 `PV_*` 图层、自动修正天正/镜像底图 ECS `(210 0 0 -1)` 翻转多段线与圆坐标。
- **高接线率智能组串引擎**：
  - 连通跨双策略优选 + 全边缘链式借块 + 零头邻串吸收/匀块；
  - 面板内置 **「最大跨距」** 预设与自定义输入框（默认 `3500mm`，支持 `2500 / 3500 / 5000 / 8000 / 不限`），实时诊断未入串原因；
  - 独立「出图、编号与组件改色」子面板、多段线覆盖校验与重复组件过滤。

## 包含命令（共 13 条）

| 命令 | 说明 |
| --- | --- |
| `PVHELP` | 命令行速查全部 13 条命令与标准设计流程 |
| `PVINIT` | 一键创建标准光伏图层 (`PV_*`) 并自动就绪健康中文字体样式 |
| `PVARRAY` | 可视化全中文组件排布面板 + 实时例图（支持障碍避让、横竖通道与安全退距） |
| `PVSTRING` | 自动组串接线与逆变器配置（可调最大跨距、跨机微调串长、按容量配组件、正负双线沿通道汇流） |
| `PVCHECK` | 全图/框选工程自检（重叠块、线段级漏串核对、标注块数核对、压降超标、容配比与锁定图层） |
| `PVCALC` | 直流电缆算量、压降校核与桥架选型计算书（全中文 GBK `.txt` 导出并一键打开 + CAD 表格） |
| `PVTABLE` | 汇流汇总表（逐串明细表 / 逆变器精简表 + 全中文 GBK CSV 导出并一键用 Excel 打开） |
| `PVFONT` | 文字样式诊断与一键换字（点选正常中文文字即可吸取样式并批量修复全图光伏文字） |
| `PVCOLOR` | 独立一键修改光伏组件颜色（默认 8# 灰、任意色号、选色板及恢复随层） |
| `PVTOP` | 一键置顶全图所有光伏遮罩文字与逆变器圆标 |
| `PVHR` | 一键显隐全图直流汇流线 (`PV_DC_POS` / `PV_DC_NEG` / `PV_INVERTER_LINE`) |
| `PVSTAT` | 一键统计组件块数、组串数与装机容量 (`kWp` / `MWp`) |
| `PVCLEAN` | 一键清理组串接线、标注、汇总表或全部组件 |

## 文件说明与编码

| 文件 | 编码与换行 | 说明 |
| --- | --- | --- |
| `PVDesignHelper_Win_GBK_v4.lsp` | GBK (CP936, 无 BOM) + CRLF | 主程序（内置完整全中文 GBK DCL，可单文件独立运行） |
| `PVDesignHelper_Win_GBK_v4.dcl` | GBK (CP936, 无 BOM) + CRLF | 配套全中文可视化面板定义文件（10 个对话框） |
| `.gitattributes` | UTF-8 + LF | 锁定 `*.lsp`/`*.dcl` 原始字节，防止跨平台拉取乱码 |

## 安装与使用

1. 将 `PVDesignHelper_Win_GBK_v4.lsp` 与 `PVDesignHelper_Win_GBK_v4.dcl` 放在同一目录（建议将该目录加入 AutoCAD「选项 → 文件 → 支持文件搜索路径」与「受信任的位置」）。
2. 在 AutoCAD 2020 命令行输入 `APPLOAD` 加载 `PVDesignHelper_Win_GBK_v4.lsp`（可加入启动组）。
3. 命令行输入 **`PVHELP`** 查看命令速查，推荐流程：`PVINIT` → 绘制边界 (`PV_BOUNDARY`) 与障碍 (`PV_OBSTACLE`) → `PVARRAY` → `PVSTRING` → `PVCHECK` → `PVTABLE` / `PVCALC`。
