# RExt 插件分发、安装与加载方案 v0.8

> 状态：评审草案  
> 范围：Workshop、`.rextpkg`、工具箱安装、Manifest、EXE 补丁和 RExtCore 子插件加载  
> 本文只定义方案，不包含业务代码开发。

## 1. 最终简化原则

1. Workshop 只负责下载，安装、启用、排序和卸载全部由工具箱负责。
2. 每个 `.rextpkg`只描述一个逻辑插件和一个引导用关键 DLL。
3. Manifest 使用可注释的 `manifest.yaml`，不再使用 JSON。
4. Ogre 只加载 RExtCore；RExtCore 再根据工具箱生成的启用列表加载子插件。
5. 只有 RExtCore 包可以包含 EXE 补丁；子插件只声明原版游戏 SHA-256。
6. 工具箱完全不包含游戏 RVA、pattern、反汇编或补丁点推导知识。
7. RExtCore 运行时只校验修改后 EXE 的节区指纹、子插件 `rextcoreCompatVersion` 和子插件原版游戏信息。
8. RExtCore 不解析依赖、不排序、不回滚插件加载；错误采用 fail-fast，允许直接终止游戏进程。
9. 不再设计共用安装引擎。包解析、哈希、补丁、备份和事务能力全部属于工具箱。

## 2. 总体架构

```text
Workshop 项目（订阅、下载）
  ├─ RExtCore.rextpkg
  ├─ IMExt.rextpkg
  └─ UTF8Ext.rextpkg
            │
            ▼
工具箱
  ├─ 解析 .rextpkg 和 manifest.yaml
  ├─ 计算原版/修改后 EXE 指纹
  ├─ 处理依赖、冲突和用户指定加载顺序
  ├─ staging、备份、事务和状态库
  ├─ 安装 RExtCore、子插件和默认配置
  └─ 写 RExtPlugins/plugins.yaml
            │
            ▼
修改后的 rwr_game.exe
  └─ RExtPlugins/RExtCore/ogre_init.cfg
       └─ RExtCore
            ├─ 校验当前 EXE SectionFingerprint
            ├─ 按 plugins.yaml 的 enabled 顺序读取子插件
            ├─ 校验 rextcoreCompatVersion
            ├─ 校验子插件 originalInfo
            └─ 加载各插件 manifest 指定的 entryDll
```

职责边界：

- 工具箱负责所有安装期决策，包括依赖、版本、冲突、备份和顺序。
- RExtCore 只负责最小的运行期校验和 DLL 加载。
- 子插件不读取其他插件的 Manifest，不执行依赖检查，也不决定自身加载顺序。

## 3. 包格式

### 3.1 Workshop 项目根目录

```text
<workshop-item>/
  RExtCore.rextpkg
  IMExt.rextpkg
  UTF8Ext.rextpkg
```

可分发包后缀固定为 `.rextpkg`。一个 Workshop 项目可以包含多个包，每个包包含一个逻辑插件。

### 3.2 `.rextpkg`内部结构

```text
manifest.yaml                 # 必需，YAML 格式
preview.png                   # 可选，包根目录预览图
payload/
  plugin/
    <entry DLL>
    <该插件依赖的其他 DLL>
  game_files/
    <需要安装到游戏目录的文件>
  config/
    <该插件的默认配置文件>
```

约定：

- `manifest.yaml`是包内唯一 Manifest。
- 根目录只允许 `manifest.yaml`、一个由 `preview`指定的预览图和 `payload/`。
- `payload/`下只允许 `plugin/`、`game_files/`、`config/`。
- `payload/plugin/`直接存放 DLL，不再创建插件名子目录。
- `payload/plugin/`中只有一个 DLL 被 `entryDll`指定为引导入口，其余文件是该入口的私有运行依赖。
- `payload/config/`直接存放默认配置文件，不再创建插件名子目录。
- `payload/game_files/`保存需要复制到游戏目录的其他文件。
- 所有路径必须是 UTF-8 相对路径，拒绝绝对路径、`..`、盘符、ADS、设备名和大小写碰撞。
- 不允许存在未列入 Manifest `files`的 payload 文件。

包根目录的 `preview`只供工具箱展示，不安装进游戏目录。

## 4. 安装后的目录

```text
<Game>/
  rwr_game.exe
  RExtPlugins/
    RExtCore/
      RExtCore.dll
      manifest.yaml
      ogre_init.cfg
    SubPlugins/
      IMExt/
        IMExt.dll
        <私有 DLL>
        manifest.yaml
      UTF8Ext/
        UTF8Ext.dll
        manifest.yaml
    Configs/
      RExtCore/
        <默认配置>
      IMExt/
        <默认配置>
      UTF8Ext/
        <默认配置>
    Logs/
      RExtCore/
        RExtCore.log
      IMExt/
        IMExt.log
      UTF8Ext/
        UTF8Ext.log
    plugins.yaml
    .rext-manager/
      state.yaml
      journal/
      backups/
      defaults/
      config-backups/
      staging/
      logs/
```

`RExtPlugins/Configs`和 `RExtPlugins/Logs`都按插件 ID 建立一级子目录。`Configs`保存用户配置，`Logs`保存插件运行期日志；两者都不进入 `.rextpkg`载荷，也不参与 Manifest 文件校验。`.rext-manager/logs`只保存工具箱自身日志，不能与插件日志目录混用。

安装映射：

- RExtCore 的 `payload/plugin/*`安装到 `RExtPlugins/RExtCore/`。
- 子插件的 `payload/plugin/*`安装到 `RExtPlugins/SubPlugins/<name>/`。
- 包根目录的 `manifest.yaml`复制到对应插件代码目录中；安装器只允许回填 RExtCore 的 `patchedSectionFingerprint`。
- 任意插件的 `payload/config/*`安装到 `RExtPlugins/Configs/<name>/`。
- 每个插件的运行期日志写到 `RExtPlugins/Logs/<name>/`；日志目录不属于包载荷，也不参与 Manifest 文件校验。
- `payload/game_files/*`安装到 Manifest 指定的游戏相对路径。
- `payload/game_files/*`禁止覆盖 `rwr_game.exe`和安装器管理的控制文件。
- 用户修改后的配置不参与运行期完整性判断，更新时默认不覆盖用户修改。

