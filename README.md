# IRON TALON 云端渲染包

《铁爪行动 IRON TALON》Code2Video 成片的云端 GPU 渲染包（源码 + CC0 贴图 + 配乐 + 渲染脚本）。

## 云端使用

```bash
cd /root/rivermind-data
curl -L -o iron-talon-render.tar.gz https://raw.githubusercontent.com/lertone/iron-talon-render/main/iron-talon-render.tar.gz
tar -xzf iron-talon-render.tar.gz
cd iron-talon
bash cloud/render.sh
```

脚本依次：安装 Node / ffmpeg / 中文字体 / Chrome → npm ci → 构建 → GPU 自检 → 逐帧录制 16 镜 → 离线渲染音轨 → 剪辑混流。

## 画质档位

```bash
# 4K 母版
RES_W=3840 RES_H=1608 SAMPLES=8 SHADOW=4096 MSAA=8 bash cloud/render.sh
# 只重拍指定镜头
ONLY=s09_crash,s13_attack bash cloud/render.sh
```

产物：film/IRON_TALON_final.mp4（2.39:1 母版）、film/IRON_TALON_final_1080p.mp4（16:9）、分离音轨 sfx.wav / music.wav。
贴图来自 Poly Haven（CC0），出处见 public/tex/CREDITS.json。
