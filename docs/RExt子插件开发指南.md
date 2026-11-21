# RExtCore 子插件开发与接口指南

> 状态：随当前 RExtCore 源码和分发方案 v0.5 同步  
> 适用对象：准备开发、联调或发布 RExtCore 子插件的开发者  
> 本文只描述开发接口和接入约束，不代替 [插件分发、安装与加载方案](plugin_installation_and_loading_design.md)。

## 1. 接入架构与实现状态

### 1.1 总体链路

```text
Workshop / 本地 .rextpkg
          │
          ▼
       工具箱
  ├─ 校验 Manifest、文件与依赖
  ├─ 安装插件、配置和 game_files
  ├─ 修改 EXE / 写入 VERSIONINFO Tag
  └─ 生成 RExtPlugins/plugins.yaml
          │
          ▼
修改后的 rwr_game.exe
          │  plugins_extra.cfg
          ▼
      RExtCore.dll
  ├─ 已实现：Overlay / Config / Input / Event / Hook / RenderWindowHook
  ├─ 已实现：当前通过 Ogre 入口启动 RExtCore
  └─ 目标待实现：读取 plugins.yaml，校验并加载子插件
          │  SubPlugins/<name>/<entryDll>
          ▼
      子插件 DLL
  └─ 通过 RExtCore 公共接口注册 Hook、Overlay、配置和输入观察
```

图中最后一段“读取 `plugins.yaml` 并加载子插件”是目标协议，当前源码尚未实现。现阶段实际加载链仍是 Ogre 读取 `plugins_extra.cfg`，现有子插件通过 `dllStartPlugin` / `dllStopPlugin` 接入。

各层职责：

| 层 | 负责 | 不负责 |
| --- | --- | --- |
| 工具箱 | 包校验、安装/更新/卸载、依赖与顺序、文件备份、EXE Patch | 游戏运行期 Hook 和插件初始化 |
| RExtCore | 游戏兼容门槛、统一运行时服务、Hook 链、Overlay/Config/Input/Event | 子插件业务逻辑、子插件之间依赖排序 |
| 子插件 | 入口生命周期、Hook 目标、UI/配置内容、业务逻辑 | 修改 EXE、决定自身加载顺序、重复实现核心输入系统 |
| 共享边界 | `manifest.yaml`、`plugins.yaml`、`rextcoreAbi`、RExtCore SDK | 从 DLL `VERSIONINFO` 推导运行期版本 |

阅读顺序建议：

- 新插件从第 2～4 节开始，确定工程、包和生命周期；
- 需要改游戏行为时阅读第 5～6 节；
- 开发 UI 时阅读第 7 节，再按需阅读 Config/Input/Event；
- 发布前依次检查第 14～17 节。

### 1.2 当前实现状态

当前仓库已经具备可复用的 Overlay、Config、Input、Event 和渲染窗口状态接口，但“读取 `plugins.yaml`、校验子插件 Manifest、加载 `entryDll`”的新运行期加载器尚未在 RExtCore 源码中落地。

| 能力 | 当前状态 | 对插件开发者的影响 |
| --- | --- | --- |
| RExtCore 由 Ogre 加载 | 已实现 | 当前入口仍是 `dllStartPlugin` / `dllStopPlugin` |
| Overlay / Config / Input / Event API | 已实现并有现有插件使用 | 可以直接开发和联调 |
| ChainHookManager 与 HookSlot | 已实现并有 UTF8Ext、IMExt 等插件使用 | 可用于 Inline/IAT Hook 开发和联调 |
| RemoteClass 初始化辅助 | 已实现为可选头文件层 | 可简化 RVA、符号、vtable 和 Hook 组初始化 |
| `manifest.yaml` 和 `.rextpkg` 规范 | 已冻结设计，工具箱待实现 | 可以按规范准备发布文件 |
| `RextPlugin_Start` / `RextPlugin_Stop` | 已定义为目标协议，加载器尚未实现 | 现在只导出新入口不会被当前 RExtCore 自动加载 |
| `plugins.yaml` 驱动的子插件加载 | 尚未实现 | 现在不要宣称目标协议已可独立运行 |

现有 IMExt、EnhancedUX 仍通过 Ogre 的 `dllStartPlugin` / `dllStopPlugin` 接入。新插件可以同时导出新旧入口并复用一个幂等初始化函数，便于迁移；在目标加载器正式落地前，必须继续使用当前可工作的加载路径。

## 2. 开发环境与二进制约束

第一版发布目标固定为：

- Windows x86 / Win32；
- MSVC v143，C++17；
- Release、静态 CRT `/MT`；
- 工程默认调用约定保持 `__cdecl`，不得使用 `/Gz`、`/Gr` 等改变默认约定的编译选项；
- RExtCore 与插件使用相同的 `rextcoreAbi`；
- 相同的 `imgui.h`、`imconfig.h`、STL 和编译器 ABI。

`rextcoreAbi` 只是显式协议版本，不能消除编译器、结构体布局或 CRT 差异。不要混用 x64/x86、Debug/Release、动态 CRT 或不同 MSVC 工具集发布插件。

工程至少需要：

1. 包含 RExtCore 公共头文件和 `Common` 头文件目录；
2. 包含与 RExtCore 完全一致的 `third_party/imgui` 和 `third_party/imgui/backends` 头文件；
3. 链接发布版 `RExtCore.lib`；
4. 不编译 `imgui.cpp`、`imgui_draw.cpp`、`imgui_tables.cpp`、`imgui_widgets.cpp` 或任何 ImGui backend `.cpp`。

ImGui 采用方案 B：实现只在 RExtCore.dll 中编译一份并导出，插件只消费导出的符号。插件自行编译另一份 ImGui 会造成上下文、字体 atlas、后端状态和全局变量分叉。

```cpp
#pragma comment(lib, "RExtCore.lib")
```

源码统一按 UTF-8 保存，路径和界面字符串使用 UTF-8。Windows 文件 API 需要宽字符路径时，再通过 `std::filesystem::path` 做边界转换。

## 3. 发布包与 Manifest

### 3.1 `.rextpkg` 目录

```text
manifest.yaml
preview.png                    # 可选，由 manifest.preview 指定
payload/
  plugin/
    EnhancedUX.dll             # entryDll 及私有依赖
  game_files/                  # 需要复制到游戏根目录的文件
  config/
    enhanced_ux.yaml           # 首次安装使用的默认配置
```

规则：

- 一个 `.rextpkg` 只描述一个逻辑插件和一个 `entryDll`；
- `payload/plugin/` 直接放 DLL，不创建插件名子目录；
- 其他私有 DLL 同时放在 `payload/plugin/`，它们不是独立插件；
- `payload/game_files/` 不得覆盖 `rwr_game.exe`、加载器控制文件或其他插件目录；
- 所有 payload 文件必须列入 Manifest `files`，不得夹带未声明文件；
- 包内路径只能使用 UTF-8 相对路径。

### 3.2 最小 `manifest.yaml`

```yaml
schemaVersion: 1
kind: plugin
name: EnhancedUX
version: "1.3.0"
rextcoreAbi: 1
entryDll: EnhancedUX.dll
preview: preview.png

originalInfo:
  rwr_game.exe:
    originalExeSha256: "<64 位小写十六进制>"

# 仅供工具箱安装期使用，RExtCore 不解析。
dependencies:
  ChatBubble: ">=1.2.0 <2.0.0"

files:
  plugin:
    - path: payload/plugin/EnhancedUX.dll
      target: RExtPlugins/SubPlugins/EnhancedUX/EnhancedUX.dll
      sha256: "<64 位小写十六进制>"
  gameFiles: []
  config:
    - path: payload/config/enhanced_ux.yaml
      target: RExtPlugins/config/EnhancedUX/enhanced_ux.yaml
      sha256: "<64 位小写十六进制>"
```