## 5. 加载器配置

### 5.1 `ogre_init.cfg`

该文件位于 RExtCore 目录内：

```text
RExtPlugins/RExtCore/ogre_init.cfg
```

内容：

```ini
PluginFolder=.\RExtPlugins\RExtCore
Plugin=RExtCore
```

`PluginFolder`按游戏进程工作目录解析，不能假设它相对 `ogre_init.cfg`自身目录解析。修改后的 EXE 直接写入 `.\RExtPlugins\RExtCore\ogre_init.cfg`。当前已确认原 EXE 有足够空间进行定长覆盖，因此不设计追加或插入协议。

`ogre_init.cfg`是工具箱生成的固定控制文件，不属于任何包载荷，也不允许插件通过 `gameFiles`覆盖。

### 5.2 `plugins.yaml`

`plugins.lock.json`被 `RExtPlugins/plugins.yaml`取代。该文件不再具有锁或状态快照语义，只是工具箱生成的加载器配置：

```yaml
# 仅列出需要加载的子插件；顺序就是实际加载顺序。
enabled:
  - UTF8Ext
  - IMExt
```

规则：

- 工具箱是唯一写入者，RExtCore 只读。
- `RExtCore`不写入列表，它由 `ogre_init.cfg`先行加载。
- 列表顺序就是子插件 DLL 的加载顺序。
- 有确定依赖时，工具箱按依赖关系生成顺序。
- 没有依赖约束时，用户可以任意调整顺序，工具箱保留该顺序。
- RExtCore 不再校验依赖闭包、版本范围、循环依赖或列表与依赖图是否一致。

## 6. YAML Manifest

### 6.1 格式约束

- 文件名为 `manifest.yaml`，UTF-8 无 BOM。
- 单文档 YAML，不允许一个文件包含多个 YAML document。
- 允许使用注释。
- 第一版不允许 YAML anchor、alias 或自定义 tag，避免解析差异。
- 重复 key 必须拒绝。
- 产品版本、RExtCore 兼容版本和版本范围必须加引号，例如 `version: "1.2.0"`、`rextcoreCompatVersion: "1.0.0"`。
- `rextcoreCompatVersion`必须严格为 `X.Y.Z`，三个部分都只能是无符号 32 位范围内的非负十进制整数，不允许前导零、预发布后缀、构建元数据、`v`前缀、缺段或额外段。
- v0.8 直接以 `rextcoreCompatVersion` 替代旧的整数 `rextcoreAbi`，不提供旧 Manifest 字段迁移；缺少新字段的 Manifest 必须拒绝。
- SHA-256 值统一写成 64 位小写十六进制字符串；运行时转换为 32 字节比较。
- `schemaVersion`固定为 `1`。

### 6.2 通用字段

```yaml
schemaVersion: 1
kind: core                 # core | plugin
name: RExtCore             # 显示名、唯一 ID、安装目录名
version: "1.0.0"           # 严格 SemVer 2.0.0
rextcoreCompatVersion: "1.0.0"  # 编译所依赖的 RExtCore 兼容基线
entryDll: RExtCore.dll     # 唯一引导 DLL
preview: preview.png       # 可选
description: "插件简介"     # 可选；字符串或 locale 映射
```

`entryDll`必须位于 `payload/plugin/`根层，安装后必须位于插件自己的代码目录中。

#### description 字段

`description`是选填字段，用于向用户提供主插件或子插件的简介。它只作为展示元数据，不参与 `name`、产品版本、`rextcoreCompatVersion`、依赖、冲突或加载顺序判断。新增该选填字段不改变 `schemaVersion: 1`。

解析器必须同时支持以下两种写法：

```yaml
# 模式一：单一字符串。
description: "用于在游戏聊天框中提供输入法支持。"
```

```yaml
# 模式二：按 BCP 47 locale 提供多语言简介。
description:
  zh-CN: "用于在游戏聊天框中提供输入法支持。"
  en: "Provides input method support for the in-game chat box."
```

多语言模式规则：

- key 必须是合法的 BCP 47 locale 字符串，例如 `zh-CN`、`en`、`zh-Hans-CN`；比较时不区分大小写。
- value 必须是非空字符串，不支持嵌套对象、数组、数字或布尔值。
- 工具箱使用当前 Windows 用户 UI 语言的 BCP 47 标签进行匹配。先尝试完整标签，再按 `zh-Hans-CN -> zh-Hans -> zh` 的顺序逐级匹配父级标签；仍无匹配时，使用 YAML 映射中第一个声明的简介。
- 映射顺序具有业务含义，解析器必须保留 YAML 声明顺序，不能按 key 排序后选择默认项。
- `description`缺失、显式写为 `null` 或空字符串时视为没有简介，不作为 Manifest 校验失败条件；多语言映射不能为空，且不能存在仅大小写不同的重复 locale。

### 6.3 RExtCore Manifest

```yaml
schemaVersion: 1
kind: core
name: RExtCore
version: "1.0.0"
rextcoreCompatVersion: "1.0.0"
entryDll: RExtCore.dll
preview: preview.png
description:
  zh-CN: "RExt 插件体系的核心模块，负责游戏环境校验、公共接口和子插件加载。"
  en: "Core module for the RExt plugin ecosystem, providing game validation, shared interfaces, and sub-plugin loading."

# 这里只描述原版游戏。
originalInfo:
  rwr_game.exe:
    originalExeSha256: "<64 位十六进制>"
    gameVersionLabel: "1.98.1"

# 只有 core 允许存在 patchInfo。
patchInfo:
  patchProtocol: 1
  replacements:
    rwr_game.exe:
      # 包内为 null；工具箱应用补丁后必须写入实际值。
      patchedSectionFingerprint: null
      writes:
        - foa: 4461440
          bytes: "<Base64 replacement bytes>"
        - foa: 4461452
          bytes: "<Base64 replacement bytes>"

files:
  plugin:
    - path: payload/plugin/RExtCore.dll
      target: RExtPlugins/RExtCore/RExtCore.dll
      sha256: "<64 位十六进制>"
  gameFiles: []
  config: []
```

