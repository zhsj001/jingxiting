# 音频与资源替换说明

静息庭**默认零音频文件**：所有音效与环境音都用 WebAudio API 实时合成，
所以 `npm install` 之后不需要下载任何素材，`npm run dev` 直接可用。

但如果你想换成真实录音（自己的木鱼声、雨声等），按下面的规则放文件即可，
**不需要改任何代码**——程序启动时会自动检测并优先使用你的文件。

---

## 一、放文件

把音频文件放进本目录 `public/audio/`，命名为下列文件名之一：

| 文件名 | 用途 | 规格建议 | 缺失时行为 |
|---|---|---|---|
| `woodfish.mp3` | 叩木鱼的单次音效 | mp3 / wav，0.2–1.5 秒 | 回落到合成音 |
| `beads.mp3` | 拨动念珠的单次音效 | mp3 / wav，0.5–3 秒 | 回落到合成音 |
| `bow.mp3` | 俯身致意的一记磬声 | mp3 / wav，1–4 秒 | 回落到合成音 |
| `ambience-rain.mp3` | 「听雨」房间的循环环境音 | mp3，30 秒以上，**必须无缝** | 回落到合成雨声 |
| `ambience-dusk.mp3` | 「晚照」房间的循环环境音 | 同上 | 回落到合成音 |
| `ambience-bamboo.mp3` | 「竹影」房间的循环环境音 | 同上 | 回落到合成音 |
| `ambience-night.mp3` | 「夜阑」房间的循环环境音 | 同上 | 回落到合成音 |
| `ambience-empty.mp3` | 「空室」房间的循环环境音 | 同上 | 回落到合成音 |

> 环境音文件会被 `loop` 循环播放，请使用**首尾衔接自然**的素材，
> 否则循环点会有明显的接缝。可用 `ffmpeg -i in.wav -af "afade=t=out:st=28:d=2,afade=t=in:st=0:d=2" out.mp3` 做首尾淡入淡出。

## 二、如何生效

1. 把文件放进 `public/audio/`
2. 重启开发服务器（`npm run dev`），或重新构建（`npm run build`）
3. 打开浏览器控制台，会看到这样的提示，说明替换成功：

```
[静息庭] 已载入自定义音频：woodfish.mp3
```

如果没有任何提示，说明文件没被找到——检查文件名是否完全一致、扩展名是否为 `.mp3`。

## 三、其他资源

**3D 场景的全部几何体都是程序化生成的**（`src/core/builders.js`），
不依赖任何 `.glb` / `.gltf` 模型文件，也不使用任何贴图图片。

唯一的一张贴图是浮尘粒子的圆形柔光，它由 Canvas 在运行时实时绘制
（`buildMotes` 函数内），无需替换。

如果你想换成实拍素材，请修改 `src/core/builders.js` 中的 `buildMotes`，
把 `CanvasTexture` 换成 `new THREE.TextureLoader().load('/textures/dust.png')`，
并把对应文件放到 `public/textures/`。

## 四、音量

音量在页面右上角的设置里调节（`SettingsPanel.vue`），
控制的是 WebAudio 的 master gain，范围 0–100%。

三个音量层级的结构（`src/core/audio.js`）：

```
master gain  ←  用户音量
  ├── sfxGain      ← 交互音效（木鱼 / 念珠 / 磬 / 房间过场）
  └── ambienceGain ← 环境音（雨 / 暮色 / 竹叶 / 夜虫 / 空室）
```

`ambienceGain` 的开关按钮就在设置浮层里，标题是「环境音」。
