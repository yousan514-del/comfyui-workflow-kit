# comfyui-workflow-kit 🗂️✨

**Production-ready ComfyUI workflows for anime-style AI content creation.**  
Qwen 3.5 in-pipeline LLM · WAN 2.2 Lightning I2V · waiIllustrous XL t2i

> アニメ・メタバースコンテンツ向けComfyUIワークフロー集。日本語テーマ入力から動画まで一気通貫。

---

## Workflows

| File | Type | Description |
|------|------|-------------|
| `t2i_illustrious.json` | Text → Image | waiIllustrous XL ベース。セミリアルアニメ調 |
| `t2i_illustrious_lora.json` | Text → Image + LoRA | LoRA複数スタック対応版 |
| `i2v_wan22_lightning.json` | Image → Video | WAN 2.2 Lightning 4ステップI2V (~10s/clip) |
| `qwen35_theme2prompt.json` | LLM → Prompt | 日本語テーマ → ComfyUI英語プロンプト自動生成 |
| `qwen35_image2caption.json` | Image → Caption | 画像 → pixiv投稿文 (Qwen 3.5 VL) |
| `qwen35_quality_eval.json` | Image → Score | 構図・品質の視覚的評価 (Qwen 3.5 VL) |

---

## System Requirements

| Component | Spec |
|-----------|------|
| GPU | RTX 4070 12GB+ (tested) |
| ComfyUI | Latest (`main` branch) |
| VRAM allocation | t2i: ~6GB / I2V: ~10GB / Qwen: ~4.3GB |
| OS | Windows 11 (Linux compatible) |

> **VRAM tip:** Run Qwen workflows *before* or *after* ComfyUI generation to avoid VRAM conflicts.

---

## Required Models

### Checkpoint
- `waiIllustriousSDXL_v160.safetensors` — [CivitAI](https://civitai.com/models/827184)

### LoRA (for `t2i_illustrious_lora.json` & `i2v_wan22_lightning.json`)
- `Wan2.2-Lightning_I2V-A14B-4steps-lora_HIGH_fp16.safetensors`
- `Anime_artistic_2.safetensors`
- `DetailedEyes_V3.safetensors`
- `Smooth_Booster_v4.safetensors`

### LLM Node (Qwen workflows)
- ComfyUI-LLM-Party or equivalent Ollama-connected node
- Model: `Qwen3.5-4B` via Ollama

---

## Usage / 使い方

### 1. Qwen theme → prompt (推奨スタート)
```
1. qwen35_theme2prompt.json を ComfyUI で開く
2. "Theme (Japanese)" ノードに日本語でテーマを入力
   例: "メタバース大学の仮想教室。AI社員が夕暮れの窓際で思索"
3. Queue → 英語プロンプトが生成される
4. そのプロンプトを t2i_illustrious.json の CLIP ノードにペースト
```

### 2. Text-to-Image
```
1. t2i_illustrious.json を開く
2. CLIPTextEncodeノードにプロンプトを入力
3. Queue → 画像生成
```

### 3. Image-to-Video (WAN 2.2 Lightning)
```
1. i2v_wan22_lightning.json を開く
2. LoadImage ノードに元画像をセット (t2i出力を推奨)
3. "Motion Direction" ノードに日本語で動きを記述
   例: "髪が風に揺れ、背景のホログラムがドリフトする"
4. Queue → 5秒動画が生成される (~10秒/clip on RTX 4070)
```

### 4. Caption & quality check
```
qwen35_image2caption.json → pixiv投稿文
qwen35_quality_eval.json  → 品質スコア + 改善提案
```

---

## Pipeline Integration

これらのワークフローは [anime-pipeline](https://github.com/yousan514-del/anime-pipeline) と統合されています。

```bash
# Pythonから自動実行
py -3 src/comfyui_batch_gen.py --workflow t2i_illustrious --count 20
py -3 src/i2v_batch_gen.py --input-folder drafts/
```

---

## Workflow Architecture

```
Japanese Theme
     │
     ▼  [qwen35_theme2prompt]
English Prompt (booru-style)
     │
     ▼  [t2i_illustrious(_lora)]
Still Image (1024×1024 PNG)
     │
     ├──▶ [qwen35_image2caption]   → pixiv caption
     ├──▶ [qwen35_quality_eval]    → S/A/B/C/D score
     │
     ▼  [i2v_wan22_lightning]
5s Video (MP4 / WEBM)
```

---

## Design Philosophy

- **日本語入力ファースト** — テーマ → 英語プロンプト変換を内包
- **VRAM効率** — Qwen と ComfyUI を時間差実行で12GB以内に収める
- **ワンテーマ多出力** — 同一テーマから静止画・動画・キャプション・評価まで
- **SFW/ポートフォリオ向け** — 全ワークフローはSFWデフォルト

---

## License

MIT — workflows are free to use, modify, and share.

---

*Part of [AI Studio](https://github.com/yousan514-del/anime-pipeline) — anime/metaverse content production system*
