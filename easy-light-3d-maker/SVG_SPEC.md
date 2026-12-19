# EasyLight3DMaker SVG インポート／エクスポート仕様書 (v1.3.0)

本書は **EasyLight3DMaker（簡単軽量3Dメーカー）** が扱う SVG ファイルの入力（SVG → 3D ブロック変換）および出力（3D → SVG 逆変換エクスポート／ラウンドトリップ）の正式仕様です。  
外部 AI（ChatGPT / Claude / Gemini 等）への SVG 生成指示、手動調整、他ツール連携時の基準として利用できます。

---

## 1. 対応する SVG 要素と 3D プリミティブ変換ルール

| SVG 要素 | 変換先 3D プリミティブ | 特徴・マッピング補足 |
|:--|:--|:--|
| `<rect>` | `Box`（角丸 `rx`/`ry` 付き可） | `rx` / `ry` からベベル半径 `radius` を算出（最大 `0.45`） |
| `<circle>` | `Sphere` | 正円（等幅・等高の球体） |
| `<ellipse>` | `Sphere` | 楕円比率に応じた扁平・縦長スフィア |
| `<polygon>` / `<polyline>` | `Prism`（三角形）または `Box` | 頂点面積比 `< 0.62` または 3 頂点は `Prism`、極細スリバー（アスペクト比 `> 5.0`）は `Box` に安全降格 |
| `<line>` | `Box` | `stroke-width` を太さとして細長い棒状ブロック化 |
| `<path>` | `Box` / `Sphere` / `Prism` | 曲線有無とバウンディングボックス面積比から自動判定 |

### 禁止・スキップされる要素
- **非対応 / 無視要素**: `<text>`, `<defs>`, `<clipPath>`, `<mask>`, `<style>`, `<metadata>`, `<title>`, `<desc>`, グラデーション（`url(...)`）、フィルター、外部画像参照
- **全画面白背景の自動除外**: `viewBox` の幅・高さ `92%` 以上を占める `#FFFFFF`（白）の `<rect>` はキャンバス背景として自動スキップされます（`data-el3d-export="1"` の往復ファイルを除く）
- **不可視・極小要素の除外**: `fill="none"` かつ `stroke` 未指定の要素、通常インポート時の全体面積 `0.1%` 未満の微小ノイズ
- **セキュリティ制限**: XML DTD（`<!DOCTYPE ...>`）禁止、プレビュー解析上限 `512 KB`

---

## 2. 座標系・サイズ基準・パーツ上限

- **推奨キャンバス**: `viewBox="0 0 200 200"`
- **水平方向**: `x = 100` を左右対称の中心基準として配置
- **接地位置**: 底面が `y = 180..190` 付近に来るように配置（3D 空間では `Y-up` に変換され、最小 Y が `Y = 0` に接地）
- **3D 正規化サイズ**: 最大辺（幅または高さ）を `target_size = 3.0` に正規化
  - SVG の `Y` 軸（下向き）は 3D の `Y` 軸（上向き）へ反転変換
  - パーツ数上限（通常 SVG インポート）: `10` 〜 `75` パーツ（超過時は面積が大きい順に優先採用）
  - **3頭身／5頭身モード**: インポート時に頭身モードを選択できます。3頭身は既定 `30` パーツ、5頭身は推奨 `75` パーツです
  - 結合モデルは合計 `300` パーツまで扱えます
  - **5頭身生成時の規約**: AI 生成 SVG では `data-pos-z` を出力せず、前後配置はアプリ側の自動配置・`side` / `top` ガイド・彫刻変形に委ねてください（読み込み自体は旧ファイル・手動調整・往復互換のため `data-pos-z` に対応しています）
  - ラウンドトリップ用（`data-el3d-export="1"`）: 3D → SVG 書き出しファイルは 1 ファイル最大 `75` パーツです

---

## 3. 前後レイヤー分け（`<g id="front">` / `<g id="back">`）

同一 `viewBox` 内に `<g id="front">` と `<g id="back">` が存在する場合、正面パーツと背面専用パーツを分離して 3D 配置します。

1. **グループ外要素の扱い**: `<g id="front">` / `<g id="back">` が検出された場合、グループ外のガイド枠・補助線は自動的に除外されます。
2. **背面パーツの X 反転 (`back_auto_flip_x`, 既定 ON)**:
   - `<g id="back">` を「背中側から見た図」として描いた場合、インポート時に `viewBox` 中心 X で自動左右反転して正面座標系に合わせます。
   - `<g id="back" data-coord="front">` が指定されている場合（3D → SVG 書き出し等）、すでに正面座標系のため反転はスキップされます。
