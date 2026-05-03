# FlaUI - Code Wiki

## 1. 项目概述

FlaUI 是一个强大的 .NET UI 自动化库，用于自动化测试 Windows 应用程序（Win32、WinForms、WPF、Store Apps 等）。它基于 Microsoft 的原生 UI 自动化库，并提供了对 UIA2 和 UIA3 两种技术的支持。

**主要特性：**
- 支持 UIA2 和 UIA3 两种自动化技术
- 简洁的 API 设计，提供对 UI 元素的全面访问
- 内置各种控件的封装（Button、TextBox、ListBox 等）
- 截图和录制功能
- 键盘和鼠标输入模拟
- 事件处理支持

**支持的平台：**
- .NET Framework 4.8
- .NET 8.0 Windows
- .NET 10.0 Windows

## 2. 项目结构

```
/workspace
├── src/
│   ├── FlaUI.Core/             # 核心库，定义基础接口和通用功能
│   ├── FlaUI.UIA2/             # UIA2 具体实现
│   ├── FlaUI.UIA3/             # UIA3 具体实现
│   ├── FlaUI.Core.UnitTests/   # 单元测试
│   ├── FlaUI.Core.UITests/     # UI 自动化测试
│   ├── FlaUI.TestUtilities/    # 测试工具类
│   └── TestApplications/       # 测试应用程序（WinForms 和 WPF）
└── FlaUI.sln                   # 解决方案文件
```

## 3. 核心模块详解

### 3.1 FlaUI.Core 模块

FlaUI.Core 是整个库的核心，定义了基础架构和通用功能。

**主要命名空间：**
- `FlaUI.Core` - 基础类
- `FlaUI.Core.AutomationElements` - UI 元素
- `FlaUI.Core.Conditions` - 查找条件
- `FlaUI.Core.Input` - 输入操作
- `FlaUI.Core.Patterns` - 自动化模式
- `FlaUI.Core.Definitions` - 定义和枚举
- `FlaUI.Core.Tools` - 工具类
- `FlaUI.Core.Capturing` - 截图功能

### 3.2 自动化实现模块

- **FlaUI.UIA2** - 基于 Microsoft 的托管 UI 自动化库，主要用于旧版应用程序
- **FlaUI.UIA3** - 基于 COM 互操作的最新 UI 自动化库，提供对新式应用更好的支持

## 4. 关键类与方法

### 4.1 Application 类