关键约束：

- `name` 同时是显示名、逻辑 ID 和安装目录名，发布后不可改名；
- `version` 必须是带引号的 SemVer 2.0.0；
- `rextcoreAbi` 必须与目标 RExtCore 精确相等；
- 子插件只记录原版游戏 `originalExeSha256`，不记录 EXE Patch、FOA、修改后指纹或 `.rsrc` 处理算法；
- 子插件 Manifest 不得包含 `patchInfo`；
- `dependencies`、`conflicts` 和加载顺序由工具箱处理，RExtCore 运行期不兜底；
- 安装后的 `manifest.yaml` 是版本、ABI 和游戏原版信息的唯一事实源，DLL `VERSIONINFO` 不是。

安装后路径固定为：

```text
RExtPlugins/
  SubPlugins/EnhancedUX/EnhancedUX.dll
  SubPlugins/EnhancedUX/manifest.yaml
  config/EnhancedUX/enhanced_ux.yaml
  plugins.yaml
```

`plugins.yaml` 只保存工具箱决定的有序 `enabled` 列表。插件不得自行修改它，也不得依赖自己的加载顺序。

## 4. 插件入口与生命周期

目标协议的必需导出：

```cpp
extern "C" __declspec(dllexport) void RextPlugin_Start();
extern "C" __declspec(dllexport) void RextPlugin_Stop();
```

建议把新旧入口都指向同一个幂等生命周期实现：

```cpp
namespace {
bool g_started = false;

bool StartPluginImpl() {
    if (g_started) {
        return true;
    }

    // 注册配置、Overlay、事件和输入回调。
    g_started = true;
    return true;
}

void StopPluginImpl() noexcept {
    if (!g_started) {
        return;
    }

    // 按注册的逆序注销所有带 handle 的资源。
    g_started = false;
}
}

extern "C" __declspec(dllexport) void RextPlugin_Start() {
    (void)StartPluginImpl();
}

extern "C" __declspec(dllexport) void RextPlugin_Stop() {
    StopPluginImpl();
}

// 仅用于当前 Ogre/plugins_extra.cfg 过渡期。
extern "C" __declspec(dllexport) void dllStartPlugin() {
    (void)StartPluginImpl();
}

extern "C" __declspec(dllexport) void dllStopPlugin() {
    StopPluginImpl();
}
```

生命周期规则：

1. `Start` 在插件首次绘制前执行，完成回调注册和静态资源初始化；
2. 不要在 `DllMain` 中加载 DLL、创建线程、注册 Overlay 或执行耗时初始化；
3. `Stop` 必须可重复调用，并按依赖逆序释放句柄、Hook、线程和日志；
4. 当前 EventManager 的多数注册接口没有注销句柄，因此插件第一版应被视为“进程生命周期插件”，不支持运行中热卸载；
5. `Stop` 失败不能让半初始化插件继续运行。目标协议采用 fail-fast，无法恢复的初始化错误应明确记录并终止进程。

## 5. Hook 开发与 ChainHookManager

### 5.1 接口边界

插件应通过导出的 `HookTool::GetChainHookManagerInstance()` 使用统一 Hook 链，不应直接调用 MinHook、Frida 或维护自己的 trampoline。相关头文件：

- `RExtCore/HookTool/chain_hook_manager.h`：Hook 注册、注销、事务和 original 句柄；
- `RExtCore/HookTool/remote_function_type.h`：函数指针包装、Inline/IAT 槽类型和远程调用宏。

`ChainHookManager` 自身是 RExtCore 导出对象；`IHookSlot`、`HookSlot` 等是插件和 RExtCore 共同编译的头文件模板/虚接口。双方必须使用同一 SDK 和相同编译器 ABI。

### 5.2 ChainHookManager 公共接口

| 接口 | 语义 |
| --- | --- |
| `StartTransaction` / `EndTransaction` | 开始/结束 Hook 事务；支持嵌套，最外层结束才提交挂起更新 |
| `RegisterInlineSlot(IHookSlot*)` | 注册 Inline Hook 链节点 |
| `UnregisterInlineSlot(IHookSlot*)` | 立即移除指定 Inline 节点并重连链 |
| `RegisterIatSlot(IIatHookSlot*)` | 按模块、DLL、符号解析 IAT，并注册独立 IAT 链节点 |
| `UnregisterIatSlot(IIatHookSlot*)` | 立即移除指定 IAT 节点并重连或恢复 IAT 原值 |
| `QueryOriginalFunction(void* target)` | 获取随目标 Hook 链更新的 `OriginalFunctionHandle` |

直接注册时推荐的模式：

```cpp
auto* chain = HookTool::GetChainHookManagerInstance();
chain->StartTransaction();

const bool inlineRegistered = chain->RegisterInlineSlot(&g_inlineSlot);
const bool iatRegistered = chain->RegisterIatSlot(&g_iatSlot);

// 即使部分注册失败，也必须结束事务。
chain->EndTransaction();

if (!inlineRegistered || !iatRegistered) {
    if (inlineRegistered) {
        chain->UnregisterInlineSlot(&g_inlineSlot);
    }
    if (iatRegistered) {
        chain->UnregisterIatSlot(&g_iatSlot);
    }
    return false;
}
```

规则：

- 新注册的 Inline 节点追加到目标函数链尾，调用顺序与注册顺序一致；
- 同一 IAT identity 共用一条 segment，identity 为“目标模块 + 被导入 DLL + 符号”；
- 目标模块为空字符串表示主程序；模块/DLL 名在 identity 中统一转小写，符号保持原样；
- 一次 IAT 注册会解析目标模块中匹配 `(dllName, symbol)` 的全部导入槽并纳入同一 segment；
- `StartTransaction` 与 `EndTransaction` 必须配对；嵌套事务只有最外层结束才提交；
- 新 IAT segment 的槽写入、original/hooked 状态在 `EndTransaction` 统一提交；
- `Unregister*` 立即生效，不需要事务包裹；
- 注销后要主动重连的链指针由管理器处理，插件不要把 `trampoline` 或 `original` 的旧裸指针长期缓存；
- 不要调用全局 `UnregisterAll`；它不是插件 API，会拆除所有模块的 Hook。

### 5.3 original 句柄

`OriginalFunctionHandle` 是线程安全的共享状态订阅，不是函数封装本身：

```cpp
auto original = HookTool::GetChainHookManagerInstance()->QueryOriginalFunction(
    reinterpret_cast<void*>(&::GetClientRect));

if (original.IsHooked()) {
    using GetClientRectFn = BOOL (__stdcall*)(HWND, LPRECT);
    auto* originalFn = reinterpret_cast<GetClientRectFn>(original.Get());
    if (originalFn) {
        RECT rect{};
        originalFn(hwnd, &rect);
    }
}
```

语义：

- 即使目标当前未 Hook，也可先取得有效句柄；之后同目标开始 Hook 时会收到更新；
- `Get()` 返回当前链 original：Inline 场景通常为 trampoline，IAT 场景为真实函数地址；
- `IsHooked()` 表示目标当前是否处于已提交 Hook 状态；
- 链拆除后 `Get()` 为 `nullptr`、`IsHooked()` 为 `false`，同一 target 再次 Hook 时状态可复用；
- 每次调用前重新检查 `Get()`，不要缓存句柄返回的裸函数地址；
- 句柄和 `ChainHookManager` 由 RExtCore 持有，插件只持有副本。

