---
name: blender-3d-animation
description: 用 Blender 做真正会动的 3D 动画并导出成片——骨骼绑定、pose 动画、相机运镜、确定性渲染。用于「白模预演」「3D 短片」「让角色动起来」「加运镜」「镜头切换」「角色一致性」「不要 AI 抽卡」这类需求。覆盖绑骨、关键帧、取景反推、材质灯光、逐帧渲染、时长对齐，以及 AI 视频模型喂料的接口。用户说「白模都是静态的」「要运镜」「角度变动」「3D 动画」「blender 动画」时使用。
allowedTools: Read Bash Write Edit
---

# Blender 3D 动画

把「一堆方块」变成「会演、会动、镜头会走」的 3D 短片。

## 什么时候用

- 要 3D 动画短片 / 白模预演
- 角色要抬手、转身、走路（不是整体平移）
- 镜头要推拉摇移、角度变化、镜头切换
- 要给 AI 视频模型喂「动作骨架」（R2V 驱动）
- 要绝对一致性（同一角色每帧一样，不抽卡）

## 铁律（血泪换来的）

**1. 静态白模 + 提示词 = 抽卡。动态骨架 + 提示词 = 重绘。**
差别不在提示词写得多好，在于你给 AI 的是「一张图」还是「一段动作」。

**2. 相机机位别用启发式自动构图。**
「主体必须完整落在画面内」这条规则对特写镜头是错的——特写本来就该切出画面。
实测它会把 2.35 米的脸部特写推到 14.6 米外。用闭式解反推（见下）。

**3. 先渲首帧末帧看构图，再全量渲。**
8 镜 × 96 帧要 8 分钟，首末帧预览只要 12 秒。构图错了重渲 8 次就是 1 小时。

**4. 时长必须对齐。**
白模 2 秒、要求 4 秒，AI 会把后 2 秒自己编。先让白模时长 = 目标时长。

**5. 关键帧插值用 BEZIER，不要 CONSTANT。**
阶梯插值让动作一跳一跳，喂给视频模型会糊成一团。

---

## 标准流程

```
1. build_scene.py    建模 + 绑骨 + 动作关键帧
2. add_joints.py     补关节球（填方块旋转的缝）
3. reframe.py        按 fill/lens/move 反推相机机位
4. render_final.py --preview-frames    先看构图（12 秒）
       ↓ 不对就回 3，改 fill / azimuth / elevation
5. render_final.py   全量渲染（8 镜 ≈ 8 分钟）
6. (可选) batch_r2v.py   白模 clip 当驱动 → AI 重绘
7. assemble.py       归一化 + 拼成片
```

脚本都在 `<repo>/pipeline/04_blender_previs/scripts/`。

---

## 1. 骨骼绑定

**用「顶点组 + Armature 修改器」，不要用 bone parenting。**

bone parenting 依赖 `matrix_parent_inverse` 的精确计算，算错一点骨骼一旋转肢体就飞出去。
刚性蒙皮（每个 mesh 全身顶点权重 1.0 绑到一根骨）是标准做法，Blender 内部按骨骼矩阵直接变换。

```python
# 每块方块完全绑一根骨
vg = ob.vertex_groups.new(name="THANOS.upper_arm.R")
vg.add(range(len(ob.data.vertices)), 1.0, 'REPLACE')
mod = ob.modifiers.new("Armature", 'ARMATURE')
mod.object = arm_obj
```

骨骼层级（方块人够用）：

```
root
└─ spine
   ├─ head
   ├─ upper_arm.L → forearm.L → hand.L
   ├─ upper_arm.R → forearm.R → hand.R
   ├─ thigh.L → shin.L → foot.L
   └─ thigh.R → shin.R → foot.R
```

骨骼 head/tail 必须和网格位置**精确对齐**。验证方法：

```python
h = arm.matrix_world @ bone.head_local      # 骨骼头
c = mesh.matrix_world.translation           # 网格中心
# 两者的差应该在半个肢体长度内
```

## 2. 动作关键帧

```python
pb = arm.pose.bones["THANOS.upper_arm.R"]
pb.rotation_mode = 'XYZ'
for frame, angle in [(97, 0.0), (120, -2.0), (144, -2.0)]:
    pb.rotation_euler = (angle, 0, 0)
    pb.keyframe_insert("rotation_euler", frame=frame)

# 插值必须 BEZIER
for fc in arm.animation_data.action.fcurves:
    for kp in fc.keyframe_points:
        kp.interpolation = 'BEZIER'
```