[Application.cs](file:///workspace/src/FlaUI.Core/Application.cs)

负责启动、附加和管理应用程序进程。

**主要方法：**

| 方法 | 描述 |
|------|------|
| `Launch(string executable, string arguments = "")` | 启动应用程序 |
| `Launch(ProcessStartInfo processStartInfo)` | 使用进程信息启动应用 |
| `Attach(int processId)` | 附加到指定进程 ID |
| `AttachOrLaunch(ProcessStartInfo processStartInfo)` | 附加或启动应用程序 |
| `GetMainWindow(AutomationBase automation, TimeSpan? waitTimeout = null)` | 获取应用主窗口 |
| `GetAllTopLevelWindows(AutomationBase automation)` | 获取所有顶级窗口 |
| `Close(bool killIfCloseFails = true)` | 关闭应用程序 |
| `Kill()` | 强制终止应用程序 |

**使用示例：**
```csharp
var app = Application.Launch("notepad.exe");
using (var automation = new UIA3Automation())
{
    var window = app.GetMainWindow(automation);
    // 对窗口进行操作
    app.Close();
}
```

### 4.2 AutomationBase 抽象类

[AutomationBase.cs](file:///workspace/src/FlaUI.Core/AutomationBase.cs)

所有自动化实现（UIA2 和 UIA3）的基类。

**主要属性：**

| 属性 | 描述 |
|------|------|
| `PropertyLibrary` | 提供属性标识符库 |
| `EventLibrary` | 提供事件标识符库 |
| `PatternLibrary` | 提供模式标识符库 |
| `ConditionFactory` | 条件工厂，用于创建搜索条件 |

**主要方法：**

| 方法 | 描述 |
|------|------|
| `GetDesktop()` | 获取桌面根元素 |
| `FromHandle(IntPtr hwnd)` | 从窗口句柄获取元素 |
| `FromPoint(Point point)` | 从坐标获取元素 |
| `FocusedElement()` | 获取当前焦点元素 |

### 4.3 AutomationElement 类

[AutomationElement.cs](file:///workspace/src/FlaUI.Core/AutomationElements/AutomationElement.cs)

所有 UI 元素的基类，提供对 UI 元素的访问和操作。

**主要属性：**

| 属性 | 描述 |
|------|------|
| `FrameworkAutomationElement` | 具体的框架元素（UIA2/UIA3） |
| `Parent` | 父元素 |
| `AutomationId` | 元素的自动化 ID |
| `Name` | 元素名称 |
| `ControlType` | 控件类型 |
| `IsEnabled` | 元素是否启用 |
| `IsOffscreen` | 元素是否在屏幕外 |

**主要方法：**

| 方法 | 描述 |
|------|------|
| `FindFirstChild(ConditionBase condition)` | 查找第一个匹配的子元素 |
| `FindFirstDescendant(ConditionBase condition)` | 查找第一个匹配的后代元素 |
| `FindAllChildren(ConditionBase condition)` | 查找所有匹配的子元素 |
| `FindAllDescendants(ConditionBase condition)` | 查找所有匹配的后代元素 |
| `AsButton()`, `AsTextBox()` 等 | 转换为具体控件类型 |
| `Click()` | 点击元素 |
| `DoubleClick()` | 双击元素 |
| `RightClick()` | 右键点击元素 |
| `Focus()` | 设置焦点到元素 |
| `Capture()` | 截取元素屏幕截图 |

### 4.4 ConditionFactory 类

[ConditionFactory.cs](file:///workspace/src/FlaUI.Core/Conditions/ConditionFactory.cs)

提供创建搜索条件的工厂方法。

**主要方法：**

| 方法 | 描述 |
|------|------|
| `ByAutomationId(string automationId)` | 按 AutomationId 搜索 |
| `ByControlType(ControlType controlType)` | 按控件类型搜索 |
| `ByClassName(string className)` | 按类名搜索 |
| `ByName(string name)` | 按名称搜索 |
| `ByText(string text)` | 按文本搜索（同 ByName） |
| `ByProcessId(int processId)` | 按进程 ID 搜索 |

**使用示例：**
```csharp
// 通过各种条件查找元素
var element = window.FindFirstDescendant(cf => cf.ByAutomationId("Button1"));
var textBox = window.FindFirstDescendant(cf => cf.ByControlType(ControlType.Edit).And(cf.ByName("Input")));
```

### 4.5 UIA3Automation 类

[UIA3Automation.cs](file:///workspace/src/FlaUI.UIA3/UIA3Automation.cs)

UIA3 的具体实现类，继承自 `AutomationBase`。

## 5. 自动化元素

FlaUI 提供了对各种常见控件的封装，位于 `FlaUI.Core.AutomationElements` 命名空间。

**主要控件元素类：**

| 类名 | 描述 | 文件 |
|------|------|------|
| `Window` | 窗口元素 | [Window.cs](file:///workspace/src/FlaUI.Core/AutomationElements/Window.cs) |
| `Button` | 按钮 | [Button.cs](file:///workspace/src/FlaUI.Core/AutomationElements/Button.cs) |
| `TextBox` | 文本框 | [TextBox.cs](file:///workspace/src/FlaUI.Core/AutomationElements/TextBox.cs) |
| `CheckBox` | 复选框 | [CheckBox.cs](file:///workspace/src/FlaUI.Core/AutomationElements/CheckBox.cs) |
| `RadioButton` | 单选按钮 | [RadioButton.cs](file:///workspace/src/FlaUI.Core/AutomationElements/RadioButton.cs) |
| `ComboBox` | 下拉框 | [ComboBox.cs](file:///workspace/src/FlaUI.Core/AutomationElements/ComboBox.cs) |
| `ListBox` | 列表框 | [ListBox.cs](file:///workspace/src/FlaUI.Core/AutomationElements/ListBox.cs) |
| `Tree` | 树控件 | [Tree.cs](file:///workspace/src/FlaUI.Core/AutomationElements/Tree.cs) |
| `DataGridView` | 数据网格 | [DataGridView.cs](file:///workspace/src/FlaUI.Core/AutomationElements/DataGridView.cs) |
| `Menu`、`MenuItem` | 菜单和菜单项 | [Menu.cs](file:///workspace/src/FlaUI.Core/AutomationElements/Menu.cs) |
| `Tab`、`TabItem` | 标签页和标签项 | [Tab.cs](file:///workspace/src/FlaUI.Core/AutomationElements/Tab.cs) |
| `ScrollBar` | 滚动条 | [ScrollBarBase.cs](file:///workspace/src/FlaUI.Core/AutomationElements/Scrolling/ScrollBarBase.cs) |

## 6. 输入系统

### 6.1 Keyboard 类

提供键盘输入功能。

**主要方法：**

| 方法 | 描述 |
|------|------|
| `Press(VirtualKeyShort key)` | 按下键 |
| `Release(VirtualKeyShort key)` | 释放键 |
| `Type(string text)` | 输入文本 |
| `TypeSimultaneous(params VirtualKeyShort[] keys)` | 同时按下多个键 |
| `Type(VirtualKeyShort key)` | 按下并释放键 |

### 6.2 Mouse 类

提供鼠标操作功能。

**主要方法：**

| 方法 | 描述 |
|------|------|
| `MoveTo(Point point)` | 移动鼠标到指定点 |
| `LeftClick()` | 左键点击 |
| `LeftDoubleClick()` | 左键双击 |
| `RightClick()` | 右键点击 |
| `DragDrop(Point startPoint, Point endPoint)` | 拖放操作 |
| `Scroll(int lines)` | 滚动鼠标滚轮 |

### 6.3 Touch 类

提供触摸输入功能。

## 7. 模式系统

FlaUI 封装了 UI Automation 的各种模式，提供了对控件功能的访问。

**主要模式类：**

| 模式 | 描述 | 文件 |
|------|------|------|
| `InvokePattern` | 可调用控件（如按钮） | [InvokePattern.cs](file:///workspace/src/FlaUI.Core/Patterns/InvokePattern.cs) |
| `ValuePattern` | 具有值的控件 | [ValuePattern.cs](file:///workspace/src/FlaUI.Core/Patterns/ValuePattern.cs) |
| `TogglePattern` | 可切换控件（如复选框） | [TogglePattern.cs](file:///workspace/src/FlaUI.Core/Patterns/TogglePattern.cs) |
| `ExpandCollapsePattern` | 可展开/折叠控件 | [ExpandCollapsePattern.cs](file:///workspace/src/FlaUI.Core/Patterns/ExpandCollapsePattern.cs) |
| `SelectionPattern` | 可选择控件 | [SelectionPattern.cs](file:///workspace/src/FlaUI.Core/Patterns/SelectionPattern.cs) |
| `TextPattern` | 文本控件 | [TextPattern.cs](file:///workspace/src/FlaUI.Core/Patterns/TextPattern.cs) |
| `WindowPattern` | 窗口控件 | [WindowPattern.cs](file:///workspace/src/FlaUI.Core/Patterns/WindowPattern.cs) |
| `ScrollPattern` | 可滚动控件 | [ScrollPattern.cs](file:///workspace/src/FlaUI.Core/Patterns/ScrollPattern.cs) |

## 8. 截图与录制功能

### 8.1 Capture 类

提供截图功能。

**主要用法：**
```csharp
// 截图整个屏幕
var screenShot = Capture.Screen();

// 截图单个元素
var elementScreenshot = Capture.Element(automationElement);

// 保存截图到文件
elementScreenshot.ToFile("screenshot.png");
```

### 8.2 VideoRecorder 类

提供屏幕录制功能。

[VideoRecorder.cs](file:///workspace/src/FlaUI.Core/Capturing/VideoRecorder.cs)

## 9. 工具类

### 9.1 Retry 类

提供重试功能，方便处理异步 UI 更新。

**主要方法：**

| 方法 | 描述 |
|------|------|
| `WhileTrue(Func<bool> condition, TimeSpan timeout)` | 条件为真时持续重试 |
| `WhileNull<T>(Func<T> function, TimeSpan timeout)` | 结果为 null 时持续重试 |
| `Search<T>(Func<T> searchFunc, TimeSpan timeout)` | 搜索元素直到找到或超时 |

### 9.2 Wait 类

提供等待功能。

## 10. 项目依赖关系

```
FlaUI.Core
    ↓
    ├→ FlaUI.UIA2 (依赖 FlaUI.Core)
    └→ FlaUI.UIA3 (依赖 FlaUI.Core)
        ↓
        └→ Interop.UIAutomationClient
```

**主要 NuGet 依赖：**
- `System.Management` - 用于系统管理功能
- `System.Drawing.Common` - 用于绘图功能（非 .NET Framework 版本）
- `Microsoft.Win32.Registry` - 用于注册表访问

## 11. 运行与测试

### 11.1 构建项目

使用 .NET CLI 构建项目：
```bash
dotnet build src/FlaUI.sln
```

### 11.2 运行测试

```bash
# 运行单元测试
dotnet test src/FlaUI.Core.UnitTests

# 运行 UI 测试
dotnet test src/FlaUI.Core.UITests
```

### 11.3 简单示例

```csharp
using FlaUI.Core;
using FlaUI.Core.AutomationElements;
using FlaUI.UIA3;

class Program
{
    static void Main(string[] args)
    {
        // 启动记事本
        var app = Application.Launch("notepad.exe");
        
        try
        {
            // 创建 UIA3 自动化对象
            using (var automation = new UIA3Automation())
            {
                // 获取主窗口
                var window = app.GetMainWindow(automation);
                Console.WriteLine($"窗口标题: {window.Title}");
                
                // 查找文本框
                var textBox = window.FindFirstDescendant(cf => cf.ByControlType(FlaUI.Core.Definitions.ControlType.Edit))?.AsTextBox();
                if (textBox != null)
                {
                    // 输入文本
                    textBox.Text = "Hello, FlaUI!";
                }
                
                // 保存文件（需要手动操作，这里仅作示例）
            }
        }
        finally
        {
            app.Close();
        }
    }
}
```

## 12. 最佳实践

1. **使用 `using` 语句** - 确保自动化对象被正确释放
2. **使用条件查找** - 优先使用 AutomationId，这是最稳定的查找方式
3. **添加等待** - UI 操作通常需要时间，使用 Retry 或 Wait 类
4. **正确的错误处理** - UI 自动化中经常会遇到各种异常
5. **使用合适的 Automation 技术** - UIA3 适合新应用，UIA2 适合旧应用
6. **保持测试独立** - 每个测试应该能够独立运行

## 13. 架构设计模式

FlaUI 采用以下设计模式：

1. **抽象工厂模式** - 通过 `AutomationBase` 和具体实现类
2. **装饰器模式** - 在 `AutomationElement` 和 `FrameworkAutomationElementBase` 关系中
3. **工厂模式** - `ConditionFactory` 用于创建条件对象
4. **适配器模式** - 适配 UIA2 和 UIA3 不同的 API

## 14. 扩展点与贡献指南

如果需要扩展 FlaUI：

1. 继承相关基类
2. 在 `AutomationElements` 中添加新控件类
3. 在相应的实现库（UIA2/UIA3）中提供具体实现
4. 遵循项目现有代码风格和命名约定

## 15. 参考资源

- 项目 GitHub 仓库: https://github.com/FlaUI/FlaUI
- Wiki: https://github.com/FlaUI/FlaUI/wiki
- YouTube 教程: [H Y R Tutorials](https://www.youtube.com/playlist?list=PLacgMXFs7kl_fuSSe6lp6YRaeAp6vqra9)
- NuGet 包:
  - FlaUI.Core
  - FlaUI.UIA2
  - FlaUI.UIA3

---

*此文档最后更新于 2026年5月3日，基于 FlaUI 5.0.0 版本。*