### 5.4 `IHookSlot`

`IHookSlot` 是所有 Hook 节点的公共基类，槽对象本身不拥有对应 Hook 链的注册状态。

| 成员 | 作用 |
| --- | --- |
| `RawPtrItem` | `FunctionPtrItem<void*>` 的公共别名 |
| `GetHookType()` | 默认返回 `HookSlotType::Inline`；IAT 槽覆盖为 `Iat` |
| `GetTargetRawFunctionPtr()` | 返回目标函数裸地址；Inline 槽由目标 `FunctionPtrItem` 提供 |
| `GetRawHook()` | 返回当前 Hook 函数包装 |
| `GetRawTrampoline()` | 返回链中下一跳；可能在链重连时被修改 |
| `GetRawOriginal()` | 返回目标链真正 original；IAT 与 Inline 的语义由对应槽维护 |

插件通常不直接实现 `IHookSlot`，而是使用 `HookSlot` 或 `IatHookSlot`。槽对象必须保持进程生命周期或直到成功注销；不得把栈对象或短生命周期成员注册到管理器。

### 5.5 `HookSlot`

`HookSlot<FuncPtr, ForceOverride>` 用于 Inline Hook，模板参数由构造函数自动推导：

```cpp
inline static HookTool::FunctionPtrItem<decltype(&MyTargetFunction)> g_target =
    &MyTargetFunction;

inline static HookTool::HookSlot g_hookSlot {
    &g_target,
    &MyHookFunction
};
```

关键字段：

| 字段 | 语义 |
| --- | --- |
| `ItemType` | `FunctionPtrItem<FuncPtr, ForceOverride>` |
| `targetRef` | 指向真实目标函数包装；不能为空 |
| `hook` | 当前 Hook 函数 |
| `trampoline` | 链中下一 Hook 或 original，由管理器维护 |
| `original` | 当前目标链的真正 original |

关键方法：

- `CallTrampoline(...)`：正常转交给链中下一节点或原函数，Hook 默认应使用它；
- `CallOriginal(...)`：绕过后续 Hook，只有明确需要原始行为时才使用；
- `CallHook(...)`：直接调用本槽 Hook，通常不在 Hook 内使用；
- `GetRaw*`：供 `ChainHookManager` 更新链，插件不要自行改写。

`ForceOverride` 取值为 `FORCE_OVERRIDE_FUNCTION_SIGN::AUTO`、`KEEP` 或 `OVERRIDE`，主要用于 MSVC x86 大对象/非平凡返回值的物理 ABI 选择。只有确认目标真实调用方式与自动判定不一致时才强制覆盖；错误的返回值 ABI 会直接破坏调用栈。

### 5.6 `IIatHookSlot` 与 `IatHookSlot`

`IIatHookSlot` 在 `IHookSlot` 上增加 IAT identity 和解析结果：

| 成员 | 作用 |
| --- | --- |
| `GetIatModuleName()` | 要搜索导入表的目标模块；空字符串表示主程序 |
| `GetIatDllName()` | 被导入 DLL 名称 |
| `GetIatSymbol()` | 导入符号名称 |
| `GetIatSlotAddrs()` | 注册后解析出的全部 `void**` IAT 槽 |
| `SetResolvedIat(...)` | 由 `ChainHookManager` 注册时调用，插件不得主动调用 |

`IatHookSlot<FuncPtr, ForceOverride>` 的构造形式：

```cpp
inline static HookTool::IatHookSlot g_iatSlot {
    nullptr,             // target 在注册时由管理器解析
    "user32.dll",        // 被导入 DLL
    "GetClientRect",     // 导入符号
    &MyIatHookFunction
};
```

字段：

- `target`：解析后的真实函数地址，注册前为空；
- `hook`：IAT Hook 函数；
- `trampoline`：同一 IAT identity 的下一节点或真实函数；
- `original`：真实函数地址，不随 Inline trampoline 变化；
- `m_moduleName` / `m_dllName` / `m_symbol`：identity 字符串副本；
- `m_iatSlotAddrs`：本次解析命中的全部 IAT 槽。

Hook 函数签名必须与目标函数物理 ABI 完全一致。x86 下要明确 `__cdecl`、`__stdcall`、`__thiscall` 等调用约定；大对象/非平凡返回值可能需要正确的 `ForceOverride` 或专用 ABI 包装。不要用 `reinterpret_cast` 绕过签名不匹配，也不要把 C++ 成员函数直接冒充普通函数。

### 5.7 推荐的分组注册方式

多个槽应通过 `ClassHookAutoInitializer` 分组，由 `ClassHookInitManager::InitHookGroup()` 统一提交。这样可以避免每个槽各自开启事务，并让 Hook 组与 RemoteClass 初始化依赖绑定。

```cpp
class MyHookEntry
    : public HookTool::ClassHookAutoInitializer<MyHookEntry> {
public:
    static int __cdecl MyHookFunction(int value) {
        return g_hookSlot.CallTrampoline(value);
    }

    inline static HookTool::FunctionPtrItem<decltype(&MyHookFunction)> g_target{};
    inline static HookTool::HookSlot g_hookSlot{&g_target, &MyHookFunction};

    inline static bool m_isClassHookRegistered = []() {
        using Resource = HookTool::ClassHookResource<MyHookEntry>;
        Resource::m_hookGroupName = "MyPluginHooks";
        Resource::m_groupHooks = {&g_hookSlot};
        return true;
    }();
};

// Start 阶段，且 RemoteClass 目标函数地址已经就绪后：
HookTool::ClassHookInitManager::Instance().InitHookGroup("MyPluginHooks");
```

`ClassHookResource<Derived>` 提供 `m_hookGroupName`、`m_groupHooks`、`m_isClassHooked`。`ClassHookAutoInitializer` 当前最多允许一个非 Hook 基类，并要求该基类对应的 `RemoteClassInitResource<Base>::m_isClassInitialized` 已完成。Hook 组初始化本身会开启/结束事务。

分组辅助是一次性设计：`m_isClassHooked` 置位后不会由 `UnregisterInlineSlot` / `UnregisterIatSlot` 自动复位，也没有“卸载整个 Hook 组”的公共接口。需要运行中反复启用/禁用 Hook 的插件，应直接管理各槽的注册状态，并自行从 `ClassHookResource::m_groupHooks` 注销已注册槽；不要依赖重复调用 `InitHookGroup` 完成重装。

## 6. RemoteClass 初始化辅助

`RExtCore/HookTool/remote_class_init.h` 是可选辅助头文件，不是实现 Hook 的强制入口。它适合把 RVA、导出符号、虚表和 Hook 槽的初始化组合成可分组、可检查依赖的静态声明；目标函数未定义时也可以继续使用 `HookSlot` 和手工初始化 `FunctionPtrItem`。

### 6.1 RemoteClass 声明

一个最小的 RVA 初始化包装类：

```cpp
class MyRemoteClass
    : public HookTool::RemoteClassAutoInitializer<MyRemoteClass> {
public:
    static int __cdecl MyFunction(int value) {
        return HookTool::INVOKE_REMOTE_STATIC(
            g_function, MyFunction, value);
    }

    inline static HookTool::FunctionPtrItem<decltype(&MyFunction)> g_function = nullptr;

    inline static bool m_isClassInitResourceRegistered = []() {
        using Resource = HookTool::RemoteClassInitResource<MyRemoteClass>;
        Resource::m_isClassInitialized = false;
        Resource::m_moduleName = nullptr; // nullptr / 空字符串 = 主程序
        Resource::m_importRVA = {
            { MY_GAME_BUILD_RVA, &g_function },
        };
        Resource::m_isClassRegistered = true;
        return true;
    }();
};
```