3. **`back_` プレフィックス規則**:
   - `<g id="back">` 内の各パーツ ID には自動で `back_` プレフィックスが付与されます（すでに `back_` で始まる場合は二重付与されません）。
4. **背面厚みと Z 配置パラメータ**:
   - `back_z_offset`（既定 `0.0`）: 前面本体背面への密着オフセット調整
   - `back_depth_scale`（既定 `0.35`, 範囲 `0.1` 〜 `2.5`）: 背面パーツを薄板・スラブとして配置する厚み倍率
   - `hair`, `cape`, `cloak`, `mantle`, `veil`, `wing`, `scarf`, `ribbon`, `ponytail`, `twintail`, `braid` 等は背面薄板パーツとして自動認識され、過度に厚くならないよう上限制御されます。
5. **頭頂部・横髪の包み込み規則**:
   - `hair_top` / `top_hair` / `helmet` 等の頭頂パーツは頭部全体を覆う Z 厚みに自動拡張されます。
   - `hair_side_l` / `hair_side_r` 等は頭部側面に沿うカーテン状の Z 厚みで配置されます。
6. **前髪・薄板パーツ・前後配置の自動補正**:
   - 前髪は目より前に出ないようクランプされます。
   - 髪・マント・盾・刃・髭・角・スカート・胸当て・手足・装備などの薄板パーツには厚みの上限が適用され、前後配置も自動で補正されます。明示された `data-scale-z` は尊重されます。
   - 背面マント・長髪は `data-scale-z >= 0.08` とし、広がりは厚みではなく後述の彫刻変形 `bend`（反転前の値で `+15` 〜 `35`）で表すのが推奨です。
7. **側面／上面参照ガイド（`<g id="side">` / `<g id="top">`）**:
   - `side`（側面）／`top`（上面）ガイドは 3D パーツ化されず、パーツ数上限 `75` にも数えません。パーツの奥行き位置と厚みの補正に使われます。
   - ガイド図形は、同一 `id`、または `side_` / `top_` プレフィックス付き `id` で `front` / `back` のパーツと対応付けられます。対応が付かない場合は部位によるフォールバックで補正されます。
   - 明示された `data-pos-z` / `data-scale-z` がある場合は、そちらがガイドより優先されます。
   - ガイド適用はインポート UI で ON / OFF を切り替えられます（既定 ON）。

---

## 4. `id` と `group`（部位グループ）のマッピング規則

### 4.1 部位グループ一覧（7種）
`head` / `torso` / `arm_L` / `arm_R` / `leg_L` / `leg_R` / `misc`

### 4.2 `id` 決定の優先順位
1. 明示的 `id` / `data-name`（正規化・重複時は `_2`, `_3` 付与。`<g id="back">` 内は `back_` 付与）
2. 形状・位置ヒューリスティック（上部中央=`head`, 小型対称=`eye_l/r`, 側面=`arm_l/r`, 下部=`leg_l/r` 等）

### 4.3 `group` 決定ルール
1. **`data-group` 属性**（明示指定されている場合は最優先で採用）
2. **キーワード一致**（`id` / 親 `<g>` 名 / `data-name`）:
   - `head`: `head`, `face`, `eye`, `pupil`, `mouth`, `nose`, `ear`, `hat`, `hair`, `helmet`, `visor`, `antenna`, `crown`
   - `torso`: `torso`, `body`, `chest`, `belly`, `waist`, `jacket`, `shirt`, `core`, `panel`, `tie`, `collar`, `neck`
   - `arm_L` / `arm_R`: `arm`, `hand`, `sleeve`, `wing`, `shoulder`, `elbow`, `fist`（`_l`/`left` または `posX <= 0` で `arm_L`、`_r`/`right` または `posX > 0` で `arm_R`）
   - `leg_L` / `leg_R`: `leg`, `foot`, `feet`, `shoe`, `boot`, `thigh`, `knee`, `pant`, `ankle`
3. **空間ヒューリスティック**: 上記に一致しない場合、モデル全体に対する相対高さ (`h_ratio`) と X 位置 (`x_ratio`) から推定（未分類は `misc`）。

### 4.4 配置装飾・トリム判定キーワード
- **前面装飾 (`front_decor`)**: `eye`, `pupil`, `brow`, `mouth`, `nose`, `cheek`, `emblem`, `badge`, `logo`, `button`, `buckle`, `pocket`, `ribbon`, `gem`, `goggle` 等
- **帽子つば (`hat_brim`)**: `brim`, `cap_brim`, `hat_brim`, `cap_visor`, `hat_visor` 等
- **縁取り・細部トリム (`trim`)**: `edge`, `rim`, `border`, `outline`, `frame`, `trim` または線画のみ（`fill="none"` + `stroke`）

