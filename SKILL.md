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
need  = max(ex, ey)            # 只取「相机自身屏幕平面」上的包围盒投影
d     = (need/fill) / (2·tan(fov/2))
```

**`need` 里不要放深度 `ez`。** 把包围盒的深度方向也算进去，会让 `need` 虚高、
相机被推到很远，主体在画面里只剩几个像素。正确做法是把 bbox 投影到相机的
right / up 两个轴上取 `max(ex, ey)`。

相机朝向永远 lock 到主体中心：`(center - loc).to_track_quat('-Z','Y').to_euler()`。

### 三个必踩的坑

| 坑 | 症状 | 修法 |
|---|---|---|
| 俯角太大 | 整帧纯黑 | `floor_z` 限制相机最低高度 |
| 主体是「飞行轨迹并集」 | 相机退到 37 米，人变像素 | `bbox_frames: "last"` 按落点取景 |
| 物体初始 scale 太小 | 主体在画面里几个像素 | 先确认 bbox 真实尺寸，别按"应该有"估 |
| `need` 混进了深度 | 距离虚高、主体太小 | 只用屏幕平面投影 `max(ex, ey)` |

## 3.5 窄场景的机位约束（走廊 / 巷子 / 电梯井）

**只夹 `floor_z` 是不够的，侧面也会穿墙。**

在 4.6 米宽的巷子里拍侧面跟拍、环绕、斜 45° 机位时，闭式解算出的距离会把相机
推到墙体实心内部，**整帧纯黑**，而且不报错。实测 14 镜里有 5 镜中招。

修法：给相机加一个「通道约束」——超限时绕主体**旋转**到通道内，保持距离不变：

```python
def clamp_to_corridor(p, center, floor_z, limit=1.85):
    rel = p - center
    if abs(rel.x) > limit:
        horiz = math.hypot(rel.x, rel.y)
        nx = limit * (1 if rel.x > 0 else -1)
        ny = math.sqrt(max(horiz*horiz - nx*nx, 0.04)) * (1 if rel.y >= 0 else -1)
        p.x, p.y = center.x + nx, center.y + ny
    p.z = max(p.z, floor_z)
    return p
```

三条配套纪律：

1. **逐帧夹，不是只夹基准机位。** 运镜（`orbit`/`track`/`pan`）的每一帧位置都要过一遍
   `clamp_to_corridor`，只夹 `solve()` 算出的基准点没用。
2. **场景里的道具也要让路。** 机位被夹到 `|x| ≤ 1.85` 之后，贴墙道具的内沿必须 > 1.9，
   否则空调外机、垃圾桶会正好挡死镜头（实测 S10 整镜被一台外机遮掉）。
3. **窄场景里 `azimuth` 别超过 ±60°。** 超出后约束会把机位拉回侧前方，取景角度和你写的不一样，
   不如一开始就把角度写小。

## 4. 材质灯光（确定性渲染）

`materialize.py` 给白模加材质 + 三点光 + 世界环境，EEVEE 直接渲出有质感的画面。

**为什么走确定性渲染**：同一 .blend、同一帧，渲一百次都一样。角色一致性 100%，
不存在 AI 抽卡漂移。代价是几何是方块，质感要自己做。

**EEVEE 没有 Z pass**。要深度图用 Mist pass（原生支持，参数按包围盒归一化），
或材质覆盖（Geometry.Position → 到相机距离 → Map Range → Emission）。

## 4.5 特效道具与镜头剔除

**特效是白模里最容易翻车的东西**，因为它发光、面积大、还会动。

| 症状 | 根因 | 修法 |
|---|---|---|
| 整屏白条 | 刀光弧做成了实心圆盘，挡在相机和主体之间 | 用沿弧排布的小方块带（`add_arc`），并且弧心放在**交手点**而不是相机前 |
| 特写糊成大白球 | 用大球当雨雾 | 改成贴地极扁薄片（z 0.004）+ 低 alpha |
| 远景里飘着别镜头的角色 | 没做逐镜剔除 | 见下 |
| 特效在不该出现的镜头里闪 | 特效自身的显隐关键帧被镜头剔除覆盖了 | 特效的显隐由它自己的时间轴管，**不要**和角色剔除混在同一套逻辑里 |

**逐镜角色剔除**（多角色必做）：每个镜头只保留该镜的主体，其余角色整段隐藏。
用 `hide_render` + CONSTANT 插值，每个镜头起始帧打一个关键帧：

```python
for ob in character_meshes:
    for s in shots:
        hidden = not any(ob.name.startswith(p) for p in s["show"])
        ob.hide_render = bool(hidden)
        ob.keyframe_insert("hide_render", frame=s["frame_start"])
    # 关键帧插值必须 CONSTANT，否则显隐会插值出半透明/闪烁