`RemoteClassInitResource<Derived>` 字段：

| 字段 | 作用 |
| --- | --- |
| `m_moduleName` | 目标模块名；空表示主程序 |
| `m_importSymbol` | 通过 `GetSymbolProc` 初始化的导出符号列表 |
| `m_importRVA` | 通过模块基址 + RVA 初始化的函数地址列表 |
| `m_importVTable` | 先取得 vtable 基址，再按字节偏移取得虚函数地址 |
| `m_isClassRegistered` | 标记该类已经声明初始化资源 |
| `m_isClassInitialized` | 初始化完成标志；未声明资源的类默认视为已初始化 |

两个可选头文件级管理器的常用接口：

| 类 | 接口 | 作用 |
| --- | --- | --- |
| `RemoteClassInitManager` | `Instance()` | 取得当前 DLL 内的辅助初始化管理器 |
| `RemoteClassInitManager` | `InitModuleClass(name)` | 执行指定模块的 RemoteClass 初始化；`nullptr` 表示主程序 |
| `RemoteClassInitManager` | `InitAll()` | 执行当前 DLL 已登记的全部 RemoteClass 初始化 |
| `ClassHookInitManager` | `Instance()` | 取得当前 DLL 内的 Hook 组管理器 |
| `ClassHookInitManager` | `InitHookGroup(name)` | 批量注册指定组内的 Inline/IAT 槽 |
| `ClassHookInitManager` | `InitAll()` | 批量注册当前 DLL 的所有 Hook 组 |

`RemoteClassAutoInitializer<Derived, Bases...>` 会先检查 `Bases...` 的初始化状态，再初始化当前类的符号、RVA 和 vtable 条目。插件可在 `Start` 阶段调用：

```cpp
auto& remote = HookTool::RemoteClassInitManager::Instance();
if (!remote.InitModuleClass("OgreMain.dll")) {
    return false;
}
if (!remote.InitModuleClass(nullptr)) { // 主程序
    return false;
}
```

`InitModuleClass(name)` 只执行模块名精确匹配的任务；`nullptr` 匹配 `m_moduleName == nullptr` 或空字符串。插件需要时也可使用 `InitAll()`，但大型插件应优先按模块初始化，减少不必要的解析。

### 6.2 RemoteClass 与 Hook 的依赖顺序

通常顺序是：

1. 完成插件自身配置和模块地址解析；
2. 执行 `RemoteClassInitManager::InitModuleClass(...)`，填充目标函数指针；
3. 执行 `ClassHookInitManager::InitHookGroup(...)`，注册 Hook 槽；
4. 只有 Hook 组成功后才启动依赖这些 Hook 的业务逻辑。

`ClassHookAutoInitializer<Derived, Base>` 只检查 `Base` 的 RemoteClass 初始化，不会替插件完成 `InitModuleClass`。如果 Hook 槽的 `FunctionPtrItem` 仍为空，`RegisterInlineSlot` 会失败；IAT 槽则可以由管理器自行解析导入表。

### 6.3 可选远程调用宏

`remote_function_type.h` 还提供：

- `INVOKE_REMOTE_VIRTUAL(vtableOffset, FuncName, ...)`：通过 vtable 偏移调用虚函数；
- `INVOKE_REMOTE_MEMBER(AddressOrItem, FuncName, ...)`：调用指定成员函数，自动传入 `this`；
- `INVOKE_REMOTE_STATIC(AddressOrItem, FuncName, ...)`：调用静态/全局目标函数；
- `INVOKE_REMOTE_SIGNATURE(AddressOrItem, Signature, ...)`：使用显式签名调用。

这些宏依赖正确的物理调用约定和返回 ABI。只有在 `AbiAligner` 已验证目标布局、函数签名和 x86 调用约定后才能使用；升级游戏构建或更改 RVA 必须重新验证。


## 7. Overlay 开发

### 7.1 由 RExtCore 持有唯一 ImGui 上下文

所有 Overlay 绘制都在游戏主线程的 DX9 Present 或 OpenGL SwapBuffers 路径中执行。插件不得：

- 调用 `ImGui::CreateContext` / `DestroyContext`；
- 初始化任何 ImGui backend；
- 调用 `ImGui_ImplWin32_NewFrame`、`ImGui_ImplDX9_NewFrame`、`ImGui_ImplOpenGL3_NewFrame`；
- 调用 `ImGui::NewFrame`、`ImGui::Render`；
- 自行 hook `Present`、`SwapBuffers` 或游戏窗口过程；
- 修改 `io.IniFilename`、`io.DisplaySize` 或 backend 的窗口状态。

绘制回调必须使用传入的 `ImGuiContext*`。不要长期保存 context 给其他线程，也不要在回调外直接访问 ImGui 全局状态。

### 7.2 字体和样式初始化

插件字体应在 `RegisterImGuiInitCallback` 中、当前 context 第一次 `NewFrame` 前添加。回调只在首次初始化时运行一次；如果 ImGui 已经完成初始化，再注册会返回 `false`。因此插件必须在首次 Overlay 帧之前完成注册。

```cpp
static std::filesystem::path g_fontPath;
static ImFont* g_pluginFont = nullptr;

void __stdcall OnImGuiInit(ImGuiContext* context, void* userData) {
    (void)userData;
    ImGui::SetCurrentContext(context);

    ImGuiIO& io = ImGui::GetIO();
    g_pluginFont = io.Fonts->AddFontFromFileTTF(
        g_fontPath.u8string().c_str(),
        18.0f,
        nullptr,
        io.Fonts->GetGlyphRangesChineseSimplifiedCommon());

    ImGui::GetStyle().WindowRounding = 6.0f;
}
```

规则：

- 字体文件路径由插件自己解析，并保证在回调执行时有效；
- `AddFontFromFileTTF` 失败时 `g_pluginFont` 可能为空，应回退到 RExtCore 默认字体；
- 插件不调用 `io.Fonts->Build()`；由 RExtCore 的 backend/首帧流程负责 atlas 构建；
- 在绘制中使用 `ImGui::PushFont(g_pluginFont)` / `ImGui::PopFont()` 成对切换字体；
- 插件自定义 style 应 Push/Pop 平衡，或只设置本窗口局部样式；
- 不要把 ImGui 对象、`std::function` 捕获对象或字体资源放到可能先卸载的 DLL 内存中。

### 7.3 注册普通 UI

```cpp
static uint32_t g_drawHandle = 0;

void DrawMyOverlay(ImGuiContext* context) {
    ImGui::SetCurrentContext(context);

    if (g_pluginFont) {
        ImGui::PushFont(g_pluginFont);
    }

    ImGui::SetNextWindowPos(ImVec2(40.0f, 120.0f), ImGuiCond_FirstUseEver);
    ImGui::Begin(u8"My Plugin", nullptr, ImGuiWindowFlags_AlwaysAutoResize);
    ImGui::TextUnformatted(u8"Hello");
    ImGui::End();

    if (g_pluginFont) {
        ImGui::PopFont();
    }
}

bool RegisterOverlay() {
    auto* overlay = Overlay::GetOverlayManagerInstance();

    if (!overlay->RegisterImGuiInitCallback(&OnImGuiInit, nullptr)) {
        return false;
    }

    return overlay->RegisterUIDrawCallback(
        &DrawMyOverlay,
        Overlay::UIFlags::None,
        g_drawHandle);
}
```

