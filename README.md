# 10 张难图评测集（V47 / 方案 B）

本目录包含 10 张筛选出的高难度图表、**完整未删减的 V47 运行时提示词**（及含 `update_rule.md` 的直接标注完整提示词）、纯题干文件（不含答案）与标准答案对照文件。

## 文件清单
- `00_FULL_PROMPT_V47.md`：原始 V47 完整运行时提示词（`VLM_RUNTIME_PROMPT.md` + `OBSERVATION_FIELDS.md` + `FIELD_RULES_APPENDIX.md`，约 150KB / ~41K tokens）
- `01_DIRECT_ANNOTATION_FULL_PROMPT.md`：直接标注版完整提示词（含扁平 `{attribute, meaning}` 输出说明 + 完整 `update_rule.md` + 完整 V47 提示词）
- `02_QUESTIONS_ONLY.json`：10 道测试题干（不含参考答案，可直接发给待测模型）
- `03_ANSWER_KEY.json`：10 张图的参考标准答案（`encoding_pairs` 方案 B）+ 考点说明 + 已知标注备注
- `images/`：10 张原图（按 `01_...`–`10_...` 编号命名，保持原分辨率与格式）

## 10 张题列表

| # | 文件 | Key | 难度/考点 | 标准条数 |
|---|---|---|---|---|
| 01 | `images/01_dual_key_temp_31314159889668380.png` | `31314159889668380` | 双对角线同色板不同单位图例（Celsius + Fahrenheit）：测试 v39 双 key 拆分与对角线分离框 | 2 |
| 02 | `images/02_multi_channel_baltic_10203536643157233.jpg` | `10203536643157233` | 超复杂混合图例（线色/符号/四圆点/面色/疏密交叉排线/圆半径）：测试多通道拆解与最简属性名 | 6 |
| 03 | `images/03_multipanel_turkish_9429480461563485.jpg` | `9429480461563485` | 2×2 多子图土耳其语规划图（4 独立图例 + 虚线/点线）：测试多语言 OCR 与多图例分离 | 7 |
| 04 | `images/04_mirrored_dual_bar_141089400803998135.jpg` | `141089400803998135` | 上下镜像双图表独立同通道（Essential oil vs Bitterness）：测试独立 key 同名属性不误并 | 2 |
| 05 | `images/05_brightness_wind_12244230212124646.jpg` | `12244230212124646` | 灰度流场风速图（light/plain/dark）：测试 brightness 明度通道闭集规则 | 1 |
| 06 | `images/06_polar_timeline_175640454200165965.png` | `175640454200165965` | 极坐标/径向时间图（1852–2014）：测试 angular position + circle linestyle + bubble color | 3 |
| 07 | `images/07_subgraph_nyc_39265827971843370.jpg` | `39265827971843370` | NYC 昼夜人口双 3D 地图：测试 subgraph position 多子图位置编码 + bar hue + bar height | 3 |
| 08 | `images/08_icon_vs_symbol_208995238930317029.jpg` | `208995238930317029` | 市值前五公司矩阵（颜色=行业，圆/方=美国/非美国）：测试 icon color vs symbol shape（r38 曾 dirty） | 2 |
| 09 | `images/09_compound_italian_207376757833489837.jpg` | `207376757833489837` | 环意自行车赛意大利语复合图例：测试 diamond fullness + diamond size + circle radius + sector radius + linestyle + shape | 7 |
| 10 | `images/10_atlas_multikey_963418545275344938.jpg` | `963418545275344938` | Pergamon 苏联综合图集（4 主图 + 多附图）：测试超大密度图谱多 key 识别与文本读取 | 2 |

## 标准答案与备注（供评分对照）