### 6.4 子插件 Manifest

```yaml
schemaVersion: 1
kind: plugin
name: EnhancedUX
version: "1.3.0"
rextcoreCompatVersion: "1.0.0"
entryDll: EnhancedUX.dll
preview: preview.png
description: "为游戏提供增强界面和实用工具。"

# 子插件唯一可靠的原版游戏信息是完整 EXE SHA-256。
originalInfo:
  rwr_game.exe:
    originalExeSha256: "<64 位十六进制>"

# 仅供工具箱安装期使用，RExtCore 运行时不解析。
dependencies:
  ChatBubble: ">=1.2.0 <2.0.0"

conflicts:
  - name: IncompatiblePlugin
    version: ">=1.0.0 <2.0.0"

files:
  plugin:
    - path: payload/plugin/EnhancedUX.dll
      target: RExtPlugins/SubPlugins/EnhancedUX/EnhancedUX.dll
      sha256: "<64 位十六进制>"
  gameFiles: []
  config:
    - path: payload/config/enhanced_ux.yaml
      target: RExtPlugins/Configs/EnhancedUX/enhanced_ux.yaml
      sha256: "<64 位十六进制>"
```

子插件 Manifest 不得出现 `patchInfo`、FOA、replacement bytes 或修改后 EXE 指纹。出现时拒绝整个包。

### 6.5 文件条目

```yaml
- path: 包内相对路径
  target: 安装后的游戏相对路径
  sha256: "64 位小写十六进制"
```

- `plugin`目标必须位于 `RExtPlugins/RExtCore/`或 `RExtPlugins/SubPlugins/<name>/`。
- `config`目标必须位于 `RExtPlugins/Configs/<name>/`。
- `gameFiles`目标位于游戏根目录，但不能覆盖 `rwr_game.exe`。
- `gameFiles`不能写入 `ogre_init.cfg`、`plugins.yaml`、`.rext-manager/**`、`RExtCore/**`或其他插件目录。
- 所有安装目标都做大小写不敏感冲突检查。

### 6.6 名称即 ID

- `name`是显示名、逻辑 ID 和安装目录名，三者完全一致。
- 依赖、冲突和 `plugins.yaml`均使用该名称。
- 名称不得为空、不得以空格或点结尾、不得包含路径分隔符或 Windows 设备名。
- 只有大小写不同的名称视为冲突。
- 插件发布后不能改名；改名视为新插件。

### 6.7 Manifest 版本源

安装后的 `manifest.yaml`是产品版本、RExtCore 兼容版本和原版游戏信息的唯一事实源。

以下内容只是派生信息：

- DLL 的 Windows `VERSIONINFO`；
- EXE VERSIONINFO Tag；
- 工具箱状态库；
- 启动日志中的版本字符串。

RExtCore 启动插件时不读取 DLL `FileVersion`。

## 7. 版本与兼容性

### 7.1 两个版本字段的职责

每个插件 Manifest 同时保留以下两个版本字段：

| 信息 | 来源 | 用途 |
| --- | --- | --- |
| `version` | Manifest | 产品发布版本；用于更新提示、界面展示、日志和子插件之间的依赖比较 |
| `rextcoreCompatVersion` | Manifest | 编译时依赖的 RExtCore 兼容基线；用于工具箱预检和 RExtCore 运行期加载判断 |
| `originalExeSha256` | Manifest | 判定子插件是否针对当前原版游戏构建 |
| `patchProtocol` | RExtCore Manifest | 工具箱解释 FOA/replacement bytes |
| `patchedSectionFingerprint` | 安装后的 RExtCore Manifest | RExtCore 校验当前修改后 EXE |

`version` 与 `rextcoreCompatVersion` 不合并，原因是两者变化频率和业务含义不同：

- `version`是产品版本，每次对用户可见的发布都可以递增，包括新增功能、界面调整、内部修复或仅重新打包。
- `rextcoreCompatVersion`是兼容基线，只在插件对 RExtCore 的最低能力要求发生变化时递增。
- 兼容版本发生变化必然要求产生新的产品版本；产品版本发生变化不一定改变兼容版本。
- `schemaVersion`描述 Manifest 数据结构，`patchProtocol`描述 EXE Patch 数据格式，二者都不表示产品兼容关系。

不直接把产品 `version` 当作 RExtCore 兼容门槛，也不另外增加 `minimumRextcoreExportLevel`。子插件开发时通常只持有当前 SDK 的一个基线版本，无法准确枚举更早版本存在哪些导出或能力；单一 `rextcoreCompatVersion` 能表达“至少需要哪一版 Core”，同时让产品版本继续承担发布节奏。

### 7.2 `rextcoreCompatVersion` 的格式和业务含义

`rextcoreCompatVersion`必须严格写成 `X.Y.Z`，例如：

```yaml
rextcoreCompatVersion: "1.0.0"
```

三个分量都是 `uint32` 范围内的非负整数，不允许 `1.0`、`1.0.0.0`、`v1.0.0`、`01.0.0`、`1.0.0-beta.1` 或 `1.0.0+build.1`。RExtCore 和工具箱必须使用同一套严格校验，不得对非法字符串宽松放行。

该字段表示“子插件要求 RExtCore 至少具备的兼容能力”，不是子插件精确使用到的单个接口列表，也不是 RExtCore 产品版本范围。版本递增规则如下：

| 变化类型 | 是否更新 `rextcoreCompatVersion` | 典型情况 |
| --- | --- | --- |
| Major | 必须递增，并将 Minor、Patch 清零 | 已有导出函数删除或改签名、类布局或共享结构体不兼容、既有函数契约发生破坏性变化 |
| Minor | 必须递增，并将 Patch 清零 | 只新增导出函数、导出类型或能力，既有导出和契约保持兼容 |
| Patch | 视是否需要提高最低 Core 基线决定 | 不新增导出，但插件需要依赖某个可观察行为修复；只有内部重构、性能优化、日志调整且无可观察变化时保持原值 |