`RegisterUIDrawCallback` 的语义：

- 可在任意线程调用，注册任务在 Overlay 下一帧冲刷后生效；
- 回调顺序等于成功注册顺序；
- 每个注册获得稳定、不复用的 `uint32_t` handle；
- 注销延迟生效，不能假设调用返回后当前帧立即停止回调；
- `UIFlags::Interactive` 表示注册时就需要键鼠交互；
- 普通展示窗口使用 `UIFlags::None`。

窗口位置需要自行确定，不要依赖其他插件最后设置的 ImGui 光标或窗口栈状态。需要保存位置时继续使用窗口内部状态；RExtCore 负责 `rextcore_imgui.ini` 的路径和持久化。

### 7.4 动态管理 Interactive 状态

插件应自己判断其 UI 何时可操作。例如窗口平时只读，打开编辑模式时切换 Interactive：

```cpp
overlay->SetUIDrawCallbackInteractive(g_drawHandle, editMode);
```

该调用可在任意线程执行，并在下一帧生效。不得把 Interactive 永久设为 `true` 来“顺便获得鼠标”，否则游戏输入会一直被抑制。OverlayManager 会汇总内置配置窗口和所有 Interactive UI，InputManager 据此统一处理 OIS 输入抑制与系统光标，不需要插件调用 `ShowCursor`。

### 7.5 注册 Config 页

Config 页只负责绘制页签内容。RExtCore 已创建外层窗口、页签、滚动区域和标题，插件不得再调用 `Begin` / `End` 包住整个页面。

```cpp
static uint32_t g_configPageHandle = 0;

void DrawMyConfigPage(ImGuiContext* context) {
    ImGui::SetCurrentContext(context);

    auto* config = Config::GetConfigManagerInstance();
    const bool oldValue = config->ReadBool(
        g_configHandle, {u8"General", u8"Enabled"}, true);
    bool value = oldValue;
    if (ImGui::Checkbox(u8"Enabled", &value) && value != oldValue) {
        config->WriteBool(g_configHandle, {u8"General", u8"Enabled"}, value);
    }
}

void RegisterConfigUi() {
    Overlay::ConfigPage page;
    page.title = u8"My Plugin"; // OverlayManager 保存 std::string 副本
    page.drawFn = &DrawMyConfigPage;
    page.configFile = g_configHandle;

    Overlay::GetOverlayManagerInstance()->RegisterConfigPage(
        page, g_configPageHandle);
}
```

`ConfigPage::title` 在注册时复制，调用方可在函数返回后释放原字符串。Config 页的持久化仍由插件调用 ConfigManager 完成，RExtCore 不会猜测控件与 YAML 键的映射。

### 7.6 文本输入、IME 与语言

标准 ImGui `InputText` 在 Interactive 状态下由 RExtCore 的窗口消息链处理。需要 TSF/TextStore 协同的插件可以注册文本输入状态回调：

```cpp
void __stdcall OnOverlayTextInput(bool wantsTextInput, void* userData) {
    // 切换插件的平台 IME 接管状态；不得在此阻塞。
}
```

当系统输入服务只能提交最终 UTF-16 文本时，可在上述回调的 `wantsTextInput == true` 生命周期内调用：

```cpp
overlay->AddTextInputCharactersUTF16(text, length);
```

该接口必须在游戏主线程、当前 Overlay 文本输入过程中调用。普通插件优先使用 ImGui 自带的 `InputText` 和 RExtCore 默认 IME 路径。

Overlay 推荐语言通过以下接口获取和订阅：

```cpp
const char* localeTag = overlay->GetCurrentLocaleTag(); // "en" 或 "zh-CN"
```

`RegisterLocaleChangedCallback` 注册成功后会先收到当前语言一次，之后仅在用户实际切换并保存成功时通知。回调在游戏主线程执行，`localeTagUtf8` 在进程生命周期内有效。推荐在回调中一次性重建插件的 `std::string` 文本表，避免每帧比较字符串。

### 7.7 跨线程绘制控制

`PostDrawTask` 是“任意线程 -> 游戏主线程 Overlay 帧”的一次性控制命令通道。任务在 `NewFrame` 后、普通绘制回调前执行，适合刷新 UI 缓存、提交一次性 UI 状态变化。

它不是业务数据反向通道，也不替代插件自己的业务同步。任务中不要阻塞、等待游戏线程或执行长耗时操作。子插件业务线程持续发布数据时，应自行使用范围明确的数据队列或三缓冲。

## 8. ConfigManager

每个插件应使用自己的 YAML，例如 `RExtPlugins/config/EnhancedUX/enhanced_ux.yaml`。ConfigManager 支持多文件、共享路径引用计数、缺失文件自动创建和注释尽量保留的定点写回，适合作为插件默认配置入口。

```cpp
Config::ConfigFileHandle g_configHandle = 0;

bool InitConfig() {
    std::filesystem::path modulePath;
    if (!HookTool::GetModuleFilePath(
            reinterpret_cast<uintptr_t>(&RextPlugin_Start), modulePath)) {
        return false;
    }

    const std::filesystem::path pluginDir = modulePath.parent_path();
    const std::filesystem::path configDir =
        pluginDir.parent_path().parent_path() / u8"config" / pluginDir.filename();

    g_configHandle = Config::GetConfigManagerInstance()->RegisterConfigFile(
        configDir / u8"enhanced_ux.yaml");
    if (g_configHandle == 0) {
        return false;
    }

    bool enabled = Config::GetConfigManagerInstance()->ReadBool(
        g_configHandle, {u8"General", u8"Enabled"}, true);
    (void)enabled;
    return true;
}
```

`RegisterConfigFile` 在文件或父目录缺失时会自动创建。读取不存在或类型不匹配的键会返回调用方传入的默认值。写回示例：

```cpp
auto* config = Config::GetConfigManagerInstance();
config->WriteString(
    g_configHandle,
    {u8"Overlay", u8"Font"},
    u8"msyh.ttc");
config->WriteFloat(
    g_configHandle,
    {u8"Overlay", u8"Opacity"},
    0.85f);
```

写回规则：

- 标量定点编辑会保留文件原有注释、空行和 CRLF；
- 列表写回会保留键上方注释，但列表内部注释不保证保留；
- flow map、类型不匹配等无法安全定位的结构会返回 `false`，不会强行重写文件；
- 所有字符串按 UTF-8 解释，路径优先使用 `std::filesystem::path`；
- 返回 `false` 表示磁盘写入或写后校验失败，UI 应保留原值或显示错误；
- 同一路径重复注册共享 handle 和引用计数，最终由每个持有者分别注销。

配置变更订阅：

```cpp
uint32_t g_configChangedHandle = 0;

config->RegisterConfigChangedCallback(
    g_configHandle,
    [](Config::ConfigFileHandle handle, const std::vector<std::string>& keys) {
        // 游戏主线程；按 keys 更新插件运行状态。
    },
    g_configChangedHandle);
```

回调只在 RExtCore 游戏主循环调用 `FlushPendingCallbacks()` 后执行。插件不需要自己启动冲刷循环；测试工程可以手动冲刷。注销使用 `UnregisterConfigChangedCallback(g_configChangedHandle)`。

升级规则：

- 每个新增字段都必须在代码中提供合理默认值；
- 工具箱不负责把新字段自动补到所有旧用户配置；
- 不要因为缺键就覆盖整份用户 YAML；
- `payload/config/` 只提供首次安装的默认文件，用户修改后的配置不参与运行期完整性校验；
- 不在 Manifest 中声明的运行时新配置文件可以在首次使用时由插件和 ConfigManager 创建。