```

**坑**：想让某个零件在镜头里消失，用 `scale → 0.001`，不要用 `hide_render`。
`hide_render` 的关键帧会和镜头剔除打架，导致 bbox 计算把它算进去、主体被推远。

**坑**：判断"这个物体属于哪个角色"要用 `ob.name.startswith(prefix)`，
不是 `prefix in subject_list`（后者是整串相等，`A_` 匹配不上 `["A_scabbard"]`）。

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

### 同一件事的三条 H3 通路

白模喂 H3 现在有三条路，**能力相同、交付方式不同**，别混着记：

| 通路 | 形态 | 采样可控性 | 适合 |
|---|---|---|---|
| AICG3D 节点包 | 本地 ComfyUI 自定义节点 | ❌ 只能 steps + sampler | 批量稳定出片 |
| MiniMax H3 云 API | `POST /v2/video_generation` | ❌ 完全黑盒 | 没有 GPU 机器、要省事 |
| comfy-core 原生节点 | `MiniMaxH3ReferenceToVideo` + `ManualSigmas` | ✅ 任意 sigma 序列 | 追高遵循度（渐进采样） |

**云 API**（实测请求体）：

```
POST {base}/v2/video_generation        Authorization: Bearer <key>
{ "model": "MiniMax-H3",
  "content": [
    {"type": "text",      "text": "<prompt>"},
    {"type": "image_url", "image_url": {"url": "..."}, "role": "reference_image"},
    {"type": "video_url", "video_url": {"url": "..."}, "role": "reference_video"} ],
  "resolution": "768p", "duration": 4, "ratio": "16:9", "aigc_watermark": false }
→ {"task_id": "..."}    轮询 GET {base}/v2/query/video_generation/{task_id}
```

**原生节点链**（要自定义 sigma 就只能走这条，AICG3D 渲染节点没有 sigmas 输入）：

```
UNETLoader → CLIPLoader(type="minimax") → VAELoader ×2
  → MiniMaxH3ReferenceToVideo(clip, vae, audio_vae,
        ref_images.ref_image_0..6, ref_videos.ref_video_0..2,
        ref_audios.ref_audio_0..2, prompt, width, height, length)
  → BasicGuider / RandomNoise / KSamplerSelect / ManualSigmas
  → SamplerCustomAdvanced → VAEDecode + VAEDecodeAudio → VHS_VideoCombine
```

### H3 硬限制（踩一次记一辈子）

| 项 | 限制 | 后果 |
|---|---|---|
| 参考图片 | ≤ 9 张（原生节点只有 7 个槽） | 超出直接 400 |
| 参考视频 | ≤ 3 个 | 超出 400 |
| 参考音频 | ≤ 3 段；三类合计 ≤ 12 | 超出 400 |
| 至少一个参考 | 图/视频/音频任一 | 全空 = 400 |
| 时长 | **4–15 整数秒** | 白模 3 s 也得请求 4 s，生成后裁到 3 s |
| prompt | ≤ 7000 字符 | 超出 400 |
| 产出链接 | **24 小时过期** | 生成后必须立刻下载 |
| 本地素材 | 服务端自己下载 | 本地路径读不到，必须先传公网无鉴权 URL |

### 提示词必须点名分工

H3 是多模态参考，**不点名它会把白模里的方块人当成角色本身**，给方块贴材质。

```
Video 1 是动作与运镜的唯一来源：完全沿用其走位、肢体动作、镜头运动、构图与节奏。
Image 1 是角色 A 的唯一外观来源：只取面部、发型、服装；不要沿用 Video 1 里方块人的外形。
【约束】人物比例写实、无文字水印、无多余肢体、画面不要出现方块人外观。
```

H3 没有独立的 negative 字段，负面词塞进 `【约束】`。

**白模交出去之前必须满足**：clip 无 burn-in 字幕、满画幅无黑边、每镜 4–6 s、物体尺寸合理。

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

### ffmpeg 三个坑

1. **PNG 序列的起点必须是 `0001`**。Blender 按**场景帧号**命名，S02 的第一帧叫 `0097.png`，
   ffmpeg 的 `-i %04d.png` 只从 1 开始找，会报 `Could find no file or sequence`。
   渲完先按镜头内顺序重编号，或者让渲染脚本用 `frame_start` 归零的相对帧号。
2. **drawtext 里的 Windows 路径要转义冒号**（`C\:/Windows/Fonts/arial.ttf`），
   否则 filter 解析直接报 `No option name near`。更稳的做法是文字走 `textfile=`。
3. **直拼会花屏**。不同来源的片段 SPS/PPS/时基不一致，必须先各自归一化重编码再 concat。

## 耗时参考

实测环境：集显（无独显，AMD 780M），1344×768。

| 项 | 耗时 |
|---|---|
| 单帧（EEVEE，8 采样，关光追） | ~2.0 秒 |
| 单帧（EEVEE，16 采样，开光追） | ~5.5 秒 |
| 单帧（Cycles CPU，40 采样 + OIDN） | **~37.8 秒** |
| 单镜 96 帧（EEVEE 关光追） | ~3.2 分钟 |
| 14 镜 1392 帧全量（EEVEE 关光追） | ~47 分钟 |
| 首末帧预览（14 镜，50% 分辨率） | ~1 分钟 |

**没有独显就先关掉 EEVEE Next 的光追**：

```python
scene.eevee.use_raytracing = False
scene.eevee.taa_render_samples = 8
```

实测开光追要 5.5 s/帧、关掉 2.0 s/帧，14 镜 1392 帧从 2 小时降到 47 分钟，
而白模预演的画质差别肉眼看不出来。**Cycles 在集显上别碰**——实测 37.8 s/帧，
1392 帧要 14 小时以上；有 NVIDIA 独显时再考虑。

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