### 01_dual_key_temp (`31314159889668380`)
- **考点**：双对角线同色板不同单位图例（Celsius + Fahrenheit）：测试 v39 双 key 拆分与对角线分离框
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_recovered_multikey`（旧表 `r38`: `clean`）
- **备注**：补充说明：原图左下角图例标题印刷原文为 'Average temperature in degress Farhenheit'（原图拼写如此）。
```json
[
  {
    "attribute": "region color",
    "meaning": "Average temperature by country in degrees Celsius (dark red: [25, +inf); red: 20-25; light red: 15-20; light blue: 10-15; cyan: 5-10; blue: 0-5; dark blue: (-inf, 0))"
  },
  {
    "attribute": "region color",
    "meaning": "Average temperature in degress Farhenheit (dark red: [77, +inf); red: 68-77; light red: 59-68; light blue: 50-59; cyan: 41-50; blue: 32-41; dark blue: (-inf, 32))"
  }
]
```

### 02_multi_channel_baltic (`10203536643157233`)
- **考点**：超复杂混合图例（线色/符号/四圆点/面色/疏密交叉排线/圆半径）：测试多通道拆解与最简属性名
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
- **备注**：人工看图补充：图例中 Tourism/Fishery/Aquaculture/Water-Food Security 每项含 4 个圆点（2 实心 + 2 空心），地图上填充圆点个数表示程度；当前标准答案未单列该填充计数通道。此外 Runoff Along Industries 的线色偏灰蓝，闭集归桶为 blue。
```json
[
  {
    "attribute": "region texture",
    "meaning": "High Density Agriculture Activity (crosshatch: Medium; dense crosshatch: High)"
  },
  {
    "attribute": "line color",
    "meaning": "Runoff Type (red: Runoff Along FarmLands; blue: Runoff Along Industries)"
  },
  {
    "attribute": "point color",
    "meaning": "Impact Sector (pink: Tourism; red: Fishery; cyan: Aquaculture; grey: Water/Food Security)"
  },
  {
    "attribute": "region color",
    "meaning": "Pollution Source Sector (pink: Agriculture; brown: Industry; grey: Wastewater Treatment Plant; cyan: Household; blue: Other)"
  },
  {
    "attribute": "circle radius",
    "meaning": "River Impact Magnitude (small to large)"
  },
  {
    "attribute": "symbol shape",
    "meaning": "Feature Symbol (cross: River Mouth)"
  }
]
```

### 03_multipanel_turkish (`9429480461563485`)
- **考点**：2×2 多子图土耳其语规划图（4 独立图例 + 虚线/点线）：测试多语言 OCR 与多图例分离
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
- **备注**：补充说明：按 update_rule.md 第 66 条，4 个子图各有独立标题和独立图例，多面板排布本身不足以证明存在 subgraph position 编码，因此标准答案未强填 subgraph position。
```json
[
  {
    "attribute": "region color",
    "meaning": "Doluluk Boşluk (black: Doluluk; white: Boşluk)"
  },
  {
    "attribute": "region color",
    "meaning": "Bölgesel Fonksiyon (brown: Konut Ağırlıklı Alan; purple: Ticari+Konut Ağırlıklı Alan; yellow: Ticari Ağırlıklı Alan; brown: Meydan+Yeşil Alan; grey: Askeri Alan; green: Yeşil, Rekreasyon Alanı; cyan: Balıkçılar Bölgesi)"
  },
  {
    "attribute": "line linestyle",
    "meaning": "Bölgesel Fonksiyon (dotted: Ana Yol Aksları)"
  },
  {
    "attribute": "region color",
    "meaning": "Tescilli Yapı Durumu (red: Tescilli Anıtsal Yapılar; brown: Tescilli Olmayan Yapılar)"
  },
  {
    "attribute": "line linestyle",
    "meaning": "Tescilli Yapı Durumu (dashed: Kentsel Sit Etkileme Geçiş Alanı)"
  },
  {
    "attribute": "region color",
    "meaning": "İşlev Analizi (red: Ticari Yapılar; orange: Ticari+Konut Yapıları; brown: Konut Yapıları; blue: Eğitim Yapıları; yellow: Kültürel Anıtsal Yapılar; grey: Yönetim Yapıları)"
  },
  {
    "attribute": "line linestyle",
    "meaning": "İşlev Analizi (dashed: Gezilen Alan)"
  }
]
```

### 04_mirrored_dual_bar (`141089400803998135`)
- **考点**：上下镜像双图表独立同通道（Essential oil vs Bitterness）：测试独立 key 同名属性不误并
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
- **备注**：补充说明：上下两半图的数值大小实际还由 bar height 表达；当前标准答案仅列出两条独立 bar color（按 v39 规则两条独立 key 合法共存）。
```json
[
  {
    "attribute": "bar color",
    "meaning": "Essential oil component (light blue: Farnesene & other oils; yellow: Caryophyllene; orange: Humulene; green: Myrcene)"
  },
  {
    "attribute": "bar color",
    "meaning": "Alpha acid content (Bitterness) (purple: Bitterness (Alpha acid percent))"
  }
]
```

### 05_brightness_wind (`12244230212124646`)
- **考点**：灰度流场风速图（light/plain/dark）：测试 brightness 明度通道闭集规则
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
```json
[
  {
    "attribute": "line brightness",
    "meaning": "wind speed (dark: 1 mph; dark: 3 mph; plain: 5 mph; plain: 10 mph; light: 15 mph; light: 30 mph)"
  }
]
```

### 06_polar_timeline (`175640454200165965`)
- **考点**：极坐标/径向时间图（1852–2014）：测试 angular position + circle linestyle + bubble color
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
```json
[
  {
    "attribute": "circle linestyle",
    "meaning": "Metric type (solid: Number of visitors per year)"
  },
  {
    "attribute": "bubble color",
    "meaning": "Metric type (light orange: Number of Total Climbers per year; orange: Number of Successful Climbers per year)"
  },
  {
    "attribute": "angular position",
    "meaning": "Year (1852 to 2014)"
  }
]
```

### 07_subgraph_nyc (`39265827971843370`)
- **考点**：NYC 昼夜人口双 3D 地图：测试 subgraph position 多子图位置编码 + bar hue + bar height
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
```json
[
  {
    "attribute": "subgraph position",
    "meaning": "Time of day (left: by day; right: at night)"
  },
  {
    "attribute": "bar hue",
    "meaning": "Population (grey (Low) to red (High))"
  },
  {
    "attribute": "bar height",
    "meaning": "Population (short (Low) to tall (High))"
  }
]
```

### 08_icon_vs_symbol (`208995238930317029`)
- **考点**：市值前五公司矩阵（颜色=行业，圆/方=美国/非美国）：测试 icon color vs symbol shape（r38 曾 dirty）
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `dirty`）
```json
[
  {
    "attribute": "icon color",
    "meaning": "Sector (green: Energy; cyan: Consumer staples; yellow: Materials; black: Information technology; blue: Financial; purple: Industrial; orange: Health care; red: Telecommunications)"
  },
  {
    "attribute": "symbol shape",
    "meaning": "Company Origin (circle: U.S. company; square: non-U.S. company)"
  }
]
```

### 09_compound_italian (`207376757833489837`)
- **考点**：环意自行车赛意大利语复合图例：测试 diamond fullness + diamond size + circle radius + sector radius + linestyle + shape
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_glyph_restored`（旧表 `r38`: `clean`）
```json
[
  {
    "attribute": "symbol shape",
    "meaning": "Tipo di tappa / evento (cross: tappa; circle: tappa vinta dal vincitore del Giro; cross: prologo)"
  },
  {
    "attribute": "circle color",
    "meaning": "Tipo di tappa / evento (pink: le giornate in cui il vincitore del Giro conquista o mantiene la maglia rosa (primo nella classifica generale))"
  },
  {
    "attribute": "line linestyle",
    "meaning": "Localizzazione tappe (solid: tappe solo in Italia; dashed: tappe anche all'estero)"
  },
  {
    "attribute": "diamond fullness",
    "meaning": "Città partenza / arrivo (hollow: città partenza = città arrivo; solid: città partenza ≠ città arrivo)"
  },
  {
    "attribute": "diamond size",
    "meaning": "totale Giri vinti in carriera (small (1) to large (5))"
  },
  {
    "attribute": "circle radius",
    "meaning": "totale tappe del Giro vinte in carriera (small (2) to large (10))"
  },
  {
    "attribute": "sector radius",
    "meaning": "totale giorni con maglia rosa in carriera (small (5) to extra large (30))"
  }
]
```

