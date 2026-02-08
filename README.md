# LLM Training Artifacts

LLM講座最終課題のトレーニング成果物アーカイブ。

## バージョン比較

| Version | Score | Strategy | Status |
|---------|-------|----------|--------|
| V7.1 | (pending) | SFT + DPO Filtered | 🔄 実行待ち |
| V7.0 | 0.277 | SFT + DPO | ❌ DPO汚染で大幅ダウン |
| V6.1 | 0.58 | SFT only | ✅ ベストスコア |
| V6.0 | 0.50 | SFT only | - |
| V5.2 | 0.42 | SFT only | クリーニング追加 |
| V5.1 | 0.38 | SFT only | - |
| V4.1 | 0.35 | SFT only | - |

## フォルダ構成

```
llm-training-artifacts/
├── README.md
├── notebooks/          # Jupyter Notebooks (.ipynb)
│   ├── v7.1_pending_sft_dpo_filtered.ipynb
│   ├── v7.0_0.277_sft_dpo.ipynb
│   └── ...
└── inference/          # Inference Results (.json)
    ├── v7.0_0.277_sft_dpo.json
    ├── v6.1_0.58_sft_only.json
    └── ...
```

## 命名規則

`v{VERSION}_{SCORE}_{SKILL}.{ext}`

- VERSION: バージョン番号 (例: v7.1)
- SCORE: 評価スコア (例: 0.58, pending)
- SKILL: 使用した学習手法 (sft_only, sft_dpo, sft_dpo_filtered)

## 学習戦略の違い

| Strategy | Description |
|----------|-------------|
| sft_only | SFT(Supervised Fine-Tuning)のみ |
| sft_dpo | SFT + DPO(Direct Preference Optimization) |
| sft_dpo_filtered | SFT + DPO(汚染データフィルタリング済み) |

## 教訓

1. **DPOは慎重に**: V7.0でDPO導入時、汚染データにより0.58→0.277に大幅ダウン
2. **データクリーニングが重要**: V5.2以降のクリーニングで安定したスコア向上
3. **シンプルが強い**: SFTのみのV6.1が最高スコア

---
Generated: 2026-02-08
