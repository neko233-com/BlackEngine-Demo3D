# Demo3D 设计说明

## 目标

纯 Wang、确定性、可离屏验收的小型 3D 玩法，作为 Android APK + adb + MuMu 视觉验收的准备件。
主体走软件光栅，无 GPU 依赖，因此无需 `vk.linked()` 保护；APK / 无 GPU 环境同样可跑。

## 状态机

```
State { t, yaw, cam_yaw, px, py, pz, score, flash, targets:List<Target> }
Input { dx, dz, orbit, action }
step(s, input, dt) -> State    // 纯函数，克隆状态后修改返回
```

- `yaw` 每帧固定 `dt * 1.1` 自增（旋转立方体）
- `cam_yaw` 由 `orbit` 驱动相机环绕
- `px/pz` 由 `dx/dz` 以 `4.8 * dt` 移动，钳制在 ±3.1
- `py` 是 `0.55 + 0.07*sin(t*3)` 的确定性浮动
- `action` 时对每个未拾取目标做 XZ 距离判定，< 0.95 则 `taken=true`、`score+=1`、`flash=0.5`
- `flash` 按 `dt` 衰减；无墙钟、无随机源

## 渲染管线（软件）

1. 背景清屏为深蓝 `(18,24,38)`
2. 相机：半径 7.2、俯仰 0.46 rad、环绕 `cam_yaw`，`look_at(0,0.55,0)`
3. `perspective(58deg, aspect, 0.1, 100) * look_at`
4. 几何：6x6 棋盘地面（72 三角）、3 座金字塔（各 6 三角，命中后变地面标记）、玩家立方体（12 三角）
5. 每三角：世界法线翻向外侧 → `shade = 0.34 + 0.66*max(0, dot(n,-L))` → 顶点投影 + 透视除法
6. 深度排序（远到近）+ 屏幕空间重心坐标三角形填充 + 逐像素深度测试
7. HUD：左上角按得分画方块，命中时上下边缘闪条

## 确定性

- `run_demo` 对同一组三状态渲染两遍，逐帧比较 `frame_hash`；不一致写 -1 并使 `hash_stable=false`
- 三帧哈希互不相同（旋转 / 移动 / 命中均可从像素验证）
- 测试双跑 `step` 输入流逐字段比对；`shot_check.inspect_header` 校验三张 PNG 签名/尺寸，`inspect` 完整解码起始帧并计非黑像素（解释器里全解码三张太慢）

## 限制

- 无真实键盘 / 触摸输入：由宿主把输入映射为 `Input` 传入 `step`
- 无 GPU / Vulkan / 阴影 / 纹理；刻意保持软件路径以保证 APK 可跑
- PNG 为 stored DEFLATE（无压缩），只保证像素正确与可解码
- 三帧尺寸 96x72：解释器中 PNG CRC 与解码昂贵，刻意小规模；native 更快
- APK / adb / MuMu：[blocked] 本机未安装、未执行