子插件默认把自己编译所用 SDK 的 `rextcoreCompatVersion` 写入 Manifest。即使插件实际只调用了更旧接口，保守声明较新的 SDK 基线是允许的；这种做法会增加最低 Core 要求，但不会产生错误放行。若开发者经过验证确认只依赖旧接口，也可以主动声明更低的兼容基线。

新增导出只增加 Minor，不要求已有插件重新编译或重新发布。破坏已有导出、导出签名、类布局、共享结构体或函数行为契约时才增加 Major。旧的 `requiresCore`、整数 `rextcoreAbi` 和独立 `minimumRextcoreExportLevel` 都删除，不保留第二套精确相等或接口级别判断。

### 7.3 RExtCore 与子插件的兼容判断

兼容判断只有一条，按版本分量比较：

```text
plugin.rextcoreCompatVersion.major == core.rextcoreCompatVersion.major
AND
core.rextcoreCompatVersion >= plugin.rextcoreCompatVersion
```

在同一 Major 内，`>=`先比较 Minor，再比较 Patch。例如：

| 插件要求 | 当前 RExtCore | 结果 | 原因 |
| --- | --- | --- | --- |
| `2.5.0` | `2.5.1` | 兼容 | Major 相同，Core 的 Minor/Patch 不低于插件 |
| `2.5.0` | `2.4.9` | 不兼容 | Major 相同，但 Core 低于插件基线 |
| `2.5.3` | `2.5.1` | 不兼容 | Core 的 Patch 低于插件要求 |
| `1.4.0` | `2.0.0` | 不兼容 | Major 不同，2.x 不保证兼容 1.x 插件 |
| `1.0.0` | `1.1.0` | 兼容 | RExtCore 仅向后兼容地新增 Minor 能力 |

工具箱的安装、启用和更新预检必须使用与 RExtCore 运行期完全相同的公式，不得改成精确相等，也不得以产品 `version` 更高为由绕过兼容基线。

若 RExtCore 产品版本从 `2.5.0` 更新到 `2.5.1`，但只是内部修复且兼容基线仍可保持 `2.5.0`，则 `rextcoreCompatVersion` 不需要变化；若该修复成为插件可依赖的新行为基线，可以提升到 `2.5.1`，`2.5.0` 插件仍继续兼容，只要求新行为的插件声明 `2.5.1`。

初始协议下 RExtCore 和现有子插件的 `rextcoreCompatVersion` 都从 `1.0.0` 开始。加载失败日志必须同时输出子插件要求值和当前 RExtCore 值，例如：

```text
RExtCore compatibility mismatch: EnhancedUX, required=2.5.0, current=2.4.9
```

### 7.4 子插件之间

- 子插件之间只比较产品 `version`。
- 依赖和冲突只在工具箱安装阶段处理。
- RExtCore 不读取 `dependencies`，不检查依赖，也不拒绝循环依赖。
- 若工具箱生成了错误顺序或遗漏依赖，允许 RExtCore 在加载或运行中失败。

### 7.5 子插件与游戏

子插件只保存：

```yaml
originalInfo:
  rwr_game.exe:
    originalExeSha256: "<64 位十六进制>"
```

RExtCore 启动时要求子插件此值等于 RExtCore Manifest 中的同字段。子插件不保存原版节区指纹，也不保存修改后 EXE 指纹。

## 8. EXE 补丁

### 8.1 工具箱知识边界

工具箱只允许：

- 计算原版 EXE SHA-256；
- 读取 PE 头和节区表；
- 计算排除 `.rsrc`后的 EXE 节区指纹；
- 写入 Manifest 给出的 FOA 和 replacement bytes；
- 写入四个约定 VERSIONINFO Tag；
- 复制、哈希、备份和事务提交。

工具箱不得包含游戏 RVA、指令 pattern、反汇编、结构体定义或补丁点推导逻辑。

### 8.2 Patch Protocol 1

```yaml
patchInfo:
  patchProtocol: 1
  replacements:
    rwr_game.exe:
      patchedSectionFingerprint: null
      writes:
        - foa: 123456
          bytes: "<Base64>"
        - foa: 234567
          bytes: "<Base64>"
```

规则：

1. `foa`是原版 EXE 中的文件偏移，不经过 ImageBase 换算。
2. `bytes`使用标准 Base64，解码后不能为空。
3. 第一版只允许定长覆盖，不允许追加、插入、删除或截断。
4. 每个写入区间必须位于原文件范围，且互不重叠。
5. 写入按 FOA 升序执行。
6. `patchedSectionFingerprint`在包内为 null，安装器完成 Patch 后计算并填入安装目录中的 Manifest。
7. `patchProtocol`只由工具箱解释，RExtCore 不处理 FOA 或 replacement bytes。

### 8.3 修改后 EXE 的节区指纹

这是修改后 EXE 的唯一逻辑身份。

```text
sha256(
  "RWR-PATCHED-SECTIONS-v1\0" ||
  当前 EXE 中除 .rsrc 外的全部节区
)
```

节区按 PE 节区表原始顺序处理，每节编码：

```text
uint32_le(nameLength) + nameBytes
+ uint32_le(virtualAddress)
+ uint32_le(virtualSize)
+ uint32_le(rawAddress)
+ uint32_le(rawSize)
+ rawBytes
```

不包含原版 EXE SHA-256、补丁数据哈希或 patchProtocol。排除 `.rsrc`后，Tag 和版本资源变化不会改变指纹。

### 8.4 VERSIONINFO Tag

修改后的 EXE 只保留四个 Tag：

- `OriginalSha256`：修改前原版 EXE 的 SHA-256。
- `SectionFingerprint`：修改后 EXE 的 `patchedSectionFingerprint`。
- `GameVersion`：用于展示和诊断的游戏版本标签。
- `PatchedTimestamp`：本次补丁写入时间。

不再写入 Core 名称、Core 产品版本、RExtCore 兼容版本、Patch Protocol 或 Patch 数据哈希。

`OriginalSha256`来自 `originalInfo.rwr_game.exe.originalExeSha256`，`SectionFingerprint`来自安装后回填的 `patchInfo.replacements.rwr_game.exe.patchedSectionFingerprint`，`GameVersion`来自 `originalInfo.rwr_game.exe.gameVersionLabel`，`PatchedTimestamp`由工具箱在安装时生成。

