# moon-magnetic-earth-chaos — 設計書

## ディレクトリ構成

```
moon-magnetic-earth-chaos/
├── PROMPT.md
├── README.md (未作成)
├── CONVERSATION.md (未作成)
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── design.md
└── src/
    ├── index.html          # メインシミュレーター
    ├── summary.html        # 冒頭テロップ用
    └── narration-script.json (ナレーション作成後)
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| Canvas 2D API | ブラウザ標準 | 地球・月・パーティクル描画 |
| RequestAnimationFrame | ブラウザ標準 | 60fps アニメーションループ |
| CSS Animation | ブラウザ標準 | summary.html の演出 |

外部ライブラリなし（バニラ JS のみ）

## コンテナレベルのデータフロー

```mermaid
graph LR
  Browser -->|HTTP GET :8888| nginx
  nginx -->|/usr/share/nginx/html/| StaticFiles
  StaticFiles -->|index.html / summary.html| Browser
```

## モジュールレベルのデータフロー

```mermaid
graph TD
  RAF[requestAnimationFrame] --> update
  RAF --> draw

  update --> |phase=moon-removed| ChaosCalc[カオス軸計算]
  update --> |phase=field-removed| SolarWind[太陽風パーティクル更新]
  update --> HUDUpdate[HUD数値更新]

  ChaosCalc --> |axialTilt| State
  SolarWind --> |atmosphere, radiation| State

  draw --> drawStars[背景星描画]
  draw --> drawSunGlow[太陽光演出]
  draw --> drawMagneticField[磁力線描画]
  draw --> drawEarth[地球描画]
  draw --> drawMoon[月描画]
  draw --> drawAurora[オーロラ描画]
  draw --> drawSolarParticles[太陽風パーティクル描画]

  State --> draw
```

## イベントシーケンス

| フェーズ | トリガー | 変化 |
|--------|---------|------|
| normal | 起動時 | 地軸23.5°固定、月公転 |
| moon-removing | REMOVE MOON ボタン | 月がフェードアウト |
| moon-removed | 1.5秒後 | 地軸カオス開始、KILL MAG FIELD ボタン表示 |
| field-removing | KILL MAGNETIC FIELD ボタン | fieldStrength が 0 へ減衰 |
| field-removed | fieldStrength=0 | 太陽風ON、大気侵食、オーロラ拡大 |

## 演出テクニック

- **地軸カオス**: 3周波数重畳サイン波（Laskar 研究の圧縮近似）
- **磁力線**: ベジェ曲線、パルスアニメーション付き
- **太陽風**: 磁場あり→磁力線に沿って偏向、磁場なし→大気に衝突し侵食
- **オーロラ**: 極付近の楕円、磁場消滅後に赤道方向へ拡大
- **HUD**: カラー変化でクリティカル状態を視覚化
