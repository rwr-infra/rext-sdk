# RExtCore 子插件开发与接口指南

> 适用版本：RExtCore 产品版本 `2.2.0`，兼容基线 `rextcoreCompatVersion: 1.2.0`，插件协议 `schemaVersion: 1`  
> 适用对象：开发、联调、发布 RExtCore 子插件的开发者  
> 配套文档：[插件分发、安装与加载方案](plugin_installation_and_loading_design.md)、[Ogre 纹理接入与 ImGui 绘制示例](ogre_texture_imgui_guide.md)

本文只描述当前 SDK 中真实导出、可由子插件使用的接口。`manifest.yaml` 是运行期版本、依赖和文件信息的唯一事实源；`version.rc` 只是 Windows 二进制元数据，不参与兼容判断。

## 1. 接入架构与职责

```text
Workshop / 本地 .rextpkg
          |
          v
RExt 工具箱
  - 校验 Manifest、文件哈希和依赖
  - 安装 DLL、Configs、game_files
  - 处理 EXE Patch、备份与 plugins.yaml 顺序
          |
          v
rwr_game.exe
  - Ogre 仅加载 RExtCore.dll
          |
          v
RExtCore.dll
  - 校验修改后 EXE 节区指纹
  - 读取 plugins.yaml 和子插件 Manifest
  - 校验 originalExeSha256、rextcoreCompatVersion、entryDll
  - LoadLibraryExW + RextPlugin_Start
          |
          v
RExtPlugins/SubPlugins/<PluginId>/<entryDll>
  - Hook / Overlay / Config / Event / Input / I18n
```

| 层 | 负责 | 不负责 |
| --- | --- | --- |
| RExt 工具箱 | 安装、更新、卸载、EXE 补丁、备份、依赖图、加载顺序 | 游戏运行期 Hook、UI、插件业务 |
| RExtCore | 游戏兼容门槛、DLL 加载/停止、公共运行时服务 | 子插件间依赖排序和业务状态 |
| 子插件 | 自身 Hook、UI、配置、线程、业务逻辑、资源回收 | 修改 EXE、自行改变加载顺序 |
| SDK | 公共头、导入库、匹配的 DLL、Manifest、开发文档 | 游戏 ABI、私有实现、内部队列 |

### 1.1 SDK 内容与第三方依赖边界

RExtCore SDK 只提供子插件开发和运行所需的稳定接口：

- 公共头文件、匹配版本的 `RExtCore.lib` 与 `RExtCore.dll`；
- Core Manifest、版本文档和子插件开发文档；
- Dear ImGui 公共头文件及对应的 STB helper。

当前唯一支持的第三方头文件依赖是 Dear ImGui。游戏 ABI、私有实现、内部队列和宿主专用头文件不属于公共 SDK。若未来需要新增第三方依赖，应先通过 PIMPL、公开 POD 或接口隔离判断能否移出公共头，而不是让所有子插件被动承担新的依赖和 ABI 风险。

## 2. SDK 包布局与工程配置

SDK 目录必须作为同一套发布产物整体使用，其中的 DLL、LIB、头文件、Manifest 和文档来自同一次构建：

```text
rext-sdk-2.2.0/
  include/
    RExtCore/...
    Common/...
    imgui.h
    imconfig.h
    imstb_rectpack.h
    imstb_textedit.h
    imstb_truetype.h
  lib/
    RExtCore.lib
  bin/
    RExtCore.dll
  docs/
    subplugin_development_guide.md
    plugin_installation_and_loading_design.md
    ogre_texture_imgui_guide.md
  manifest.yaml
  VERSION.txt
  SHA256SUMS.txt
  SDK_DEPENDENCIES.md
  SDK_DEPENDENCIES.zh-CN.md
  README.md
  README.zh-CN.md
```

### 2.1 Visual Studio 配置

首版发布目标固定为：

- Windows x86 / Win32；
- MSVC v143，C++17，Release；
- 静态 CRT `/MT`；
- 源码字符集和执行字符集均使用 UTF-8（在 **C/C++ → Command Line → Additional Options** 中加入 `/utf-8`）；
- 默认调用约定 `__cdecl`；
- 与 RExtCore 使用同一份且未经修改的 `imgui.h`、`imconfig.h` 和 STB helper；
- 使用 `remote_function_type.h` 或 `remote_class_init.h` 时，开启 **最大优化（优选速度）(/O2)** 和 **全程序优化 (/GL)**，并保持链接时代码生成（`/LTCG`）启用。

工程设置：

1. `Additional Include Directories` 加入 `rext-sdk-<version>/include`；
2. `Additional Library Directories` 加入 `rext-sdk-<version>/lib`；
3. 链接 `RExtCore.lib`；
4. 运行期使用游戏目录中的 RExtCore.dll；
5. 不编译 `imgui.cpp`、`imgui_draw.cpp`、`imgui_tables.cpp`、`imgui_widgets.cpp` 或任何 ImGui backend。

> **ImGui 头文件必须保持只读。**
>
> 不能修改 `imconfig.h`，也不能修改 `imgui.h`、ImGui 的 STB helper 或其他任何 ImGui 头文件；不能在子插件中通过预处理器重新定义 ImGui 配置宏，也不能把修改后的头文件复制进工程覆盖 SDK 版本。ImGui 本体由 RExtCore 统一编译，子插件只使用同一套头文件声明。头文件或配置不一致可能造成类型布局差异、未定义行为、字体或渲染状态异常，而且此类问题通常很难定位。

SDK 只附带公共 API 实际需要的 ImGui 头文件。`imgui_internal.h` 不属于受支持接口，子插件不能依赖该头文件或 ImGui 内部结构。所有 C++ 文件必须使用 `/utf-8` 编译；SDK 中的中文注释和 `u8` 字面量在未指定该选项时可能按系统代码页解析并导致编译失败。

#### 2.1.1 Hook 类型抽象的优化要求

`remote_function_type.h` 和 `remote_class_init.h` 使用模板完成任意函数指针转换、调用约定识别、函数签名推导、HookSlot/IatHookSlot 适配和 trampoline 包装。这些抽象能让 Hook 代码保持类型安全，但如果在 Debug、无优化或未启用链接时代码生成的构建中使用，编译器可能无法内联或折叠中间层，最终在真实函数调用前保留多层无意义的跳转和包装调用。

因此，只要工程直接或间接使用这两个头文件，就强烈建议：

- **C/C++ → Optimization → Maximum Optimization (Favor Speed) `/O2`**；
- **C/C++ → Optimization → Whole Program Optimization `/GL`**；
- 保持链接器 **Link Time Code Generation `/LTCG`** 启用；
- 发布构建不要关闭函数级链接或改用明显更低的优化级别。

该建议适用于任意函数指针强转、函数签名推导和通过模板包装后执行的调用。它不只影响 Hook 安装阶段，也会影响 Hook 回调调用 `CallTrampoline()`、`CallOriginal()` 或其他类型化函数指针的热路径。

```cpp
#pragma comment(lib, "RExtCore.lib")

#include <RExtCore/rext_core.h>
#include <RExtCore/HookTool/remote_class_init.h>
#include <RExtCore/Overlay/overlay_manager.h>
#include <RExtCore/Config/config_manager.h>
```

ImGui 实现只由 RExtCore.dll 提供。子插件自行编译 ImGui 会产生不同的 context、字体 atlas、backend 状态和 CRT 分配边界。

### 2.2 禁止混用

一个可用组合必须来自同一次发布：

- `RExtCore.dll`；
- `RExtCore.lib`；
- `include/` 公共头；
- `manifest.yaml`；
- 与当前构建一致的 ImGui 头。

不要混用 Debug/Release、x86/x64、动态 CRT、不同 MSVC 工具集，或从两个 RExtCore 版本拼接 DLL/LIB/SDK。SDK 中的 Manifest 用于开发期核对版本；实际运行校验以已安装 Core Manifest 为准。

## 3. 版本与运行期兼容

### 3.1 两个版本字段

| 字段 | 含义 | 是否参与运行期判断 |
| --- | --- | --- |
| `version` | 产品或插件 SemVer | 子插件之间由工具箱比较 |
| `rextcoreCompatVersion` | 插件要求的最低 RExtCore 兼容基线 | 是 |

`rextcoreCompatVersion` 必须是严格的 `X.Y.Z` 非负整数，不允许 beta、build metadata、前导零或通配范围。RExtCore 的兼容版本与产品版本可以不同。

判断规则：

1. Major 必须相同；
2. 子插件要求的版本不得高于当前 Core 的兼容版本；
3. Minor/Patch 按数值比较，不按字符串排序。

新增导出通常提升 Minor；删除导出、修改签名、破坏共享结构布局或既有函数契约时提升 Major。纯内部修复且没有可观察契约变化时不必提升兼容版本。子插件记录“当前 SDK 的兼容基线”即可，不存在 `minimumRextcoreExportLevel` 或逐函数接口级别。

当前 SDK 对应 RExtCore 产品版本 `2.2.0`、兼容基线 `1.2.0`。使用该 SDK 新建的插件默认声明 `rextcoreCompatVersion: "1.2.0"`；如果经过验证只依赖更早的兼容接口，也可以按实际最低能力要求声明旧基线。

### 3.2 游戏兼容信息

子插件 Manifest 只记录原版游戏：

```yaml
originalInfo:
  rwr_game.exe:
    originalExeSha256: "<64 位小写十六进制>"
```

子插件不得包含 `patchInfo`，也不应计算修改后 EXE 的节区指纹。RExtCore 已先完成游戏构建兼容门槛，并在加载子插件时校验其原版 SHA-256。子插件间依赖只按产品 `version` 判断，由工具箱负责。

## 4. 插件入口与生命周期

### 4.1 必需导出

```cpp
extern "C" __declspec(dllexport) void RextPlugin_Start(void);
extern "C" __declspec(dllexport) void RextPlugin_Stop(void);
```

规则：