### 8.5 EXE 状态识别

工具箱需要判断游戏 EXE 是否属于当前插件体系，但不需要判断它对应哪个历史 RExtCore 版本。

| 当前 EXE | 判定 |
| --- | --- |
| 哈希等于某个已知原版 | 原版 |
| 四个 Tag 完整，且 `OriginalSha256`可与备份或状态库互相验证 | 属于当前插件体系 |
| 没有完整 Tag | 不属于当前插件体系 |

安装或更新 RExtCore 时：

1. 当前 EXE 必须等于已知原版，或具有完整的四个 Tag；否则判定为未知修改版并阻断。
2. 当前 EXE 是原版时，直接比较它的 SHA-256 与目标 RExtCore 的 `originalExeSha256`。
3. 当前 EXE 是插件体系修改版时，使用工具箱保存的原版 EXE 备份作为 Patch 输入。
4. 原版备份的 SHA-256 必须与目标 RExtCore 的 `originalExeSha256`匹配。
5. 匹配时直接生成新的修改后 EXE，不关心当前修改版对应旧版还是新版 RExtCore。
6. 备份缺失或不匹配时阻断，要求通过 Steam 校验恢复原版。

因此工具箱不需要对历史 Core 版本建立识别矩阵。

## 9. 工具箱生命周期流程

### 9.1 状态定义

工具箱至少区分以下状态：

| 对象 | 状态 | 含义 |
| --- | --- | --- |
| 包 | `available` / `incompatible` | Workshop 中可安装或当前不兼容 |
| RExtCore | `installed` / `active` / `disabled` / `broken` | 文件已安装、EXE 已 Patch、主动停用或需要修复 |
| 子插件 | `installed` / `enabled` / `disabled` / `broken` | 文件已安装、写入加载列表、已停用或校验失败 |

`enabled`是用户在 `plugins.yaml`中表达的加载意图。`active`表示当前 EXE 确实带有 RExtCore 需要的节区指纹。游戏未运行时工具箱只能判断磁盘状态；游戏启动后是否运行正常由 RExtCore 的 fail-fast 决定。

### 9.2 扫描与通用校验

1. 扫描 Steam 游戏目录和 Workshop 项目目录。
2. 只在 Workshop 项目根目录查找 `.rextpkg`。
3. 解包并解析 `manifest.yaml`、预览图和文件清单。
4. 校验 YAML 结构、名称规则、文件哈希、路径、`entryDll`和包目录。
5. 检查 `kind=plugin`不能包含 `patchInfo`。
6. 读取已安装状态，分别展示“可安装、已安装、已启用、需要更新、需要修复”。
7. 所有安装、更新、禁用和卸载动作都必须取得游戏安装锁，并要求游戏未运行。

### 9.3 通用事务

RExtCore 和子插件共用以下事务骨架：

1. 在 `.rext-manager/staging/<txid>`展开所有载荷。
2. 校验包内文件、目标路径和冲突。
3. 生成完整的文件替换、删除和备份清单。
4. 备份将被覆盖或删除的文件及目标插件目录。
5. 写 journal，记录事务前状态和最终目标状态。
6. 用临时文件加同卷替换提交。
7. 重新读取目标文件并校验。
8. 更新 `state.yaml`；失败时由 journal 回滚到事务前状态。

### 9.4 RExtCore 安装

前提：游戏未安装 RExtCore，或者已有状态被明确识别为同一核心的重装。

1. 校验 RExtCore 包的 `kind`为 `core`、`entryDll=RExtCore.dll`。
2. 检查四个目标 Tag 和原版备份，确定当前 EXE 是原版还是已由工具箱管理的修改版。
3. 选择 Patch 基线：
   - 当前 EXE 是原版时使用当前 EXE；
   - 当前 EXE 是受管理修改版时使用原版备份；
   - 当前 EXE 未知时阻断并要求 Steam 校验。
4. 校验 Patch 基线的 SHA-256 与 `originalInfo.rwr_game.exe.originalExeSha256`一致。
5. 在 staging 中应用 `patchInfo`，只允许定长 FOA 覆盖。
6. 写入 `OriginalSha256`、`SectionFingerprint`、`GameVersion`、`PatchedTimestamp`四个 Tag。
7. 计算修改后 EXE 的节区指纹，回填安装目录 Manifest 的 `patchedSectionFingerprint`。
8. 安装 RExtCore DLL 到 `RExtPlugins/RExtCore/`。
9. 按 9.13 的配置策略安装 `payload/config/*`到 `RExtPlugins/Configs/RExtCore/`。
10. 创建 `RExtPlugins/Logs/RExtCore/`。
11. 生成 `RExtPlugins/RExtCore/ogre_init.cfg`。
12. 首次安装时创建空的 `RExtPlugins/plugins.yaml`；重装时保留现有 `enabled`列表。
13. 提交 EXE、Core 目录、Manifest 和控制文件，标记 RExtCore `installed + active`。

### 9.5 RExtCore 禁用与启用

RExtCore 没有独立的运行期开关，启用状态由“游戏 EXE 是否带当前 Patch”决定。

禁用 RExtCore：

1. 要求先清空或禁用全部子插件，避免留下无法执行的启用列表。
2. 用工具箱保存的原版 EXE 备份恢复 `rwr_game.exe`。
3. 保留 RExtCore 文件、子插件文件、配置和 `plugins.yaml`，方便之后重新启用。
4. 将状态标记为 `disabled`，此时游戏不加载 RExtCore。

启用 RExtCore：

1. 重新校验 `RExtPlugins/RExtCore/`中的 Manifest 和 Core DLL。
2. 重新校验原版备份与核心 `originalExeSha256`一致。
3. 重新应用 Patch、写四个 Tag、计算节区指纹。
4. 确认 `plugins.yaml`中的每个子插件仍满足当前 `rextcoreCompatVersion` 兼容判断和原版游戏信息；不满足时在写 EXE 前阻断。
5. 恢复 `ogre_init.cfg`并标记为 `active`。

### 9.6 RExtCore 更新

