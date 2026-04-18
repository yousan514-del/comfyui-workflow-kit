# LoRA Training Log — Custom Character LoRA

## 概要 / Overview

`ComfyUI_trained_lora_640_steps_00001_.safetensors` — **自作キャラクターLoRA**

waiIllustriousSDXL v1.60 をベースに、オリジナルキャラクター「NetaYume Lumina」の
一貫した外見・画風を保持するためにトレーニングした LoRA。

---

## 🗒 制作の経緯 / Creation Story

> **「なぜ自分でトレーニングしたか」**

ComfyUI でアニメイラストを量産し始めたとき、最大の問題は **キャラクターの一貫性** だった。
同じプロンプトを使っても、髪の色・目の形・衣装がバラバラになる。
pixiv に投稿するためには「シリーズとして認識されるビジュアル資産」が必要だと気づいた。

Civitai に近いキャラLoRAを探したが、自分の「メタバース大学の研究者」という世界観に
合うものはなかった。**自分で作るしかない**という結論に至った。

トレーニングデータは手動で厳選した20枚程度の高品質生成画像を使用。
640ステップという短いトレーニングだが、キャラクターの特徴（銀髪・青い瞳・
研究者風衣装）を十分に学習している。

---

## Training Configuration

| Parameter | Value | Notes |
|-----------|-------|-------|
| Base model | waiIllustriousSDXL v1.60 | SDXL系アニメモデル |
| Training tool | ComfyUI (built-in trainer) | |
| Steps | **640** | 過学習を避けるため少なめに設定 |
| Learning rate | default | |
| Network rank | 32 (推定) | safetensors size: 98MB |
| Network alpha | 16 (推定) | |
| Trigger word | `netayume_lumina` | |
| Resolution | 1024×1024 | |
| Training images | ~20枚 | 手動キュレーション |

---

## Dataset Design / データセット設計

```
training_dataset/
├── 001.png  + 001.txt  "1girl, silver hair, blue eyes, researcher outfit, ..."
├── 002.png  + 002.txt  "1girl, silver hair, ponytail, lab coat, ..."
├── 003.png  + 003.txt  "1girl, silver hair, classroom, hologram, ..."
...
└── ~20 images total
```

**キュレーション基準:**
- 品質スコア 80点以上（`quality_eval.py` で確認）
- 顔・全身・バストアップ・横顔を均等に含む
- 同一衣装で複数の構図・アングル
- 背景にバリエーションをつける（背景過学習を防ぐ）

---

## Training Process

```
[1] データセット準備
    quality_eval.py で80点未満を除外
    → 高品質画像のみ training_dataset/ に移動

[2] キャプション生成
    qwen35_image2caption.json で各画像にキャプション
    → 手動で確認・修正

[3] ComfyUI でトレーニング開始
    Network rank: 32, alpha: 16
    Steps: 640 (チェックポイント: 160, 320, 480, 640)

[4] 各チェックポイントで品質確認
    t2i_illustrious_lora.json でテスト生成
    → 640ステップが最もバランスが良かった
```

---

## Results / 結果

### Before (LoRAなし)
- キャラクターの外見が毎回変わる
- "silver hair researcher" でもばらつきが大きい

### After (LoRA適用、strength 0.8)
- 銀髪・青い瞳の一貫性が大幅に向上
- 衣装のスタイルが固定される
- 世界観（メタバース・研究者）との親和性が高い画像が生成される

### Usage in production
```python
# t2i_illustrious_lora.json での適用例
LoRA: ComfyUI_trained_lora_640_steps_00001_.safetensors
Strength: 0.8  (0.7-0.9 が最適レンジ)
Trigger: "netayume_lumina, 1girl"
```

---

## Second Iteration: test1-2.safetensors

| Parameter | Value |
|-----------|-------|
| Base model | waiIllustriousSDXL v1.60 |
| Steps | 推定 ~500 |
| File size | 82MB (rank 28相当) |
| Purpose | スタイル強化・実験版 |

**経緯:** 640ステップ版の弱点（手のディテール、複雑な背景での崩れ）を
補完するため、追加データ（複雑な構図・手のクローズアップ）を加えた
第2世代LoRA。現在も実験中。

---

## Lessons Learned / 学んだこと

1. **640ステップは十分すぎる** — それ以上は過学習のリスクが高い
2. **キャプション品質が肝心** — キャプションが曖昧だとLoRAも曖昧になる
3. **データの多様性 > 量** — 20枚でも角度・構図・表情が多様なら効果的
4. **strength 0.8が黄金比** — 0.9以上は個性が強くなりすぎる
5. **品質フィルタリングは必須** — 低品質画像をデータに入れると顕著に影響が出る

---

## Files

| File | Size | Description |
|------|------|-------------|
| `ComfyUI_trained_lora_640_steps_00001_.safetensors` | 98MB | Main character LoRA v1 |
| `test1-2.safetensors` | 82MB | Style enhancement LoRA v2 (WIP) |

---

*Trained locally on RTX 4070 12GB · waiIllustriousSDXL v1.60 · Feb 2026*