- 不导出 `dllStartPlugin` / `dllStopPlugin`；
- 不导出 `RextPlugin_GetDescriptorV1`；RExtCore 直接读取已安装的 `manifest.yaml`；
- 不直接写 `ogre_init.cfg` 或 `plugins.yaml`；
- `RextPlugin_Start` 完成配置注册、日志初始化、普通 Hook 分组安装、Overlay 注册，并注册后续 Ogre 动态库加载/卸载事件；
- `RextPlugin_Stop` 必须按初始化逆序释放所有回调、窗口消息处理器、Config 注册、Overlay 页面、仍由插件自身持有的 Hook 分组和业务对象；
- 针对 `RenderSystem_Direct3D9`、`RenderSystem_GL` 等 Ogre 动态插件目标的 Hook，必须在 `RegisterLoadLibCallback()` / `RegisterUnloadLibCallback()` 的对应边界安装和拆除。不能把拆除工作推迟到 `RextPlugin_Stop`，因为对应插件 DLL 可能在该函数执行前就已经卸载；
- 不要以 `EndLoop`、`StartGameDeinit` 或 `EndGameDeinit` 代替 `RextPlugin_Stop`。这些事件仍可能早于最终插件停止。

当前 `SubPluginLoader` 在停止时逆序调用 `RextPlugin_Stop`，但模块映射会保留到进程结束；这不能作为省略业务清理的理由。插件仍必须保证停止后不再被任何已注册回调引用。

Ogre 渲染插件 Hook 的生命周期边界如下：

| 边界 | 目标模块状态 | 插件应执行的动作 |
| --- | --- | --- |
| `RegisterLoadLibCallback()` 回调 | 目标 DLL 已成功加载，插件可能尚未完成初始化 | 为匹配的 DX9/OpenGL 插件安装独立 Hook 分组 |
| `RegisterUnloadLibCallback()` 回调 | 目标 DLL 仍然映射，紧接着 Ogre 才会实际卸载 | 在插件卸载前拆除所有指向该 DLL 的 Hook 分组 |
| `RextPlugin_Stop()` | 目标 Ogre 插件可能已经卸载 | 只注销 load/unload 事件订阅并清理仍有效的普通插件资源，不再触碰已卸载模块的 Hook |