**关节缝**：方块绕骨骼 head 旋转，接缝必然裂开。在每个关节位置放一个球
（绑到子骨骼、以骨骼 head 为球心），旋转时球跟着转，把裂缝盖住。
`add_joints.py` 就是干这个，实测 16 个球盖住所有接缝。

## 3. 相机运镜

**参数化，不要启发式。**

```json
{
  "camera": "CAM_S05",
  "subject": ["THANOS_head"],
  "lens": 120, "fill": 0.72,
  "azimuth": 0, "elevation": 3,
  "move": "push", "move_amount": 0.12,
  "floor_z": 1.2
}
```

| 参数 | 含义 |
|---|---|
| `subject` | 取景主体（物体名前缀列表） |
| `lens` | 焦距 mm |
| `fill` | 主体占画面比例（0.55 松 / 0.85 紧） |
| `azimuth` | 方位角，0 = 正面，正 = 向右转 |
| `elevation` | 俯仰，正 = 俯视，负 = 仰拍 |
| `move` | `push`/`pull`/`orbit`/`crane`/`pan`/`tilt`/`track`/`static` |
| `move_amount` | 运动幅度 |
| `floor_z` | 相机离地最低高度（防钻地面出黑帧） |
| `hide` | 本镜隐藏的物体前缀（宇宙镜头不要地面） |
| `bbox_frames` | `all`（默认，整段并集）/ `first` / `last` |

**距离是算出来的，不是试出来的：**

```
h_fov = 2·atan(sensor_w/2 / lens)
v_fov = 2·atan(tan(h_fov/2) · res_h/res_w)
need  = max(bbox.x, bbox.y, bbox.z) · 0.9
d     = (need/fill) / (2·tan(fov/2))
```

相机朝向永远 lock 到主体中心：`(center - loc).to_track_quat('-Z','Y').to_euler()`。

### 三个必踩的坑

| 坑 | 症状 | 修法 |
|---|---|---|
| 俯角太大 | 整帧纯黑 | `floor_z` 限制相机最低高度 |
| 主体是「飞行轨迹并集」 | 相机退到 37 米，人变像素 | `bbox_frames: "last"` 按落点取景 |
| 物体初始 scale 太小 | 主体在画面里几个像素 | 先确认 bbox 真实尺寸，别按"应该有"估 |

## 4. 材质灯光（确定性渲染）

`materialize.py` 给白模加材质 + 三点光 + 世界环境，EEVEE 直接渲出有质感的画面。

**为什么走确定性渲染**：同一 .blend、同一帧，渲一百次都一样。角色一致性 100%，
不存在 AI 抽卡漂移。代价是几何是方块，质感要自己做。

**EEVEE 没有 Z pass**。要深度图用 Mist pass（原生支持，参数按包围盒归一化），
或材质覆盖（Geometry.Position → 到相机距离 → Map Range → Emission）。

## 5. 导出

```bash
blender -b scene.blend -P render_final.py -- \
  --shots shots.json --out ./out --resolution 1344x768 --samples 20

# 只看构图
blender -b scene.blend -P render_final.py -- \
  --shots shots.json --out ./preview --preview-frames --skip-video
```

产出：

```
out/
├─ manifest.json
└─ S01/
   ├─ clip.mp4          # 本镜成片
   ├─ frames/0001.png   # 逐帧
   └─ shot.json
```

### 坑：相对路径

Blender 的 `render.filepath` 拿相对路径会解析到**盘符根目录**（`C:\final_preview`）。
脚本里必须 `os.path.abspath()`。

## 6. 时长对齐

```bash
blender -b scene.blend -P retime.py -- --target 4.0
```

把整个时间轴等比伸缩。

**坑**：不能同时遍历 `bpy.data.objects` 和 `bpy.data.actions`——同一批关键帧会被缩放两遍变成 k²。

## 7. 喂给 AI 视频模型（可选）

**先想清楚要不要走这条路。** 实测结论：**画面质量由首帧决定，不是由白模精确度决定。**

白模是方块，R2V 再重绘也只能给方块加材质，变不出人的比例。
要好看的成片，「AI 生成电影级首帧 → I2VA → 超分」通常赢；
要动作精确（走位、道具交接、手势）才轮到 R2V。
对比数据见 `docs/ROUTE_CHOICE.md`。

白模 clip 当**动作驱动**，参考图锁脸，让模型把方块演成真角色。

```bash
python pipeline/05_gateway/r2v_transfer.py \
  <白模clip.mp4> <角色参考图.png> <输出.mp4> "<提示词>" [seed] [steps]
```

节点链（ComfyUI AICG3D）：

