# BlackEngine-Demo3D

独立 git demo 仓库。**不是** BlackEngine 主仓模块，不修改主仓 / wang 仓库任何文件。
纯 Wang 实现的小型 3D 玩法 demo：软件光栅 + 确定性玩法，无 GPU / FFI 依赖，可在 APK / 无 GPU 环境运行。

## 玩法

旋转的玩家立方体在地面网格上移动；三座浮动金字塔是目标。用显式输入驱动，
靠近目标（XZ 距离 < 0.95）时按 action 拾取，得分 +1。

输入映射（demo 不读真实键盘，键盘只由宿主映射到 `Input` 传入 `step`）：

| 键（约定） | Input 字段 |
|---|---|
| W / S | `dz = +1 / -1` |
| A / D | `dx = -1 / +1` |
| Q / E | `orbit = -1 / +1`（相机环绕） |
| Space | `action = true`（拾取） |

`step(state, input, dt)` 是纯函数：无墙钟、无随机源、无可变模块全局。同一输入流双跑逐字段一致。

## 依赖边界

**自带最小实现**，`wang.toml` 无 git+tag 依赖：

| 本地模块 | 作用 | 与 BlackEngine 的关系 |
|---|---|---|
| `src/wmath.wang` | Vec3 / Mat4 / 透视 / look_at | 只读参考 `src/core/bmath.wang`，重写子集 |
| `src/bits.wang` | 算术 XOR（Wang 无位运算） | 参考 `src/core/png.wang`，本地构建查找表，无全局可变状态 |
| `src/frame.wang` | RGB8 帧缓冲 + 深度三角形填充 + frame_hash | 参考 `src/core/image.wang`，自写最小光栅 |
| `src/png.wang` | 纯 Wang PNG 编码（stored DEFLATE） | 参考 `src/core/png.wang` |
| `src/image_io.wang` | `fs.write_bytes` 落盘 | 参考 `src/core/image_io.wang` |
| `src/shot_check.wang` | PNG 签名 / IHDR / 非黑像素校验 | 参考 `src/tools/visual_verify.wang` |
| `src/demo3d.wang` | 玩法 + 渲染 + `run_demo` | 新代码 |

未使用 BlackEngine 的 GPU / Vulkan 路径；**无可选 GPU 分支**，因此无需 `vk.linked()` 保护。
若将来接入 GPU，必须显式保护 `if !vk.linked() { return; }`，且不得静默降级。

## 命令（仓库根目录，PowerShell）

```powershell
$w = "$env:USERPROFILE\Desktop\Code\neko233-Projects\wang\target\debug\wang.exe"

& $w check src\main.wang
& $w run src\main.wang                         # 解释器跑，落三张 PNG + 打印证据
& $w build-bin src\main.wang --backend native --no-plugins -o build\demo3d
& .\build\demo3d\blackengine-demo3d.exe         # native AOT 跑（更快）

& $w test tests\demo_3d.test.wang -j 1           # 解释器套件
& $w test tests\demo_3d.test.wang -j 1 --native   # native 套件
```

## 视觉证据

`build/shots/demo3d-start.png`（起始）、`demo3d-mid.png`（旋转/移动后）、
`demo3d-end.png`（目标命中后，得分 1）。尺寸 96x72，8-bit RGB PNG。
测试校验：三张 PNG 签名 + IHDR 尺寸（解释器快速路径）、起始帧 IDAT 完整解码后非黑像素 > 0、三帧 framebuffer 非黑像素 > 0、双跑 `frame_hash` 一致且三帧互不相同。

## Android APK 打包（[blocked] 本机未验证）

参考 wang 仓库 `scripts\build-apk.ps1`：

```powershell
& "$env:USERPROFILE\Desktop\Code\neko233-Projects\wang\scripts\build-apk.ps1" -Jdk "C:\path\to\jdk-17" -AndroidSdk "C:\Android\Sdk"
```

要求：JDK 17+、Android SDK `platforms;android-35` + `build-tools;35.0.0`。
脚本从 wang 仓 `examples\tour.wang` 构建 wasm playground，产出 `dist\wang-playground.apk`。
**它不是直接打包本 demo**：要把本 demo 装进 APK，需把 playground 的 wasm 入口替换为
`src\main.wang` 的 `wang build --target wasm` 产物（或改 `-SkipAssets` 后替换 assets）。
本仓库未打包 APK：**[blocked]** 本机无 JDK / Android SDK，未验证。

## adb + MuMu 视觉验收（[blocked] 本机未验证）

典型连接（MuMu 默认常为 7555，多开可用 7556 等）：

```powershell
adb connect 127.0.0.1:7555
adb devices
adb install -r dist\wang-playground.apk
adb shell am start -n com.neko233.wang.playground/.MainActivity
```

MuMu 侧需在「设置 → ADB」开启调试；若端口不同以模拟器显示为准。
**本机 MuMu / adb 未安装，以上命令未执行、未验证；不声称跑过模拟器。**
验收替代：离屏 PNG + 测试数字证据。