### 4.5 彫刻変形（`data-el3d-deform`）

各パーツに彫刻変形（先細り・曲げ・膨らみ・ねじり）を JSON 形式の属性で指定できます。

```xml
<rect id="cape" fill="#334488" data-el3d-deform='{"axis":"y","taper":-0.55,"bend":20}'/>
```

| キー | 意味 | 範囲・既定値 |
|:--|:--|:--|
| `axis` | 変形の基準軸 | `x` / `y` / `z`（既定 `y`） |
| `taper` | 先細り | `-0.8` 〜 `1.5` |
| `bend` | 曲げ（度） | `-90` 〜 `90` |
| `bulge` | 膨らみ | `-0.8` 〜 `1.5` |
| `twist` | ねじり（度） | `-180` 〜 `180` |

- 変形の決定優先順位は `data-el3d-deform` > メタデータ > 既定値です。
- 不正な JSON が指定された場合は、そのパーツだけ安全にフォールバックし、他のパーツには影響しません。
- `<g id="back">` 内のパーツでは、背面から見た図を正面座標系へ反転する関係で `bend` の符号が反転して適用されます（往復ファイルや `data-coord="front"` の正面座標ファイルでは反転しません）。背面マント・長髪を外側へ反らせる場合は、反転前の値で `bend` に `+15` 〜 `35` を指定してください。

---

## 5. AI にキャラクター／小物 SVG を生成させる推奨プロンプト例

アプリ内の「📋 SVG用AIプロンプトコピー」で生成されるルールに準拠した推奨例です。

### 例1：背面パーツありキャラクター（front / back 2層）
```text
あなたは軽量3D積み木モデリングアプリ「EasyLight3DMaker」向けの正面シルエットSVGデザイナーです。
次のルールで <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg">...</svg> の生コードのみ出力してください。
- 要素数: 3頭身は30個まで、5頭身は75個まで。単色フラット fill="#RRGGBB" のみ（グラデ・影・text・全画面白背景は禁止）。
- <rect>, <circle>, <ellipse>, <polygon> を優先し、x=100 中心の正面視・底面 y=185 付近接地。
- <g id="front"> に本体（head, hair_top, hair_side_l/r, eye_l/r, body, arm_l/r, leg_l/r 等）を配置。
- <g id="back"> に背面専用パーツ（long_hair_back, cape, backpack 等）を背面から見た配置で単純図形で配置。背面マント・長髪は data-scale-z >= 0.08 とし、広がりは data-el3d-deform の bend +15〜35 で表す。
- 彫刻変形が必要なパーツにだけ data-el3d-deform='{"axis":"y","taper":-0.55,"bend":20}' のようなJSON属性を付けてよい（axis は x/y/z、taper・bulge は -0.8〜1.5、bend は -90〜90、twist は -180〜180）。
- 5頭身では data-pos-z を出力しないこと。前後配置はアプリ側の自動配置と side/top ガイド、彫刻変形に委ねる。
- 奥行きが曖昧なパーツには <g id="side">（側面）と <g id="top">（上面）の参照ガイドを付けてよい。ガイドの id は対応パーツと同一、または side_/top_ プレフィックス付きにする。side ガイドは、キャラクターの正面が左を向く向きで描くこと（左側が体の前、右側が体の後ろ）。top ガイドは、キャラクターの正面が上を向く向きで描くこと（上側が体の前、下側が体の後ろ）。
モチーフ: [例：青いマントとリボンを付けたチビ冒険者]
```

### 例2：単層モデル（ロボット・小物・建物）
```text
EasyLight3DMaker用の正面シルエットSVGを1つだけ生コードで出力してください。
- viewBox="0 0 200 200"、x=100 中心、底面 y=185 付近、パーツ数 8〜30個（上限75個）。
- すべて意味のある短い id（例: body, roof, window_l, door, bottle_neck, label）と単色 fill="#RRGGBB" を付ける。
- グラデーション・フィルター・テキスト・線のみ図形は使わない。
- 先細り・曲げ・膨らみ・ねじりが必要なパーツにだけ data-el3d-deform のJSON属性を付けてよい。
モチーフ: [例：魔法のポーション瓶 / レトロな木製宝箱]
```

---

## 6. 3D → SVG 書き出し（逆変換エクスポート）出力仕様

モデラーの「ファイル ▾ → SVGとして書き出し (.svg)」から現在の3Dモデルを書き出す際の仕様です。