因此，子插件必须在 `RextPlugin_Start()` 中尽早注册 load/unload 回调；RExtCore 会在各子插件启动后冲刷注册队列，使回调能够在后续 Ogre 渲染插件加载前生效。详细示例见 [8.2 Ogre 渲染插件 Hook 的加载/卸载边界](#82-ogre-渲染插件-hook-的加载卸载边界)。

### 4.2 配置与日志目录

```cpp
std::filesystem::path configDir;
std::filesystem::path logDir;
const char* pluginId = u8"Example";

RExtCore::PluginSystem::GetSubPluginConfigDirectory(pluginId, configDir);
RExtCore::PluginSystem::GetSubPluginLogDirectory(pluginId, logDir);
```

两个函数都根据 RExtCore 已解析的安装目录和 `pluginId` 返回位置，目录不存在时会自动创建。`pluginId` 必须与 Manifest 的 `name` 和 SubPlugins 文件夹名完全一致。

安装后目录：

```text
RExtPlugins/
  RExtCore/
    RExtCore.dll
    manifest.yaml
    ogre_init.cfg
  SubPlugins/
    Example/
      Example.dll
      manifest.yaml
  Configs/
    Example/
      example.yaml
  Logs/
    Example/
      Example-<timestamp>.log
  plugins.yaml
```

### 4.3 最小入口示例

```cpp
namespace {
    constexpr const char* kPluginId = u8"Example";
    uint32_t g_configPageHandle = 0;
    uint32_t g_loopHandle = 0;
    Config::ConfigFileHandle g_config = 0;
    bool g_started = false;

    void DrawConfig(ImGuiContext* context) {
        if (ImGui::GetCurrentContext() != context) {
            ImGui::SetCurrentContext(context);
        }
        ImGui::TextUnformatted(u8"Example settings");
    }

    void OnLoop() {
        // Game-thread update; do not do blocking work here.
    }
}

extern "C" __declspec(dllexport) void RextPlugin_Start(void) {
    std::filesystem::path configDir;
    if (!RExtCore::PluginSystem::GetSubPluginConfigDirectory(kPluginId, configDir)) {
        return;
    }

    g_config = Config::GetConfigManagerInstance()->RegisterConfigFile(
        configDir / std::filesystem::u8path(u8"example.yaml"));
    if (g_config == 0) {
        return;
    }

    Overlay::ConfigPage page;
    page.title = u8"Example";
    page.drawFn = DrawConfig;
    page.configFile = g_config;
    if (!Overlay::GetOverlayManagerInstance()->RegisterConfigPage(page, g_configPageHandle)) {
        return;
    }

    Event::GetEventManagerInstance()->RegisterLoopCallback(OnLoop, g_loopHandle);
    g_started = true;
}

extern "C" __declspec(dllexport) void RextPlugin_Stop(void) {
    if (!g_started) {
        return;
    }
    if (g_loopHandle != 0) {
        Event::GetEventManagerInstance()->UnregisterLoopCallback(g_loopHandle);
        g_loopHandle = 0;
    }
    if (g_configPageHandle != 0) {
        Overlay::GetOverlayManagerInstance()->UnregisterConfigPage(g_configPageHandle);
        g_configPageHandle = 0;
    }
    if (g_config != 0) {
        Config::GetConfigManagerInstance()->UnregisterConfigFile(g_config);
        g_config = 0;
    }
    g_started = false;
}
```

示例省略了错误日志和业务清理。真实插件应在失败时按已经完成的部分逆序回滚，而不是留下半初始化状态。

### 4.4 加载校验

RExtCore 在加载任何 DLL 前先验证所有启用插件：

1. `plugins.yaml` 只包含有序 `enabled` 列表；
2. 每个 `SubPlugins/<name>` 目录存在；
3. Manifest 的 `name` 与目录名、加载项名称一致；
4. `rextcoreCompatVersion` 与当前 Core 兼容；
5. `originalExeSha256` 与 Core Manifest 一致；
6. `entryDll` 是位于插件目录内的普通 DLL 文件名。

随后按 `plugins.yaml` 顺序加载 DLL、解析两个入口，再按同一顺序调用 `RextPlugin_Start`。停止时逆序调用 `RextPlugin_Stop`。RExtCore 不解析子插件依赖、不重新排序，也不保证插件之间的初始化先后关系。

## 5. Hook 开发约定

### 5.1 必须先理解的三层对象

| 对象 | 作用 |
| --- | --- |
| `FunctionPtrItem` | 带类型的远程函数指针，负责调用约定与 ABI 适配 |
| `HookSlot` / `IatHookSlot` / `CallSiteHookSlot` | Inline、IAT、直接相对分支 Hook 节点，保存 hook、trampoline、original |
| `ChainHookManager` | 为函数入口、IAT 和直接相对分支维护有序调用链、事务提交和 original 查询 |

> **性能提示：**`remote_function_type.h` 和 `remote_class_init.h` 的模板会在编译期完成函数指针转换、调用约定识别和函数签名推导。只要使用这些能力，就应按 [2.1.1](#211-hook-类型抽象的优化要求) 开启 `/O2`、`/GL` 并保持 `/LTCG`；否则强转后的函数指针调用可能残留多层无意义的跳转和包装调用，在 Hook 热路径上产生额外开销。

`IHookSlot` 是统一基类。`HookSlot<Func>` 表示 Inline Hook 节点；`IIatHookSlot` 表示 IAT Hook 接口；`ICallSiteHookSlot` 表示直接相对分支 Hook 接口。业务代码通常直接使用模板推导构造：

```cpp
HookSlot slot { &Class::m_targetFunction, &MyHook };
IatHookSlot iat { "", "version.dll", "GetFileVersionInfoW", &MyIatHook };
CallSiteHookSlot callSite {
    &Class::m_callSiteAddress,
    &MyCallSiteHook,
    HookTool::DirectBranchMode::Auto
};
```

### 5.2 调用链语义

每个节点有三个入口：

- `CallHook(...)`：调用当前节点安装的 hook；
- `CallTrampoline(...)`：调用链中的下一个节点；保留其他 Hook 时必须优先使用；
- `CallOriginal(...)`：绕过剩余 Hook，直接调用真实函数，仅用于明确要求独占目标的场景。

同一目标函数的 Inline 节点按注册顺序执行。IAT 链按 `(目标模块, 被导入 DLL, 导入符号)` 建立独立 segment。直接相对分支链按 E8/E9 指令地址建立独立链，两者链尾都直接接真实目标函数。`StartTransaction()` / `EndTransaction()` 可以嵌套；只有最外层事务结束才统一提交链、IAT 槽和调用点字节。

`CallOriginal()` 只绕过当前逻辑链中的后续节点。调用点或 IAT 的 `original` 是真实目标地址；该目标入口若另有 Inline Hook，直接调用这个地址仍会自然进入目标入口的 Inline 链。需要使用 `CallTrampoline()` 保留同链后续节点。

### 5.3 推荐的 ClassHookAutoInitializer 写法

```cpp
inline constexpr const char* kHookGroup = u8"Example_FeatureHooks";

class ExampleHookEntry
    : private Game::SomeClass,
      public HookTool::ClassHookAutoInitializer<ExampleHookEntry, Game::SomeClass> {
public:
    void SomeHook(Ogre::String& value);

    inline static HookTool::HookSlot Some {
        &Game::SomeClass::m_someFunction,
        &SomeHook
    };

    static inline bool m_isClassHookRegistered = []() {
        using HookRC = HookTool::ClassHookResource<ExampleHookEntry>;
        HookRC::m_hookGroupName = kHookGroup;
        HookRC::m_groupHooks = { &Some };
        return true;
    }();
};
```

要点：

- Hook 类的 this 布局必须与 ABI 基类一致；`ClassHookAutoInitializer` 目前只允许一个非 Hook 父类；
- `m_isClassHookRegistered` 是框架约定的静态注册哨兵，必须保留该名称；
- `ClassHookResource<Derived>::m_groupHooks` 可以登记 Inline、IAT 和 CallSite 槽，框架会按槽的 `HookSlotType` 分发；
- `RemoteClassAutoInitializer` 用于解析符号、RVA 或 vtable 偏移，不能代替 Hook 分组管理。

### 5.4 初始化与卸载顺序

```cpp
bool StartHooks() {
    auto& remote = HookTool::RemoteClassInitManager::Instance();
    if (!remote.InitModuleClass(u8"OgreMain.dll")) return false;
    if (!remote.InitModuleClass(nullptr)) return false;

    return HookTool::ClassHookInitManager::Instance()
        .InitHookGroup(kHookGroup);
}

void StopHooks() {
    // 仅用于在 RextPlugin_Start 中直接安装的普通 Hook 组。
    HookTool::ClassHookInitManager::Instance()
        .UninitHookGroup(kHookGroup);
}
```

每个业务分组使用唯一名称。普通 Hook 组由 `RextPlugin_Stop` 按启动逆序调用 `UninitHookGroup()`，并检查返回值；DX9/OpenGL 等 Ogre 渲染插件 Hook 组必须在其 unload 回调中、目标 DLL 实际卸载前拆除，不能等待 `RextPlugin_Stop`。未初始化的组视为成功；安装失败时框架会尝试回滚该组已经登记的槽。不得在 Hook 仍安装时析构静态 `HookSlot` 或卸载所属 DLL。

### 5.5 直接使用 ChainHookManager

手工注册时：

```cpp
auto* hooks = HookTool::GetChainHookManagerInstance();
hooks->StartTransaction();
const bool registered = hooks->RegisterInlineSlot(&slot);
hooks->EndTransaction();

// Later, before destroying slot:
hooks->StartTransaction();
hooks->UnregisterInlineSlot(&slot);
hooks->EndTransaction();
```

`QueryOriginalFunction(target)` 返回 `OriginalFunctionHandle`。它提供无锁的 `Get()` 和 `IsHooked()`，并随链创建/拆除同步；句柄失效后 `Get()` 返回 `nullptr`。`OriginalFunctionState` 是该句柄共享的底层状态，业务代码通常不需要直接操作。

调用点链使用独立的 `QueryOriginalCallSite(callSiteAddress)`。它和函数入口查询分离，避免 E9 函数入口地址同时作为函数地址和调用点地址时产生语义混淆。

### 5.6 IAT Hook

`IatHookSlot` 需要提供：

- `moduleName`：目标模块；空字符串表示主程序；
- `dllName`：被导入 DLL；
- `symbol`：导入符号；
- `hookFn`：与目标签名一致的函数。

注册后由 `ChainHookManager` 解析并填充真实函数地址和 IAT 槽列表。与 Inline Hook 相同，槽对象必须在注销成功后才能释放。IAT segment 与 Inline 链解耦，链尾直接调用真实函数。

### 5.7 直接相对分支/CallSite Hook

`CallSiteHookSlot<Func>` 用于直接相对分支，当前只接受：

| 原首字节 | 结果 | 约束 |
| --- | --- | --- |
| `E8 rel32` | `ResolvedBranchKind::CallRel32` | 调用者函数里的直接相对 `CALL` |
| `E9 rel32` | `ResolvedBranchKind::JumpRel32` | 仅用于函数入口或跳转 thunk |

`DirectBranchMode::Auto` 自动识别 E8/E9；也可以使用 `CallRel32Only` 或 `JumpRel32Only` 明确限定。短跳 `EB rel8`、条件跳转、`FF /2`/`FF /4` 间接调用/跳转和远跳均不支持自动模式。把普通函数中途的 E9 作为跳转入口使用会破坏调用栈语义，调用方必须保证 E9 位于入口或 thunk。当前安全字节写入实现面向 Windows x86，其他平台注册会失败。

调用点槽的回调签名必须是被调用函数的签名，而不是包含该指令的 caller 函数签名。`FunctionPtrItem` 会按该签名处理调用约定、参数和返回值。

```cpp
HookTool::FunctionPtrItem<void*> g_site = nullptr;

int __cdecl OnCalled(int value) {
    return CallSite.CallTrampoline(value) + 1;
}

inline HookTool::CallSiteHookSlot<int (__cdecl*)(int)> CallSite {
    &g_site,
    &OnCalled,
    HookTool::DirectBranchMode::Auto
};
```

安装和注销必须位于事务之间：

```cpp
auto* hooks = HookTool::GetChainHookManagerInstance();
hooks->StartTransaction();
const bool registered = hooks->RegisterCallSiteSlot(&callSite);
hooks->EndTransaction();

hooks->StartTransaction();
const bool removed = hooks->UnregisterCallSiteSlot(&callSite);
hooks->EndTransaction();
```

事务行为：

- 注册只验证原字节、解码目标、建立链和登记待提交状态，不立即写调用点；
- 只有最外层 `EndTransaction()` 才写入 E8/E9；
- 嵌套内层结束不会提交或恢复；
- 最后一个节点注销时，在最外层事务结束恢复原始五字节；
- 登记后在同一事务内注销不会产生实际代码写入。

调用点链的 `original` 始终是原 E8/E9 直接解码出的 callee 地址，不是该 callee 的 Inline trampoline。CallSite 与 callee 入口的 Inline Hook 位于不同地址时可以正常共存：

```text
caller 的 E8 CallSite Hook
  -> 后续 CallSite 节点
  -> 原始 callee 地址
  -> callee 入口 Inline Hook
  -> 原始函数逻辑
```

- `CallTrampoline()` 保留后续 CallSite 节点，并最终调用原始 callee；
- 不调用 trampoline 直接返回会跳过原始 callee，也就不会进入 callee 的 Inline 链；
- `CallOriginal()` 绕过后续 CallSite 节点，但直接调用原始 callee 地址，因此仍会命中 callee 入口上的 Inline Hook；
- 每个节点链只有同一物理地址上同时存在不兼容补丁时才会失败，例如同一个入口既注册 Inline 又注册 CallSite。

旧插件不需要修改。`HookSlotType` 只在末尾追加 `CallSite`，既有 Inline/IAT 槽布局、虚表和导出不变；使用 `CallSiteHookSlot` 的新插件需要匹配版本的新 `RExtCore.dll/lib` 和头文件。

独立回归测试位于 `test/chain_hook_manager_callsite_test`。它只编译 HookTool 所需模块和测试入口，不编译完整 `RExtCore.dll`。

## 6. Overlay 开发

### 6.1 context 与线程所有权

ImGuiContext 和 DX9/OpenGL backend 由 RExtCore 在游戏渲染线程管理。SDK 不提供 `GetImGuiContext()`，子插件不得缓存或跨线程使用 context。允许使用 context 的两个窗口是：

1. `RegisterImGuiInitCallback()` 注册的一次性初始化回调；
2. `RegisterUIDrawCallback()` 注册的绘制回调。

在回调中如果 `ImGui::GetCurrentContext() != context`，可以临时调用 `ImGui::SetCurrentContext(context)`，返回时不要修改全局当前 context 用于其他线程。

### 6.2 初始化字体和样式

```cpp
void __stdcall OnInitImGui(ImGuiContext* context, void* userData) {
    if (ImGui::GetCurrentContext() != context) {
        ImGui::SetCurrentContext(context);
    }
    ImGuiIO& io = ImGui::GetIO();
    ImFont* font = io.Fonts->AddFontFromFileTTF(
        u8"C:/Path/To/Font.ttf",
        18.0f,
        nullptr,
        io.Fonts->GetGlyphRangesChineseFull());
    if (font) {
        io.FontDefault = font;
    }
}

Overlay::GetOverlayManagerInstance()->RegisterImGuiInitCallback(
    OnInitImGui,
    nullptr);
```

回调在 backend 初始化后、当前 context 第一次 `NewFrame()` 前执行一次。只在这里增加字体、合并字体或设置基础样式；不要 Begin/End 窗口，也不要把 context 保存到全局供其他线程使用。当前接口没有单独的注销函数，因此 `userData` 必须活到回调执行完成，插件应在 `RextPlugin_Stop` 前仍保证其有效。

### 6.3 普通 UI 绘制与层级

```cpp
void DrawHud(ImGuiContext* context) {
    if (ImGui::GetCurrentContext() != context) {
        ImGui::SetCurrentContext(context);
    }

    ImGui::SetNextWindowBgAlpha(0.75f);
    ImGui::Begin(u8"HUD", nullptr,
        ImGuiWindowFlags_NoDecoration | ImGuiWindowFlags_AlwaysAutoResize);
    ImGui::TextUnformatted(u8"Hello");
    ImGui::End();
}

uint32_t drawHandle = 0;
Overlay::GetOverlayManagerInstance()->RegisterUIDrawCallback(
    DrawHud,
    Overlay::UIFlags::None,
    drawHandle);

uint32_t messageDrawHandle = 0;
Overlay::GetOverlayManagerInstance()->RegisterUIDrawCallback(
    DrawPluginNotice,
    Overlay::UIFlags::None,
    Overlay::OverlayPriority::Message,
    messageDrawHandle);
```

`DrawCallback` 始终在游戏主线程、当前 ImGui 帧内执行。注册/注销、交互状态和优先级修改会排队，在 RExtCore 下一次安全冲刷点生效。句柄稳定且不复用，0 表示无效句柄。普通 UI 默认不接管输入。

不传优先级的三参数重载使用 `OverlayPriority::DefaultUI`，即 `32500`：位于原生 HUD 上方、MenuSystem 下方，也低于原生 `LastAlwaysOn` 十字光标层。四参数重载用于需要固定业务层级的回调。

`UIFlags`：

| 值 | 含义 |
| --- | --- |
| `None` | 只绘制，不主动接管键鼠 |
| `Interactive` | 注册后初始进入交互状态 |
| `DrawAfterConfig` | 在 Config 主窗口构建完成后执行回调；用于读取当前帧的页面展开状态或绘制 Config 预览控件，不直接表示最终渲染层级 |

交互状态可以动态切换：

```cpp
overlay->SetUIDrawCallbackInteractive(drawHandle, true);
// ... later
overlay->SetUIDrawCallbackInteractive(drawHandle, false);
```

处于交互状态的回调会临时提升到 `OverlayPriority::Topmost`，退出交互后恢复到其已保存的基础优先级，不会要求插件重复设置 `Topmost`。`IsUIInteractive()` 返回全局交互状态；它由所有交互 UI 共同维护，不能假设只代表当前插件。

#### 6.3.1 OverlayPriority 与游戏 UI 层级

RExtCore 已在 Core 私有实现中接管 Ogre RenderQueue 的 Overlay 分层。子插件只需要选择语义层级，不得自行 Hook RenderQueue、修改游戏 Overlay ZOrder 或接触 Ogre 类型。

`OverlayPriority` 表示“在首个原生 priority 大于等于该值的 Overlay 前插入”的边界。在当前游戏版本中，原生顶层 Overlay 的 `ZOrder` 为 `0、50、100、…、450`，进入 RenderQueue 后按 `ZOrder * 100` 排序：

| `OverlayPriority` | 数值 | 插入位置与典型用途 |
| --- | ---: | --- |
| `Field` | `0` | 最底层原生 Overlay 边界之前 |
| `Inventory` | `5000` | 原生 `OverlayInventory` 边界之前 |
| `Radio` | `10000` | 原生 `OverlayRadio` 边界之前 |
| `Map` | `15000` | 原生 `OverlayMap` 边界之前 |
| `MapViewRTT` | `20000` | 原生 `OverlayMapViewRTT` 边界之前 |
| `Scoreboard` | `25000` | 原生 `OverlayScoreboard` 边界之前 |
| `HUD` | `30000` | 原生 HUD Overlay 边界之前 |
| `DefaultUI` | `32500` | 原生 HUD 之后、MenuSystem 之前；普通非交互 UI 的默认层级 |
| `Menu` | `35000` | 原生 `OverlayMenu` 边界之前 |
| `Menu2` | `40000` | 原生 `OverlayMenu2` 边界之前 |
| `Message` | `42500` | MenuSystem 上方、原生 `LastAlwaysOn`/十字光标下方；消息提示和全局配置按钮使用该层 |
| `LastAlwaysOn` | `45000` | 原生 `LastAlwaysOn` 边界之前 |
| `Topmost` | `65534` | 所有原生 Overlay 之后；交互 UI、Config 及必须覆盖十字光标的元素使用该层 |

**层级属于具体根 Overlay，不属于整个游戏 View。** 上表描述的是 10 个原生根 Overlay 的初始及稳定 ZOrder 边界，不代表 `MapView`、`InventoryView` 等某个 View 的全部元素都固定位于同名根层中：

- 游戏的每个顶层 `OverlayContainer` 通过 `add2D` 选择自己的根 Overlay；同一 View 的控件可以分布在不同根层，也可以在显示状态变化时换层。部分通用控件未指定根层时默认加入 `OverlayHUD`。
- `InventoryView` 的物品槽和列表容器创建并显示在 `OverlayInventory`（priority `5000`），不是 `OverlayHUD`；其中与普通游戏 HUD 共用的装备提示控件会在背包关闭时换到 `OverlayHUD`，打开 Inventory 时再回到 `OverlayInventory`。
- 并非画面中所有“地图内容”都属于 `OverlayMap`。真正的 `OverlayMap` 元素使用 priority `15000`，如果与 `OverlayInventory` 在同一 viewport 同时可见，会排在物品槽之后；但主三维场景或 RenderTexture 底图在进入 Overlay group 之前就已完成渲染，`OverlayInventory` 当然可以显示在这些底图上方。
- Ogre 只比较同一 viewport、同一 `RENDER_QUEUE_OVERLAY` 队列组中的元素顺序。不能仅凭一个 View 中的物品盖住了地图底图，就推断 `OverlayInventory` 被临时提升到了 `OverlayHUD`，也不能认为该 View 的所有元素都位于 `OverlayInventory`。

因此，`OverlayPriority` 的数值仍然表示正确的根层插入边界；实际业务需要的是“覆盖某个根层中的元素”时使用对应枚举，而不能把整个游戏 View 当成一个不可拆分的视觉层。

使用原则：

- 普通 HUD、信息面板和消息以外的非交互 UI 使用无 priority 重载，保持 `DefaultUI`，不要为方便而普遍提升到 `Topmost`。
- 需要覆盖 MenuSystem、但仍应位于游戏十字光标下方的全局控件使用 `Message`。
- Config 窗口、由真实系统鼠标控制的交互 UI，以及明确要求覆盖十字光标的单个提示元素使用 `Topmost`。
- 只要求某一帧或某个操作阶段改变层级时，应在条件成立时调用 `SetUIDrawCallbackPriority()`，并在条件结束时恢复到业务基础层级。
- `DrawAfterConfig` 解决的是回调执行时机，不是层级。需要在本帧 Config 页面完成展开判定后读取 `IsConfigPageExpanded()` 的回调，应使用该标志；最终显示层级仍由 callback 的 priority 决定。

#### 6.3.2 动态修改层级

```cpp
overlay->SetUIDrawCallbackPriority(
    drawHandle,
    previewActive
        ? Overlay::OverlayPriority::Topmost
        : Overlay::OverlayPriority::DefaultUI);
```

`SetUIDrawCallbackPriority()` 修改的是回调保存的基础优先级：

- 在回调自身执行期间调用时，同一回调后续写入的窗口、文字和直接 draw-list 图元立即切换到新层级，当前帧即可生效；
- 从其他线程或其他时机调用时，修改进入注册队列，在下一帧冲刷后生效；
- 回调处于交互状态时仍由交互状态临时覆盖为 `Topmost`；退出交互后恢复这里保存的基础优先级，而不是硬编码回到 `DefaultUI`。

避免每帧重复提交相同的优先级修改；插件应记录当前已应用的状态，只在目标层级变化时调用。

#### 6.3.3 单 context 分层提交与插件约束

RExtCore 内部只维护一个 ImGui context、一份 font atlas 和一次 `ImGui::NewFrame()` / `ImGui::Render()`。Core 在回调执行前设置当前层级，并自动为普通 ImGui 窗口以及 `AddText`、`AddRect` 等直接写入 `ImDrawList` 的图元插入私有层级边界。最终在 Ogre 原生 Overlay 的不同 priority 边界按层提交同一份 draw data，子插件无需也不得编写 Ogre 或 backend 分层代码。

因此子插件必须遵守：

- 只使用常规 `ImGui::Begin/End`、控件 API 和 draw-list 绘制；不要调用 `ImGui::NewFrame()`、`ImGui::Render()` 或任何 backend 的 `RenderDrawData()`；
- 不要清空、重建、复制或重排 `ImDrawList::CmdBuffer`，也不要删除或改写 Core 插入的内部回调和边界记录；
- 不要在回调外保存 `ImGuiContext*`、`ImDrawList*` 或 `ImDrawCmd*`；它们的生命周期仅覆盖当前 game-thread 帧构建；
- 不要依赖固定的 Ogre 指针、Overlay 名称或 ZOrder 数字绕过 `OverlayPriority`；若现有命名层不能满足业务，应先评估在 Core 中增加新的语义边界，而不是暴露原始 priority。

### 6.4 Config 页面

```cpp
void DrawExampleConfig(ImGuiContext* context) {
    if (ImGui::GetCurrentContext() != context) {
        ImGui::SetCurrentContext(context);
    }
    ImGui::TextWrapped(u8"Example plugin settings");
}

Overlay::ConfigPage page;
page.title = u8"Example";       // UTF-8，OverlayManager 持有副本
page.drawFn = DrawExampleConfig;
page.configFile = g_config;     // 可绑定 ConfigManager 文件句柄

uint32_t pageHandle = 0;
overlay->RegisterConfigPage(page, pageHandle);
```

Config 页回调只负责绘制页面内容：

- 不要自行 Begin/End 页签容器；
- 不要重复创建主 Config 窗口；
- 不要处理主窗口滚动和标签切换；
- 控件修改后直接调用 ConfigManager 保存，或修改已明确允许实时变化的业务状态；
- `IsConfigPageExpanded(pageHandle)` 可用于只在当前页展开时绘制预览或启用拖动。普通绘制回调若要在同一帧读取该结果，应使用 `UIFlags::DrawAfterConfig`；如果展开时还需要覆盖其他 UI，可同时将自身基础优先级动态设置为 `Topmost`，收起或关闭 Config 后恢复。

`SetConfigWindowVisible()` 只打开/关闭主配置窗口。默认快捷键由 RExtCore 统一管理，子插件不需要注册同一快捷键。

### 6.5 非阻塞消息与延迟绘制

```cpp
overlay->PostOverlayMessage(u8"Export completed", 4.0f);
overlay->PostDrawTask([](ImGuiContext* context) {
    // Runs later in the game-thread frame, not at the PostDrawTask call site.
});
```

`PostOverlayMessage()` 立即返回，消息由 Overlay 队列异步展示、按时间淡出，最多保留固定数量的最新消息。消息统一在 `OverlayPriority::Message`（`42500`）提交，位于 MenuSystem 上方、原生十字光标下方。`PostDrawTask()` 也会排队到后续游戏主线程帧，并以 `DefaultUI` 执行；不应把关键业务状态更新或资源释放只放在该回调中，插件停止前应确保生命周期足以覆盖已经提交的任务。

### 6.6 文本输入、locale 与 Config 可见性

`RegisterOverlayTextInputCallback()` 在交互 UI 的 `io.WantTextInput` 状态变化时通知平台输入后端。TSF/TextStore 等不自然产生 `WM_CHAR` 的路径，可通过 `AddTextInputCharactersUTF16()` 把已经提交的字符送入当前 ImGui 输入框。回调只表示“是否希望文本输入”，不等于 Overlay 已获得系统焦点。

推荐语言接口：

```cpp
const char* localeTag = overlay->GetCurrentLocaleTag(); // u8"en" / u8"zh-CN"

void __stdcall OnLocaleChanged(const char* tag, void* userData) {
    // Rebuild translated strings stored by the plugin.
}
uint32_t localeHandle = 0;
overlay->RegisterLocaleChangedCallback(OnLocaleChanged, nullptr, localeHandle);
```

注册成功后回调会立即收到当前值一次，之后只在语言实际变化时通知。子插件不要每帧比较 locale 字符串；在回调中统一刷新自己的文本对象即可。`configFile` 不属于 Overlay 的全局语言配置，插件自己的页面翻译状态亦由插件维护。

### 6.7 Ogre 纹理与 RTT 绘制

`OverlayManager` 可以把游戏或子插件已经创建好的 Ogre 2D 纹理、RTT 纹理接入当前 ImGui Overlay。绘制时不复制像素，也不需要子插件向 RExtCore 传递 `Ogre::TexturePtr` 或缓存的 DX9/OpenGL 原生句柄；插件只保存一个稳定的逻辑句柄，再用 helper 或标准 ImGui 接口提交绘制。完整的最小模板见 [Ogre 纹理接入与 ImGui 绘制示例](ogre_texture_imgui_guide.md)。

首版支持 Direct3D9 与 OpenGL 3.3+。OpenGL 2.x 不在支持范围内。可接入对象是已加载或运行时可用的 1D/2D Ogre 纹理及其 RTT；Cube、3D 等类型会报告为 `Unsupported`。纹理桥不解析 Ogre Material、Technique、Pass 或 TextureUnitState，也不会模拟它们的滚动、旋转、动画帧或 Shader 效果。需要显示材质的最终画面时，由资源拥有者先渲染到 RTT，再注册该 RTT。

使用的公共头文件：

```cpp
#include <RExtCore/Overlay/overlay_manager.h>
#include <RExtCore/Overlay/ogre_texture_types.h>
#include <RExtCore/Overlay/ogre_texture_helpers.h>
```

基本流程：

1. 确认目标纹理已经由游戏或子插件创建并可用。RExtCore 不会替调用方调用 Ogre 的 `load()`。
2. 在游戏主线程或渲染线程，用名称、资源组或 Ogre ResourceHandle 注册纹理，保存返回的逻辑句柄。句柄稳定且永不复用，`0` 表示无效。
3. 在绘制时用 `GetOgreTextureInfo()` 查询状态。只有 `Ready` 才使用其宽高、RTT 标记和 UV 元数据。纹理未出现、仍在加载、切图失效或设备丢失时跳过绘制即可，恢复可用后无需重新注册。
4. 用 `ImageOgreTexture()`、`DrawOgreTexture()` 或标准 ImGui 图元 API 绘制。
5. 不再使用该纹理时调用 `UnregisterOgreTexture()`。插件停止时必须释放自身仍持有的全部纹理句柄。

注册、注销与查询接口：

| 接口 | 作用 |
| --- | --- |
| `RegisterOgreTextureByName(name, group, refMode, filterMode, flags, outHandle)` | 按 Ogre 纹理名和资源组注册。`group` 为 `nullptr` 或空字符串时使用 `Autodetect`。返回 `true` 表示请求已被接受，随后通过 `GetOgreTextureInfo()` 观察实际状态 |
| `RegisterOgreTextureByResourceHandle(resourceHandle, refMode, filterMode, flags, outHandle)` | 按 Ogre 资源句柄注册，适用于调用方已经拿到 `Resource::getHandle()` 的场景 |
| `UnregisterOgreTexture(handle)` | 释放调用方持有的注册。之后句柄永久无效，延迟提交的 ImGui 绘制会被安全跳过 |
| `SetOgreTextureFilterMode(handle, filterMode)` | 修改该注册的采样过滤方式，只影响 RExtCore 对该纹理的绘制，不修改 Ogre 原纹理的采样配置 |
| `GetOgreTextureInfo(handle, outInfo)` | 查询当前状态、过滤方式、宽高以及是否为 RTT。它也是业务判断纹理是否可绘制的接口 |
| `GetOgreImTextureID(handle)` | 取得可直接交给 ImGui 的 `ImTextureID`。普通场景优先使用 `OgreTextureRef()` 或绘制 helper |

注册时必须选择引用策略：

| `OgreTextureRefMode` | 适用场景与行为 |
| --- | --- |
| `WeakLookup` | 纹理由游戏或资源组管理，插件只观察它。RExtCore 不长期持有该纹理；同名资源重新加载或切图重建后可以重新绑定。地图资源、临时界面纹理通常使用此模式 |
| `HoldRef` | 纹理需要由此次注册保持存活，例如插件自建且由插件管理的 RTT。它只维持注册对纹理资源的引用，不代表 RExtCore 接管 RTT 的 `Viewport`、更新开关或其他生产者对象；插件仍须主动销毁自建资源 |

`OgreTextureFilterMode` 支持 `Linear`（默认，双线性）和 `Point`（最近邻）。放大像素图、无平滑缩放的状态图标或调试纹理可使用 `Point`，其余场景优先保持 `Linear`。

`OgreTextureFlags` 可按位组合，使用 `OgreTextureFlags::A | OgreTextureFlags::B`：

| 标志 | 含义 |
| --- | --- |
| `None` | 普通 2D 纹理的默认选项 |
| `IsRenderTarget` | 声明这是 RTT。RTT 的 usage 通常也能被自动识别；创建时尚未完整初始化的手动纹理可显式添加此标志 |
| `ReleaseOnMapSwitch` | 新地图切换开始时自动注销该注册。它只释放注册本身，不会代替插件销毁自建的 RTT、`Viewport`、更新开关或渲染监听器 |

`OgreTextureStatus` 是业务查询状态：

| 状态 | 含义 |
| --- | --- |
| `Pending` | 注册请求已被接受，纹理正在等待或重新等待可用 |
| `Ready` | 当前纹理可以绘制 |
| `Missing` | 当前按名称、资源组或资源句柄找不到对应纹理 |
| `Invalidated` | 已找到资源，但资源卸载、切图、重新加载或图形设备丢失/重置期间暂时不可用；恢复后会自动重新检查 |
| `Unsupported` | 对象不是可接入的 1D/2D 纹理，例如 Cube 或 3D 纹理 |
| `Released` | 该注册已显式注销、随切图释放或随游戏反初始化清理 |

`OgreTextureInfo` 的 `width`、`height` 只在资源可用后有效，`isRenderTarget` 表示 RTT 身份，`filterMode` 是当前注册使用的过滤方式，`uv0` / `uv1` 是归一化后的逻辑采样范围。`Released` 仅用于短期诊断：RExtCore 只保留最近 64 个释放快照，较早句柄以及从未分配的句柄会让 `GetOgreTextureInfo()` 返回 `false`。业务不能把释放快照当作长期状态记录。

`ogre_texture_helpers.h` 提供以下 header-only 辅助函数：

| 辅助函数 | 作用 |
| --- | --- |
| `OgreTextureRef(handle)` | 把逻辑句柄转换为标准 ImGui API 使用的 `ImTextureRef`；句柄为 `0` 时得到无效纹理引用 |
| `MapOgreTextureSubUV(info, logicalUv0, logicalUv1, outUv0, outUv1)` | 把调用方定义的逻辑子矩形转换为最终采样 UV。输入和输出均以左上角为 `(0,0)`、右下角为 `(1,1)`，当前 DX9 与 OpenGL 后端都不需要额外翻转 |
| `ImageOgreTexture(handle, size, logicalUv0, logicalUv1, bgCol, tintCol)` | 在当前 ImGui 窗口中按光标位置绘制，布局和染色语义等同 `ImGui::ImageWithBg`。仅在 `Begin()` / `End()` 之间调用；纹理未 `Ready` 时自动跳过 |
| `DrawOgreTexture(drawList, handle, pMin, pMax, logicalUv0, logicalUv1, tintCol)` | 直接向 `ImDrawList` 的 `pMin..pMax` 矩形提交纹理，适合 HUD、背景/前景 draw list 或自绘组件。只有 `Ready` 时返回 `true` |

`ogre_texture_types.h` 还提供 `HasOgreTextureFlag(flags, flag)` 用于检查标志，以及 `EncodeOgreImTextureID()`、`IsOgreImTextureID()`、`DecodeOgreTextureHandle()` 这组低层整数转换函数。普通组件优先使用 `OgreTextureRef(handle)` 或 `GetOgreImTextureID(handle)`；只有确实需要把 ImGui 绘制引用还原成逻辑句柄时才使用解码函数。业务状态与注销操作应保存逻辑句柄，不要自行解析或假定绘制引用的位布局。

在普通 ImGui 窗口内绘制时：

```cpp
Overlay::OgreTextureInfo info{};
if (overlay->GetOgreTextureInfo(g_textureHandle, info) &&
    info.status == Overlay::OgreTextureStatus::Ready) {
    // 只显示纹理左上角的 1/4 子区域；最后一个参数控制染色与透明度。
    Overlay::ImageOgreTexture(
        g_textureHandle,
        ImVec2(160.0f, 160.0f),
        ImVec2(0.0f, 0.0f),
        ImVec2(0.5f, 0.5f),
        ImVec4(0.0f, 0.0f, 0.0f, 0.0f),
        ImVec4(1.0f, 1.0f, 1.0f, 0.72f));
}
```

直接向当前帧的背景 draw list 提交居中组件：

```cpp
const ImVec2 displaySize = ImGui::GetIO().DisplaySize;
const float side = (std::min)(180.0f, (std::min)(displaySize.x, displaySize.y) * 0.25f);
const ImVec2 pMin((displaySize.x - side) * 0.5f, (displaySize.y - side) * 0.5f);
const ImVec2 pMax(pMin.x + side, pMin.y + side);

Overlay::DrawOgreTexture(
    ImGui::GetBackgroundDrawList(),
    g_textureHandle,
    pMin,
    pMax,
    ImVec2(0.0f, 0.0f),
    ImVec2(1.0f, 1.0f),
    IM_COL32(255, 255, 255, 184)); // 白色染色叠加约 72% 不透明度
```

`tintCol` 会与纹理颜色及 Alpha 相乘。对白底透明边的原生素材，可以只设置顶点色把它染成任意颜色，例如橙红色 `IM_COL32(255, 104, 48, 220)`；黑色边会保持黑色，透明区域仍然透明。只想调整可见度时使用白色 RGB 加目标 Alpha。`ImageOgreTexture` 接受 `ImVec4`，`DrawOgreTexture` 和 `ImDrawList::AddImage` 接受 `ImU32`。

必须使用标准 ImGui API 自定义几何或交互时，可按下面的等价步骤绘制：

```cpp
Overlay::OgreTextureInfo info{};
if (overlay->GetOgreTextureInfo(handle, info) &&
    info.status == Overlay::OgreTextureStatus::Ready) {
    ImVec2 uv0{};
    ImVec2 uv1{};
    Overlay::MapOgreTextureSubUV(
        info,
        ImVec2(0.0f, 0.0f),
        ImVec2(0.5f, 0.5f),
        uv0,
        uv1);
    ImGui::ImageWithBg(
        Overlay::OgreTextureRef(handle),
        ImVec2(160.0f, 160.0f),
        uv0,
        uv1,
        ImVec4(0.0f, 0.0f, 0.0f, 0.0f),
        ImVec4(1.0f, 1.0f, 1.0f, 0.72f));
}
```

实现和使用时遵守以下边界：

- 所有纹理注册、注销、过滤方式修改和状态查询都只允许在游戏主线程或渲染线程调用；绘制回调本身满足这一要求。不要把纹理句柄交给工作线程操作。
- `GetOgreImTextureID()` 和 `OgreTextureRef()` 得到的值应视为当前注册的绘制引用，不要把它当作 DX9/OpenGL 原生句柄或跨插件传递的资源所有权。
- 纹理未 `Ready` 时直接跳过绘制。不要轮询强行加载资源，也不要因为一次 `Pending`、`Missing` 或 `Invalidated` 就永久丢弃句柄。
- RTT 与普通纹理的方向一致，逻辑 UV 始终从左上到右下；不要在 OpenGL 下额外执行 `1 - v`。
- 纹理资源由谁创建，谁负责停止更新并销毁。`StartGameDeinit` 时，拥有 RTT 的插件应先在自己的回调中停更新、移除相关监听器和 `Viewport`、销毁 RTT。正常窗口关闭时还必须注册 [8.4 窗口关闭回调](#84-窗口关闭回调)，在游戏原始关闭流程开始前完成同样的销毁；只依赖 `RextPlugin_Stop()` 可能过晚。RExtCore 会在插件清理完成后注销其仍保留的纹理注册并安全跳过后续绘制。
- `WeakLookup` 与 `ReleaseOnMapSwitch` 只处理纹理注册的生命周期，不接管插件自己维护的 Ogre 对象。
- 如果插件只是接入已有纹理，应先通过自己的资源适配逻辑取得稳定的纹理名、资源组或 ResourceHandle，再调用本指南接口。RExtCore 的公共纹理 API 不暴露 Ogre Material 或 TextureUnitState。

## 7. Config 服务

### 7.1 文件句柄

```cpp
Config::ConfigManager* config = Config::GetConfigManagerInstance();

Config::ConfigFileHandle handle = config->RegisterConfigFile(
    configDir / std::filesystem::u8path(u8"example.yaml"));
if (handle == 0) {
    // fail fast / rollback
}
```

同一规范化路径会被共享，内部引用计数管理生命周期。`RegisterConfigFile()` 会按需创建父目录和空文件。插件停止时必须调用 `UnregisterConfigFile(handle)`；最后一个引用注销后文件状态才释放。

### 7.2 读取与写入

```cpp
bool enabled = config->ReadBool(handle, {u8"Feature", u8"Enabled"}, true);
int limit = config->ReadInt(handle, {u8"Feature", u8"Limit"}, 10);
std::string path = config->ReadString(
    handle, {u8"Paths", u8"Output"}, u8"");
std::vector<std::string> patterns = config->ReadStringList(
    handle, {u8"UTF8", u8"Patterns"}, u8"");

config->WriteBool(handle, {u8"Feature", u8"Enabled"}, enabled);
config->WriteStringList(handle, {u8"UTF8", u8"Patterns"}, patterns);
```

可用类型为 `std::string`、`std::vector<std::string>`、`int`、`float`、`bool`。键路径是 `std::vector<std::string>`，每个元素是一层 YAML 映射键。路径和文本均按 UTF-8 处理。

写入设计为定点编辑 YAML 字节，尽量保留键上方注释、行尾注释、空行和 CRLF；缺失键可自动补齐。flow map、类型冲突或无法安全插入的结构会返回 `false` 并且不落盘。写入返回 `true` 代表文件操作和校验成功，不代表通知回调已经执行。

### 7.3 变更通知

```cpp
uint32_t callbackHandle = 0;
config->RegisterConfigChangedCallback(
    handle,
    [](Config::ConfigFileHandle file, const std::vector<std::string>& keys) {
        // Game main thread: refresh plugin state from file.
    },
    callbackHandle);

config->UnregisterConfigChangedCallback(callbackHandle);
```

任意线程都可以提交注册/注销。RExtCore 在主循环冲刷通知队列后执行回调。`Write*` 的 `keys` 表示本次修改路径；`Reload()` 使用空 `keys` 表示整文件可能变化。不要在 Config 回调中执行阻塞 I/O、等待游戏线程或再次触发大量同步写盘。

`Init()` 和 `FlushPendingCallbacks()` 是 RExtCore 宿主 API，不属于导出的 SDK 接口，子插件不应调用。

## 8. Event 服务

### 8.1 生命周期与 UI 状态

`EventManager` 提供以下分类的注册/注销接口：

| 分类 | 回调时机 |
| --- | --- |
| Loop | 每帧游戏主循环 |
| StartLoop / EndLoop | 主循环启动边界和结束边界 |
| StartSwitchMap / EndSwitchMap | 地图切换开始和结束 |
| StartGameDeinit / EndGameDeinit | 游戏业务反初始化边界 |
| WindowClose | 游戏窗口收到 `WM_CLOSE` 后、原始游戏关闭处理开始前同步执行 |
| MapView / ChatLogView / InventoryView | 游戏 UI 状态变化 |
| MenuSystem | 游戏菜单系统状态变化 |
| LoadLib / UnloadLib | Ogre 动态库加载成功后、实际卸载前 |

UI 状态使用 `GameOverlayStatus`：

```cpp
enum GameOverlayStatus {
    Invalid = -1,
    Opening = 0,
    Opened = 1,
    Closing = 2,
    Closed = 3
};
```

`InventoryView` 直接关闭时可能跳过 `Closing`。如果业务只允许完全打开状态，应明确判断 `Opened`，不要接受 `Opening`。

```cpp
uint32_t menuHandle = 0;
Event::GetEventManagerInstance()->RegisterMenuSystemStatusChangedCallback(
    [](Event::GameOverlayStatus status) {
        if (status == Event::GameOverlayStatus::Opened) {
            // Menu fully opened: hide/disable game-space controls.
        }
    },
    menuHandle);
```

回调注册和注销通过队列提交，在游戏主线程执行。停止插件时必须注销所有句柄。不要等待 `EndLoop` 去代替 `RextPlugin_Stop`，也不要在回调中执行长时间阻塞操作。

### 8.2 Ogre 渲染插件 Hook 的加载/卸载边界

`LoadLibCallback` 的签名为：

```cpp
using LoadLibCallback = std::function<void(const std::string&)>;
```

加载事件在 `Ogre::DynLibManager::load()` 成功返回后触发；卸载事件在 `Ogre::DynLibManager::unload()` 实际卸载模块之前触发。因此，对于 DX9/OpenGL 等由 Ogre 动态加载的渲染插件，正确顺序是：

```text
RextPlugin_Start
  -> RegisterLoadLibCallback / RegisterUnloadLibCallback
Ogre DynLibManager::load("RenderSystem_Direct3D9" 或 "RenderSystem_GL")
  -> LoadLib 回调
  -> InitModuleClass + InitHookGroup
...
Ogre DynLibManager::unload(...)
  -> UnloadLib 回调
  -> UninitHookGroup
  -> Ogre 实际卸载目标 DLL
...
RextPlugin_Stop
  -> 注销 LoadLib / UnloadLib 回调
  -> 清理仍有效的普通资源
```

不得在 `RextPlugin_Start()` 中直接安装依赖 `RenderSystem_*` 的 Hook，因为此时目标插件未必已经加载；也不得在 `RextPlugin_Stop()` 中才执行 `UninitHookGroup()`，因为目标 DLL 可能已经卸载，Hook 后端将无法安全恢复原始指令或解析模块地址。

推荐为每种渲染后端使用独立 Hook 组和状态，例如：

```cpp
namespace {
    constexpr const char* kDx9HookGroup = u8"Example_RenderSystemDx9";
    constexpr const char* kGlHookGroup = u8"Example_RenderSystemGl";

    Event::EventManager::CallbackHandle g_loadLibHandle = 0;
    Event::EventManager::CallbackHandle g_unloadLibHandle = 0;
    bool g_dx9HooksInitialized = false;
    bool g_glHooksInitialized = false;

    bool InitDx9Hooks() {
        auto& remote = HookTool::RemoteClassInitManager::Instance();
        if (!remote.InitModuleClass(u8"OgreMain.dll")) {
            return false;
        }
        if (!remote.InitModuleClass(u8"RenderSystem_Direct3D9.dll")) {
            return false;
        }
        if (!HookTool::ClassHookInitManager::Instance()
                 .InitHookGroup(kDx9HookGroup)) {
            return false;
        }
        g_dx9HooksInitialized = true;
        return true;
    }

    void OnLoadLib(const std::string& libName) {
        if (libName == u8"RenderSystem_Direct3D9" && !g_dx9HooksInitialized) {
            InitDx9Hooks();
        } else if (libName == u8"RenderSystem_GL" && !g_glHooksInitialized) {
            // Same pattern, using kGlHookGroup and RenderSystem_GL.dll.
        }
    }

    void OnUnloadLib(const std::string& libName) {
        auto& hookGroups = HookTool::ClassHookInitManager::Instance();
        if (libName == u8"RenderSystem_Direct3D9" && g_dx9HooksInitialized) {
            g_dx9HooksInitialized = false;
            if (!hookGroups.UninitHookGroup(kDx9HookGroup)) {
                DebugPrint(u8"Failed to uninit DX9 hooks before plugin unload");
            }
        } else if (libName == u8"RenderSystem_GL" && g_glHooksInitialized) {
            g_glHooksInitialized = false;
            if (!hookGroups.UninitHookGroup(kGlHookGroup)) {
                DebugPrint(u8"Failed to uninit OpenGL hooks before plugin unload");
            }
        }
    }
}

bool RegisterRenderPluginEvents() {
    Event::EventManager* events = Event::GetEventManagerInstance();
    if (!events->RegisterLoadLibCallback(OnLoadLib, g_loadLibHandle)) {
        return false;
    }
    if (!events->RegisterUnloadLibCallback(OnUnloadLib, g_unloadLibHandle)) {
        events->UnregisterLoadLibCallback(g_loadLibHandle);
        g_loadLibHandle = 0;
        return false;
    }
    return true;
}

void UnregisterRenderPluginEvents() {
    Event::EventManager* events = Event::GetEventManagerInstance();
    if (g_unloadLibHandle != 0) {
        events->UnregisterUnloadLibCallback(g_unloadLibHandle);
        g_unloadLibHandle = 0;
    }
    if (g_loadLibHandle != 0) {
        events->UnregisterLoadLibCallback(g_loadLibHandle);
        g_loadLibHandle = 0;
    }
}
```

上述 `libName` 使用当前 RExtCore/Ogre 回调传入的插件名形式；不要无条件假定它包含 `.dll` 扩展名。需要兼容路径或扩展名差异时，可使用 `std::filesystem::path` 提取文件名主干，但必须保持 load 与 unload 使用同一套匹配规则。

其他约束：

- 每个渲染后端使用独立 Hook 组，避免 DX9 与 OpenGL 共用组名或在未加载的后端上执行卸载；
- load 回调中的初始化失败必须回滚已经完成的部分，并保持对应初始化状态为 `false`；
- unload 回调中必须在 Ogre 真正卸载 DLL 前完成 `UninitHookGroup()`，并检查返回值；
- 不要在 unload 回调中注销 load/unload 事件自身，否则后续重新加载其他 Ogre 插件时无法再次收到通知；
- load/unload 回调运行在 Ogre 动态库管理调用栈中，应保持短小，不得阻塞、等待游戏线程或主动卸载目标模块；
- `RextPlugin_Stop()` 即使晚于目标 DLL 卸载，也必须注销 load/unload 回调句柄，防止残留回调指向正在停止的插件。

### 8.3 主线程任务与窗口消息

```cpp
Event::GetEventManagerInstance()->PostMainThreadTask([]() {
    // Queued to the game main thread; returns before execution.
});
```

窗口消息处理器签名为：

```cpp
using WindowMessageHandleFunction =
    std::function<LRESULT __stdcall(HWND, UINT, WPARAM, LPARAM, bool&)>;
```

通过 `RegisterWindowMessageHandleFunction()` 注册。优先级使用 `uint32_t`；数值越小越先执行，同一优先级严格保持注册顺序。RExtCore 使用以下锚点：

- `kWindowMessagePriorityPreInput = 0x10000000`（Overlay 热键等前置处理）；
- `kWindowMessagePriorityOverlayInput = 0x20000000`（ImGui 输入链）；
- `kWindowMessagePriorityDefault = 0x80000000`（普通插件）。

只有确实需要抢在默认流程前处理时才使用低数值优先级。处理器返回 `LRESULT`，并通过引用参数 `handled` 表示是否终止后续处理。不要无差别吞掉输入、焦点、绘制尺寸或切图相关消息；无法识别的消息应保持 `handled=false`。

`InstallWndProcBase()` 由 RExtCore 的窗口 Hook 调用，不属于子插件 SDK API。子插件只注册处理器，不重复安装 WndProc。

### 8.4 窗口关闭回调

创建并拥有 Ogre RTT、RenderTexture、Viewport 或其他随窗口销毁的图形资源的插件，应通过 `RegisterWindowCloseCallback()` 接收主动关闭通知：

```cpp
void OnWindowClose() noexcept {
    // 先停止业务更新与新绘制。
    g_visible = false;

    // 先注销纹理引用，再销毁本插件拥有的 RTT、Viewport、
    // RenderTexture、更新开关和渲染监听器。清理必须可重复调用。
    ReleaseRegisteredTextures();
    DestroyPluginOwnedGraphicsResources();
}

uint32_t g_windowCloseHandle = 0;
Event::GetEventManagerInstance()->RegisterWindowCloseCallback(
    OnWindowClose,
    g_windowCloseHandle);
```

该回调在游戏窗口过程收到 `WM_CLOSE` 时同步执行，早于游戏原始的窗口关闭处理。RExtCore 会先运行全部 `WindowClose` 回调，再清理自己的纹理注册与 ImGui 后端，最后才把消息交给游戏原始处理。因此，资源拥有者必须在这里释放自己的 RTT 及其他 Ogre 图形对象；仅依赖 `StartGameDeinit` 或 `RextPlugin_Stop()` 可能已经晚于游戏销毁图形设备。

回调没有参数，运行在窗口消息所在的主线程。它只负责短小、幂等的同步清理：不要创建 UI、不要等待其他线程、不要调用 `DestroyWindow`，也不要吞掉关闭消息。命令注册与其他 Event 回调一样排队生效；停止插件时调用 `UnregisterWindowCloseCallback(g_windowCloseHandle)` 并清零句柄。

`WindowClose` 只覆盖经过游戏窗口过程的正常关闭路径，不保证强制结束进程、系统关机或其他跳过消息的退出方式。`StartGameDeinit` 与 `RextPlugin_Stop()` 中的清理仍须保留，并与窗口关闭路径共享同一份可重复调用的释放函数。只接入外部纹理、不拥有 Ogre 图形对象的插件通常只需注销纹理句柄；创建 RTT 或其 `Viewport` 的插件必须主动销毁这些对象。

## 9. Input 服务

### 9.1 被动观察

```cpp
void __stdcall OnKeyEvent(const Input::KeyEvent& event, void* userData) {
    if (event.action == Input::KeyAction::Pressed &&
        event.key == ImGuiKey_F8 && !event.repeat) {
        // Observe only.
    }
}

uint32_t observerHandle = 0;
Input::GetInputManagerInstance()->RegisterKeyEventCallback(
    OnKeyEvent, nullptr, observerHandle);
```

观察回调在游戏主线程、OIS 输入回调内同步执行，覆盖键盘、鼠标主键/侧键和垂直滚轮，但不携带鼠标坐标。回调是纯观察接口，不能改变本次输入是否继续传给游戏。需要坐标时：

- 用 `GetCrosshairScreenPosition(viewportX, viewportY)` 获取游戏十字光标在渲染/视口坐标中的位置；
- 或由业务自行查询真实系统 cursor，并遵守当前窗口焦点与鼠标状态。

`KeyEvent` 中 `nativeOisKey` 是原始设备码；键盘为 OIS KeyCode，鼠标为按钮序号。`wheelDelta` 正数表示向上/远离用户，负数表示向下/靠近用户。鼠标按键使用与输入系统一致的 `ImGuiKey_MouseLeft/Right/Middle/X1/X2`。

### 9.2 输入捕获

```cpp
uint32_t capture = 0;
input->AcquireGameInputCapture(Input::InputDeviceFlags::Keyboard, capture);
// ... business lifetime ...
input->ReleaseGameInputCapture(capture);

uint32_t keyCapture = 0;
input->AcquireGameKeyInputCapture(ImGuiKey_F8, keyCapture);
input->ReleaseGameInputCapture(keyCapture);
```

设备级捕获用于阻止指定 OIS 设备输入继续传给游戏；按键级捕获只屏蔽一个 `ImGuiKey`，不会自动改变鼠标可见性、裁剪或设备级状态。两类捕获句柄统一用 `ReleaseGameInputCapture()` 释放，不能混用未登记的句柄。

Runtime 查询包括：

- `IsGameInputCaptured(devices)`；
- `IsGameKeyInputCaptured(key)`；
- `QueryRuntimeState(state)`；
- `IsKeyDown(key)`。

不要用轮询代替事件，除非查询的是确需每帧采样的持续状态。`SendGameKeyEvent(key, pressed)` 会向游戏输入路径注入按键事件，仅用于明确的业务动作。

### 9.3 与 Overlay/Config 的关系

InputManager 负责 OIS 层观察、捕获、焦点/光标/裁剪和游戏输入放行；OverlayManager 负责 ImGui Win32 消息翻译与 UI 命中。二者通过公开查询接口协作，插件不要自行 hook `keyPressed/keyReleased` 来实现已存在的按键屏蔽能力，也不要假设 `IsUIInteractive()` 等价于“当前插件获得独占输入”。

## 10. RenderWindow 与通用组件

### 10.1 RenderWindowFrameCache

```cpp
RenderWindowHook::Win32Window::RenderWindowFrameCache cache;

void OnFrame() {
    cache.ResetFrame();

    RECT renderRect{};
    float sx = 1.0f;
    float sy = 1.0f;
    cache.GetRenderClientRect(&renderRect);
    cache.GetRenderToClientScale(&sx, &sy);
}
```

一个 cache 实例只绑定一个帧循环/线程，不能跨线程共享。`ResetFrame()` 在本帧第一次查询前调用；之后同一帧的查询复用一致快照。`renderWidth/renderHeight` 是渲染尺寸，`realClient` 是 RExtCore 被动观测的真实客户区，`renderToClientScale` 用于渲染坐标到客户区坐标换算。子插件不得自己发布或覆盖这些状态。

### 10.2 GameControlButton

`Overlay::Components::GameControlButton` 是游戏内十字光标按钮：

- 普通状态通过 InputManager 鼠标事件触发点击，不轮询；
- 位置使用渲染区域相对比例，分辨率或文字变化后会重新限制在屏幕内；
- `configPreview=true` 时只允许用系统鼠标拖动，不会把点击当成业务动作；
- 调用方每帧执行 `Draw(label, renderWidth, renderHeight, visible, configPreview)`，即使 `visible=false` 也应调用以清理待处理点击；
- `Initialize()` 注册观察回调，`Shutdown()` 必须由插件停止流程调用。

### 10.3 CrosshairContextMenu

`CrosshairContextMenu` 用于把游戏十字光标命中的游戏对象转换为 ImGui 右键菜单：

```cpp
CrosshairContextMenu menu;
menu.Initialize(u8"Example.Player", overlayDrawHandle);
menu.UpdateHoverTarget(x, y, width, height,
    rawValue, displayValue, crosshairX, crosshairY);
menu.Draw(context);
```

`rawValue` 是业务使用的原始字符串副本；`displayValue` 只用于 ImGui 显示，可以在显示前过滤非法编码，但不得改变业务值。`RegisterItem()` 的 `Measure` 回调负责按当前 ImGui 上下文测量条目宽度，`Draw` 回调返回 `true` 表示执行了关闭菜单的动作。组件会在菜单打开时使用 Overlay Interactive 接管真实系统鼠标，并在外部点击或动作完成后关闭。

## 11. I18n、快捷键和常用模块

### 11.1 文本管理

`Common/Utils/i18n.h` 提供 locale 枚举、UTF-8 文本选择、全局文本管理器和宏：

```cpp
struct Texts {
    std::string title;
};

void LoadTexts(Texts& texts, Common::I18n::Locale locale) {
    I18N_SET(texts.title, locale, u8"example.title",
        I18N_T(Common::I18n::Locale::English, u8"Example"),
        I18N_T(Common::I18n::Locale::ChineseSimplified, u8"示例"));
}

Common::I18n::TextManager<Texts> texts(LoadTexts);
```

文本 ID 是稳定的字符串 ID，locale 选择使用枚举/预生成文本对象，不在绘制路径中做字符串比较。插件应在收到 Overlay locale 变化时调用 `texts.SetLocale(...)`，然后直接读取 `texts.GetTexts()`。`GetCurrentLocaleTag()` 返回标准 `en` 或 `zh-CN`，子插件可以自行处理翻译，但不需要把 `i18n.h` 的 `TextManager` 类作为导出接口依赖。

### 11.2 ImGuiKeyChord 快捷键

快捷键字符串规则：

- 修饰键：`Ctrl`、`Shift`、`Alt`、`Super`；
- 主键使用 ImGui `GKeyNames` 的命名，例如 `F12`、`A`、`PageUp`、`Keypad0`；
- 用 `+` 分割，不区分大小写、空格、下划线和连字符；
- 只接受一个非修饰主键，不支持鼠标、Gamepad 或物理左右修饰键作为主键。

```cpp
ImGuiKeyChord chord = ImGuiKey_None;
Overlay::ParseHotkeyString(u8"Ctrl+Shift+F12", chord);

char buffer[128]{};
Overlay::FormatHotkeyString(chord, buffer, sizeof(buffer));

ImGuiKey win32Key = Overlay::Win32KeyEventToImGuiKey(wParam, lParam);
Overlay::Win32VirtualKey vk{};
Overlay::ImGuiKeyToWin32VirtualKey(winKey, vk);
```

这些函数是 header-only 辅助库，属于 SDK 的一部分。配置和事件内部唯一使用的键位表示是 `ImGuiKeyChord`，不要在业务中另建字符串键位系统。

## 12. 导出面与发布检查

### 12.1 当前 SDK 导出面

所有稳定跨 DLL 接口均通过 `REXT_API` 标记或头文件内辅助库提供。当前可公开使用的主要接口：

| 模块 | 接口 |
| --- | --- |
| Overlay | `RegisterImGuiInitCallback`、两个 `RegisterUIDrawCallback` 重载、`UnregisterUIDrawCallback`、`SetUIDrawCallbackInteractive`、`SetUIDrawCallbackPriority`、`RegisterConfigPage`、`UnregisterConfigPage`、`IsConfigPageExpanded`、`SetConfigWindowVisible`、`IsConfigWindowVisible`、`GetCurrentLocaleTag`、locale 回调注册/注销、文本输入回调注册/注销、`AddTextInputCharactersUTF16`、`PostDrawTask`、`PostOverlayMessage`、`IsUIInteractive`、`GetOverlayManagerInstance`；含 `OverlayPriority`、`UIFlags`、`ConfigPage` 公共类型 |
| Overlay 纹理 | `RegisterOgreTextureByName`、`RegisterOgreTextureByResourceHandle`、`UnregisterOgreTexture`、`SetOgreTextureFilterMode`、`GetOgreTextureInfo`、`GetOgreImTextureID`；含 `OgreTextureRefMode`、`OgreTextureFilterMode`、`OgreTextureFlags`、`HasOgreTextureFlag`、`OgreTextureStatus`、`OgreTextureInfo` 公共类型及低层 `EncodeOgreImTextureID` / `IsOgreImTextureID` / `DecodeOgreTextureHandle` 辅助函数 |
| Overlay 纹理辅助 | `ogre_texture_helpers.h` 的 `OgreTextureRef`、`MapOgreTextureSubUV`、`ImageOgreTexture`、`DrawOgreTexture` |
| Config | `GetConfigManagerInstance`、文件注册/注销、五种读取、五种写入、`Reload`、变更回调注册/注销 |
| Event | 生命周期/切图/反初始化/窗口关闭/UI 状态回调、`RegisterWindowCloseCallback` / `UnregisterWindowCloseCallback`、`RegisterLoadLibCallback` / `UnregisterLoadLibCallback`、`RegisterUnloadLibCallback` / `UnregisterUnloadLibCallback`、`PostMainThreadTask`、窗口消息处理器注册/注销、`GetEventManagerInstance` |
| Input | `GetInputManagerInstance`、按键事件观察、设备/按键捕获、Runtime 查询、按键状态、十字光标位置、游戏按键注入 |
| Hook | `GetChainHookManagerInstance`、Inline/IAT/CallSite 注册/注销、事务、`QueryOriginalFunction`、`QueryOriginalCallSite`、`OriginalFunctionHandle` |
| Hook 辅助 | `module_utils.h` 模块查询、`remote_function_type.h` 函数/槽类型、`remote_class_init.h` 远程类与 Hook 分组辅助、`stub_function_manager.h`、`virtual_function_utils.h` |
| RenderWindow | `RenderWindowState`、`RenderWindowFrameCache` |
| PluginSystem | `GetSubPluginConfigDirectory`、`GetSubPluginLogDirectory` |
| Components | `GameControlButton`、`CrosshairContextMenu` |
| Common | `i18n.h` 文本管理、`string_utils.h` 字符串分割与基础处理、`my_debug.h` 调试日志、ImGui `ImGuiKeyChord` 辅助库 |

`Init()`、`FlushPendingCallbacks()`、`Start()`、`Stop()`、`InstallWndProcBase()`、`ObserveD3D9Present()`、`ObserveOpenGLSwap()`、`OnBeforeDX9Reset()`、`OnSceneManagerCreated()` 等宿主驱动函数不由子插件调用。SDK 不提供 Ogre 插件入口、游戏 ABI 头、内部路径/Manifest 实现头或 Hook backend 头，也不把 Ogre RenderQueue、OverlayElement 或 ImGui backend 分层实现暴露给子插件。

`Common/Debugger/my_debug.h` 是公开的单头文件日志入口。SDK 默认包含 `my_debug_simple_impl.h`，通过 Windows 调试器输出日志，不要求 plog 或其他第三方库。仓库内的宿主模块通过 `MY_DEBUG_USE_PLOG` 选用文件日志后端；`my_debug_plog_impl.h` 和 plog 均不进入 SDK。子插件应继续使用统一的 `DebugPrint`、`DumpStack`、`DumpHex` 等宏，不要自行引入 plog，也不要直接依赖 `remote_debug.h`。

`Common/Utils/string_utils.h` 只依赖 C++ 标准库和必要的 Windows API，是 SDK 提供的通用字符串工具，`Split` 已合入该头文件。依赖 utfcpp 的 UTF-8 修复和缓冲区辅助函数位于仓库内部的 `string_utils_utf8.h`；该头文件和 `utf8_utilities.h` 不进入 SDK。RExtCore 公开头文件中的代码说明必须使用 `中文说明 + English description` 的双语形式，避免子插件开发者因注释语言不同而遗漏契约。

### 12.2 每个子插件的发布清单

发布前逐项确认：

1. Manifest 的 `name`、目录名、DLL 文件名和 `plugins.yaml` 条目一致；
2. `version`、`rextcoreCompatVersion` 为团队批准的版本，且 `version.rc` 与 Manifest 同步；
3. `originalInfo.rwr_game.exe.originalExeSha256` 是当前官方原版 EXE 的 SHA-256；
4. 导出 `RextPlugin_Start` 和 `RextPlugin_Stop`，没有 `dllStartPlugin/dllStopPlugin`；
5. 普通 Hook 分组在 Stop 中逆序 `UninitHookGroup()`；DX9/OpenGL 等 Ogre 渲染插件 Hook 已在对应 unload 回调、目标 DLL 实际卸载前拆除；
6. 所有 Event/Config/Overlay/Input/窗口消息句柄与纹理逻辑句柄在 Stop 中注销；创建 RTT 的插件已注册 `WindowClose` 回调，并能在该回调及 `StartGameDeinit` 中幂等地停止更新、销毁自建的 `Viewport`、`RenderTexture` 和 RTT；
7. 配置、日志、字体、模板和其他运行文件使用 `std::filesystem` 和 UTF-8；
8. 不在插件中编译 ImGui 本体或 backend，不链接第二个 RExtCore 版本，且 `imconfig.h` 与其他 ImGui 头文件均与 SDK 原文件完全一致；
9. 已用 SDK Release `/MT` Win32 `/utf-8` 工程完成编译、加载和停止测试；
10. 使用 `remote_function_type.h` 或 `remote_class_init.h` 时，已确认 Release 构建启用 `/O2`、`/GL` 和 `/LTCG`；
11. 发布包只包含 Manifest 声明的文件，哈希由发布流程生成，不手写或复用旧哈希；
12. 已确认只通过 `my_debug.h` 使用日志，没有额外链接 plog 或依赖 `my_debug_plog_impl.h`；
13. 已确认字符串分割使用 `string_utils.h`，没有依赖 SDK 不提供的 `string_split.h` 或 `string_utils_utf8.h`。

### 12.3 调试建议

- 优先检查 `RExtPlugins/Logs/<PluginId>/` 下的滚动日志；
- Hook 失败先确认 `RemoteClassInitManager::InitModuleClass()` 和 `InitHookGroup()` 的返回；
- Overlay 不显示时先区分“注册被队列拒绝”“DrawCallback 未执行”和“没有帧工作”；
- Ogre 纹理不显示时先用 `GetOgreTextureInfo()` 区分 `Pending`、`Missing`、`Invalidated`、`Unsupported` 和 `Ready`；确认调用发生在游戏主线程/渲染线程，只有 `Ready` 才应提交绘制；
- 输入异常时分别检查 InputManager 的设备/按键捕获状态、Overlay 的 `IsUIInteractive()`、窗口消息 `handled` 以及插件自己的 WndProc 优先级；
- Config 回调没有执行时检查 RExtCore 主循环是否仍在冲刷、句柄是否已注销；
- 发布前检查 SDK 内的 `SDK_DEPENDENCIES.md` 或 `SDK_DEPENDENCIES.zh-CN.md`，确认插件没有引入 SDK 未支持的第三方依赖。


