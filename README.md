# Yamato_3D

戰艦大和（1945 年 4 月狀態）1:1 GLB 模型的網頁版檔案。只放已驗收的網頁檔與預覽圖；母檔（master GLB、.blend）不放在這裡。

## 資料夾規則

每個模組一個資料夾：

```
<模組>/
  web/        <資產>_web_LOD0.glb、<資產>_web_LOD1.glb、manifest.json
  previews/   預覽圖（WebP）
```

- LOD0：2K WebP 貼圖＋meshopt 壓縮；LOD1：1K 貼圖、較少分段，供遠景或行動裝置。
- `manifest.json` 列出每個檔案的大小、三角面數、glTF Validator 結果與 SHA-256。
- 座標：+Y 向上，艦艏（砲口）朝 +Z，單位公尺。

## 目前內容

| 模組 | 內容 | 驗收 |
|---|---|---|
| `m4m5_aa/` | 12.7 cm 高角砲（防盾式、開放式）、25 mm 三聯裝（防盾式、開放式）、25 mm 單裝、13 mm 聯裝、九四式高射裝置，共 7 種 × LOD0/LOD1 | 2026-12-26 |

## 資料來源與授權聲明

模型依公有領域圖面與已發表的實測數據製作，未描摹他人的模型、套件或現代線圖。

參考圖片之一：Yamato1945.png，作者 Alexpl，CC BY-SA 3.0。