## 9. InputManager

InputManager 是 RExtCore 唯一的 OIS 键鼠策略入口。插件不得再 hook OIS、系统鼠标计数或游戏原始键处理来实现 Overlay 输入抑制。

### 9.1 观察按键

```cpp
uint32_t g_keyHandle = 0;

void __stdcall OnKeyEvent(const Input::KeyEvent& event, void* userData) {
    if (event.action == Input::KeyAction::Pressed &&
        event.key == ImGuiKey_F5) {
        // 只观察，不得阻塞本次输入。
    }
}

Input::GetInputManagerInstance()->RegisterKeyEventCallback(
    &OnKeyEvent, nullptr, g_keyHandle);
```

- 观察回调是纯观察，不允许修改本次输入是否进入游戏；
- 回调在游戏主线程的 OIS 输入回调内同步执行，不得阻塞或做重活；
- `ImGuiKey` 是统一键位表示，`nativeOisKey` 仅用于诊断；
- 注册/注销可来自任意线程，由 RExtCore 游戏主循环冲刷；
- 注销使用 `UnregisterKeyEventCallback(handle)`。

### 9.2 临时捕获游戏输入

插件自己的模态 UI 或快捷键编辑状态需要阻止 OIS 输入进入游戏时，使用独立 capture：

```cpp
uint32_t g_captureHandle = 0;
Input::GetInputManagerInstance()->AcquireGameInputCapture(
    Input::InputDeviceFlags::Keyboard | Input::InputDeviceFlags::Mouse,
    g_captureHandle);

// 状态结束时必须释放，重复 Stop 前先判断 handle != 0。
Input::GetInputManagerInstance()->ReleaseGameInputCapture(g_captureHandle);
```

为避免 handle 泄漏，建议在插件内封装 RAII 对象，并让析构调用 release。

`AcquireGameInputCapture` 只控制 OIS 游戏输入，不接管 WndProc，也不会自动显示系统光标。Overlay Interactive 是 InputManager 的独立内置来源；配置窗口或 Interactive UI 打开时，不需要插件重复 capture。`SendGameKeyEvent` 只允许游戏主线程调用，普通插件不应使用它绕过输入策略。

## 10. EventManager 与窗口消息

### 10.1 游戏生命周期回调

```cpp
auto* events = Event::GetEventManagerInstance();
events->RegisterLoopCallback([]() {
    // 每个游戏主循环帧执行。
});
events->RegisterStartLoopCallback([]() {
    // 主循环启动前执行一次。
});
events->RegisterEndLoopCallback([]() {
    // 主循环退出时执行一次。
});
```

这些注册接口通过任务队列提交，当前没有对应的注销句柄。每帧回调必须简短；不要在回调内阻塞等待另一个线程。插件若需要运行中停用逻辑，应使用自己的状态开关，不能依赖卸载 DLL。

### 10.2 任意线程回到游戏主线程

```cpp
Event::GetEventManagerInstance()->PostMainThreadTask([]() {
    // 在游戏主线程执行，不得同步等待本任务完成。
});
```

该接口适合一次性操作投递，不代表一个通用双向消息总线。持续数据同步仍由插件按业务选择合适的数据结构。

### 10.3 窗口消息处理器

```cpp
static LRESULT __stdcall OnMyWindowMessage(
    HWND hwnd, UINT msg, WPARAM wParam, LPARAM lParam, bool& handled) {
    if (msg == WM_APP + 100) {
        handled = true;
        return 0;
    }
    return 0;
}

Event::GetEventManagerInstance()->RegisterWindowMessageHandleFunction(
    &OnMyWindowMessage,
    Event::EventManager::kWindowMessagePriorityDefault);
```

处理器按无符号 `uint32_t` 优先级升序执行，数值越小越早；相同优先级保持注册顺序。处理器设置 `handled=true` 后，后续处理器和原始窗口过程不再执行，其返回值成为 WndProc 结果。

OverlayManager 和 InputManager 已注册自己的内置处理器。插件只处理自己的私有消息，不要重复翻译鼠标、键盘、IME 或光标消息；确需跨过内置输入层时，才使用 `kWindowMessagePriorityPreInput` 等锚点。窗口消息注册当前同样没有注销句柄，回调对象必须保持进程生命周期有效。

## 11. 渲染窗口尺寸

插件不得自行调用被 hook 的 `GetClientRect` 反查原始函数，也不得自行维护“渲染分辨率”和“真实窗口客户区”两套坐标。

RExtCore 统一提供 `RenderWindowFrameCache`：

```cpp
RenderWindowHook::Win32Window::RenderWindowFrameCache g_windowCache;

void BeginPluginFrame() {
    g_windowCache.ResetFrame();
}

RECT renderRect{};
if (g_windowCache.GetRenderClientRect(&renderRect)) {
    const int renderWidth = renderRect.right - renderRect.left;
    const int renderHeight = renderRect.bottom - renderRect.top;
    (void)renderWidth;
    (void)renderHeight;
}

float scaleX = 1.0f;
float scaleY = 1.0f;
g_windowCache.GetRenderToClientScale(&scaleX, &scaleY);
```

语义：

- `GetRenderClientRect` 返回 Overlay/游戏逻辑使用的固定渲染分辨率；
- `GetRenderToClientScale` 返回真实客户区与固定渲染分辨率之间的比例；
- `GetGameHwnd` 返回当前游戏窗口句柄；
- 同一帧内重复查询只使用该 `FrameCache` 第一次取得的 seqlock 快照；
- 在一个明确的主循环/业务帧入口调用 `ResetFrame()`，不要每次查询都重置；
- 一个 `RenderWindowFrameCache` 实例只能由一个线程使用；插件自有线程必须创建自己的实例；
- 插件模块负责 `new` / `delete` 该实例，生命周期应覆盖使用它的线程；
- 插件的 Overlay ImGui 鼠标交互由 RExtCore 完成坐标处理和输入抑制，不需要再次手工乘除坐标缩放。

真实 ClientRect、Hook 原函数查询和状态发布均属于 RenderWindowHook 内部。插件只读取渲染快照，不直接发布状态。

> 说明：`render_window_state.h` 文件头仍保留较早的 DRAFT 注释，但对应 `.cpp` 已加入当前 RExtCore 工程。发布 SDK 前应同步清理这条注释，并冻结该 ABI。

## 12. 快捷键工具

快捷键统一使用 `ImGuiKeyChord`，字符串解析使用 RExtCore 导出工具，不要另写按键名称表。

```cpp
ImGuiKeyChord chord = ImGuiKey_None;
if (!Overlay::ParseHotkeyString(u8"Ctrl+Shift+F12", chord)) {
    return false;
}

char text[128]{};
if (!Overlay::FormatHotkeyString(chord, text, sizeof(text))) {
    return false;
}
```

可用的导出接口位于 `Overlay/overlay_hotkey.h`：

| 接口 | 用途 |
| --- | --- |
| `ParseHotkeyString` | UTF-8 字符串 -> `ImGuiKeyChord` |
| `FormatHotkeyString` | chord -> 稳定 UTF-8 字符串 |
| `Win32KeyEventToImGuiKey` | Win32 键盘事件 -> `ImGuiKey` |
| `Win32KeyEventToImGuiKeyChord` | Win32 键盘事件 -> 主键 + 通用修饰位 |
| `MatchesHotkeyMessage` | 精确匹配 `WM_KEYDOWN` / `WM_SYSKEYDOWN`，忽略自动重复 |
| `ImGuiKeyToWin32VirtualKey` | `ImGuiKey` -> VK + extended 标志 |

