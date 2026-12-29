# Ogre 纹理接入与 ImGui 绘制示例

本文展示子插件如何把一张已经存在的 Ogre 2D 纹理或 RTT 纹理接入 `RExtCore`，并在 ImGui 中绘制成自定义组件。接口定义、状态含义和资源生命周期规则见 [子插件开发与接口指南](subplugin_development_guide.md#67-ogre-纹理与-rtt-绘制)。

示例不访问游戏地址、函数偏移或内部结构，也不使用“小地图”概念。它假设资源拥有者已经准备好一张名为 `Example_StatusAtlas`、位于自动检测资源组中的纹理。为了同时演示子区域裁剪、染色和透明度，示例还假设：

- 纹理是 2×2 图集，本组件只显示左上角一格，因此逻辑 UV 为 `(0,0)..(0.5,0.5)`；
- 这一格是白底透明边的状态图标，适合用顶点色染成橙红色；
- 纹理由游戏或其他资源拥有者管理，本插件只观察它，所以使用 `WeakLookup` 且只注销注册，不负责销毁 Ogre 纹理资源。

把纹理名、UV、目标尺寸和颜色常量替换为实际值即可适配其他组件。

## 1. 最小模板

```cpp
#include <RExtCore/Event/event_manager.h>
#include <RExtCore/Overlay/ogre_texture_helpers.h>
#include <RExtCore/Overlay/overlay_manager.h>

#include <imgui.h>

#include <algorithm>
#include <cstdint>

namespace {
    constexpr const char* kTextureName = u8"Example_StatusAtlas";
    constexpr ImVec2 kLogicalUv0(0.0f, 0.0f);
    constexpr ImVec2 kLogicalUv1(0.5f, 0.5f);

    // RGB 把白色图标染成橙红色，Alpha 184/255 约为 72% 不透明度。
    constexpr ImU32 kTint = IM_COL32(255, 104, 48, 184);

    struct ExampleState {
        Overlay::OverlayManager* overlay = nullptr;
        uint32_t drawHandle = 0;
        uint32_t textureHandle = 0;
        Event::EventManager::CallbackHandle deinitHandle = 0;
        Event::EventManager::CallbackHandle windowCloseHandle = 0;
        bool visible = false;
    };

    ExampleState g_state;

    void ReleaseTexture() noexcept {
        if (g_state.overlay && g_state.textureHandle != 0) {
            g_state.overlay->UnregisterOgreTexture(g_state.textureHandle);
        }
        g_state.textureHandle = 0;
    }

    void Draw(ImGuiContext* context) {
        if (!context || !g_state.overlay || !g_state.visible ||
            g_state.textureHandle == 0) {
            return;
        }
        if (ImGui::GetCurrentContext() != context) {
            ImGui::SetCurrentContext(context);
        }

        const ImVec2 displaySize = ImGui::GetIO().DisplaySize;
        const float side = (std::min)(
            180.0f,
            (std::min)(displaySize.x, displaySize.y) * 0.25f);
        if (side <= 0.0f) {
            return;
        }

        const ImVec2 pMin(
            (displaySize.x - side) * 0.5f,
            (displaySize.y - side) * 0.5f);
        const ImVec2 pMax(pMin.x + side, pMin.y + side);

        Overlay::OgreTextureInfo info{};
        if (!g_state.overlay->GetOgreTextureInfo(
                g_state.textureHandle, info) ||
            info.status != Overlay::OgreTextureStatus::Ready) {
            // 首次绑定、切图或设备重置期间跳过即可，稍后会自动恢复。
            return;
        }

        Overlay::DrawOgreTexture(
            ImGui::GetBackgroundDrawList(),
            g_state.textureHandle,
            pMin,
            pMax,
            kLogicalUv0,
            kLogicalUv1,
            kTint);
    }

    void OnWindowClose() noexcept {
        // 外部纹理只释放注册。若本插件拥有 RTT，还必须在这里先释放
        // 注册，再销毁自己的 Viewport、更新开关和 RenderTexture。
        g_state.visible = false;
        ReleaseTexture();
    }

    bool StartExample() {
        Overlay::OverlayManager* overlay =
            Overlay::GetOverlayManagerInstance();
        Event::EventManager* events =
            Event::GetEventManagerInstance();
        if (!overlay || !events) {
            return false;
        }

        g_state = ExampleState{};
        g_state.overlay = overlay;
        if (!overlay->RegisterUIDrawCallback(
                &Draw,
                Overlay::UIFlags::None,
                g_state.drawHandle)) {
            return false;
        }

        // 纹理已由外部拥有，使用 WeakLookup；资源组传 nullptr 即 Autodetect。
        if (!overlay->RegisterOgreTextureByName(
                kTextureName,
                nullptr,
                Overlay::OgreTextureRefMode::WeakLookup,
                Overlay::OgreTextureFilterMode::Linear,
                Overlay::OgreTextureFlags::None,
                g_state.textureHandle)) {
            overlay->UnregisterUIDrawCallback(g_state.drawHandle);
            g_state = ExampleState{};
            return false;
        }

        if (!events->RegisterWindowCloseCallback(
                &OnWindowClose,
                g_state.windowCloseHandle)) {
            ReleaseTexture();
            overlay->UnregisterUIDrawCallback(g_state.drawHandle);
            g_state = ExampleState{};
            return false;
        }

        g_state.visible = true;
        return true;
    }

    void StopExample() {
        if (!g_state.overlay) {
            return;
        }

        g_state.visible = false;
        if (Event::EventManager* events =
                Event::GetEventManagerInstance()) {
            if (g_state.windowCloseHandle != 0) {
                events->UnregisterWindowCloseCallback(
                    g_state.windowCloseHandle);
            }
            if (g_state.deinitHandle != 0) {
                events->UnregisterStartGameDeinitCallback(
                    g_state.deinitHandle);
            }
        }
        ReleaseTexture();
        if (g_state.drawHandle != 0) {
            g_state.overlay->UnregisterUIDrawCallback(g_state.drawHandle);
        }
        g_state = ExampleState{};
    }
}

extern "C" __declspec(dllexport) void RextPlugin_Start(void) {
    StartExample();
}

extern "C" __declspec(dllexport) void RextPlugin_Stop(void) {
    StopExample();
}
```

这个模板的每帧工作只有三步：取得当前帧绘制回调、确认纹理为 `Ready`、向背景 draw list 提交一个矩形。纹理查找、设备恢复、原生句柄解析和采样覆写由 `RExtCore` 处理，子插件不接触 DX9/OpenGL 句柄。组件本身只负责目标位置、尺寸、逻辑 UV 和显示颜色。

## 2. 绘制方式的选择

`DrawOgreTexture()` 直接接收 `pMin` 和 `pMax`，适合固定位置 HUD、背景图层或自己计算布局的组件。上面的模板只进行两次 UV 比较和一次 `AddImage` 提交。

如果组件是普通 ImGui 窗口里的控件，改用 `ImageOgreTexture()`：

```cpp
ImGui::Begin(u8"Example");
Overlay::ImageOgreTexture(
    g_state.textureHandle,
    ImVec2(160.0f, 160.0f),
    ImVec2(0.0f, 0.0f),
    ImVec2(0.5f, 0.5f),
    ImVec4(0.0f, 0.0f, 0.0f, 0.0f),
    ImVec4(1.0f, 104.0f / 255.0f, 48.0f / 255.0f, 184.0f / 255.0f));
ImGui::End();
```

它沿用 `ImGui::Image` 的光标布局，因此可以直接和 `SameLine()`、按钮、文本组合。纹理未 `Ready` 时不会占用布局或提交非法绘制。

需要自定义顶点、旋转或其他图元时，使用标准 ImGui API：

```cpp
Overlay::OgreTextureInfo info{};
if (g_state.overlay->GetOgreTextureInfo(
        g_state.textureHandle, info) &&
    info.status == Overlay::OgreTextureStatus::Ready) {
    ImVec2 uv0{};
    ImVec2 uv1{};
    Overlay::MapOgreTextureSubUV(
        info, kLogicalUv0, kLogicalUv1, uv0, uv1);

    ImGui::Image(
        Overlay::OgreTextureRef(g_state.textureHandle),
        ImVec2(160.0f, 160.0f),
        uv0,
        uv1);
}
```

ImGui 1.92.5 的 `ImGui::Image()` 不再接收 tint 参数；需要染色时改用 `ImGui::ImageWithBg()`、`ImDrawList::AddImage()`，或直接使用本文的两个 helper。

## 3. UV 子区域与方向

逻辑 UV 始终以纹理左上角为 `(0,0)`、右下角为 `(1,1)`。只显示一个图集格子时，应把逻辑子矩形的起止点交给 `MapOgreTextureSubUV()` 或绘制 helper，不需要手写后端判断。

- 完整显示：`(0,0)..(1,1)`。
- 2×2 图集左上格：`(0,0)..(0.5,0.5)`。
- 横向 4 格图集的第 1 格：`(0,0)..(0.25,1)`。

DX9 与 OpenGL 3.3+ 下都直接按上述逻辑方向采样。即使是 RTT，也不要额外把 V 改成 `1 - V`，否则画面会上下颠倒。纹理的像素宽高可从 `OgreTextureInfo::width` 和 `height` 取得；显示区域由 `pMin`/`pMax` 或 `ImageOgreTexture()` 的 `size` 决定，两者互不改变。

## 4. 染色与透明度

绘制颜色会乘到纹理采样结果上：

- 保持原色、只降低不透明度：使用白色 RGB 加目标 Alpha，例如 `IM_COL32(255, 255, 255, 184)`；
- 把白底透明边图标染成橙红色：使用 `IM_COL32(255, 104, 48, 220)`；
- 黑色区域乘任何 RGB 仍为黑色，透明区域的 Alpha 仍为 0。

`DrawOgreTexture()` 使用 `ImU32`；`ImageOgreTexture()` 使用 `ImVec4`，分量范围是 `0.0f..1.0f`。Alpha 只影响该次 ImGui 绘制，不会修改游戏原纹理。

## 5. 接入自带 RTT 的插件

如果纹理由本插件创建，适配时只需改变三处：

1. 使用 `OgreTextureRefMode::HoldRef` 注册，让注册保持该纹理资源存活；对自建 RTT 可同时添加 `OgreTextureFlags::IsRenderTarget`。
2. 资源拥有者仍负责停止 RTT 更新，并在销毁时移除自己的 `Viewport`、`RenderTexture`、渲染监听器和其他生产者对象。`ReleaseOnMapSwitch` 或 `UnregisterOgreTexture()` 不会替插件执行这些动作。
3. 把正常退出清理注册到 `StartGameDeinit`，把窗口关闭清理注册到 `WindowClose`，两者调用同一个幂等函数：

```cpp
void CleanupOwnedGraphics() noexcept {
    g_state.visible = false;

    // 先注销纹理引用，再停止并销毁本插件拥有的 RTT 生产者。
    ReleaseTexture();
    DestroyOwnedRttAndProducer(); // 由插件按自己的 Ogre 对象实现，必须可重复调用
}

Event::GetEventManagerInstance()->RegisterStartGameDeinitCallback(
    CleanupOwnedGraphics,
    g_state.deinitHandle);
Event::GetEventManagerInstance()->RegisterWindowCloseCallback(
    CleanupOwnedGraphics,
    g_state.windowCloseHandle);
```

`DestroyOwnedRttAndProducer()` 是业务适配点，不属于公共纹理 API。`StartGameDeinit` 和 `RextPlugin_Stop()` 都需要调用它；`WindowClose` 尤其重要，因为窗口关闭可能发生在失焦或设备丢失状态，插件必须先于游戏原始窗口处理销毁自己拥有的图形对象。该函数不要创建 UI、阻塞或等待其他线程。

## 6. 接入检查清单

1. 纹理名、资源组与资源拥有者实际创建的名称一致；不确定资源组时可以传 `nullptr` 使用自动检测。
2. 游戏或资源组管理的外部纹理由 `WeakLookup` 观察；插件自行维持生命周期的纹理使用 `HoldRef`。
3. 每帧只绘制 `OgreTextureStatus::Ready` 的纹理；其余状态跳过，不自行调用 Ogre `load()`。
4. 在游戏主线程或渲染线程调用纹理 API；ImGui draw callback 满足此要求。
5. UV 使用左上到右下的逻辑坐标；RTT 不额外翻转 V。
6. 缩放像素素材时可把过滤方式设为 `Point`；需要平滑缩放时保持 `Linear`。
7. `RextPlugin_Stop()` 注销纹理句柄和所有事件/绘制回调；自建 RTT 在 `StartGameDeinit` 与 `WindowClose` 中主动清理。