1. 解析新核心包，读取新 `version`、`rextcoreCompatVersion`、原版游戏信息和 Patch 数据。
2. 校验当前 EXE 属于原版或受管理修改版。
3. 从原版备份准备 Patch 输入，并验证其 SHA-256 等于新核心的 `originalExeSha256`。
4. 用工具箱中的已安装子插件 Manifest 重新计算依赖、冲突和 `plugins.yaml`目标顺序。
5. 对 `plugins.yaml`中所有已启用子插件，按新核心的 `rextcoreCompatVersion` 预检兼容性和原版 SHA-256。
6. 任一已启用插件不兼容时阻断更新，或由用户明确选择禁用这些插件后重试。
7. 备份旧 EXE、旧 Core 目录、旧 Manifest 和控制文件。
8. 应用新 Patch、写 Tag、计算新节区指纹并回填新 Manifest。
9. 替换 RExtCore 目录，并按 9.13 的配置策略处理 RExtCore 配置。
10. 重写 `ogre_init.cfg`。
11. 保留 `Configs/RExtCore/`和 `Logs/RExtCore/`，不得用新包默认配置覆盖用户文件或清空日志。
12. 保留 `plugins.yaml`的启用集合和用户顺序；仅在用户确认禁用不兼容插件时移除对应 ID。
13. 提交事务并记录新旧核心版本。

如果 RExtCore 当前处于 `disabled`，更新只替换核心文件并保留原版 EXE，更新后仍为 `disabled`；用户之后通过“启用 RExtCore”流程重新 Patch。

### 9.7 RExtCore 卸载

1. 要求 `plugins.yaml`的 `enabled`为空；否则阻断或要求用户选择“全部禁用”。
2. 当前 EXE 为受管理修改版时，用原版备份恢复 `rwr_game.exe`。
3. 删除 `RExtPlugins/RExtCore/`、`ogre_init.cfg`和 `plugins.yaml`。
4. 默认保留 RExtCore 和子插件的用户配置、运行期日志、原生配置基线与备份，可由用户额外选择删除。
5. 标记 RExtCore 未安装，相关子插件显示为“已安装但缺少 Core”。

### 9.8 子插件安装

安装只负责让插件文件完整落盘，不默认修改 `plugins.yaml`：

1. 要求 RExtCore 已安装，并读取当前 Core Manifest。
2. 校验子包 `kind=plugin`、`entryDll`位于 `payload/plugin/`，且包内不存在 `patchInfo`。
3. 校验 `rextcoreCompatVersion` 满足兼容判断，且 `originalInfo.rwr_game.exe.originalExeSha256`与当前 Core 一致。
4. 校验所有依赖已安装，版本范围满足；检查冲突、名称冲突、文件冲突和反向依赖。
5. 在 staging 中准备 `RExtPlugins/SubPlugins/<name>/`。
6. 首次安装时按配置模板策略复制 `payload/config/*`到 `RExtPlugins/Configs/<name>/`。
7. 创建 `RExtPlugins/Logs/<name>/`；已有日志目录时保持原样。
8. 备份同名插件目录和将被覆盖的游戏文件。
9. 提交 DLL、私有文件和已安装 `manifest.yaml`。
10. 状态标记为 `installed`，默认不加入 `plugins.yaml`。

用户选择“安装并启用”时，只有在安装事务成功后才继续执行启用流程。

### 9.9 子插件启用

1. 要求插件状态为 `installed`或 `disabled`，且代码目录与 Manifest 完整。
2. 要求 RExtCore 已安装且处于 `active`，并再次校验 `rextcoreCompatVersion` 兼容性和原版游戏 SHA-256。
3. 校验依赖插件已安装且已启用；有未满足依赖时阻断。
4. 检查已知冲突和反向依赖，任何未解决冲突都阻断。
5. 计算目标顺序：
   - 有依赖时，依赖方必须排在依赖之后；
   - 无依赖约束时，保留用户当前顺序；
   - 新插件默认追加到末尾，用户可在工具箱中移动。
6. 对 `plugins.yaml`做完整生成和原子替换，只写名称列表。
7. 状态标记为 `enabled`。

### 9.10 子插件禁用

1. 从 `plugins.yaml`的 `enabled`列表移除插件名称，不改动其他条目顺序。
2. 有其他已启用插件依赖它时，默认阻断。
3. 用户明确选择“级联禁用”时，按反向依赖顺序一并移除依赖方。
4. 保留 `SubPlugins/<name>/`、配置、运行期日志和原生配置基线。
5. 状态标记为 `disabled`。

### 9.11 子插件更新

1. 要求新包 `name`与已安装插件完全一致；升级版本默认必须大于旧版本，降级必须由用户显式确认。
2. 校验新包的 `rextcoreCompatVersion` 能在当前 Core 上兼容，且原版游戏 SHA-256 与当前 Core 一致。
3. 重新计算依赖、反向依赖、冲突和加载顺序。
4. 有已安装插件依赖旧版本范围时，先升级依赖方或阻断。
5. 备份旧 `SubPlugins/<name>/`、旧 Manifest、旧原生配置模板和用户配置。
6. 在 staging 中安装新代码并替换 `SubPlugins/<name>/`。
7. 按配置升级策略处理 `payload/config/*`；`Logs/<name>/`不参与更新事务，更新失败时也不删除。
8. 若插件原本已启用，保留 `plugins.yaml`中的启用状态；只有依赖关系要求时才调整位置。
9. 任一步失败则回滚插件目录、配置和 `plugins.yaml`。
10. 更新状态中的版本、Manifest 哈希、原生配置模板哈希和文件所有权。

### 9.12 子插件卸载

1. 插件仍在 `plugins.yaml`中时，先执行禁用。
2. 有其他已安装插件依赖它时默认阻断，或由用户选择一并卸载依赖方。
3. 对插件拥有的 `gameFiles`逐个检查当前哈希：
   - 等于安装哈希时，从备份恢复；
   - 已被 Steam 或用户修改时，不覆盖，记录冲突。
