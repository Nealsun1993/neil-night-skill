# Neil Monochrome Night

> A Codex skill for atmospheric night-scene reconstruction.

把普通的夜景或低光环境照片，重构为具有工业雾霾、城市光污染与补色冲突的 9:16 竖幅夜景。它不是一层赛博朋克滤镜：skill 会先识别原图的地点特征和空间关系，再重新组织构图、光源、空气与地面，让结果保留原场景的辨识度，同时获得完整的视觉叙事。

## 效果对比

上半部分是原始手机夜景，下半部分是 Skill 重构结果。四组案例覆盖建筑、社区步道、城市水岸与商业空间。

<p align="center">
  <img src="examples/01-hotel-before-after.jpg" width="48%" alt="建筑夜景重构前后对比">
  <img src="examples/02-walkway-before-after.jpg" width="48%" alt="社区步道夜景重构前后对比">
</p>
<p align="center">
  <img src="examples/03-harbor-before-after.jpg" width="48%" alt="城市水岸夜景重构前后对比">
  <img src="examples/04-supermarket-before-after.jpg" width="48%" alt="商业空间夜景重构前后对比">
</p>

## 特点

- **保留地点 DNA**：锁定建筑轮廓、道路走向、店面结构、树线等 2–4 个关键锚点。
- **重构 9:16 画面**：围绕上部空气场、中部场景和下部材质场重新组织竖幅构图，而不是简单拉伸或补边。
- **强调补色冲突**：以大面积冷色环境场对抗更小、更亮的红、粉、琥珀或暖白光源。
- **塑造污染空气**：用工业颗粒、雾霾、距离衰减和城市天光形成有颜色的夜空与纵深。
- **按场景选择天气**：支持干燥污染雾、雨后湿地、正在下雨、水面与室内凝结；雨不是每张图的必选项。
- **让光落到真实材质上**：光源、空气散射、建筑响应与破碎反射必须能够互相对应。
- **控制画面重量**：通过留白、物件密度、光源层级和材质细节调节轻重，不靠压暗曝光制造“高级感”。
- **场景内文字**：默认生成一处与建筑结合的两词英文短句，也可以指定精确文字或关闭文字。

## 安装

将仓库克隆到 Codex 的 skills 目录：

```bash
git clone https://github.com/Nealsun1993/neil-night-skill.git \
  ~/.codex/skills/neil-monochrome-night-v0-1
```

也可以下载 ZIP，解压后把整个目录放到：

```text
~/.codex/skills/neil-monochrome-night-v0-1
```

重新打开 Codex 会话后即可调用。

## 使用

在 Codex 中附上一张环境主导的夜景或低光照片，然后直接调用 skill，例如：

```text
使用 $neil-monochrome-night-v0-1 改造这张夜景照片，保留建筑和道路特征，生成 9:16 竖图。
```

你还可以追加具体要求：

```text
使用 $neil-monochrome-night-v0-1 处理这张图。保留雨后湿地，但不要正在下雨；主色采用蓝红对抗，不要新增文字。
```

处理多张照片时，skill 会逐张分析，并在天气、色彩组合、文字和构图上避免机械重复。源文件不会被覆盖。

## 目录结构

```text
neil-night-skill/
├── SKILL.md                       # 核心工作流与验收门
├── agents/openai.yaml             # Codex 中的显示信息与默认调用语句
├── references/
│   ├── style-kernel.md            # 风格关系、光色结构与失败方向
│   └── typography.md              # 场景内文字规则
├── examples/
│   └── *-before-after.jpg          # 公开效果对比图
├── LICENSE                         # MIT 许可证
└── README.md                       # 安装、使用与案例说明
```

Codex 执行时以 `SKILL.md` 和 `references/` 为主要运行材料；`examples/` 只用于展示，不参与运行。

## 限制

- 更适合建筑、街道、社区、店面、室内空间与城市水岸等环境照片，不适合主体必须严格保真的近景人像或产品照。
- 这是受原图约束的场景重构，不是逐像素忠实调色；外围几何、天气、次要物件和构图可能被合理调整。
- 场景内文字的拼写与排版效果仍取决于所使用的图像生成模型，必要时需要再次生成或后期校正。
- 输出比例和分辨率受图像工具能力影响；当结果偏离 9:16 时，可能需要重新生成、扩图或场景感知裁切。
- 本仓库提供 Codex skill，不包含图像生成模型、服务额度或第三方 API。

## License

[MIT](LICENSE) © 2026 Nealsun1993