### 10_atlas_multikey (`963418545275344938`)
- **考点**：Pergamon 苏联综合图集（4 主图 + 多附图）：测试超大密度图谱多 key 识别与文本读取
- **来源**：`gemini38_fixed / delivery_pairs_flat_b_recovered_multikey`（旧表 `r38`: `clean`）
- **备注**：补充说明：原图含 4 张主地图（Agriculture / Main Industrial Developments / Livestock / Changes in Population Distribution）及多张附图；当前自动恢复版标准答案仅覆盖其中 2 张主图（Agricultural zones + Population change），评审时若模型能正确读出其余主图/附图应视为加分项，不应判错。
```json
[
  {
    "attribute": "region color",
    "meaning": "Agricultural zones (light brown: Tundra and wooded tundra; green: Forests with small agricultural areas in river valleys; light green: Flax, cereals and root crops; dark green: Fodder crops, potatoes and cereals; brown: Winter wheat, maize and cash crops; orange: Spring wheat and cash crops; pink: Cash crops (cotton), cereals (rice, wheat) and orchards; purple: Cotton and orchards)"
  },
  {
    "attribute": "region color",
    "meaning": "Population change (1939 = 100) (dark red: [150, +inf); red: 125 - 150; light red: 110 - 125; pink: 100 - 110; grey: 90 - 100; cyan: 75 - 90; dark cyan: (-inf, 75))"
  }
]
```