字符串格式遵循 ImGui 的 `GKeyNames` 命名，例如 `Ctrl+Alt+F5`、`Shift+PageUp`。键名匹配忽略大小写、空格、下划线和连字符；只允许一个非修饰主键。Alt 组合的捕获仍需经过 `WM_SYSKEYDOWN`，否则在 Win32 默认流程中可能收不到。

## 13. 版本、兼容性与失败策略

### 13.1 子插件只关心两种版本

| 字段 | 含义 | 谁校验 |
| --- | --- | --- |
| `version` | 产品 SemVer，用于展示、更新和子插件依赖 | 工具箱 |
| `rextcoreAbi` | RExtCore 二进制接口编号 | 工具箱预检 + RExtCore 运行期精确比较 |

不要从 DLL `VERSIONINFO` 推导兼容性，也不要在源码里另存一份版本号作为事实源。安装后的 Manifest 才是唯一来源。

子插件对游戏只记录 `originalInfo.rwr_game.exe.originalExeSha256`。RExtCore 加载时要求它与 Core Manifest 相同。子插件不计算、不保存修改后 EXE 指纹，也不处理 `.rsrc` 节区剔除规则。

### 13.2 当前兼容检查的过渡状态

当前 `RExtCore/rext_core.cpp` 仍保留面向旧版本的 `HookTool::IsGameCompatible()` 检查。它不属于新的子插件协议，也不能代替目标加载器的以下检查：

1. 当前修改后 EXE 的 `patchedSectionFingerprint`；
2. 子插件 `rextcoreAbi` 精确相等；
3. 子插件 `originalExeSha256` 与 Core Manifest 相等。

在新加载器落地时，应由 RExtCore 集中完成这些检查。子插件不要复制游戏 Patch 检查逻辑；现有插件中的旧 `IsGameCompatible()` 调用应在迁移时清理。

### 13.3 fail-fast

目标运行期不尝试跳过坏插件或回滚加载顺序。Manifest 缺失、入口 DLL 加载失败、必需导出缺失、ABI 或原版 SHA 不匹配时，RExtCore 应记录明确错误并终止进程。插件自己的不可恢复初始化错误也应遵循同一原则，避免以半初始化状态继续运行。

## 14. 接口速查

| 头文件 | 入口 | 用途 |
| --- | --- | --- |
| `RExtCore/rext_core.h` | `REXT_API`、`GetEventManagerInstance` | 基础导出宏和事件管理器 |
| `RExtCore/Overlay/overlay_manager.h` | `GetOverlayManagerInstance` | UI、Config 页、字体、IME 状态、语言和绘制命令 |
| `RExtCore/Overlay/overlay_hotkey.h` | `ParseHotkeyString` 等 | 字符串与 ImGui/Win32 键位转换 |
| `RExtCore/Config/config_manager.h` | `GetConfigManagerInstance` | 多 YAML 注册、读取、定点写回和变更通知 |
| `RExtCore/Input/input_manager.h` | `GetInputManagerInstance` | OIS 键鼠观察、游戏输入 capture 和按键状态 |
| `RExtCore/Event/event_hooks.h` | `GetEventManagerInstance` | 生命周期回调、主线程任务和 WndProc 链 |
| `RExtCore/RenderWindowHook/Win32Window/render_window_state.h` | `RenderWindowFrameCache` | 渲染分辨率、真实客户区缩放和窗口句柄 |
| `RExtCore/HookTool/module_utils.h` | `GetModuleFilePath` | 获取当前 DLL 或主程序的 UTF-8 文件路径 |
| `RExtCore/HookTool/chain_hook_manager.h` | `GetChainHookManagerInstance` | Inline/IAT Hook 事务、注销和 original 句柄 |
| `RExtCore/HookTool/remote_function_type.h` | `IHookSlot` / `HookSlot` / `IIatHookSlot` / `IatHookSlot` | Hook 槽和远程函数调用包装 |
| `RExtCore/HookTool/remote_class_init.h` | `RemoteClassInitManager` / `ClassHookInitManager` | 可选的 RVA/符号/vtable 与 Hook 组初始化辅助 |
| `Common/Utils/i18n.h` | `Common::I18n::TextManager` | 可选的源码级中英文文本表工具，不跨 DLL 暴露 ABI |

OverlayManager 当前仍导出 `GetImGuiContext()` 作为兼容入口；新的绘制代码应优先通过回调参数取得 context。不要把它缓存给业务线程，也不要在任意时刻主动调用与 ImGui 帧相关的函数。若后续移除该接口，按回调方式编写的插件不需要调整。

### 14.1 导出面清单

| 模块 | 可调用接口 | 说明 |
| --- | --- | --- |
| Hook | `GetChainHookManagerInstance` | 获取 RExtCore 唯一 `ChainHookManager` |
| Hook | `StartTransaction` / `EndTransaction` | 开始/结束 Hook 事务；必须配对，最外层结束才提交 |
| Hook | `RegisterInlineSlot` / `UnregisterInlineSlot` | 注册/注销 Inline Hook 槽 |
| Hook | `RegisterIatSlot` / `UnregisterIatSlot` | 注册/注销 IAT Hook 槽，自动解析导入槽 |
| Hook | `QueryOriginalFunction` | 返回 `OriginalFunctionHandle`；通过其 `Get` / `IsHooked` 安全查询当前 original |
| Overlay | `GetImGuiContext` | 兼容接口，不推荐新代码使用 |
| Overlay | `RegisterImGuiInitCallback` | 首次 `NewFrame` 前初始化字体/样式 |
| Overlay | `RegisterUIDrawCallback` / `UnregisterUIDrawCallback` | 普通 UI 注册与注销 |
| Overlay | `SetUIDrawCallbackInteractive` | 动态切换某个 UI 是否接收键鼠 |
| Overlay | `RegisterConfigPage` / `UnregisterConfigPage` | Config 页注册与注销 |
| Overlay | `RegisterOverlayTextInputCallback` / `UnregisterOverlayTextInputCallback` | Overlay 文本输入接管状态 |
| Overlay | `AddTextInputCharactersUTF16` | TSF/TextStore 最终文本提交 |
| Overlay | `SetImGuiIniPath` | 宿主配置 ini 路径；插件不得改 |
| Overlay | `SetConfigWindowVisible` / `IsConfigWindowVisible` | 插件主动打开或查询配置窗口 |
| Overlay | `GetCurrentLocaleTag` | 查询 Overlay 推荐语言 |
| Overlay | `RegisterLocaleChangedCallback` / `UnregisterLocaleChangedCallback` | 订阅语言变化 |
| Overlay | `PostDrawTask` | 任意线程向下一帧 Overlay 投递一次性控制任务 |
| Overlay | `IsUIInteractive` | 查询全局 Overlay 交互状态 |
| Config | `RegisterConfigFile` / `UnregisterConfigFile` | 注册或释放独立 YAML |
| Config | `ReadString` / `ReadStringList` / `ReadInt` / `ReadBool` / `ReadFloat` | 带默认值的读取 |
| Config | `WriteString` / `WriteStringList` / `WriteInt` / `WriteFloat` / `WriteBool` | 定点写回 |
| Config | `Reload` | 从磁盘重读并广播整文件变化 |
| Config | `RegisterConfigChangedCallback` / `UnregisterConfigChangedCallback` | 主线程变更通知 |
| Input | `RegisterKeyEventCallback` / `UnregisterKeyEventCallback` | 只读按键观察 |
| Input | `AcquireGameInputCapture` / `ReleaseGameInputCapture` | 临时阻止 OIS 游戏输入 |
| Input | `IsGameInputCaptured` / `QueryRuntimeState` / `IsKeyDown` | 查询 capture、焦点和按键状态 |
| Input | `SendGameKeyEvent` | 仅游戏主线程的受控按键注入 |
| Event | `RegisterLoopCallback` / `RegisterStartLoopCallback` / `RegisterEndLoopCallback` | 主循环生命周期 |
| Event | `RegisterStartSwitchMapCallback` / `RegisterEndSwitchMapCallback` | 切换地图生命周期 |
| Event | `RegisterStartGameDeinitCallback` / `RegisterEndGameDeinitCallback` | 游戏反初始化生命周期 |
| Event | `RegisterLoadLibCallback` | 观察动态库加载 |
| Event | `PostMainThreadTask` | 任意线程向游戏主线程投递一次性任务 |
| Event | `RegisterWindowMessageHandleFunction` | 注册 WndProc 处理器；当前无注销句柄 |
| Event | `InstallWndProcBase` | 宿主安装窗口过程；插件不得调用 |