4. 删除 `RExtPlugins/SubPlugins/<name>/`和已安装 Manifest。
5. 默认保留 `RExtPlugins/Configs/<name>/`，并询问是否删除用户配置。`RExtPlugins/Logs/<name>/`默认保留，由工具箱或用户单独清理。
6. 删除 `.rext-manager/defaults/<name>/`中的原生模板记录。
7. 更新 `state.yaml`和 `plugins.yaml`，移除插件所有权。

### 9.13 配置升级策略

工具箱不自动向旧配置插入新字段，也不做 YAML 语义合并。推荐理由：

- `yaml-cpp`重新序列化通常会丢失注释和原始排版；
- 工具无法确定新字段是否应覆盖用户的显式设置；
- 插件最了解字段的默认值、迁移条件和缺失键行为；
- 自动补键会把“配置语义错误”隐藏在工具层。

插件必须自行对缺失 key 使用默认值，并保证旧配置在新增字段后仍可加载。若插件需要复杂迁移，应自行提供一次性迁移代码或迁移工具，不应由通用安装器猜测。

工具箱保存两类配置数据：

1. `.rext-manager/defaults/<name>/<version>/`：当前版本发布时未经修改的原生配置模板。
2. `.rext-manager/config-backups/<name>/<timestamp>/`：更新或覆盖前对用户实际配置的备份。

更新时逐个配置目标处理：

- 目标不存在：复制新原生模板。
- 当前文件哈希等于上一版本原生模板哈希：说明用户未修改，可安全替换为新原生模板。
- 当前文件哈希不等于上一版本原生模板哈希：保留用户文件，不新增、删除或重排字段。
- 新包移除了某个旧配置目标：不自动删除用户文件，只提示。
- 新旧包对同一目标产生所有权冲突：默认阻断。

原生配置模板必须保存，因为它是判断“用户是否修改过配置”的唯一可靠基线，也支持“恢复默认配置”操作。用户配置备份用于更新失败回滚和显式重置，不参与运行期加载。

### 9.14 可选子插件打包功能

工具箱可以提供 `.rextpkg`打包工具，但第一版只支持子插件，不负责打包 RExtCore：

1. 输入一个子插件工程目录，其中包含 `manifest.yaml`、可选预览图和 `payload/`。
2. 校验 `kind=plugin`、`entryDll`、严格 `X.Y.Z` 的 `rextcoreCompatVersion`、依赖、文件路径和 SHA-256。
3. 要求 `payload/plugin/`至少包含一个 DLL，且只有一个 `entryDll`。
4. 拒绝 `patchInfo`、FOA 和 replacement bytes。
5. 校验 `payload/config`和 `payload/game_files`的目标路径，不允许覆盖安装器控制文件。
6. 按 Manifest 重建最终文件哈希，生成 `<name>-<version>.rextpkg`；文件名只用于展示。
7. 回填 `sha256`时应做 YAML 标量级更新，尽量保留作者注释和排版。
8. 打包时可选择确定性 ZIP 时间戳，便于比较相同输入的产物。

RExtCore 包继续由核心项目构建流程自行生成和验证，工具箱打包功能不是核心发布的前置条件。

### 9.15 Steam 更新

- 当前 EXE 节区指纹与已安装 Core Manifest 不一致时，将 RExtCore 标记为 `broken`。
- 不使用旧备份强行覆盖已被 Steam 更新的 EXE。
- 保留 `plugins.yaml`和用户启用集合，但阻止继续加载和启用新插件。
- 提示用户恢复原版后重新安装兼容的 RExtCore。

## 10. RExtCore 运行期加载

### 10.1 启动校验

RExtCore 只执行以下校验：

1. 计算当前 `rwr_game.exe`的 `patchedSectionFingerprint`，与自身安装目录 Manifest 记录值比较。
2. 读取 `RExtPlugins/plugins.yaml`的 `enabled`列表。
3. 对每个子插件读取 `RExtPlugins/SubPlugins/<name>/manifest.yaml`。
4. 要求子插件 `rextcoreCompatVersion` 与当前 RExtCore 兼容：Major 相等且当前 RExtCore 版本不低于子插件要求。
5. 要求子插件 `originalInfo.rwr_game.exe.originalExeSha256`与 RExtCore Manifest 同字段相等。
6. 加载 Manifest 指定的 `entryDll`。

RExtCore 不校验：

- 子插件产品版本范围；
- 子插件之间依赖；
- 子插件之间冲突；
- 加载顺序是否满足依赖；
- 插件文件哈希；
- 历史 Core 版本；
- 安装事务是否完整；
- 其他 VERSIONINFO Tag。

### 10.2 失败策略

上述任一校验失败时采用 fail-fast：

- 记录明确错误信息；
- 立即终止游戏进程；
- 不尝试跳过错误插件、回退顺序或恢复已经加载的插件。

RExtCore 不保证错误安装可以安全运行，这是将顺序和依赖完全交给工具箱后的明确边界。

### 10.3 子插件协议

子插件必须导出：

```cpp
extern "C" __declspec(dllexport)
void RextPlugin_Start();

extern "C" __declspec(dllexport)
void RextPlugin_Stop();
```

不再提供 `RextPlugin_GetDescriptorV1`。子插件的名称、产品版本、RExtCore 兼容版本、原版游戏信息和入口 DLL 已经全部存在于 `manifest.yaml`，Descriptor 没有额外可靠信息。

RExtCore 先读取 Manifest，再按 `entryDll`执行 `LoadLibraryExW`，随后解析 `RextPlugin_Start` 和 `RextPlugin_Stop`。缺少任一必需导出时 fail-fast。

子插件不得依赖 Ogre 插件生命周期，也不再导出 `dllStartPlugin` / `dllStopPlugin`。所有初始化和清理都必须由 `RextPlugin_Start` / `RextPlugin_Stop` 承担，因为 RExtCore 的加载器可能晚于 Ogre 插件扫描阶段创建和释放子插件。

第一版不允许运行中热重载或热卸载。所有子插件只在 RExtCore 的 `dllStopPlugin` 中按逆序执行 `RextPlugin_Stop`；`EndLoop` 和 GameDeinit 事件不代表业务已经结束，不能作为统一卸载边界。为避免仍有可能存在的跨模块指针在 DLL 卸载后失效，第一版在有序停用后保持插件模块映射到进程退出。