### 6.1 投影・描画順ソート・レイヤー構造
- **正面投影（X-Y平面）**: 3D ワールドバウンディングボックスを `viewBox="0 0 200 200"` の内側 `170×170` 領域（`x: 15..185`, `y: 15..185`）にアスペクト比維持で投影します（最大比率 `0.85 < 0.92` のため、白色パーツでも背景スキップ対象になりません）。
- **Z 手前優先のペインターズアルゴリズムソート**:
  - SVG は後発要素が手前に描かれるため、`PosZ` 昇順（奥 `-Z` → 手前 `+Z`）→ `MaxZ` 昇順 → 投影面積降順の順にソートして出力します。
- **前後レイヤーグループ**:
  - `id` が `back_` で始まるプリミティブが 1 つ以上存在する場合、`<g id="back" data-layer="back" data-coord="front">` を先に出力し、続いて `<g id="front" data-layer="front">` を出力します。
  - `back_` プリミティブが存在しない場合は `<svg>` 直下にそのまま出力します。
- **複合・混在モデル対応**:
  - 複数プリミティブが混在するモデルや結合モデルを展開した状態でも、グループ構造（`data-group`）・配色（`fill`）・ユニーク `id`・奥行き（`data-pos-z`, `data-scale-z`）を失わずに書き出し、1 ファイル最大 75 パーツまでそのまま再インポート可能です（結合モデル自体は合計 300 パーツまで扱えます）。彫刻変形 `data-el3d-deform` も保持されます。

### 6.2 プリミティブ形状と SVG 要素の対応

| 3D PrimitiveType | 出力 SVG 要素 | 備考 |
|:--|:--|:--|
| `Box` | `<rect>` | `Radius > 0.02` の場合は `rx` / `ry` を出力 |
| `Cylinder` | `<rect>` | `Radius` または `CapRoundness` に応じた `rx` / `ry` を出力 |
| `Plane` | `<rect>` | 最小可視厚みを確保し `data-scale-x` / `data-scale-y` で元の板寸法を保持 |
| `Sphere` | `<circle>` または `<ellipse>` | 縦横等倍なら `<circle>`、非等倍なら `<ellipse>` |
| `Prism` / `Cone` | `<polygon>` | 二等辺三角形（頂点・右下・左下）として出力 |

- Roll 回転のみ持つプリミティブは SVG 上でも視覚が一致するよう `transform="rotate(-roll cx cy)"` を出力します。

### 6.3 ラウンドトリップ用メタ属性一覧

#### `<svg>` ルート属性
- `data-el3d-export="1"` / `data-el3d-version="1"`: EasyLight3DMaker 書き出し識別フラグ
- `data-el3d-part-name`: モデル名
- `data-el3d-center-x`, `data-el3d-min-y`, `data-el3d-scale`: 3D ⇔ SVG 座標の可逆復元パラメータ

#### 各図形要素の属性
| 属性名 | 内容 | 省略条件 |
|:--|:--|:--|
| `id` | 重複排除済み一意 ID | 必須 |
| `fill` | `#RRGGBB` カラーコード | 必須 |
| `data-name` | プリミティブ表示名 | 必須 |
| `data-group` | 部位グループ（`head`, `torso`, `arm_L`, `arm_R`, `leg_L`, `leg_R`, `misc`） | 必須 |
| `data-type` | `Box` / `Sphere` / `Cylinder` / `Cone` / `Plane` / `Prism` | 必須 |
| `data-pos-z` | 3D Z 座標 | 必須 |
| `data-scale-z` | 3D Z 奥行きスケール | 必須 |
| `data-scale-x` / `data-scale-y` | 回転済みパーツや `Plane` の元寸法 | 未回転の標準図形は省略（外部SVG編集での拡縮追従のため） |
| `data-pos-x` / `data-pos-y` | 回転済み `Prism` / `Cone` の中心座標 | 非回転・矩形・円では省略 |
| `data-rot-pitch` / `data-rot-yaw` / `data-rot-roll` | 3D 回転角（度） | `0` 付近は省略 |
| `data-radius` / `data-segments` / `data-cap-roundness` | ベベル・丸み・分割数 | 既定値時は省略 |
| `data-flat-shading` | フラットシェーディング有無（`"false"`） | `true`（既定）時は省略 |
| `data-finish` | 質感（`satin`, `matte`, `glow`, `metal`） | `satin`（既定）時は省略 |
| `data-el3d-deform` | 彫刻変形 JSON（`axis` / `taper` / `bend` / `bulge` / `twist`） | 変形なしのパーツは省略 |