`IHookSlot`、`HookSlot`、`IIatHookSlot`、`IatHookSlot` 和 `OriginalFunctionHandle` 的查询方法由 `remote_function_type.h` / `chain_hook_manager.h` 以头文件方式提供，不作为独立 DLL 导出符号。插件仍需使用与 RExtCore 完全一致的 SDK 和编译器 ABI；`RemoteClassInitManager`、`ClassHookInitManager` 同样是可选的头文件级辅助层，最终通过导出的 `GetChainHookManagerInstance` 注册 Hook。

Overlay 的 `Start`、`Stop`、`FlushRegistrationQueue`、`FlushDrawTaskQueue`、`RenderFrame`、`OnPresentDX9`、`OnSwapGL`、DX9 reset 入口和窗口消息处理器都属于 RExtCore 内部生命周期，不是插件 API。ConfigManager 的 `Init`、`FlushPendingCallbacks` 以及 EventManager 的 `Flush*` / `Run*` 也由宿主驱动，插件不应抢占这些调用点。

### 14.2 线程约定

| 操作 | 执行线程 / 生效时机 |
| --- | --- |
| Overlay 绘制、Config 页、ImGui 初始化回调 | 游戏主线程渲染帧 |
| Overlay / Input 注册与注销 | 任意线程提交，游戏主线程下一帧冲刷 |
| Config 变更回调、语言变更回调 | 游戏主线程 |
| EventManager 生命周期回调 | 对应游戏事件所在主线程 |
| `PostMainThreadTask` / `PostDrawTask` | 任意线程投递，之后在游戏主线程执行 |
| KeyEventObserver | 游戏主线程的 OIS 回调内同步执行 |
| `SendGameKeyEvent`、`AddTextInputCharactersUTF16` | 只允许游戏主线程 |
| `RenderWindowFrameCache` | 一实例一线程，无内部锁 |
| `ChainHookManager` 注册/注销和 RemoteClass 初始化 | 建议在插件 Start/主线程完成；Hook 回调线程跟随原函数调用线程 |

## 15. 发布前检查清单

- [ ] 只发布 Win32 Release、MSVC v143、C++17、`/MT` 二进制；
- [ ] 使用与 RExtCore 完全一致的 ImGui 头文件、`imconfig.h` 和 RExtCore SDK；
- [ ] 链接 `RExtCore.lib`，没有编译额外的 ImGui 或 backend 源码；
- [ ] `RextPlugin_Start` / `RextPlugin_Stop` 已导出；过渡期同时验证 `dllStartPlugin` / `dllStopPlugin`；
- [ ] Start/Stop 幂等，Stop 按逆序注销所有 handle；
- [ ] 没有在 `DllMain` 中执行重初始化和线程创建；
- [ ] 普通 UI 默认非 Interactive，只有确实需要操作时才切换为 Interactive；
- [ ] 字体只在 `RegisterImGuiInitCallback` 中注册，未自行 Build atlas；
- [ ] 配置页没有外层 `Begin` / `End`，所有 Push 均有对应 Pop；
- [ ] 每个新增配置项都有缺省值，写回失败有日志且不破坏原文件；
- [ ] 不自行 hook OIS、WndProc、Present、SwapBuffers 或 `GetClientRect`；
- [ ] 所有 Hook 都通过 `ChainHookManager` 注册，槽对象生命周期覆盖直到成功注销或进程退出；
- [ ] `StartTransaction` / `EndTransaction` 严格配对，失败注册已回滚；
- [ ] Hook 内正常使用 `CallTrampoline`，没有把链中断在 `CallOriginal`；
- [ ] Hook 签名、调用约定和 `ForceOverride` 与目标物理 ABI 一致；
- [ ] RemoteClass RVA/vtable 已在当前游戏构建上验证，`InitModuleClass` 先于 `InitHookGroup`；
- [ ] 多线程数据都有明确所有权，没有让 ImGui context 跨线程使用；
- [ ] `manifest.yaml` 的 `name` 与安装目录一致，`entryDll` 位于 `payload/plugin/`；
- [ ] payload 文件全部列入 `files`，SHA-256 为 64 位小写十六进制；
- [ ] 子插件 Manifest 不包含 `patchInfo` 或修改后游戏 EXE 指纹；
- [ ] 已测试 Overlay 打开/关闭、输入法、鼠标捕获、语言切换、配置持久化和退出清理。

## 16. 当前尚未落地的能力

以下事项完成前，不应把本文的目标协议视为可发布状态：

1. 读取 `RExtPlugins/plugins.yaml` 并按 `enabled` 顺序加载子插件；
2. 读取并校验 `RExtPlugins/SubPlugins/<name>/manifest.yaml`；
3. 计算并比对修改后 EXE 的 `patchedSectionFingerprint`；
4. 调用 `RextPlugin_Start` / `RextPlugin_Stop` 并处理缺失导出；
5. 提供正式的、不再直接依赖仓库源码树结构的子插件 SDK；
6. 为 EventManager 生命周期回调和窗口消息处理器提供可注销句柄，或明确永久禁止热卸载；
7. 冻结 `render_window_state.h` 的发布 ABI 并清理 DRAFT 状态说明。

在这些能力落地前，现有插件仍应以当前 Ogre 加载链和相关 `dllStartPlugin` / `dllStopPlugin` 入口完成实际联调。

## 17. 相关源码

- `vs_project/RExtCore/Overlay/overlay_manager.h`
- `vs_project/RExtCore/Overlay/overlay_hotkey.h`
- `vs_project/RExtCore/Config/config_manager.h`
- `vs_project/RExtCore/Input/input_manager.h`
- `vs_project/RExtCore/Event/event_hooks.h`
- `vs_project/RExtCore/HookTool/chain_hook_manager.h`
- `vs_project/RExtCore/HookTool/remote_function_type.h`
- `vs_project/RExtCore/HookTool/remote_class_init.h`
- `vs_project/RExtCore/RenderWindowHook/Win32Window/render_window_state.h`
- `vs_project/RExtCore/rext_core.cpp`
- `vs_project/IMExt/main.cpp`
- `vs_project/EnhancedUX/main.cpp`
- `vs_project/EnhancedUX/BattleWatch/battle_watch.cpp`
- `vs_project/UTF8Ext/headers/utf8_extension.h`
- `vs_project/UTF8Ext/headers/crt_file_stream_hook.h`