```
AICG3D_H3Loader
  → AICG3D_H3MediaLoader(videos=[白模clip], images=[参考图])
  → AICG3D_H3(mode=reference)
  → AICG3D_H3RenderAdvancedWithModel
  → SaveVideo
```

实测：8/8 成功，125~181 秒/镜，动作构图全保住。

### 五个接口坑

0. **R2V 会把白模的语义误解**。白模里 6 个 6 米宽的宝石方块，输出成了彩虹拖尾——
   模型没有「宝石应该小」这个先验，你没告诉它它就自己编。**白模里东西的尺寸要合理**，
   不能因为「反正是白模」就随便放。

1. `context_length` 只能取 **5/22/39/56/73**，填 32768 报 `Context frames must be one of`
2. **不能用 `AICG3D_H3SelectedVideoContext`**（输出多段上下文，渲染器拒绝"只处理单段"），用 `AICG3D_H3`
3. 必填参数缺一个就 400 → 按 `/object_info` 的 default 自动补
4. 工作流 JSON 文件走 cloudflare 一律 502 下不来 → 自己按节点定义拼图

## 8. 拼接

```bash
python pipeline/05_gateway/assemble.py
```

先归一化（统一分辨率/帧率/编码）再 concat，避免不同来源的 SPS/PPS 不兼容。

**坑：素材优先级**。成片片段目录里可能同时有 `S01_r2v.mp4`（新）和 `S01.mp4`（旧 AI 抽卡），
不显式指定就会拼错。用 `ALMA_SOURCE=render|r2v|legacy|auto` 控制。

---

## 验收（别信"渲完了"，看数字）

```bash
python - <<'EOF'
import json, pathlib
from PIL import Image, ImageChops
m = json.load(open("out/manifest.json", encoding="utf-8"))
for s in m["shots"]:
    d = pathlib.Path(s["dir"])
    fs = sorted((d/"frames").glob("*.png"))
    a = Image.open(fs[0]).convert("L")
    c = Image.open(fs[-1]).convert("L")
    px = list(ImageChops.difference(a, c).getdata())
    diff = sum(1 for p in px if p > 12) / len(px) * 100
    clip = d/"clip.mp4"
    print(f'{s["id"]} {len(fs)}帧 clip={clip.stat().st_size//1024}KB 首尾差异={diff:.1f}% '
          f'{"OK" if diff > 5 and clip.stat().st_size > 10000 else "FAIL"}')
EOF
```

**首尾帧差异 < 5% 就是没动。** 这条是唯一能防"以为自己做了动画"的硬指标。

---

## 环境

需要 Blender 3.6+（推荐 4.5 LTS）。脚本用纯 `bpy` + 标准库，不装第三方包。

调用方式：

```bash
blender -b scene.blend -P script.py -- <args>
```

**用 `-b`（后台模式）时注意**：BlenderMCP 之类的插件不会启动 socket server，
`bpy.app.background` 为真时会跳过。纯渲染不需要它。

**ffmpeg**：`-vsync` 已废弃，要改 `-fps_mode passthrough`。
Windows 上如果 PATH 里没有，可以从 `imageio_ffmpeg` 包里找，或者直接装 ffmpeg 并加进 PATH。

## 耗时参考

实测环境：集显（无独显），1344×768，20 采样。

| 项 | 耗时 |
|---|---|
| 单帧 | 1~2 秒 |
| 单镜 96 帧 | 1~2 分钟 |
| 8 镜全量 | 8~10 分钟 |
| 首末帧预览（8 镜） | 12 秒 |

有独显会快很多（EEVEE 主要吃 GPU）。Cycles 在集显上非常慢，不建议。

## 一个完整项目的文件清单

```
<project>/
├─ build_scene.py        # 建模 + 绑骨 + 动作 + 相机
├─ shots.json            # 每镜的取景参数
├─ scene.blend           # build_scene.py 的产物
├─ preview/              # --preview-frames 的产物（首末帧）
└─ out/                  # 全量渲染产物
   ├─ manifest.json
   └─ S01/
      ├─ clip.mp4
      ├─ frames/0001.png
      └─ shot.json
```

`shots.json` 最小结构：

```json
{
  "project": "demo",
  "fps": 24,
  "resolution": [1344, 768],
  "shots": [
    {
      "id": "S01",
      "frame_start": 1,
      "frame_end": 96,
      "camera": "CAM_S01",
      "subject": ["THANOS"],
      "lens": 40,
      "fill": 0.62,
      "azimuth": 0,
      "elevation": -10,
      "move": "push",
      "move_amount": 0.22,
      "floor_z": 0.5
    }
  ]
}
```