## 11. 工具箱内部实现边界

不再设计“RExtCore 与工具箱共用安装引擎”或随 RExtCore 分发安装支持 DLL。

工具箱内部自行实现或链接以下能力：

- YAML Manifest 解析；
- ZIP 包校验；
- SemVer 比较；
- SHA-256；
- PE 节区指纹；
- EXE Patch 应用；
- VERSIONINFO Tag 写入；
- 备份、journal、staging 和状态库。

这些能力属于工具箱私有实现。RExtCore 只需要自身运行时的 YAML 读取、原版 SHA-256 比较和修改后节区指纹计算，不包含安装事务能力。

## 12. 主要风险与明确取舍

| 风险 | 取舍 |
| --- | --- |
| 子插件依赖顺序由工具箱决定 | RExtCore 不兜底；错误顺序直接失败 |
| 运行时只校验 RExtCore 兼容版本和游戏原版 | 不保证兼容基线之外的错误使用、其他产品功能或未声明依赖 |
| 不校验插件文件哈希 | 文件损坏或替换可能在加载时失败 |
| fail-fast 可能导致游戏崩溃 | 接受，以换取更小、更确定的 RExtCore |
| Tag 可被伪造 | 第一版不做安全签名或防篡改承诺 |
| 用户修改配置 | 默认阻断冲突，不做自动合并 |
| 旧配置缺少新字段 | 工具箱不自动补键，由插件以默认值兜底 |
| 两个插件修改同一游戏文件 | 默认阻断，不采用 last-wins |

## 13. 已确认决策

1. Manifest 使用 `manifest.yaml`。
2. 包内目录为 `payload/plugin`、`payload/game_files`、`payload/config`。
3. `.rextpkg`只包含一个引导关键 DLL，但可包含该 DLL 的私有依赖。
4. RExtCore 安装到 `RExtPlugins/RExtCore`。
5. 子插件安装到 `RExtPlugins/SubPlugins/<name>`。
6. `ogre_init.cfg`位于 RExtCore 目录内。
7. 原版游戏信息放在 `originalInfo.rwr_game.exe`。
8. 子插件只保存 `originalExeSha256`。
9. EXE 补丁字段改名为 `patchInfo`，并按 `rwr_game.exe`归档。
10. 修改后 EXE 身份只使用排除 `.rsrc`的节区指纹。
11. EXE Tag 只保留 `OriginalSha256`、`SectionFingerprint`、`GameVersion`、`PatchedTimestamp`。
12. `plugins.lock.json`改为 `plugins.yaml`，只包含有序 `enabled`列表。
13. 加载顺序由工具箱决定，RExtCore 不排序。
14. `requiresCore`删除，Core 兼容只依据严格 `X.Y.Z` 的 `rextcoreCompatVersion`，采用同 Major 且 Core 不低于插件基线的判断。
15. 依赖和冲突只在工具箱安装期处理。
16. 不再设计共用安装引擎，安装能力完全属于工具箱。
17. 子插件不提供 `RextPlugin_GetDescriptorV1`，只要求 `RextPlugin_Start`和 `RextPlugin_Stop`。
18. 工具箱可选提供子插件 `.rextpkg`打包功能，不负责 RExtCore 打包。
19. 工具箱保存原生配置模板基线和用户配置备份，不自动迁移缺失字段。
20. Manifest 新增选填 `description`，支持单字符串或 BCP 47 locale 映射；映射无匹配时使用第一个声明项。

## 14. 实施顺序

### 阶段 A：冻结协议

- 冻结 `.rextpkg`目录结构；
- 冻结 `manifest.yaml` schema v1；
- 冻结 YAML 限制、名称规则和 SemVer 写法；
- 冻结 `plugins.yaml`格式；
- 冻结节区指纹算法和四个 Tag 名称。

### 阶段 B：工具箱

- Workshop 和游戏目录扫描；
- YAML Manifest 解析和包验证；
- 依赖、冲突和用户顺序处理；
- EXE Tag 识别；
- 原版备份和 Patch 输入选择；
- EXE Patch、Tag 和节区指纹；
- staging、备份、journal、状态库；
- RExtCore 与子插件的安装、启用、禁用、更新和卸载状态机；
- 原生配置模板基线、配置备份和更新冲突策略；
- 可选的子插件 `.rextpkg`打包器。

### 阶段 C：RExtCore

- 读取自身安装 Manifest；
- 计算当前 EXE 节区指纹；
- 读取 `plugins.yaml`；
- 做 `rextcoreCompatVersion` 和 originalInfo 校验；
- 加载 `entryDll`；
- fail-fast 诊断输出。

### 阶段 D：子插件 SDK

- 固定 `RextPlugin_Start` / `RextPlugin_Stop`导出，不提供 Descriptor；
- 提供当前 `rextcoreCompatVersion`；
- 只发布显式白名单中的公共头，不复制完整源码树；
- 随包发布匹配的 `RExtCore.lib`、`RExtCore.dll`、Core `manifest.yaml` 和开发文档；
- 公共头 include 闭包不得进入内部路径、Hook backend 或未批准第三方库；
- 当前唯一必须附带的第三方依赖为 Dear ImGui；新增第三方依赖必须先审查公共头边界；
- 约定配置缺失字段必须由插件自行兜底；
- 提供 Manifest 生成和校验工具；
- 约定 loader 配置只由工具箱生成。

## 15. 参考模式

- [Steam Workshop](https://partner.steamgames.com/doc/features/workshop/implementation?l=english)：订阅/下载与安装分离。
- [Semantic Versioning 2.0.0](https://semver.org/)：产品版本与依赖范围。
- [Ogre Plugin](https://ogrecave.github.io/ogre/api/latest/class_ogre_1_1_plugin.html)：只保留 RExtCore 引导入口。
- [SKSE](https://skse.silverlock.org/)：游戏扩展与特定游戏构建强绑定。
- [LOOT](https://loot.readthedocs.io/en/0.16.0/app/usage/groups_editor.html#cycle-avoidance)：仅作为工具箱排序参考。

