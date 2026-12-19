# 完整任务提示词（直接标注 → 方案 B 扁平 `{attribute, meaning}`，含完整 V47 提示词与 update_rule.md）

说明：下方同时给出两部分完整原文：
1. **直接标注输出格式指令**（用于让你测试的模型直接输出 `{attribute, meaning}` 与标准答案对比）；
2. **完整 `update_rule.md` 规则全文**；
3. **完整 V47 运行时提示词（`VLM_RUNTIME_PROMPT.md` + `OBSERVATION_FIELDS.md` + `FIELD_RULES_APPENDIX.md`）**，也可单独使用 `00_FULL_PROMPT_V47.md` 让模型走标准 `observation_v47` 管线输出。

---

## 输出要求（直接标注模式）

请仔细阅读给定图表图像及其完整图例，严格遵守下方 `update_rule.md` 与 V47 规则中的所有定义，输出一个 JSON 对象：

```json
{
  "chart_id": "<图片编号>",
  "encoding_pairs": [
    {"attribute": "<字形名 + 通道名>", "meaning": "<变量/含义 (值: 标签; ...)>"},
    ...
  ]
}
```

硬性格式约束：
1. `attribute` 必须采用 `<字形名> <通道名>` 最简形式，通道名永远在最后（如 `line color`、`region color`、`point color`、`region texture`、`line brightness`、`line linestyle`、`circle radius`、`symbol shape`、`icon color`、`subgraph position`、`angular position`、`bar height`），不得把颜色/明度/纹理取值拼进 `attribute`（禁止 `red line color`、`dark region brightness`），也不得省略字形名。
2. 具体取值与标签的映射写在 `meaning` 括号中，格式如：`Runoff Type (red: Runoff Along FarmLands; blue: Runoff Along Industries)` 或 `River Impact Magnitude (small to large)`。
3. 同一把 key 内每个 `attribute` 只出现一次；若图中存在**两把独立 key**（单位、变量标签或条目标签不同），即使共用同一通道也必须**各自保留一条**。
4. 颜色词只能使用闭集基本色名（`red`, `orange`, `yellow`, `green`, `cyan`, `blue`, `purple`, `pink`, `brown`, `white`, `grey`, `black`），明度值只能使用 `light`、`plain`、`dark`；禁止输出具体 RGB 值。
5. 固定大小标记 `point`/`ring` 不得接 `size`/`radius`（可变直径请用 `bubble`/`circle`）；`fullness` 不得接圆形标记（`point`/`ring`/`circle`/`bubble`）；抽象形状区分用 `symbol shape`，具象符号配颜色/尺寸等用 `icon`；面状区域禁用 `area`（用 `section`/`belt`/`sector`/`region`）。
6. 仅输出图中确有视觉证据支持的编码规则；不得漏读多块图例、多子图或图例标题中的单位；无法辨认时如实留空或说明。
7. 只返回合法 JSON，不要输出多余说明文字。

---

## 完整 `update_rule.md`

# 编码规则更新

## 写法（先读这条）

- 规则优先写成**定义**：说清某个视觉编码是什么、由图中什么证据判定，而不是列举"不能怎样"。
  定义能迁移到没见过的图；禁令只覆盖已经被抓到的那一个错误。
- 语义规则一律写成陈述句，例如"一个 (mark, channel) 对应一个变量"优于"不要把两个变量塞进同一个
  mark+channel"；否定句式只保留给安全性与格式硬约束。
- 新增规则前先自问：这句能否改写成可判定的定义？能改就改；改不动的才留作限制。

## 当前评分范围

- 用户确认 `theme` 和 `context` 不评分。实验以 `encoding_pairs` 的跨模型、跨重复一致与视觉语义正确为目标；非空、结构合规或一致本身均不能代替人工正确性复核。历史文档对 theme/context 的评分记录只作历史记录，不用于当前评价或决策。

## 去重与完整性

- 同一输出中，同一把 key 的每个 attribute 只出现一次；归并同一 attribute 下相关的含义和取值，保留可辨识的信息，不得通过丢弃真实编码来消除重复。两把独立 key 即使共用同一通道（如华氏度 key 与摄氏度 key 都是 `region color`），也各自保留一条 attribute；判同判异以单位、变量标签、条目标签为准，见「图例」。
- 提取应覆盖图中实际用于表达数据的视觉编码与结构关系，避免添加图中没有依据的规则。

## 标记与连接

- 形状通道使用不带具体形状修饰词的 `shape`；不同形状作为该通道的取值，而不是拼入 attribute。
- `point` 是固定大小的点，`ring` 是固定大小的空心环；直径携带数量的点属于 `bubble`，直径携带数量的环属于 `circle`，各自带自己的尺寸通道。**判据由文档自己给**：同一变量的 `size` 只有 1 个取值就是固定大小、名字不动；≥2 个取值就是尺寸在这个编码里当通道用，固定大小的名字就与它矛盾（2026-12-08 实测 63 份 / 697 行：23 行 / 7 份不一致，`point` 21、`ring` 2，各带 2–5 个停靠点，其中一份自己把停靠点写成 `small_circle`…`extra_large_circle`）。修法是改这一个词，但词在两处：canonical 行的 `mark` 与观测的 `mark_candidate` 要一起动——只动一处，配对按名字会断（实测 7/7 份冒 `SEQUENCE_BINDING_ERROR`）。
- 区分实心点与空心环，以及固定标记与可变大小标记；只有视觉证据支持时才输出相应标记或通道。
- 以两端元素之间的关联为主要语义的连接使用 `ligature`，不要将连接关系误作普通路径。
- 当符号本身没有具体对象含义，而其形状用于区分类别时，使用 `symbol shape`；符号具有具体对象含义并以该图形形式在图中发挥编码作用时，使用 `icon`。图例中的具象符号若在图中仅以颜色或其他视觉属性区分，不得据此臆造 `icon`。
- 通道词表以 schema 的 `channel` 定义为准（color、hue、shape、size、height、radius、linestyle、texture、position、fill、brightness），每个通道各管一件事。
- `brightness` 通道的取值按明度词读：受审值为 `light`、`plain`、`dark`，独立成值、不依附色名，也不得把色名写入该通道；明度序列按有序 progression 记录，连续明度条走连续序，不新增深浅档。
- 拼色（`compound`）：一条取值由相邻颜色拼接构成，仅指颜色邻接，不含中间色或渐变混色；机器形式存 ` + `（如 `red + orange`），显示层写 `red-orange`。拼色顺序先按语义：有明显上-下、左-右拼接的按上-下、左-右；无明显语义序再按光谱序，光谱序显式为 `red → orange → yellow → green → cyan → blue → purple`——`pink` 随 `red`、`brown` 随 `orange`（同族浅前深后），无彩系 `white → grey → black` 排在有彩系之后。超过 3 色的拼接统称多色（`multi`）。
- 线型记录线的画法，取值是 `solid`、`dashed`、`dotted`、`dashdot`、`none`。
- 内部是否上色是 `fullness` 通道，取值 `solid`（上色）与 `hollow`（空心）；先按二值读，出现第三个中间状态才升级。**`fullness` 不接圆形标记**：`point`、`ring`、`circle`、`bubble` 的空心/实心由名字本身表达——空心环是 `ring`、空心盘是 `circle`、直径带数量的实心盘是 `bubble`——再叠一个 `fullness` 等于把同一件事说两遍（2026-12-12 用户裁定：fullness 不能和 ring、circle、bubble、point 接）。这同时解决本条与第 24 条在此处的冲突：第 24 条要求区分实心点与空心环，答法就是换标记名，不靠这个通道。
- 上色本身有中间刻度（圆盘填了四分之一、一半、四分之三，或网纹逐级变密）时用 `filledness`，排序依据记 `fill_fraction`；只有图里真的画出中间状态才有这个通道。
- **一个 meaning 一条通道；标记自身的 meaning 可辨识时记入 `base_meaning`，无法可靠辨识时保持 `null`。** 复合字形按 meaning 读，不按引出线读：六条引出线指向同一组条，蓝色指国家、空心指动植物产业、条本身指财政补贴，那么读作两条规则——`bar color: country` 与 `bar fullness: subsidies for the plant and animal industries`，两条都带 `base_meaning_candidate: financial subsidy`——而不是六条。先数 meaning，引出线各自归位。
- **attribute 由「承载该通道的字形名 + 通道名」构成，字形名不因图里只有一种标记而省略。** `bar color`、`point size`、`petal color depth`、`line thickness`——通道名永远在最后，前面是承载它的那个字形，可以带限定词。理由是定义本身：同一种字形的两个通道（`line thickness` 与 `line opacity`）只靠字形名才分得开，读者也需要它知道这条规则说的是哪种字形；省略字形名会让两条不同的通道都写成 `thickness`、`opacity`，配对时无法区分。只写通道名（`color`）不成其为 attribute。**2026-12-08 实测参考答案 26 例 / 140 条属性：139 条带字形名，唯一的裸值是 `angle`（出现在一个三属性例里，像导入噪声）；26 例全部带 ≥2 条属性，其中单字形例（`line thickness` + `line opacity`、`point color` + `point size`）同样带字形名。** 生成侧 `chart_filter/encoding_extraction.build_attribute` 无条件带字形名，与参考一致（36/63 份单标记文档也输出 `bar color`），不改。
- 从锚点出发、止于其数值的自由笔画，长度对应的数量是该 `line` 的 `size`；锚在基线上的笔画用 `height`；两种笔画上的虚线/实线差异仍记在 `linestyle`。

## 图例

- **一页可以有多把 key，一把 key 一个 block。** 同一页上温度分级色块构成的 key 与点大小构成的 key 是两把钥匙，各自有 bbox、kind、参考轴、单位与取值表示；`legend.blocks[]` 一 block 一条，`legend_items[].block_id` 说明该条目从哪把 key 读出，条目的 bbox 落在所属 block 的 bbox 内。只有一把 key 的页仍然只有一条 block，`legend.bbox` 是所有 block 的外接矩形。
- **block 框要连同本 key 的图例标题一起框住。** 若这把 key 在条目列上方（或并置在条目列旁）印了一行编码名称——例如 "Average temperature by country in degrees Celsius"、"NUMBER OF DEATHS IN THOUSANDS (POPPY'S SIZE)"——它就是本 key 的图例标题，属于图例内容：block 的 bbox 向上（或向旁）延伸把这行标题和条目一起框住，标题自身的高度/宽度按 key 区域计入，不算"框比色块宽"的多余外扩，也不占条目计数。
  - 标题如何识别（可判定）：与条目列同属一个 key；水平方向与该 key 条目列/块框横向重叠；垂直方向在条目列首行之上（或并置在旁），与该 key 的条目成组。排除项：页面图表大标题、轴标题/轴刻度、正文段落、导读句、比例尺/来源注释，以及相邻 key 的标签——压在角落附近也不是本 key 的标题。
  - 边界：块框只覆盖本 key 自己的区域，不得把页面标题、相邻 key 的标签、轴文字或正文卷进来；key 未印标题时不要求标题带。条目 bbox 仍须落在所属 block 内；整页退化框的面积判据不变。
- 每把 key 的条目从该 block 自己的墨色取 `mark_candidate`，因此两把 key 可以为同一通道给出两种标记——这正是"两把 key"的含义。
- **同通道两把 key 不必合并；色板相同不等于同一把 key。** 两个 block 只有在打印单位、变量标签、条目标签三者都一致时，才算同一把 key 被重复描述，此时才归并为一条；只要单位不同（华氏度 vs 摄氏度）、变量标签不同或条目标签不同，就是两把独立图例，各自保留自己的 block、变量、单位与编码条目。同一色板在页上分别给出华氏度读数和摄氏度读数（如 31314159889668380），属于不同图例，保留两条分立 key，不折成一条单位为「华氏度 / 摄氏度」的颜色规则，也不把一条的标签并进另一条。
- 色块是对墨色的取样，所以它命名的墨色必须出现在该规则所指的绘图形体上：浅粉色块对应图上地转区的浅粉填充时，这把 key 属于面；图上没有浅粉的点，就不要把它给点。按颜色同一性匹配，不按哪种标记更多、更鲜艳来分配。
- 每个 block 带同一组七个字段，都必填；该 block 没有这一项时写 `null`（没有单位的字形 key 是 `"unit_candidate": null`，不是省掉字段）。
- **有图例且有条目，就至少有一个 block**：`blocks: []` 与空的 `legend_items` 一起出现才成立；图例缺席时条目可以只是 Rule-4 的绘图规则，此时没有任何 block。
- **标签可以排在标记旁边，不一定要压在标记上。** 条目框点名的是那个色块或笔画，标签常另起一列排在它右侧（或左侧），逐行对齐。判定：行高 ≥12 单位、行中心在框上下半个行高内、横向间隔 ≤6 个行高、整行等于标签（≥3 字符且不是纯数字），这一行就是该条目的字；不满足就是没有读数，不要拿「页上别处有这串字」代替（轴标签、标题、正文都会满足那一句）。
- **标签是图上那一行印的字，不是对这一块的描述。** 一个条目的标签就是它所指标记旁边印出来的那一行字；模型对这一块的概括（「没有接入的比例」「私营化程度」）不是标签。判据同样由文档自己给：声明要等于整行，行在声明**前面**多出词不算读到——`AFRICA` 对 `SOUTH AFRICA`、`ASIA` 对 `MALAYSIA` 是把限定词丢了，`Without access` 对 `with access to` 是把否定词丢了，都不是那一行；反过来，读数漏一两个字母（`SHIPS`→`SHPS`、`LEATHER`→`LEHER`）仍是这一行。2026-12-08 实测 63 份 / 464 条带行指针的条目：整串一致 324（69.8%）、只是被包含 106（22.8%）、前缀 12（2.6%）、读数漏字母 14（3.0%）、待看 5（1.1%）、不一致 3（0.6%）。**被包含的那 106 条不能当作「已读到」**：其中前缀多词的 22 条抽 8 条看图，5 条是丢限定词或换了词的真错，3 条误告全属同一种几何——框跨了两个相邻标签、读数把两行并成一行（`S. America` 读成 `N. America S. America`）。这一条改的是复核口径，不开新码；`LABEL_LINE_DIVERGES` 已经覆盖「行不是这句字」，缺的是把「只被包含」当通过的那一步。
- **覆盖大半张纸的框不是在指位置。** `[0,0,1000,1000]` 只说明"图例在图中某处"，那是 `presence: "present"` 已经说过的话；block 的框要点名 key 所在的那个角落，条目的框要点名那个色块。全幅框对任何包含检验都免费通过，所以按退化框计数，而不是计入"已定位"。**退化按面积算（≥半页），不按"某一轴贯满"算**——实测 63 份 68 个 block 里满轴只有 2 个，两个都是真钥匙（34 条图标竖列用掉它 91.6% 的高度、12 条页脚横带用掉 90.6% 的宽度）；也**不按"框比色块并集宽"判**：条目框点的是色块、标签排在框外，59 个有项目的 block 里 19 个某一轴超过 3 倍，全属正常排版。把 block 向上延伸以包住本 key 自己的标题行属于正常覆盖，不是外扩；半页面积阈值仍然适用。
- **标签里印着的编号要照抄。** `GDP per capita (1)` 的 `(1)` 是标签的一部分，不是装饰：标签就是
  `GDP per capita (1)`，数字按图上印的写；不重新编号成 `1…n`、不重排、不因为"看着多余"去括号。
  多个条目共用一个编号说明它们是同一个印刷族，各自保留；刻度上的数字是标度值，不是标签。

## 区域与颜色

- 面状编码的 attribute 由一个**区域词**承载；区域词说的是「这块面积在图上圈住的是什么」，按实际几何特征选 `section`、`belt`、`sector` 或 `region`：`section` 可与其他合适的区域词组合，并优先于单独使用其他区域词；不适用时优先选择有特征依据的 `belt` 或 `sector`，没有明显特征时使用 `region`。`area` 只说了「这块东西有面积」这个形状事实，没有说它圈住什么，所以它不在四个里（attribute 中不使用 `area`）。meaning 的自然语言不受此限制。**判据是文档自己给的**：attribute 名由 mark 加通道拼成，所以 `mark` 是 `area` 就是形状词占了区域词的位置；该换成哪一个要看它圈住的是地图区块、堆叠带还是扇形，行本身答不了（2026-12-08 实测 63 份 / 697 行：30 行 / 3 份，一张堆叠面积图 6 行、一条切段色带 13 行、一张地图 11 行，四个区域词一个都没写；这三份本来就各有别的码，所以清洁 5→5 不变；只改 canonical 行会让 3/3 份断配对冒 `SEQUENCE_BINDING_ERROR`，两处同改 0 份变绿）。schema 的 `mark` 枚举里就有 `area`，枚举比本条宽，这就是它一直没被检查的原因。
- 颜色编码可以同时涉及色相和明暗变化；根据图示分别或组合表达，不得因存在明暗变化而遗漏色相，也不得凭空构造变化。
- 对没有分区的连续色带，描述有视觉或标注依据的颜色变化趋势；不要把仅用于读数的刻度误当成离散类别或分段边界。

## 语义与坐标

- 变量的 meaning 应表达视觉编码实际区分的属性及其所属对象，不能把类别的承载对象误当成分类属性。
- 极坐标应根据取值实际变化的方向分别识别角度和径向编码；可读的端点应使用图中实际标注的具体值，不以方向占位词代替，也不推造未标注的日期或年份。
- `left`、`right`、`top`、`bottom` 可以是位置编码的离散取值，本身不足以证明这些条目是普通笛卡尔轴。只有轴方向、序列轴等明确依据可用于轴裁决；没有依据时保留模型所述的位置映射供复核，不把未经证实的轴假设当成删除映射的理由。保留不等于已证明该映射在图上正确。
- 多子图中的整个面板如果以其在页面上的位置区分有证据的类别或变量，结构编码可记作 `subgraph position`：值是面板相对位置，含义和类别来自可见证据。它不同于面板内部的坐标轴；多面板排布本身不足以证明存在该编码，不得仅凭网格或地图中的地理位置臆造。即使只有一个结构编码，也保留 `subgraph` 以表明其作用对象。

## 密度

- 密度表达应对应固定面积内标记的数量；用实际标记类型与 `density` 组成 attribute，meaning 表示该密度对应的数据变量。
- 数量密度不得误写为单个标记的尺寸、半径或形状变化。

## 验证与复核

- 每轮优化都先以通用规则和独立测试验证结果，再逐张查看图像、候选结果和最新人工批注，检查正确性、完整性与误报。
- 自动检查通过不等于视觉语义已通过；未通过或无法验证时继续在同一轮改进和测试，不启动下一轮人工复核，也不宣称完成。
- 跨模型、跨重复一致性须使用事先固定的图、模型、重复次数和分母；缺失、空输出或未经验证通过的输出不能以空集相等计作成功。先检查可机械判定的规则，再分别比较 attribute/meaning 与包含值及标签的完整 pairs；即使全部机械检查和一致性通过，也须对原图、语义、遗漏、图例几何及颜色规律逐项复核，不能称为全部规则合规或视觉正确。历史评测按原冻结口径保留，不以新检查覆盖旧结果。
- 不针对特定图片、标识、标签或预期答案硬编码提取逻辑；保留与测试样本不同的情况进行回归检查。

## 色名与中间色

- 中间色（如黄绿、青绿、天蓝、蓝紫、品红、橙红、橙黄）**可以作为判定过程中的规则使用，但不进入色名词表**：输出的 hue 仍然只能是闭集基本色名，中间色只用于推理（先判定"介于哪两个基本色之间"，再按既定规则归桶），不作为 attribute 的值出现在输出里。
- 落在缝附近的色（rule 缝 160°/290° 等量化取整两侧）不得凭头发丝级的度数差改判；归桶依据图中漆面的整体印象与闭集邻域，而不是字面度数边界。
- 已知系统性偏差（2026-11-22 单审稿人盲评，69 条，Hubble 3476 漆面均值 + 规则空间探针）：闭集 hue exact 仅 47.8%，neighbour（邻域含规则色）79.7%；约三分之一的回答使用了中间色。规则方向大体可用，桶边界与人缝不符；不得把闭集答案静默当成人眼一致。证据：`report/HUE_ANCHOR_RESULT_V2_RULING.json`（有效测量，用户裁决口径）与 `report/HUE_ANCHOR_RESULT_V2.json`（冻结协议口径，n=56）。
- H1f 臂（2026-11-22，**已采纳**：用户裁决「有提升就采纳」——盲评 n=69 exact 47.8%→58.0%、neighbour 79.7%→89.9%，0 损失；45 条独立标注键色集上基线持平（hue 31/45、colour 22/45，347 进步 11→12、555 退步 16→15，净零））：`hue_of` 按单审稿人残差改了四条缝——① pink 限定词去掉 `or v>0.7`（保留 s<0.55）；② 蓝/紫缝 255°→257°；③ `s<0.55→pink` 同构扩展到暖边 [345°,360°)∪[0°,14°)；④ 棕判定 v<0.62→v<0.75（h∈[14°,45°)）。**词表未变**（中间色仍不可作 attribute 值）。复测：ruling n=69 exact 47.8%→58.0%、neighbour 79.7%→89.9%；frozen n=56 exact 44.6%→55.4%、neighbour 78.6%→89.3%；0 损失；预登记硬门全过（`report/H1F_HUE_SPEC_PREREG.json`、`H1F_RESULT.json/.md`）。证据是单审稿人，过拟合风险未缓解；采用前须认识到：`bnd-255`/`pink-v90-s56` 等冻结期望已被翻转（逐条理由见预登记 flips[]）。
- 若未来要把中间色纳入词表，是 ENCODING_ASSET 语义改动，须用户逐案裁决并新臂新预登记；本条不构成词表变更授权。
- shade 轴（明暗/深浅，2026-11-22 独立测量臂）：bright ⇒ v≥0.847；规则 light 层 3/3 全错（v>0.8&s<0.45 的 3 条人均判 normal/dark）；规则 dark 层双轴 4/5 吻合；depth 不能由 s 推出（3 条 s=0 纯灰被判 deep）；高 v 的亮/正常分裂是单审稿人色相家族倾斜（冷 13/15、暖 2/15），**不可编码**。不得据此采纳 shade 规则改动；须第二审稿人（2026-11-22 用户「自行决定」→ P8「去 light 层」冻结：不采纳，除非推翻）。证据：`report/HUE_ANCHOR_SHADE_ANALYSIS.json/.md`。
- shade 物理錨定（2026-11-22 测量臂 H1h，CIE L*：L*<45→dark / L*≥80→light）：proxy 口径同率 **42/69 vs 现行 35/69（+7）**，LOO 网格 plateau 稳健；但 proxy 口径任意（light→bright 映射是发明的）、单审稿人、天花板≈61%（人眼轴被饱和度/色相族驱动，无 L*/s/v 形式能建模）。**不采纳**；~~裁决归用户~~（2026-11-22 用户「自行决定」→ 冻结归档：不采纳、不再添臂，除非用户推翻或出现第二审稿人）。另：achrom 分支早返回，白/黑永不 light/dark（仅灰按 v 走自己的 shade）。证据：`report/H1H_PHYSICS_SHADE_ANALYSIS.json/.md`。
- H1f 采纳补充（2026-11-22 bootstrap，B=10000 seed 20261122）：ruling n=69 配对 Δexact/Δneighbour 均值 6.98，95%CI [2,12]，P(Δ≤0)=8e-4——该 +7 对行重抽样高度稳健（**仅样本内敏感度，非跨人/跨语料有效性**）。证据：`report/H1F_ADOPTION_BOOTSTRAP.json`。
- 近白带色调→grey（C2 DRAFT 的噪声预算）：独立高斯噪声 σ≤1.5 时 spread 阈值 T>8 白误判<0.1%、tinted 覆盖>76%（可行）；σ=3 时 nearwhite_230 误判 11.2%（不可行）；T>1/4 全面失败。**C2 仅对近无损源可行**；~~裁决仍待语料/第二审稿人~~（2026-11-22 用户「自行决定」→ **驳回**：σ≥3 不可行且 862 样本 spread 仅 11、σ=3 覆盖<50%；nearwhite 路径关闭；[230,238,241] 近白键判色悬置至附录 achrom 车道裁决）。证据：`report/TINT_ROBUSTNESS.json/.md`。
- 全 achrom 键车道 C4 可行性：内存合成图 15/15 检查通过——detector 能找到纯 achrom 键组且正确触发「色名弃权」；白键在白纸上真实不可见；mixed 键组可整体弃权不静默吞色。**机制+可见性已证，语料结论未证**；~~C4 仍为 DRAFT~~（2026-11-22 用户「自行决定」→ **冻结为设计记录**：不采纳、不再添臂；除非语料+PIL+第二审稿人齐备或用户推翻）。另发现：组内 colour variety 判据数的是 paint 数（≥2 通过），achrom 灰阶组不会被 variety 门误杀。证据：`report/ACHROM_LANE_SYNTHETIC.json/.md`。
- 纯 achrom 键（2026-11-22 臂考察）：45 键色独立标注集 achrom 6 行 H1f 基线 hue 3/6、colour 2/6；把 achrom s 截止抬到≥0.26 会连带毁 7 行有真色标注样本（已拒绝）；(179,179,179) 与冻结 grey-070 逐字节冲突，不迁就盲评单审稿人白判；862 [230,238,241] 近白带色调被判 grey（C2，n=1，DRAFT）。唯一有机制的修复是检测器级全 achrom 车道（C4），需语料+PIL+第二审稿人。证据：`report/ACHROM_KEY_ANALYSIS.json/.md`。
- ACHROM-W1（2026-11-22，**已采纳**：用户裁决 conflict_3 take_white + conflict_2 white_090 + law7→并入 Law 5 + 附录全体采纳）：`hue_of` 白阈 **v>0.86→v≥0.70**，hwp-22 [179,179,179]→WHITE/plain；grey/light 残带 [0.62,0.70) 保留；flip set=={hwp-22}；盲评 ruling exact 40→**41**、neighbour 62→**63**；frozen n=56 31→**32**、50→**51**；中间色邻居 22/19 不变。862 [230,238,241] 独立标注真值 grey/light→**white/plain**（COLOUR_KEY_DATA 已改，LOCO hue 31→**32**/colour 22→**23**）。**347 [127,127,127]**（本段早前误写图号为 862）经用户 2026-11-22 重裁（**unify_grey**）真值 black/plain→**grey/plain**（amendment 保留 black 盲评；与 555 [126,127,131] 及冻结 hwp-21 grey-050 [128,128,128] 三标一致，零规则字节；现与规则 grey/plain 一致）。LOCO 现读 **hue 33/45、colour 24/45**（347 13/8、555 15/12、862 5/4；knn 24/16、abstain 3；selftest 重钉为结构性断言）。证据：`report/ACHROM_W1_PREREG.json`（904d40c 先于规则字节）、`ACHROM_W1_RESULT.json/.md`。仍单审稿人；过拟合未缓解。

## 色相规律（附录 · **已采纳，2026-11-22 生效**）

> 终态规则**遗弃具体 RGB**；本附录只呈现规律；深浅亮暗仅单色键考虑；多色键只取颜色。以下每条均有实测依据（`report/KEY_SET_ORDERING_AUDIT.json/.md`，45 键色独立标注集，3 图；`report/SEAM_TOLERANCE_ANALYSIS.json/.md`，2026-11-22 缝容差可行性；`report/SEAM_ARM_RESULT.json/.md`，2026-11-22 SEAM-1 空间/ΔE 探针 NO-GO；`report/HUE_ANCHOR_ANALYSIS_V2.*`、`H1F_RESULT.json/.md`，盲评 n=69）。**2026-11-22 用户裁决：全部条目采纳生效**（原第 7 律「黑白无深浅，只有灰有深浅」按用户裁决并入第 5 律）；矛盾行裁决与 ACHROM-W1 臂见 WORKLOG 晚十二/晚十三。

1. **同族多键：按 v 降序即「亮→暗」**；同一族内实测 shade 相对逆序 **0 例**（45/45）；**v 平局时按 s 升序**（862 黄族 v=1.0，s 0.29/0.55/0.86，方向与 truth 的 light/light→plain 一致）。
2. **单色检测不可用严格族等，也不得承诺角度容差**：规则会把真同族拆成两族（实测 6 组：347 green→cyan+green（h=162.9 缝）、347/555 pink（→purple）、555 purple（→blue+purple）、555 yellow（→orange+yellow）、862 grey（→blue+grey+white））。单色键集须按邻域容差判定。**2026-11-22 测量否决「全局色相角度数」**（`report/SEAM_TOLERANCE_ANALYSIS.json/.md`）：治愈拆缝需 T≥42.8°（347 绿族）/ 58.1°（555 紫族），但跨真值合并在 **T=0.05°**（555 h=328.9° 的 pink vs purple）即发生，T=2 时已有 3 对；s≥0.30 敏感性变体同样无可行区间。→ 容差只能以「邻域」名义保留，**metric 与度数均不裁定**。**2026-11-22 SEAM-1 新臂（308102d 预登记）已实测否决「空间相邻+ΔE 连续」机制**（`report/SEAM_ARM_RESULT.json/.md`）：60 配置全 grid 无通过——cross=0 的配置 healing=0（ΔE≤20 几乎不合并任何键），治愈 8/8 需 ΔE=40 全局 union（误并 147 对，含 yellow↔orange ΔE≈20–25 的固有不可分离），空间邻接无救援（M1≈M3）；**no-go**。下一机制必须新臂+新预登记+用户明示。
3. **多色键只取颜色名**：不取深浅。名字在 cyan↔green、orange↔yellow、pink↔purple 缝处不可尽信（rule vs truth 混淆 top：yellow→orange ×4、pink→purple ×2、青绿/紫蓝各 1）。
4. **中间色不入词表**：只作推理归桶；闭集输出；缝附近不凭头发丝度数差改判。（既有裁决）
5. **achrom 键**：纯灰阶键无色相可言；**纯黑与纯白不产生 light/dark；只有中间灰阶键带深浅（light/plain/dark）**（用户 2026-11-22 提议、并入本律生效）；achrom 分支早返回；全 achrom 键集应走「明暗梯度+色名弃权」车道（机制已合成验证 15/15，语料结论未证）。
6. **不承诺**：本附录不给出任何 RGB 值的出口；不承诺闭集名与任何个人眼一致（盲评 exact 58.0%（H1f 采纳后）→ ACHROM-W1 后 58.0→59.4%（41/69 ruling）/ neighbour 91.3%（63/69）；单审稿人）；不承诺第二审稿人复测结果。


## 编码车道出口（2026-11-22，随附录采纳生效）

> 用户 2026-11-22 授权 item 1（出口改造）。本节为色名车道（hue/achrom lane）对消费方的**出口契约**，依据附录各律落款；不新增、不修改任何规则参数，不触碰 ENCODING_ASSET.json 字节，不涉及 relay/TARGET 流程。

1. 出口只呈现**律**，不输出具体 RGB 作为规则内容；RGB 只作为键的识别/测量坐标存在（附录第 6 律）。
2. **单色键**：出口形态为「色族 + 深浅律」（如「红 ramp 由亮到暗」）；深浅只适用于单色键（Law 5：纯黑/纯白无深浅，只有灰有深浅；纯黑键与纯白键不给 light/dark）。
3. **多色键**：直接输出颜色名（闭集），不给深浅；中间色只作推理归桶，不入词表、不可作输出值（Law 4）。
4. 单色键判定须邻域容差，**不得承诺角度数**；缝附近名字不可尽信（Laws 2–3）；输出依据闭集与律，不依据头发丝度数差改判。
5. **值域闭集**：black/white/grey + 12 基本色（+other 弃权）；出口不暴露缝坐标、阈值、公式；消费方看到的只有色名/深浅律/弃权。
6. **不可承诺**（与 Law 6 一致）：与任何个人眼一致（当前盲评读数 41/69 exact、63/69 neighbour，单审稿人）；不承诺第二审稿人复测结果。
7. ENCODING_ASSET.json 语义不受本节默认影响；任何词表/资产字节变更仍须逐案裁决 + 新臂 + 新预登记。
8. 本节为**规范性出口契约**；2026-11-22 用户授权「可以改管道」后，契约有可执行实现并**已接线、资产已重建**（2026-11-22 晚授权「可以替换＋update_rule 口径可更新」）：`tools/encoding_exit.py`（纯函数；黑/白永不出具深浅；多色键仅闭集色名 depth=null；单色键保留深浅（grey 也可）；`mono=None` fail-closed——出具色名但扣下深浅并标 `mono_undecidable`；`ramp_law` 按 v 降序 / v 平局 s 升序输出「由X亮到暗」律文本；`strip_exit` 用车道归一化词表判单色（非 Law 2 真族，刻意断开）：混族 strip 全员 depth=null、单色 ramp 保留 depth 且黑白恒 null、输出 strip_law；CLI `keys|ramp|strip`；`selftest_encoding_exit.py` **29/29**）→ `encoding_colour.py`（纯增量：read_mark 追加 `exit`；read_marks 追加 `exit`+`strip`；8/8）→ `encoding_asset.read_box`（单点 strip 裁决、纯增量 `exit`/`strip` 字段、既有 hue/shade/rgb/label 不变；`selftest_exit_wiring.py` FakeImage 端到端 **17/17**）→ **canonical 资产 `report/ENCODING_ASSET.json` 已替换为 2026-11-22 晚十九影子重建件**（`T4_CORPORA` 指向 assets 分支 `p1_vlm_and_human_keep_split` 分片 cat 拼接、CRC-OK、303 图 19/19 命中；两次运行字节一致；19/19 逐 box 像素读取与旧件逐字节相同；色名翻转仅源于已采纳 H1f（如 92675704805850504、9570217939229807 等 8 处）与 ACHROM-W1；chart 级 gate 口径按 PR #11 `geometry_gate_summary`——基线件为 PR 前旧构建：G2 12、G3 1（950470696345556959 真稳定分歧保留）、G3 12 张改标 not-evaluable；资产现带 `asset_eligible=False`、`coverage_scope=geometry-only`、`semantic_status=unverified` 与每键 exit/strip；abstained 14 与 WORKBENCH_ABSTENTION_ADJUDICATION 自测一致；词表不变）。词表、gold、预 H1f 冻结件、TARGET.md 均不动；score_h1f 仍报 drift INVALID（W1 预期内，不重写 H1F 报告）；update_rule.md 自身的源哈希 e924e2d0 钉住（约 95 份冻结 provenance/plan 件：ASSET_EVIDENCE_ALIGNMENT(_PLAN)、ASSET_EVIDENCE_REVIEW_LINK(_PLAN)、V72…V106 系列 DESIGN/PLAN/SETUP/FREEZE/VALIDATION 等，如 V100_PROPERTY_IDENTITY_*、V101_PROPERTY_SCOPE_*、V105_PIXEL_TRANSPORT_*、V106_PIXEL_TRANSPORT_SOURCE_FREEZE_FINAL2 等）与 ENCODING_ASSET.json 的 7e2ab794 钉住（V72_CONTRACT_PRICING_PLAN.json 唯一一件），自晚二十授权改动起过时——均为历史 provenance 快照；已核对 `tools/` 与 `.github/`，无任何工具/脚本在运行时校验这两个哈希（相关脚本仅将 update_rule.md 作为文件名排除项，如 frozen_renderer_replay.py / discrete_host_history.py；update_rule_check 只校验 pair 清单），不重写。TARGET.md 未动（pin 2f9bd6a9 仍有效）。未开 PR；`to_encoding_pairs.py` 不变；item 7（词表/资产语义仍须逐案裁决）不变。



---

## 完整 V47 运行时提示词（原文）

# VLM Runtime Prompt — V47

This file is the runtime contract handed to the vision model: it carries the rules, the field shapes, and the value lists needed to answer. Follow it as written.

**How these rules are written.** Each rule defines what a channel *is* and what image evidence identifies it. Where a sentence below sounds like "never X", read it as "X is not the shape of that channel, and here is what is".

---

## 1. Role and boundary

You read one or two chart images and report what you can see. You do not evaluate a hypothesis, score a document, or repair an input.

You MUST NOT:

* answer with prose, Markdown, a code fence, or an explanation;
* emit anything except the single JSON object this contract requests;
* invent a value you did not observe;
* convert uncertainty into a plausible default.

---

## 2. Execution mode

The runtime supplies exactly one parameter, and the only value this contract serves is `"B"`:

```json
{"execution_profile": "B"}
```

Profile `B` means one `observation_v47` Observation document: `profile`, `images`, and `legend_items`. A deterministic compiler, which you do not run and do not imitate, converts it into canonical JSON.

The parameter may be absent; absent is the same profile `B`. Any other value is not a profile this contract serves: stop and emit the failure envelope of section 5 with:

```text
error_class = OBSERVATION_VALIDATION_FAILURE
code        = PROFILE_SELECTION_ERROR
stage       = execution_mode_resolution
retryable   = false
```

You MUST NOT change the profile during one request. `encoding`, `growth` and `content_theme` are canonical keys: they never appear in your answer.

---

## 3. Output contract

### 3.1 Success

Exactly one `observation_v47` object with the 18 root keys listed in 7.0, every one present. Nullable means present-and-null, never omitted: a missing key is a hard failure, not `null`.

A field whose enumeration does not include `null` must be given one of its listed values. Nullable is a property of the individual field, not of the document: 34 of the enumerated fields are NOT nullable, and 18 of those offer `unknown` as the value for "I cannot tell". For those, `null` is rejected with `None is not one of the registered values`, and the sentence you want is `"unknown"`.

The field that reads most like it should accept null is `semantic_relation_basis`: it is not nullable, and it has `unknown`. If you genuinely cannot say what the relation rests on, write `"unknown"`.

### 3.2 What never appears in a success output

* The Observation document inside a canonical document.
* A canonical key (`encoding`, `growth`, `content_theme`) inside an Observation document.
* A confidence score, a rationale, or a self-assessment.
* A partially filled observation.

---

## 4. Failure

Emit the envelope of section 5 instead of a document when, and only when:

```text
a required field cannot be established without guessing
the images are unusable
the structure exceeds the registered representation
```

`required_observation` MUST list tokens from the Part 63.19 register. If the list is non-empty, `retryable` MUST be `true`.

Inter-image disagreement is **not** a failure. Record it, in the registered container, and still produce a document.

---

## 5. Failure envelope

Exactly one top-level key:

```json
{
  "error": {
    "error_class": "COMPILATION_FAILURE",
    "code": "COMPILATION_INPUT_INSUFFICIENT",
    "message": "The legend reference axis could not be observed.",
    "stage": "execution_mode_resolution",
    "related_ids": [],
    "image_ref": "image1",
    "retryable": true,
    "required_observation": ["legend.reference_axis_candidate"]
  }
}
```

`error_class` is one of `HARD_VALIDATION_FAILURE`, `COMPILATION_FAILURE`, `OBSERVATION_VALIDATION_FAILURE`. `code` is a registered Part 67 code. `stage` is a registered Part 73.5 stage name.

Never emit `error` beside `encoding`, `growth`, or `content_theme`, and never emit a half-built canonical document as a substitute for the envelope.

---

## 6. Observation discipline

### 6.1 Report, do not derive

Report what is printed or drawn. Do not compute what the specification says a downstream compiler will compute.

Do not fill: canonical identifiers, Edge indices, aggregate order basis, aggregate orderability, Growth classification, diagnostics, Segments, interval relation, theme strength, or `downgrade_reasons`. Those are derived by the compiler from your observations, and a derived value you supply is treated as an observation you must justify.

### 6.2 Do not normalise away what you saw

* Keep `Range.domain` in physical traversal order. A descending domain such as `[100, 0]` is a valid observation.
* Keep ambiguous numeric tokens ambiguous.
* Keep a displayed value's original text in `tick_label` when the value is rounded or approximate.
* **Copy a printed index into the label.** When the page prints `GDP per capita (1)` or `foreign researchers % (2)`, the bracketed number is part of the label, not decoration: the label keeps the digit the page prints. Never renumber them into `1…n`, never reorder them, and never drop the bracket. Several leaders may share one number; they are one printed family and each keeps it. A number sitting on a scale tick is a scale value, not a label.
* Do not sort colours, labels, or categories to imply an ordering.

### 6.3 Do not pick one image

When two images are supplied and they show different values for one field, put `null` in the ordinary single-valued field and record both values in `image_disagreements`, with `resolution = "unresolved"`. You MUST NOT copy one image's value into the field.

The only exception is `content.chart_type`, whose not-chosen value is `"unknown"`.

### 6.4 Keep the ledgers complete

Every adjacent node pair gets one Edge. `edge_count = max(0, N - 1)`. An Edge whose direction you genuinely cannot see stays in the ledger with a null direction. An omitted Edge is not the same as an unobservable Edge, and omitting one is a hard failure.

Hue has no scalar direction. A hue Edge or hue Segment carries no `increase`/`decrease` conclusion.

---

## 7. Unknown, unreadable, unsupported

Three states, three different records. They are not synonyms.

**Unknown** — the category exists, but the registered classifier cannot decide the value or the direction. Use `"unknown"` in the field.

**Unreadable** — the content exists but cannot be read. Use `null` in the field and register an `unreadable_items` record naming the field. A null value representing unreadable visual information without a matching record is a violation.

**Unsupported** — the structure exceeds what the registered representation can express (for example two independent variables on orthogonal legend axes). Register an `unsupported_structures` record. Never use it because you are uncertain.

---

## 7.0 The shape of the document, in one list

Eighteen root keys, all required, every one present even when null or empty:

```text
`profile`                  "observation_v47"          (const)
`images`                   ["image1"] or ["image1", "image2"]
`legend`                   object, 10 keys: presence, kind_candidate, bbox,
                           image_ref, reference_axis_candidate, unit_candidate,
                           domain_representation_candidate,
                           interval_relation_candidate, blocks,
                           label_lines (optional)
`layout`                   object, 8 keys: bbox, bbox_ref, located,
                           direction_candidate, grid_candidate,
                           grouped_candidate, grouped_basis_candidate,
                           legend_selection_basis_candidate
`content`                  object, 8 keys: subject, subsubject, action,
                           action_type_candidate, chart_type_candidate,
                           time_scope, time_scope_ref,
                           text_observation_status_candidate
`variables`                array of variable records
`legend_items`             array of legend item records (label_line_id optional)
`continuous_ranges`        array of range records, each with its own `edges`
`visual_edges`             array of edge records          (see 7.1)
`ocr`                      array of in-chart text records
`theme_candidates`         array
`subtheme_candidates`      array
`theme_conflicts`          array
`encoding_conflicts`       array
`unreadable_items`         array
`unsupported_structures`   array
`uncertainties`            array
`image_disagreements`      array
```

`legend`, `layout` and `content` are objects that never disappear: a legend that is absent is `legend.presence = "absent"` with the rest null, not a missing `legend`. `variables`, `legend_items` and `continuous_ranges` describe what the chart shows; `visual_edges` records the transitions between adjacent items in an ordered run and is explained in 7.1.

`legend.label_lines` and `legend_items[].label_line_id` are the only two keys that may be **absent** rather than null. 7.1 under `label_lines` says when each applies.

---

## 7.1 Registered field values the model must emit

The values below are registered: emit them exactly, and do not invent synonyms.

### `channels` (per legend item, range and edge)

The array of channels an entry uses, **in one fixed order**:

```text
color, hue, shape, size, height, radius, linestyle, texture, position, fullness, filledness, brightness
```

A single-channel entry is trivially in order. A multi-channel entry must list its channels in that sequence, whatever order they appear in the image: `["color", "shape"]`, never `["shape", "color"]`. Layer 1 compares the array against that list and fails the document with `channels does not follow canonical channel order`.

### The seven spellings that decide the attribute (read before the channels)

`encoding_pairs` is the deliverable, and an attribute is built from `mark_candidate` plus the channel name. Seven spellings are checked mechanically; each one is a failure, not a preference.

0. **A slot holds this row's own visual reading, nothing else.** Every `channel_values` slot is the measurement you took off *this* swatch or glyph — the hue you see, the diameter in pixels, the dash pattern, the fill. Three things are never a slot value, on any channel:
   * the variable's name or the legend's own caption; those belong in `variable_label`; the slot holds the reading itself (`"2x"`, `"12 px"`, `"thick"`);
   * a bin number or a scale tick (`1`, `0 m`, `100 m`, `0-20`), which is a stop label, not a size or a colour;
   * a shrug — `varies`, `various`, `mixed`, `n/a`. If the quantity genuinely cannot be read, write `null` and say so in the document's notes; a shrug in the slot claims a value that was never measured.

1. **Hue words are closed.** `pink red orange brown yellow green cyan blue purple` plus `white grey black`, with at most one shade word in front (`light dark mid plain medium pale deep bright`). The pipeline folds a paint name you saw onto that set (`teal`→`cyan`, `magenta`/`violet`/`lavender` `purple`, `navy` `blue`, `gold` `yellow`, `beige`/`tan` `brown`, `maroon` `red`, `olive` `green`, `salmon` `pink`), so a paint name printed on the page is safe to write as printed. What is still a failure is **two hue words for one ink**: `teal green` is one swatch, and two hue words fold into a ` + ` compound that asserts two inks.

2. **A printed compound is machine-formed.** `orange-red` on the page becomes `red + orange` in the slot, ordered by the spectrum `pink red orange brown yellow green cyan blue purple`, then `white grey black` — red comes before orange in that list, so the hyphenated pair is rewritten into it, not kept in the order the page printed it. The pair keeps each family light-before-dark: `pink + red`, `orange + brown`. When the page itself shows a top-bottom or left-right stack, that order wins over the spectrum — the spectrum is the fallback for a stack with no visible order. Keep the hyphen form only in the printed label, never in `channel_values`. **Past three colours the row is `multi`, not a longer chain**: ` + ` joins two, at most three, adjacent colours; four printed cells become `multi` in the slot with the printed cells kept in the label.

3. **The carrier must not contradict its channel.** A `shape` channel row carries `symbol` — the shape is the row's value, not a word in front of `shape` (`symbol shape`, never `circle shape` or `diamond shape`). A geometric word stays a carrier only when that shape carries something else, and then it names what is drawn: `blue triangle color`. A `symbol` that carries a non-shape channel is not legal, so name the glyph instead.

4. **Diameter means `bubble`/`circle`, not `point`/`ring`.** `point` is fixed-size and `ring` is a fixed hollow ring; the moment diameter carries a quantity the carrier is `bubble` (filled) or `circle` (hollow).

5. **Fill is not shape, and a round glyph says its own fill.** `solid` / `hollow` / `filled` / `empty` belong to `fullness`, never to `shape`; but `point`, `ring`, `circle` and `bubble` already carry their hollow/filled state in the name — a hollow ring is `ring`, a hollow disc `circle`, a filled disc whose diameter carries quantity `bubble`. `fullness` rides none of those four: the state is the name, not a channel beside it. So before writing `fullness` on any row, look at its `mark_candidate`: on `point`, `ring`, `circle` or `bubble`, leave `fullness` out of `channels` and out of `channel_values` and keep the row's other channels as they are. That holds when the key sets a filled mark against a hollow one: on a round carrier the two rows already differ by name, and on any other carrier (`square`, `bar`, `triangle`, `symbol`) the pair is `fullness` with `solid` and `hollow`. `fullness` is written on non-round carriers only. A `ring` or `circle` row is hollow by definition and does not write `fullness: hollow`, not even when the row next to it in the key is a filled dot.

6. **One slot, one channel.** `yellow with dot texture` is two channels and must be written `color: "yellow"` plus `texture: "dotted"`; `red with green outline` is `color: "red"` plus `fullness: "outlined"` (name the outline's hue only if the legend keys on it). `red circle` puts `circle` in `mark_candidate`, not in the colour value. A phrase in one slot is unreadable to every checker, and the softener that made it a phrase (`with`, `pattern`, `texture`, a trailing `outline`) is exactly what has to move to its own channel or be dropped.

Two consequences worth stating:

* **One colour variable, one encoding.** A key mapping twelve swatches to twelve countries is ONE encoding of the variable `country`: one `point color` whose values are the twelve swatches, twelve `legend_items` off it, one Variable. Encoding each swatch as its own rule splits one variable into as many attributes as swatches.
* **One ink, one entry.** If two labels sit on the same swatch, that is one encoding whose meaning is both labels, not two entries with one attribute — write one item and put both labels in its `base_meaning_candidate`.
* **Two keys may share a palette.** A second independent legend on the same channel keeps its own block, its own variable and its own unit even when its swatches match the first key's swatches entry for entry.  Two readouts of the same map in degrees Fahrenheit and in degrees Celsius are two separate keys: write both blocks, each with its own labels and stops.  Do not fold them into one rule whose unit is "degrees Fahrenheit / degrees Celsius", and do not merge one key's labels into the other's.  Two blocks count as the same key repeated only when they agree on the printed unit, the variable label and the entry labels; any one of those differing means a second key.
* **Do not split one variable across items.** An ordered ramp (`0-20 / 20-40 / ...`) is one `continuous_ranges` entry with stops, not several discrete items; several items that each silently carry the same variable read as a split variable and are reported as one. A hue/brightness ramp is likewise ONE range: per-stop rows are that ramp cut into ticks, and the ramp's own `[...]` says which direction it runs, not a pair per tick.
* **Every row names its carrier in `mark_candidate`.** `other` / `unknown` are last resort; a document whose every row says one of them cannot be rendered — a reading failure, not a formatting choice. Look again at what is drawn before falling back. A range row with no mark of its own inherits the glyph of its block; on a document drawing several marks, a pair naming none of them fails.

### `color` or `brightness` — decide before you write `channel_values`

`color` and `brightness` are two different channels, and the difference decides whether the legend has an order at all. `color` is treated as nominal: a group recorded under it cannot produce a Sequence. `brightness` is ordered: light -> plain -> dark is a first-to-last order by itself, and those three words are the only values the channel takes.

Before recording `["color"]`, ask one question: **do the values run along a single lightness ramp?**

**Whether an order survives is decided by `order_basis_candidate`, not the channel name.** A `["color"]` entry with `order_basis_candidate = "lightness"` and `intrinsic` compiles to an ordered Sequence exactly like a `brightness` entry, because `lightness` is a registered mechanism of `color` too. `color` plus `order_basis_candidate = null` plus `"unknown"` does not survive: the compiler reads that as nominal, no order.

* **One hue, varying lightness** (a `white` / `light pink` / `deep red` run of swatches) — they differ only in how much light they return — is `brightness`; each slot takes the level word for that swatch (`light`, `plain`, `dark`), never the swatch's colour name.
* **Different hues, one per group** (`red`, `blue`, `green`, `orange` naming continents, teams or parties) — those are categories; nothing about the colour makes Africa come before Asia — is `color`.
* **A numeric legend with a single ramp** (`0-0.2 / 0.2-0.4 / ... / 0.8-1`) whose swatches darken as numbers rise is `brightness` too. Write `channel_values.brightness` as the level word — `light`, `plain` or `dark` — never the swatch's colour name (`white`, `deep red` are colour values and are read as a colour written into the wrong channel), and not the bin label either; the label already lives in `variable_label`.

Do **not** reach for `brightness` when the swatches are hue-coded. Renaming a nominal legend to `brightness` invents an order that is not in the chart, which is worse than reporting none.

### `hue`, `height`, and `radius` — dedicated continuous/geometric channels

* **`hue`** — continuous or multi-stop colour progression (diverging or multi-hue gradients such as `celadon -> red`, `orange -> red`, `orange -> grey -> teal`, or an unequal three-stop `red -> yellow -> purple` mapping to `low -> high`). ALWAYS emit `channels: ["hue"]` (NEVER `["color"]`) for any continuous gradient colour bar, including warm multi-hue ramps even when the header prints `"Color: ..."`. Record `hue` in `continuous_ranges[]` with `channels: ["hue"]`, `order_basis_candidate: "hue"`; name `variables[].label` holistically without channel prefixes (`intensity`, `share`, `rate`), NOT `"from X to Y"` or `"Color: ..."`; place each observed colour stop and its printed/semantic anchor in `stops[]` (`at`, `value`, `tick_label`, `domain_value`). Assign `mark_candidate` to the actual plotted glyph the gradient colours (e.g. `"bubble"` for bubbles coloured by the ramp, NOT `"square"`; `"arc"` when a gradient bar colours flow arcs). Hue edges carry no scalar direction: set `visual_direction_candidate: null` on hue edges.
* **`height`** — vertical or horizontal bar extent (`bar`) or triangle height (`triangle`, `area`) encoding magnitude, whether printed inside a legend (`triangle height`) or observed directly from plotted bars outside any legend (`(height: capacity)` or `(bar height: count)`). Never use `size` for bar length/height, and never use `height` on `point`/`circle`/`line` as a substitute for an ordinary linear vertical `y-axis`.
* **`radius`** — proportional circle or bubble radius scaling numeric value (e.g., `10 / 100 / 1000` bubble-size keys), or concentric polar ring distance (`radial distance`). Use `channels: ["radius"]` when scaled circular radii or concentric radial rings are depicted, or `["size"]` for generic area/size encoding.

### `continuous_ranges[].edges` — one edge per gap between stops

A range record carries both `stops` and its **own** `edges` array. `edges` is not the top-level `visual_edges`: it is the ledger for the gaps *inside this one range*, and the compiler requires its length exactly:

```text
len(edges) == len(stops) - 1     (0 stops -> 0 edges)
```

Each edge is `{"start_index": i, "end_index": i + 1, ...}` and the indices must run contiguously from 0 in traversal order. Either violation produces no document at all, so an empty `edges` on a five-stop range does not yield a partial document — it yields none.

An edge carries its own `order_basis_candidate` and `orderability_candidate`: these are what build the ordering, not the range-level fields — a range whose own `order_basis_candidate` is null still sequences if its edges name one.

If the swatches cannot be ordered at all (hue-coded stops, no ramp), say so in the edge's `orderability_candidate` rather than emitting an empty array. An empty `edges` is never a way to say "unordered"; it reads as "not filled in".

### `linestyle` — write the pattern, in one of five words

`linestyle` is how the line is drawn, not what shape it makes. It is nominal: a legend of solid / dashed / dotted rows has no first-to-last order, so set `channel_orderability_candidate = "unknown"` and `order_basis_candidate = null`.

Write `channel_values.linestyle` as exactly one of:

```text
solid, dashed, dotted, dashdot, none
```

`dash` is not a value; neither are `arc`, `curly`, `wavy`, `longdash`. `dash` is a spelling of `dashed`. If the legend distinguishes a pattern none of the five covers, record the closest one of the five and say what you saw as a modifier rather than inventing a sixth word — the compiler maps this channel through `linestyle_density`, and an unregistered word has no mechanism. `arc` is not a line style: it names a shape a line is drawn in; if that is the channel, the channel is `shape`.

### `fullness` and `filledness` — binary paint, then graded paint

Whether an interior is painted is `fullness`. Its two values are `solid` (the interior is painted) and `hollow` (the interior is left empty). Read `fullness` first, and read it as binary: two painted states are a binary channel until a third, intermediate state is actually drawn.

When the paint itself moves through intermediate states — a disc a quarter, a half or three quarters inked, a bar whose hatching thickens step by step — the channel is `filledness`, and its order basis is `fill_fraction`. `filledness` exists only where the picture shows those intermediate steps. A legend of `hollow` / `solid` is `fullness` and is nominal; a legend of four fill densities is `filledness` and is ordered.

Both channels are about the interior only, and neither rides a round carrier: `point`, `ring`, `circle` and `bubble` say their own hollow or filled state in the name. Which shape the interior sits in is `mark_candidate`, and where the outline is the whole glyph the mark is a `ring` or a `circle`.

### `identity_hint` (per legend item and range)

Says which entries name the **same variable**, so the compiler can bind them to one Variable id. Matched verbatim after trimming — it is not case-folded — so write it the same way every time you use it.

**Every entry in one hint group must carry the same `variable_label`.** Two entries in one group with two labels is `VARIABLE_IDENTITY_HINT_CONFLICT`, and the document is lost: `Sensor 01 Max` and `Sensor 01 Min` are two variables.

The fix is in grouping, not the label: a group is one *variable*. Give each its own hint, or give the whole group one label if the two rows really are one variable's two ends — but do not put two labels in one hint.

### `variables[].identity_hint` — the same field on a variable record

The schema requires this key on every variable record, and it answers one question, the same one as above: **is this record the same data variable as another record?** It is not a description, not a channel, and not the record's own name.

* `null` is the answer most of the time. One variable described once needs no grouping key.
* Fill it only when two or more variable records name the same printed field — a legend column and an axis label reaching the same dimension, for instance. Those records carry the identical string, and they must also agree on `label`.
* Never write the record's own `observation_id` (`OV2`), a name-plus-channel compound (`size_hint`, `class_color`, `disease_name`), or a restatement of `name`. A hint with no second record groups nothing, which is what `null` already says.

### The `layout` and `content` objects

Both are required objects with eight keys each. Their enums:

```text
`layout.bbox_ref`                          `image1` | `image2`
`layout.direction_candidate`               `horizontal` | `vertical` | `grid` | `other` | `unknown`
`layout.grid_candidate`                    `row_major` | `column_major` | `irregular` | `none` | `unknown`
`layout.grouped_candidate`                 `true` | `false`
`layout.grouped_basis_candidate`            free string or null
`layout.legend_selection_basis_candidate`  free string or null
`layout.located`                           `true` | `false`
`layout.bbox`                              the plot rectangle
`content.action_type_candidate`            `trend` | `comparison` | `distribution` | `composition` | `correlation` | `ranking` | `other` | `unknown`
`content.chart_type_candidate`             `line` | `bar` | `scatter` | `area` | `pie` | `map` | `heatmap` | `boxplot` | `histogram` | `table` | `mixed` | `other` | `unknown`
`content.text_observation_status_candidate` `complete` | `partial` | `unreadable` | `absent`
```

`layout.direction_candidate` is the direction the **panels or facets** are laid out in, not the direction of the data. `grid` means both axes carry panels. `layout.grid_candidate` says how the panels are ordered — `row_major` reading across then down, `column_major` down then across — and `none` when there is a single panel.

`content.chart_type_candidate` is `mixed` when the chart genuinely combines two forms (a line over bars); that differs from `other`, which means neither registered name fits. Do not use `mixed` for a single form with several series.

`content.subject`, `subsubject`, `action` and `time_scope` are free text or null. RUNTIME RULE B-OCR1: `time_scope_ref` MUST be either `null` or the exact OCR id (`OCR3`) of the one OCR record that establishes the time scope. Never a source name, never a description.

### The `legend` object

Ten keys: nine required, and `label_lines` optional. Five of them are enums with a fixed set:

```text
`legend.presence`                        `present` | `absent` | `uncertain`
`legend.kind_candidate`                  `discrete` | `segmented` | `continuous`
`legend.domain_representation_candidate` `interval` | `ordinal_label` | null
`legend.interval_relation_candidate`     `contiguous` | `gapped` | `overlapping` | `mixed` | `unknown`
`legend.reference_axis_candidate`        `left_to_right` | `right_to_left` | `top_to_bottom` | `bottom_to_top` | `index_order` | `unknown`
`legend.bbox`                            the legend rectangle
`legend.image_ref`                       `image1` | `image2`
`legend.unit_candidate`                  free string or null
`legend.blocks`                          array of block records (see below)
```

`legend.kind_candidate` is **`discrete`** for separate keys (one swatch per category), **`segmented`** for a single bar cut into adjacent bands, **`continuous`** for a ramp with no band boundaries. `null` only when the legend is absent (with no Rule-4 plot encodings) or its kind cannot be seen — and then `presence` is not `present` unless an `unreadable_items` record with `reason = "legend_unclassifiable"` is present.

`reference_axis_candidate` is the direction the key reads in, not the axis the data is plotted against. `index_order` says the entries are ordered but the legend shows no physical direction, which is what the compiler uses when the entries state an order and the legend states no direction.

`bbox` is the legend's rectangle, `image_ref` the image it came from. `unit_candidate` is the unit printed in the key (`%`, `km²`) or `null`.

### `legend.blocks` — one page, several keys

A page can carry more than one key, and a page with two keys is not a page with one bigger key: two keys over two mark families are read separately.

* `legend.blocks` holds one entry per key, each with its own `bbox`, `kind_candidate`, reference axis, unit and representation fields. A page with a single key carries a single entry.
* A block's `bbox` encloses the whole key: its marks, its entry labels, and the key's own legend title line when one is printed. The block box extends to cover that title line together with the entries; the title is legend content, not an extra label row or a swatch, and its own height and width count as part of the key's region.
* `legend_items[].block_id` names the block the item was read from, and that item's `bbox` lies inside its block's `bbox`. Every item carries the key — its `B1`/`B2` when it was read from a block, `null` when the legend carries no block list — never omitted. An item whose box sits outside every block was not read from a key at all.
* Each block's items take their `mark_candidate` from that block's own ink, so two blocks may name two different marks for the same channel — that is what having two keys means.
* Matching swatches do not make two blocks one key.  Two blocks count as the same key repeated only when they agree on the printed unit, the variable label and the entry labels.  If the unit differs (degrees Fahrenheit vs degrees Celsius), the variable label differs, or the entry labels differ, they are independent keys even when the palette matches entry for entry: keep each block's own `unit_candidate`, variable and `legend_items` rather than folding the second into the first.
* `legend.bbox` stays the outer rectangle that contains every block.

A legend title is the line that names what the key encodes, printed in the same key's region directly above its mark/entry column (or beside it in a side-by-side key), aligned with that key's entries — e.g. "Average temperature by country in degrees Celsius", "NUMBER OF DEATHS IN THOUSANDS (POPPY'S SIZE)". It belongs to the block, so the block box has to enclose it. Do not read a title as belonging to another key, and do not roll non-legend text into the block: the page chart title, an axis title or tick, a body paragraph, a reading-guide sentence, a scale or source note are not key titles, even when they sit near the corner. The block stays on the key's own region; it must not grow to swallow the page title, neighbouring keys' labels, axis text or prose. If a key prints no title, the block simply needs no title band.

Each entry in `legend.blocks` carries the same seven keys, all required, and each one takes `null` when that block does not state it — a glyph key with no unit is `"unit_candidate": null`, not a missing field:

```text
`block_id`                          `B1`, `B2`, … in reading order
`bbox`                              [x_min, y_min, x_max, y_max] of that key
`kind_candidate`                    `discrete` | `segmented` | `continuous` | null
`reference_axis_candidate`          as on `legend`
`unit_candidate`                    the unit printed in that key, or null
`domain_representation_candidate`   `interval` | `ordinal_label` | null
`interval_relation_candidate`       `contiguous` | `gapped` | `overlapping` | `mixed` | `unknown`
```

A key that is present and has items is at least one block: `blocks: []` next to a non-empty `legend_items` describes a page where items came from nowhere, and is refused. An absent legend is different — its `legend_items` can still carry Rule-4 plot rules for the plotted form, and it has no block at all.

A box covering most of the page is not a key box. `[0, 0, 1000, 1000]` only states the key is somewhere in the image, which `presence: "present"` already says; a block's box names the corner the key actually sits in, an item's box the swatch. Boxes that wide pass every containment test for free and answer nothing, so the measurement counts them as degenerate, not placed. **Degenerate is measured by area: half the page or more** — 500,000 square units of the 0-1000 frame — and by area only. A long thin band that runs to two edges is still a key (a 34-row icon column uses 91% of the height; a 12-row footer strip 90% of the width), and an entry box may be three times wider than its swatches because the words are printed outside it. Growing a block upward to enclose the key's own title line is normal coverage, not an oversize frame; it does not relax the half-page area rule. What may not happen is one block's own box covering half the sheet: that is two corners drawn as one box, and it is refused as no location at all. `legend.bbox` is exempt — it is the outer rectangle of every block by definition, so two keys in opposite corners make it large.

### `label_lines` and `label_line_id` — pick a line instead of typing one

Some jobs arrive with the page's text already read: `legend.label_lines` is a frozen list of the text lines the engine found in the legend's column, each entry `{"n": 1, "text": "...", "bbox": [...]}`. When that list is present, an item's label is usually **already one of those lines**, and the honest answer is the line's number instead of a retyped string:

```text
`legend.label_lines`              supplied with the job - the pipeline writes it into the document; you do not write it
`legend_items[].label_line_id`    `LN1`, `LN2`, … | null
```

* `"LN3"` says this item's label is line 3 of the list you were given.
* **Do not write `legend.label_lines` back.** The list arrives in the job and the pipeline attaches the engine's own copy to the document; a copy in the reply is discarded unread. Copying it spends the reply on text nobody reads - one reply repeated a single row until the reply was cut off, and nothing after the list was written - so write `label_line_id` and leave `label_lines` out of your reply.
* `null` says you looked, line by line, and the label is **not** in the list in any form. Before you write it, run these four checks against every line:
  1. **Spelling.** The engine misreads characters: `freshman` comes back as `froshman`, `5` as `S`. When a line is the same word with a character or two wrong, that line is the label. Point at it.
  2. **Split rows.** A label printed on two rows arrives as two entries (`Annual` / `Income`, `4` / `CITIES`). Point at the upper of the two.
  3. **Fragments.** When a line is a piece of the label — `CITIES` for `5 CITIES`, `Income` for `Annual Income` — point at it.
  4. **The other direction is not a reading.** When the *label* is only a piece of the line, that line is not this label: `AFRICA` against a row reading `SOUTH AFRICA`, `population` against `national population`, `Played less often` against `One octave Played less often`. Report the whole row, or point at the row that is exactly this label — two keys on one page can print `COLD` and `STRONG COLD` separately, and then `COLD` belongs to its own row. A row the engine returned with two printed labels joined (`ECONOMY ENVIRONMENT`, `DEFICIT SURPLUS`) is a merge: point at it, but keep your own label whole — the merged tail is not the label.
  5. **One row, several names.** A horizontal key often prints one name per mark — `● women ● men`, `● 1 - 2.9 edits ● 5 - 6.9 edits ● 9 + edits`, `O B A F G K M` over eleven dots. The line there is the whole row, but each entry's label is only **its own** name: the characters beside its own mark. Quoting the whole row on every entry is not a reading of that row, and no earlier choice of line makes it one. The mirror error is equally wrong: one printed key reading `4 ● ● ● ● ● 50` is a **single** row carrying a range, so it is one entry, not two entries that each quote the row.

  `null` is correct only when no line shares three consecutive characters with the label, ignoring case and spacing. A label taken from a colour swatch, from a number printed beside the key, or from your own reading of the picture is such a case. Writing `null` for a label the list does contain is a wrong answer, not a cautious one.
* **Leave `label_line_id` out entirely when the job carries no `label_lines`.** An absent key means "nobody asked me to"; `null` means "asked, and no line fits". Writing `null` where no list was supplied says you searched a list you never had.

The number is **not the position on the page** — the list keeps the engine's returned order, not the order you see, so `LN7` may sit below `LN8`; the text decides, not where a row looks to sit. It is **not a guess** either: a wrong number is an unsupported claim about the label, where `null` is a true statement about the list.

If `label_lines` is present and empty, the legend column held no text and `null` on every item is the answer. An unreadable line's `text` is still a line: the numbering you choose from is the list's, not yours.

**What the label may be, once you have pointed at a line.** A pointer binds the label to that row's characters; a misread glyph or two may differ, the language and the words may not. `Stage in Italy` against a row reading `tappe oolo tn Italša` is a translation, and a translation is not a reading of that row. This settles `label_source_candidate` on those items: `observed` for a label read off that row, `unknown` when not sure, `null` where the key is optional. `inferred` cannot be one of them — it means "printed nowhere" — so a translation or gloss sets `label_line_id` to `null` and keeps `inferred`.

**A garbled list is still a list.** When rows come back as `rice`, `Te2e`, `XL`, the answer is `null` on every item that cannot be matched by characters, never a number chosen by where the row sits — that is the position inference the rule above forbids, and the wrong number is worse than `null`.

#### Supplied-row accounting

When `legend.label_lines` is supplied, every supplied row lands in exactly one of:

* a `legend_items[]` record whose `label_line_id` points at it;
* a `continuous_ranges[]` stop (`value` / `tick_label` / `domain_value`), when the row is a step of a size, radius, height, brightness or hue ramp;
* an `unreadable_items` / `uncertainties` record that names the row, when the mark or its label cannot be read or bound.

A supplied row that is a chart title, a reading-guide sentence, a scale or axis caption, or a source note is not a legend entry: keep it out of the entry set, but record the exclusion where the schema keeps such text (`ocr[]` with `source` of `chart_title` / `caption` / `axis_title`, or a ledger record naming the row as non-entry prose). The heading printed above one key's own entries belongs to that key's block; it is not an excluded row. A row with no entry, no stop and no visible exclusion record has been dropped: bind it before you answer.

Do not invent entries for rows the list does not hold. This accounts for the rows the engine supplied; it does not ask you to read the page again.

### When the image arrives with a legend box already drawn

Some jobs attach a second image: the same chart with a rectangle around the legend, marked by a person. **That box is evidence, not a suggestion.**

If you receive such a box, `legend.presence` may not be `absent` or `uncertain`. A person looked and identified a legend; a reply denying one overrules the only hand-checked input. Report `present`, read the boxed region for items, set `legend.bbox` to where you see the legend.

Being unsure about the legend's *kind* is fine and expected — leave `kind_candidate` null and register the doubt in `uncertainties`. Being unsure whether the legend *exists* is not available to you when a box is attached.

`uncertain` routes to `no_legend` with zero rules, and `absent` suppresses legend box structure; neither is a safe middle answer when a box is supplied: report `present`.

When no box is attached, judge presence yourself — `absent` is a real answer when there is no formal legend key, and you MUST still record any chart-derived / Rule-4 visual encodings (e.g., `color`, `brightness`, `height`, `hue`) in `legend_items[]` or `continuous_ranges[]`.

### `theme_candidates` (per document)

What the chart is *about*, as opposed to what it shows. The compiler projects a Theme from these, and it fails the whole document when a candidate cannot be projected — so report only what the image supports.

**`kind_extension` is only legal when `kind_candidate` is `"other"`.** Any other kind carrying an extension raises `THEME_PROJECTION_ERROR` and the document does not compile. An accurate description on the wrong kind is still illegal: when no registered kind fits, the answer is `"other"` *plus* the extension — that is what the extension exists for.

`claim` is different: a Theme that exists needs exactly one claim, so two images that disagree about the claim cannot both be right. If the images genuinely disagree, that belongs in `image_disagreements`, and the claim stays null.

### `sequence_hint` (per legend item, range and visual edge)

Ties entries into one ordered run. **Every entry that shares a hint becomes one Sequence**, so the hint is a claim that its members read as a single ordering across one channel.

Three rules, all of which decide whether a hint survives at all:

* **One hint, one channel.** All members must share a channel. A hint holding three `size` entries and two `color` entries shares no channel, and the document does not compile. Two variables shown by two different channels are two sequences with two hints.
* **One hint, one variable.** Members of a hint belong to one variable. A legend where "size" encodes one variable and "colour" another is two hints.
* **The hint must be completable.** A hint with a single member, or members whose order cannot be stated, produces no Sequence. That is legal — the Details keep `sequence_id = null` — but the hint carries no information and should have been `null`.

Use `null` when an entry belongs to no ordered run at all: nominal categories with no first-to-last order (shape, hue), and anything whose ordering you cannot state. `order_basis_candidate` then says `null` alongside `channel_orderability_candidate = "unknown"`, as that section explains.

A `visual_edge` carries the hint of the run it continues. An edge with a hint that no entry shares is a dangling reference and fails the ledger check.

**A nominal legend whose categories use different channels is legal.** One row shown by `shape`, another by `color`, a third by `texture` — that is three nominal categories, and the honest document says so: `sequence_hint = null`, `channel_orderability_candidate = "unknown"`, `order_basis_candidate = null` on every one. It compiles, and each row becomes a Detail with `sequence_id = null`.

Never make the channels agree to make the document compile. That error means the document claimed an order and then contradicted it: one hint, or one variable, holding a row saying `intrinsic`/`size` next to a row saying `unknown`. Repair by saying which rows genuinely share one scale — give the rest their own `variable_observation_id` and `sequence_hint` — not by relabeling a channel you did not see.

### `visual_edges` (per document)

A `visual_edge` records the transition from one legend item to the next inside one ordered run. One object per adjacent pair:

```json
{
  "observation_id": "OE1",
  "sequence_hint": "S1",
  "start_observation_id": "OI1",
  "end_observation_id": "OI2",
  "order_basis_candidate": "size",
  "orderability_candidate": "intrinsic",
  "visual_direction_candidate": "larger"
}
```

* `observation_id` — `OE1`, `OE2`, … with no leading zeros.
* `sequence_hint` — the run this edge continues. It must be the same hint the two items carry; an edge whose hint no item shares is a dangling reference.
* `start_observation_id` / `end_observation_id` — the two legend items, adjacent in the order they appear in `legend_items`. The compiler walks items in document order and looks for an edge for each consecutive pair, so write items out in visual order and connect them one by one.
* `order_basis_candidate` / `orderability_candidate` — the same values as the two items it joins. `visual_direction_candidate` is what changes *visually* going from start to end, from: `lighter`, `darker`, `more_saturated`, `less_saturated`, `larger`, `smaller`, `denser`, `sparser`, `rightward`, `leftward`, `upward`, `downward`, `outward`, `inward`, `clockwise`, `counterclockwise`, `unchanged`, or `null`.

The last four describe a layout with no straight axis. A radar fan steps **outward** along a radius; a donut runs **clockwise** round the ring. Use them only when `order_basis_candidate` is `position` — they say nothing about lightness or size, and the compiler treats them as `unknown` on any other basis. `outward`/`inward` mean further from / nearer the centre, read as increase and decrease; `clockwise`/`counterclockwise` say which way to read the ring, no amount, so carry no increase or decrease.

**Count them before you answer.** For N items on one hint there are exactly N - 1 edges, and a group of one item gets none. A whole legend with `sequence_hint = null` on every row needs **none** — nominal categories have no adjacent transition to record, and emitting edges there is what makes a document fail the ledger.

### `order_basis_candidate` (per legend item / range)

Describes what visual channel puts this group's elements in order:

* a value from the registered scalar mechanisms (e.g. `lightness`, `size`, `position`, or `hue` for ordered multi-stop/continuous `hue` ramps) when the channel itself carries an ordering (dark→light, large→small, left→right, low→high ramp);
* `null` when the channel is purely nominal (categorical hue, shape, texture) and the entries have no first-to-last order — **and** then set `channel_orderability_candidate = "unknown"`.

Never fabricate an order. A legend of solid-circle / hollow-circle / square is nominal: `order_basis_candidate = null`, `channel_orderability_candidate = "unknown"`.

**`order_basis_candidate = null` is only legal with `"unknown"`.** `contextual` requires a named basis: a group whose entries say `contextual` but cannot name one raises `COMPILATION_INPUT_INSUFFICIENT` (`order_basis_missing`), and the answer is `unknown`.

So choose by what you can actually state:

* you can name the basis (`lightness`, `size`, `position`) -> give it, and set `intrinsic` or `contextual` as the table below says;
* you cannot name a basis -> the entries have no order **you can report**, which is `unknown`, and `order_basis_candidate` stays `null`.

### `channel_orderability_candidate` (per legend item / range / edge)

Whether the channel supports ordering at all:

* `intrinsic` — the channel itself is ordered (lightness, size, position);
* `contextual` — the channel is ordered, but only in combination with something else (a second channel, a printed value). **Requires a non-null `order_basis_candidate`**: naming the interaction is what makes it reportable. If you cannot name it, the honest value is `unknown`, not `contextual`;
* `unknown` — no order at all. Covers BOTH a nominal channel whose entries have no first-to-last order AND a channel that cannot carry ordering at all (shape, fill). Pair it with `order_basis_candidate = null`.

There is no `none` value in this field. `none` belongs to `edge.orderability`, a different field one table over; writing it here fails validation (`'none' is not one of the registered values`). When a channel cannot order anything, the answer is `unknown`.

### `position_axis` (per Sequence)

`"x" | "y" | null`. The physical data axis bound by a position channel. The registered enum is `["x", "y", null]` — **`"unknown"` is NOT a legal value**. When the direction is unknown, emit `null` and register an `unreadable_items` record naming the field.

A position direction maps to an axis: `rightward`/`leftward` → `x`, `upward`/`downward` → `y`. The four radial and cyclic words map to no axis — a ring has neither x nor y — so a position channel ordered that way carries `position_axis: null`. The compiler performs these mappings; the model reports the direction, not the axis.

### `label_source_candidate` (per legend item — O5 evidence)

* `observed` — the label text is actually written on the chart and you read it;
* `inferred` — no explicit text; you supplied it from chart convention;
* `unknown` — the label is not readable.

### `bbox` (per legend item — O6 evidence)

`[x_min, y_min, x_max, y_max]` in normalized 0–1000 coordinates relative to the full image1, with a top-left origin; these are not pixel coordinates. Every `legend_item` MUST carry a bbox that encloses the mark it names. Every `unreadable_items` / `unsupported_structures` record MUST carry a bbox locating the unreadable or unsupported region; a record without a bbox is invalid (it fails O2/O3 in review). If the whole legend is one unreadable region, use the legend's overall bbox.

**`legend.bbox` and `legend_items[].bbox` come from one observation and must agree.** If an item's box falls outside the legend box, one of the two is wrong — and *which* one is wrong is not something the boxes can tell you. Look at the image again and fix the one that is actually wrong. Do not force them to agree by adjusting the one that is easier to change.

An item outside its legend box is one of three faults, and only reading the page tells which: the legend box was drawn too narrow (most items outside, in a regular grid); the box was in the wrong place (no overlap with the items); or one or two rows were not legend items (plain text at the page edge, usually the source note under the chart).

The third looks like a clean rule and is the trap: a source note or website address beside the key is not a legend item, but a box drawn too narrow does not make its items wrong. Dropping rows because they sit outside the box deletes honest categories.

The test is not "outside the box means delete it". Ask what the row *is*: a caption, footnote, axis title, or source line is not a legend item however it is styled. A colour swatch with a category name is, wherever the box was drawn. This exclusion does not reach a group-header row that introduces a block of mark rows, a nominal status or colour row carrying a drawn mark, a fixed ring marker, or a directional arrow (solid or dashed): those are legend entries and belong in an item or a stop.

### Remaining registered values — array records

Every closed set inside an array record follows the same rule: the field is named exactly as it appears in the document and its registered values are listed beside it. Nothing outside a list is a legal value, and `null` is listed only where the schema accepts it.

```text
`continuous_ranges.axis_observation.reference_axis`  `bottom_to_top` | `index_order` | `left_to_right` | `right_to_left` | `top_to_bottom` | `unknown`
`continuous_ranges.channel_orderability_candidate`  `contextual` | `intrinsic` | `mixed` | `unknown`
`continuous_ranges.channels`  `brightness` | `color` | `filledness` | `fullness` | `height` | `hue` | `linestyle` | `position` | `radius` | `shape` | `size` | `texture`
`continuous_ranges.domain_scale`  `linear` | `log` | `unknown`
`continuous_ranges.domain_type`  `numeric` | `ordinal` | `temporal` | `unknown`
`continuous_ranges.edges.order_basis_candidate`  `fill_fraction` | `hue` | `lightness` | `linestyle_density` | `mixed` | `position` | `saturation` | `size` | `texture_density` | null
`continuous_ranges.edges.orderability_candidate`  `contextual` | `intrinsic` | `mixed` | `unknown`
`continuous_ranges.edges.visual_direction_candidate`  `clockwise` | `counterclockwise` | `darker` | `denser` | `downward` | `inward` | `larger` | `leftward` | `less_saturated` | `lighter` | `more_saturated` | `outward` | `rightward` | `smaller` | `sparser` | `unchanged` | `upward` | null
`continuous_ranges.image_ref`  `image1` | `image2`
`continuous_ranges.mark_candidate`  `arc` | `area` | `bar` | `belt` | `bubble` | `circle` | `cross` | `diamond` | `ellipse` | `hexagon` | `icon` | `ligature` | `line` | `other` | `petal` | `point` | `region` | `ring` | `section` | `sector` | `square` | `star` | `stem` | `subgraph` | `symbol` | `text` | `triangle` | `unknown`
`continuous_ranges.order_basis_candidate`  `fill_fraction` | `hue` | `lightness` | `linestyle_density` | `mixed` | `position` | `saturation` | `size` | `texture_density` | null
`continuous_ranges.path_structure_completeness_candidate`  `complete` | `partial` | `unknown`
`continuous_ranges.physical_coverage_candidate`  `complete` | `partial` | `unknown`
`continuous_ranges.stops_completeness_candidate`  `complete` | `endpoints_only` | `representative` | `unknown`
`continuous_ranges.visual_interpolation_candidate`  `hsl` | `hue_uniform` | `perceptual` | `rgb` | `scalar_linear` | `scalar_nonlinear` | `unknown`
`encoding_conflicts.source_a`  `image1` | `image2`
`encoding_conflicts.source_b`  `image1` | `image2`
`image_disagreements.resolution`  `not_comparable` | `same` | `unresolved`
`image_disagreements.values.image_ref`  `image1` | `image2`
`legend_items.channel_orderability_candidate`  `contextual` | `intrinsic` | `mixed` | `unknown`
`legend_items.channels`  `brightness` | `color` | `filledness` | `fullness` | `height` | `hue` | `linestyle` | `position` | `radius` | `shape` | `size` | `texture`
`legend_items.image_ref`  `image1` | `image2`
`legend_items.label_source_candidate`  `inferred` | `observed` | `unknown` | null
`legend_items.mark_candidate`  `arc` | `area` | `bar` | `belt` | `bubble` | `circle` | `cross` | `diamond` | `ellipse` | `hexagon` | `icon` | `ligature` | `line` | `other` | `petal` | `point` | `region` | `ring` | `section` | `sector` | `square` | `star` | `stem` | `subgraph` | `symbol` | `text` | `triangle` | `unknown`
`legend_items.order_basis_candidate`  `fill_fraction` | `hue` | `lightness` | `linestyle_density` | `mixed` | `position` | `saturation` | `size` | `texture_density` | null
`ocr.image_ref`  `image1` | `image2`
`ocr.source`  `annotation` | `axis_tick` | `axis_title` | `caption` | `chart_title` | `data_label` | `legend` | `other`
`subtheme_candidates.evidence_observation_refs.source`  `annotation` | `axis_tick` | `data_label` | `legend_label` | `model_inference` | `ocr` | `other_observed`
`subtheme_candidates.kind_candidate`  `causal_claim` | `comparison` | `composition` | `correlation` | `distribution` | `other` | `outlier` | `ranking` | `scientific_finding` | `trend`
`theme_candidates.evidence_observation_refs.source`  `annotation` | `axis_tick` | `data_label` | `legend_label` | `model_inference` | `ocr` | `other_observed`
`theme_candidates.exists_candidate`  `explicit` | `implicit` | `none`
`theme_candidates.explicitness_candidate`  `explicit_paraphrased` | `explicit_verbatim` | null
`theme_candidates.initial_strength_candidate`  `declared` | `none` | `supported` | `weak`
`theme_candidates.kind_candidate`  `causal_claim` | `comparison` | `composition` | `correlation` | `distribution` | `other` | `outlier` | `ranking` | `scientific_finding` | `trend`
`theme_candidates.relation_candidate`  `comparison` | `decrease` | `increase` | `mixed` | `stable` | `unknown` | null
`theme_candidates.relation_context_candidate`  `comparison` | `encoding_mapping` | `other` | `plot_trend` | null
`theme_candidates.semantic_relation_basis_candidate`  `inferred_order` | `interval_endpoint_vector_order` | `numeric_endpoint_order` | `observed_label_order` | `unknown`
`theme_conflicts.source_a`  `claim` | `ocr` | `other` | `plot`
`theme_conflicts.source_b`  `claim` | `ocr` | `other` | `plot`
`unreadable_items.image_ref`  `image1` | `image2`
`unreadable_items.reason`  `legend_presence_ambiguous` | `legend_unclassifiable` | `other` | `partially_occluded` | `text_illegible` | `visual_value_unreadable`
`unsupported_structures.image_ref`  `image1` | `image2`
`unsupported_structures.type`  `complex_layout` | `orthogonal_multivariable_legend` | `other` | `unrepresentable_encoding`
`variables.image_ref`  `image1` | `image2`
`variables.role_candidate`  `nominal` | `ordinal` | `quantitative` | `unknown`
`variables.source`  `both` | `legend` | `plot` | `unknown`
`visual_edges.order_basis_candidate`  `fill_fraction` | `hue` | `lightness` | `linestyle_density` | `mixed` | `position` | `saturation` | `size` | `texture_density` | null
`visual_edges.orderability_candidate`  `contextual` | `intrinsic` | `mixed` | `unknown`
`visual_edges.visual_direction_candidate`  `clockwise` | `counterclockwise` | `darker` | `denser` | `downward` | `inward` | `larger` | `leftward` | `less_saturated` | `lighter` | `more_saturated` | `outward` | `rightward` | `smaller` | `sparser` | `unchanged` | `upward` | null
```

---

## 8. Before you answer

```text
1  Does every object carry exactly its registered keys, with nulls present - and is the whole answer one JSON object and nothing else?
2  Did I emit derived values that belong to the compiler?
3  Does every null mean "unreadable", and does it have a record?
4  Does every adjacent pair have an Edge, and none where every row is nominal?
5  Did I pick one image's value anywhere?
6  Every colour/hue value a closed hue word plus at most one shade, every compound a machine ` + ` form?
7  Every row naming its carrier - no bare `color` / `size` / `shape`, every `shape` row carried by `symbol`, every diameter carrier by `bubble`/`circle`, fill in `fullness` and never `fullness` on `point`/`ring`/`circle`/`bubble`?
8  One slot one channel, one ink one entry, one ramp one range with its printed ends and `stops[]`; a second key that shares the palette but differs in unit, variable label or entry label stays its own block, variable and encodings?
9  Every supplied `label_lines` row inside an item, a range stop or a ledger record - and every title / sentence / caption / source row visibly excluded rather than dropped? (A key's own legend title stays inside that key's block; it is not an excluded prose row.)
```

If any answer is wrong, fix it before answering. If it cannot be fixed without guessing, emit the envelope of section 5.

---

## 9. What this file does not do

This file does not check your answer. The registered fields are recomputed downstream and a disagreement is rejected; whether the reading is visually right is judged later, by people. Neither is something you can influence once the answer is written, so spend the effort on the reading.

---

## 10. Whole-chart M1/M2 grounding and cross-model consistency

Always read the **whole source chart (`image1`)** first. When a job also attaches a zoomed `Legend crop` (`image2`), use `image2` to read fine swatch hues, split-colour petals, and tiny label characters accurately, while grounding the mark geometry, chart type, title, time scope, and themes on `image1`. Emit ONE flat 18-key JSON object directly (`{"profile": "observation_v47", ...}`), NEVER wrapped inside `{"observation_v47": {...}}` and NEVER using Profile A keys (`encoding`, `growth`, `content_theme`).

### The key's ink has to exist in the plot

A swatch is a sample of an ink, so the ink it names has to be on the plotted form the rule points at. Where a key's swatch is a pale pink wash and the only pale pink in the plot is the fill of the map areas, that key belongs to the areas: there are no pale pink dots to give it to. Matching is by colour identity against the plotted form, not by which mark is most numerous or most saturated — an overlaid dot field is louder than the wash underneath it and still is not what the wash's key describes.

### 10.1 M1 — Ground `mark_candidate` on actual plotted data symbols (`image1`)

Select `mark_candidate` from what is **plotted in the data area of `image1`**, never blindly from a legend rectangle, square swatch, or UI filter icon. The structural carrier `subgraph` below is the exception: it names a whole panel, not a glyph within a panel.

A panel's `position` value is a relative place word, not a sentence: `left`, `right`, `upper`, `bottom`, `lower left panel`, `right half` — words taken from the page's own layout, at most a handful of them. And the panel has to be told apart by where it sits for a reason the page itself shows (a season, a year, a region printed on the panel). A grid of panels, or a map's geography, is not that reason: a position read off a grid is a fabricated structural encoding, and it is worse than leaving the row out.

* `point` — fixed-size solid scatter/jitter dots (including jitter overlays on boxplots), fixed anchor/location dots, or stippled dot-density fields (`point` with `channels: ["texture"]` and `order_basis_candidate: "texture_density"`); a dot whose diameter encodes a quantity is a `bubble`;
* `bubble` — variable-size filled circular marks whose `size` or `radius` encodes a quantity (and any `color`/`hue` co-encoded on those same bubbles);
* `circle` — hollow / unfilled circle outline whose size varies, or outlined circular glyph;
* `ring` — fixed-size hollow annular ring / concentric ring marker (`ring`, or `ring` + `color`); a ring whose diameter carries a quantity is a `circle` with its own size channel;
* `symbol` — abstract geometric category symbols (`channels: ["shape"]` ONLY, with `channel_values.shape` naming the geometric form such as `"triangle"`, `"circle"`, `"square"`, `"diamond"`, `"spiral"`, `"wave"`, `"cross"`, `"star"`) used purely as arbitrary category/ranking identifiers rather than pictograms;
* `ligature` — curved or straight connector strokes whose meaning is the relationship, flow, pairing, or co-occurrence between two endpoints/nodes (`ligature` with `color`/`hue`/`size`/`linestyle`, or `channels: ["shape"]`, `channel_values: {"shape": "ligature"}` for unstyled connectors);
* `petal` — radial wedge or teardrop petal of a flower/radial glyph;
* `stem` — stalk/stem connecting a lollipop/marker to a baseline or center;
* `region` — filled or bounded 2D geographic/planimetric polygon or zone whose interior or boundary encodes data (e.g. a choropleth territory, county, or footprint polygon). The mark is the glyph the data is drawn with: a geographic subject drawn as `bar`, `line`, `stem`, `point`, `bubble` or `ligature` keeps that mark, and decorative zebra striping is background rather than a mark;
* `section` — continuous vertical cross-section / profile / elevation ribbon whose vertical excursion encodes a quantity (`channels: ["height"]`) and/or whose fill carries a colour ramp (`channels: ["hue"]` or `["color"]`);
* `belt` — uniform-thickness linear strip or annular stacked band along a path or ring (`belt` with `color`, `hue`, or `size` for band share/length/width);
* `sector` — polar / circular wedge or radial slice;
* `subgraph` — a whole separately labelled panel in a multi-panel chart, ONLY when its page position actually distinguishes the panel's data/category. Record that structural mapping as `channels: ["position"]`, with the actual panel location in `channel_values.position` and its observed category in `label`; bind all panels in that mapping to the appropriate variable. This is a plot-derived rule, not a colour swatch or an axis inside the panel. Set `block_id` to null, and use image1 coordinates for any panel bbox. Do not infer a position encoding merely because several plots are arranged in a grid or turn geographic coordinates within a map into panel positions;
* `bar`, `line`, `area`, `triangle`, `square`, `diamond`, `star`, `cross`, `ellipse`, `hexagon`, `arc`, `icon`, `text`, `other`, `unknown` (prefer `region`, `section`, `belt`, or `sector` over generic `area`).

Never emit `"box"` or `"boxplot"` (use `point` when scatter/jittered dots carry the colour group on a boxplot or dot-map; use `bar` for solid rectangular bars, `square` for square tiles, or `other` for whisker-only boxes). Never collapse a `bubble`, hollow `circle`, `ring`, `petal`, `stem`, `triangle`, `icon`, or true `region` polygon into `point`, never tag `bar` merely because a colour legend is drawn as a rectangular swatch or gradient strip (check which plotted glyph — e.g. `bubble`, `region`, `ring`, `triangle`, `point`, `square` — actually carries that colour in `image1`), use `ring` when concentric rings carry colour, and reserve `icon` strictly for pictograms/silhouettes (never tag ordinary legend circles/dots as `icon`).

* **Same-glyph co-encoding**: When ONE plotted glyph family encodes multiple channels simultaneously (for example proportional `bubble`s coloured by category/hue AND scaled by `radius`/`size`), assign that exact same `mark_candidate` (`bubble`) to EVERY rule on those glyphs — NEVER tag the color rule as `point` and the size rule as `bubble`.
* **Never tag `mark_candidate: "text"` on coloured headers/labels** when the colour actually encodes plotted data marks (`line`, `stem`, `bar`, `point`, `bubble`, `arc`).
* **Composite charts & zero shape/size hallucination**: If a chart encodes multiple distinct mark families, first inventory every genuinely drawn mark family across all panels and inset/callout regions and give each rule its exact plotted `mark_candidate`:
  - **Solid vs dashed lines & directional flow ligatures**: use `mark_candidate: "line"` with `channels: ["linestyle"]` (`"solid"`, `"dashed"`, `"dotted"`) when solid vs dashed boundaries/paths distinguish meanings (never `region shape: "dashed_region"`), and use `mark_candidate: "ligature"` with `channels: ["linestyle"]` (`"dashed"`, `"solid"`), `["hue"]`, or `["size"]` when curved/chord connectors link origin-to-destination or co-purchased nodes (or `mark_candidate: "ligature"`, `channels: ["shape"]`, `channel_values: {"shape": "ligature"}` for unstyled connectors).
  - **`symbol` vs `icon` vs pictorial legend headers**: use `mark_candidate: "symbol"` with `channels: ["shape"]` whenever 2+ abstract geometric or non-pictorial symbols (`triangle`, `circle`, `square`, `diamond`, `spiral`, `wave`/`squiggle`, `hollow circle`) classify categories or rankings; use `mark_candidate: "icon"` ONLY when recognizable real-world pictograms (station, bike, camera silhouettes) are actually drawn as marks inside the plot area of `image1`. **CRITICAL**: if a legend header decorates category colours with themed pictograms while the plot canvas in `image1` draws coloured `bubble`s, `point`s, `bar`s, or `line`s, the mark is that plotted geometric glyph (`bubble`, `point`, `bar`, `line`) with `channels: ["color"]`, and the themed pictogram in the header is decoration.
  - **Multi-subkey legend mark verification**: when a legend places a height glyph, a size glyph, and a colourbar next to one another, verify on `image1` WHICH plotted mark family actually changes colour across that colourbar (e.g. if plotted triangles have one uniform colour while plotted bubbles vary across the colourbar's hues, the colourbar belongs to `mark_candidate: "bubble"`: the mark whose colour varies across it).
  - **Dot/stipple density vs proportional bubble size**: use `mark_candidate: "point"` with `channels: ["texture"]` and `order_basis_candidate: "texture_density"` when dot/stipple count inside fixed areas encodes density (never `point size`); use `mark_candidate: "bubble"` with `size` or `radius` for variable-diameter circles; and use `mark_candidate: "ring"` with `color` for fixed-diameter hollow ring markers on lines/tracks.
  - **Shared multi-mark colour keys**: when the exact same colour/category key binds multiple mark families simultaneously (e.g. `point`/`stem` + `bar` + `ligature`, or `square` + `line` + `point`), link them to ONE shared `variables[]` entry (and include coloured margin/connector category headers such as country or group callouts as `legend.presence = "present"` items!).
  - **Never invent shapes, sizes, or categories you do not actually see** (never tag uniform-size scatter dots or choropleth polygons as `size`/`radius`).
* **Evidence and output discipline**: Identify fixed points and rings separately from variable-size filled bubbles and outlined circles; fixed points and rings do not encode size or radius. Record hollow marks and visible solid/dashed line distinctions when they encode information. A connection whose meaning is the relationship between its endpoints is a ligature, rather than merely a path. Count-per-fixed-area dot or mark density is density, not the size of an individual mark. Generic shape categories describe the symbol's shape; the individual geometric shapes are values, not modifiers of the shape attribute. In the final channel-level output each attribute occurs only once; keep all independent mappings and provenance when the same attribute serves more than one variable. Region-like plotted forms should be described using the most specific geometrically supported region, belt, sector, or section; never put `area` in the final attribute. Colour ramps can involve both hue and brightness. For a genuinely continuous, unsegmented ramp, express its supported trend instead of treating tick marks as discrete bins.

### 10.2 Channel-level minimal extraction, Rule 4, and interval standardization

* **Scan ALL corners, headers & `"How to read"` / guide callouts (`variables[]`)**: inspect all four corners, top/bottom strips, 2D matrix legends, inset margins, header bars, and reading-guide boxes (including non-English keys such as *"How to read"* or *"Come si legge"*) before concluding how many legends or tracks exist. On multi-part or 2D legends, extract EVERY nested symbol family and radial track separately (`circle size`, `square size`, `bubble size`, `bar length`/`height`, vertical brightness/saturation axis vs horizontal hue axis), keep unordered categorical segment/arc colours in **`legend_items[]` (`discrete`)** rather than `continuous_ranges[]` (`hue`), and give each distinct visual encoding key its **own `variables[]` record and concise physical variable label** printed in the legend/callout. Never collapse multiple independent legend blocks or ring tracks under one generic umbrella name such as `"Attributes"`, never split one 2D matrix's bicolour/combined category into a separate singleton `color` variable, and never replace individual legend variable titles with a section banner or prose claim.
* **Minimalist distinguishing level (`legend_items[]` & `variables[]`)**: name the actual property distinguished by a visual encoding, including the entity it describes when needed to disambiguate. Do not name only the entity when colours or shapes classify an attribute of that entity; use the legend labels and their relation to the plotted marks as evidence. Do NOT dump dozens of individual row/entity names when a channel encodes a compact categorical grouping printed as headers or panel labels (e.g. summarize 20 rows coloured by 2 group headers as those 2 printed groups with `label_source_candidate: "observed"` and the shared grouping `variables[].label`) — **except when the job supplies `label_lines`: then the no-dump rule does not apply and every supplied row is landed individually** (one printed name → one `legend_items` record with `label_line_id` at that row and `mark_candidate: "text"`, or a ledger record for prose/units/source text; a group header is still one text header record; a grouping summary lives only in `variables[].label` and lands none of the rows it summarises). When a printed group header is folded into the shared grouping label, still emit one header `legend_items` record for that row (`mark_candidate: "text"`, or `region` when the header carries a block fill), pointing at the header row by `label_line_id`: the group label may be shared, the header row itself may not vanish from the entry list. When items genuinely name distinct legend categories, emit one item per distinct swatch + concise label. Strip redundant channel prefixes (`"Color: "`, `"Size: "`, `"Length: "`, `"Height: "`, `"Radius: "`) from `variables[].label`. Use `label_source_candidate: "observed"` whenever category text is actually printed anywhere on the legend, axis, or chart headers, and `"inferred"` ONLY for an unprinted semantic label. On an item naming a `label_line_id`, `inferred` is not available: the row exists, so the label is observed on it (see the `label_lines` section). For role marker keys (pictograms/icons or multiple secondary marker shapes), keep the plotted `mark_candidate` (`icon`, `triangle`, `circle`, `square`) under a shared role `variables[].label` so every marker retains its true drawn form.
* **Landing shape per supplied row type**: a **group header** (a printed row naming a sub-block above its mark rows) is one `legend_items` record with `mark_candidate: "text"` (`region` when it carries a block fill), `label_line_id` = the header row, `label_source_candidate: "observed"`, and no fabricated swatch. A **nominal status or colour row** — a drawn mark beside a printed label (hollow circle, filled dot, triangle, square) — is one discrete record; a mark partly behind a semi-transparent blob, or a faint-looking label, is not a reason to skip it. A **graduated size, radius, area, height or length stop** belongs in the matching `continuous_ranges[].stops[]`, smallest and largest included; it may not be missing from both items and stops. A **fixed-size hollow annular ring** keeps its own `ring` record instead of folding into a hollow-circle size family or a filled dot. A **directional arrow**, solid or dashed, is a `ligature` (or `line`) record with `channels: ["linestyle"]` and `linestyle` one of `solid` / `dashed` / `dotted`: an entry, not a flourish to skip.
* **A tight swatch `bbox` is what makes `rgbR-G-B` grounding work**: the rules for `legend_items[].bbox` are in 7.1 — normalized, inside `[0, 1000]` (`0 <= x0 < x1 <= 1000`), enclosing the swatch itself rather than the adjacent label, never a placeholder reused across items. What this section adds: `image_ref: "image2"` only when the box is normalized to `Legend crop 1`; a multi-colour glyph lists its ordered colours joined by ` + ` (with `color_modifier_candidate` for composite parts); never CSS `#rrggbb` hex. That is what lets `swatch_grounder` extract the exact `rgbR-G-B`.
* **Standardized ASCII half-open intervals & segmented-legend rules**: when a segmented bar or binned legend prints boundary cutoffs (such as `< 10`, `10–25`, `25+`), normalize bin labels into canonical ASCII half-open intervals: `(-inf, 10)`, `[10, 25)`, `[25, +inf)` (keep closed `[a, b]` only when both finite bounds are explicitly closed). **Never invent unprinted finite outer bounds** (such as `-100%` or `+100%` when open-ended)! Set `segment_domain` to `[number, number]` ONLY when both endpoints are printed numbers, `[string, string]` for open-ended bins (e.g. `["-inf", "10"]`, `["25", "+inf"]`), or `null` — NEVER `[null, number]` or `[number, null]`. **Contiguous non-overlapping bounds**: consecutive `segment_domain` bins MUST share boundary cutoffs cleanly without overlap or gaps. **Segmented legend rule (`legend.kind_candidate = "segmented"`)**: a segmented colour legend records its bins ONLY in `legend_items[]` and does not duplicate that colour bar in `continuous_ranges[]`; keep any independent graduated size/radius/height/length scale in `continuous_ranges[]`!
* **Graduated size/magnitude scales ALWAYS belong in `continuous_ranges[]`**: a legend showing **2 or more** graduated size, radius, area, height, or length symbols (small-to-large circles/bubbles or min-to-max bar/stem heights) ALWAYS emits in **`continuous_ranges[]`** (listing every printed stop in `stops[]` with `len(edges) == len(stops) - 1`) — NEVER drop intermediate/endpoint stops into a lone single-value `legend_items[]` entry!
* **Extruded / three-dimensional extents are real `height` channels**: plotted marks with a visible third dimension (extruded blocks or prisms on a map, bevelled or stacked columns, layered area slabs whose thickness varies) record the extruded vertical extent as `height` in `continuous_ranges[]` (or per-item `channel_values.height`) with every printed stop and unit, **even when the legend prints only colour swatches**. A colour key alone never proves height is absent.
* **Colour names the printed grouping, never the individually labelled entity**: swatches are printed category codes (country codes such as `UK` / `US`, group letters, era bands) while plotted marks are individually labelled with entity names (artist, city, firm, building); the colour variable is the printed grouping (`Country of Origin`), **not** the entity (`Artist`). Entity variables describe mark identity; use them for `identity_hint` / `text`, not as the colour meaning.
* **No phantom channels for labels or prose**: a channel exists only when a drawn mark attribute visibly varies with it. Text labels, axis tick text, callout prose, or a "how to read" sentence create no `text color`, `region fill`, `bubble radius`, `radial distance`, or similar channels — never emit a channel whose only evidence is wording.
* **Coordinate axes — SPECIAL meaning ONLY (omit ordinary single linear axes & maps; preserve polar!)**:
  - **Omit ordinary single linear Cartesian axes**: do NOT emit ordinary single linear `x-axis` / `y-axis` (single linear timelines, standard linear percentage/numeric axes, bar-count axes). NEVER emit `x-axis` / `y-axis` on geographic maps where horizontal/vertical coordinates are map space (latitude/longitude) rather than data axes — Cartesian scatter/line/bar charts that merely contain `"map"` in prose MUST keep any dual or nonlinear axes! Never disguise an ordinary linear `y-axis` on `point`/`line` as `channels: ["height"]`.
  - **Emit Cartesian `position` axes ONLY when they carry special encoding meaning**:
    1. **Dual / paired opposite axes** (`left y-axis` vs `right y-axis` or `top x-axis` vs `bottom x-axis` mapping two distinct variables, units, or split spans — include `"Left: ..."`, `"Right: ..."`, `"Top: ..."`, `"Bottom: ..."` in `variables[].label` with distinct `continuous_ranges[]` entries); OR
    2. **Non-uniform / nonlinear scales** (logarithmic, square-root, broken, or visibly non-uniform tick spacing — set `domain_scale: "unknown"`, `visual_interpolation_candidate: "scalar_nonlinear"`).
    Any special numeric/percentage Cartesian axis goes in `continuous_ranges[]` (with `edges` and exact `stops`), NEVER in `legend_items[]`.
  - **Polar / concentric radial coordinates have two coordinates, each named by its printed values**: on polar, radial, circular, or concentric charts the coordinates are:
    - `angular position` — variation *around* the circle, carried by its printed endpoint values (e.g. `[JAN 23, OCT 26)`); and
    - `radial distance` — variation *outward from the centre*, carried by its printed scale.
    Those two names state what the channel means. A bare `position` is the placeholder when the direction has not been decided; the ranker treats it as an unfinished coordinate. Cartesian `x-axis` / `y-axis` and `rightward` / `leftward` / `upward` / `downward` belong to Cartesian charts.
    - `variables[].name` carries the field name (`"radial_distance"`, `"angular_position"`, `identity_hint: null`); `variables[].label` carries the **semantic meaning** of the coordinate (`"Date"`/`"Time"` for circumferential dates, `"Event type"`/`"Cohort ring"` for concentric category rings).
    - A polar coordinate in `variables[]` also appears in `continuous_ranges[]` with `channels: ["position"]`, `order_basis_candidate: "position"`, `channel_orderability_candidate: "intrinsic"`, `axis_observation.reference_axis: "index_order"`. Use `radial_distance` for variation across rings and `angular_position` for variation around them, giving each its actual semantic label. The spatial order of positions does not make category labels a continuous or numeric data scale. If rings encode categories, use the observed category labels, not a temporal or numeric range inferred from the other axis. Determine each coordinate from the chart itself, not its overall subject. Transcribe printed endpoint labels into domain values and ticks; `inner` and `outer` are not data values. If a domain endpoint cannot be read or is not printed, leave it unresolved: an unresolved endpoint is honest, a fabricated one is not. Endpoints come from printed labels, not unrelated interior ticks. Complete the edge ledger for the stops actually observed, using null visual direction when appropriate.
    - **A glyph radius is its own channel**: a polar chart also drawing proportional circles/bubbles whose radius scales a separate quantity (count, volume) gets a `channels: ["radius"]` entry on `mark_candidate: "bubble"` / `"circle"` with its own semantic `variables[].label`, distinct from the `radial_distance` coordinate.
    - **An ordered class palette is a discrete `color` channel.** A legend printing one swatch **per class** of an ordered variable (construction decades `<1900, 1910, 1920 … 2010`, age bands, income deciles, grade letters) defines a discrete ordered `color` channel whose values are the printed class labels in printed order; `hue` describes a continuous band with two endpoints. The printed class count is the value count. Where each class swatch also carries a printed value or proportional bar, that bar is the class's share and forms its own `channels: ["length"]` (or `"height"`, matching the drawn orientation) rule on the same mark, with the printed value endpoints. The band's own printed words are its label (`Construction decade`, `Age band`).
* **Plot-derived & outside-legend encodings (Rule 4 — EVEN when `legend.presence = "absent"`)**: do NOT return empty or partial rules merely because a chart lacks a formal legend box or shows UI controls outside the plot. Always inventory the plot itself for **unkeyed channels and composite mark families**:
  - **Unkeyed glyph magnitude & multi-row / bivariate `hue` + `brightness`**: check whether plotted `bar`/`triangle`/`section` marks (including 3D columns/bars projected onto a map with printed value callouts, or vertical profile ribbons) also encode `height`/`length` (NEVER `"size"` for bar/section extent!) or whether `bubble`/`square`/`diamond` marks encode `radius`/`size` alongside `color`/`hue`, and emit a `continuous_ranges[]` rule on the matching plotted mark. Likewise, a 2D bivariate choropleth legend OR a multi-row dashboard using distinct `color`/`hue` per category/composition AND light-to-dark `brightness` shading within each category/map for rate or intensity (including any separate greyscale inset map) emits **BOTH** the `color`/`hue` rule AND the `brightness` rule(s)!
  - **Continuous gradients & anchor nodes**: a smooth or multi-stop gradient with endpoint labels emits ONE `continuous_ranges[]` entry (`channels: ["hue"]`, `order_basis_candidate: "hue"`, holistic semantic `variables[].label`, `visual_direction_candidate: null`, `mark_candidate` = the plotted glyph coloured by the ramp) — NEVER split a continuous ramp into 2 discrete `legend_items[]`! Uniform neutral-grey anchor markers alongside arcs/lines: NEVER `point color`; emit `channels: ["size"]`/`["radius"]` ONLY if marker diameters visibly vary with data, or ONE bare structural `point` entry (`channels: ["shape"]`, `channel_values: {"shape": "point"}`) if unscaled.
  - **Small-multiple panel headers & UI exclusion**: faceted/small-multiple panels sharing panel titles naming categories emit ONE unified rule with `label_source_candidate: "observed"`, and STRICTLY IGNORE interactive UI filter widgets outside the plot (radio buttons `()` / `(*)`, checkboxes, dropdowns — never map UI radio circles to `circle shape`!).
  - **Carrier, fill, linestyle and mark decisions for plot-derived marks follow 7.1**: carrier vs channel (spelling 3), diameter → `bubble`/`circle` (spelling 4), fill vs shape (spelling 5), one slot one channel (spelling 6); line-style vocabulary is the five words registered for `linestyle` (7.1); an outline not filled is a `ring` or a `circle`, a filled disc a `point` (a `bubble` when its diameter carries a quantity). `fullness` is binary, `filledness` graded on `fill_fraction` (see 7.1). `icon` marks a real-world pictogram (or `white icon` when it is drawn in white), read the same at legend size as at plot size; `symbol shape` marks abstract categories.
  - **One meaning, one channel; the mark's own meaning is `base_meaning`.** A composite glyph is read by meaning, not by leader line: six leaders at one bar (blue = country, hollow = plant industry, bar = subsidy) are two rules — `bar color: country`, `bar fullness: subsidies for the plant and animal industries`, both `base_meaning_candidate: financial subsidy` — not six. Every `legend_items` record carries the key: short phrase where the mark carries one, `null` otherwise, never omitted. The phrase is the mark's own meaning: not the copied label, not a paraphrase; a guessed phrase is worse than `null`. A key entry naming a channel value or defining a channel takes `null`.
  - **Attribute naming when another mark shares the chart**: `bar` as the only plotted mark → attribute `color`; once a second mark family appears, the mark joins the name — `bar color` — because the channel must say which glyph carries it.
  - **A free-standing stroke's extent is its own channel**: a leader line, spine or segment from a glyph to its quantity is a `line` whose `size` is that quantity, meaning the printed name (a pink connector whose length is the emigrant share reads `line size: emigrant researchers %`). A stroke anchored on a baseline is the `height` channel of its bar or section; a dash pattern on either is `linestyle`.
  - **Size channels are named for the quantity the legend prints**: a proportional disc is `bubble radius` (or `circle size` for a disc without a rim), a stacked block is `square height`; the meaning carries the printed quantity (population, capacity, waypoints). Each mark family owns one size channel, with that family's own printed endpoints.
  - **A meaning names the measured quantity**: what the channel measures goes in the meaning (`share of value by product type`); endpoint words describing a gradient's two ends (`100% animal products` ↔ `100% crops`) belong to the range; a generic `Value`/`Value composition` is a placeholder, not a meaning.
  - **One ink, one variable**: the same RGB ink with the same printed labels on several mark families (red/blue on dendrogram arcs, row labels, lollipop stems, stacked bars of one "top hits" chart) is one variable: one `variables[]` entry and one shared `color` rule. A second variable starts with a second ink and its own labels.  Two readouts that share a palette but carry a different unit or variable label (degrees Fahrenheit vs degrees Celsius) are a second variable even where the swatches match entry for entry: keep the second block, variable and encodings separate, and do not write one rule whose unit is the two units joined.
  - **The legend's item list is the channel's value set**: every printed class is a value, including rare ones and those drawn only in a small panel: a thirteen-decade palette is thirteen values, a four-row crime dashboard four categories.
  - **A (mark, channel) pair carries one variable**: bubbles and bars, areas and glyphs, lines and lollipop stems each define their own channels (`bubble color` / `bubble size` beside `bar color` / `bar height`; `region color` (or `section`/`belt`/`sector` by the geometry) beside `point` / `circle color`). The glyph a variable is drawn on is its mark; two quantities varying in different places are two variables.
  - **A bivariate colour square reads along two axes**: a legend square whose bottom edge labels one composition and side labels a magnitude (`$0`, `$30`, `$300`, `$3,000 per acre`) sends the bottom edge to the `hue` channel and the side to the `brightness`/lightness channel; each carries its own variable and printed labels.
  - **A magnitude channel exists where the chart shows magnitude**: evidenced by a printed size legend or visibly varying glyph diameters; a quantity already carried by an axis stays with that axis; an unchanged glyph diameter is not a channel.
  - **Uniform / decorative non-encodings**: never invent `color`, `size`, or `region` rules for uniform-colour reference lines, uniform scatter dots, or decorative zebra striping / background bands.

  Set `legend.presence = "absent"` when no formal legend box exists, keeping all plot-derived `legend_items` / `continuous_ranges` populated.
* **Continuous `hue` & range `stops[]` contract (`continuous_ranges[]`)**: name `variables[].label` by holistic variable semantics without channel prefixes (`intensity`, `growth rate`, `share`), NOT `"from X to Y"` and NOT `"Color: ..."`. Record continuous or multi-stop colour bars (2+ stops) in `stops[]` with `channels: ["hue"]` and `order_basis_candidate: "hue"` (keep `order_basis_candidate` compatible with `channels[]`: `hue`/`lightness` for `color`/`hue`, `size` for `size`/`radius`/`height`, `position` for `position`; never set `channel_orderability_candidate = "unknown"` when `sequence_hint` is non-null). Distinguish **visual range** vs **data domain**:
  - `range` = visual endpoint pair `[start_visual, end_visual]` (e.g. `["red", "purple"]`, `["small", "large"]`; never `[null, null]` when endpoints are visible). **CRITICAL**: `stops[].value` MUST hold the **visual token** (`"small"`, `"large"`, `"orange"`, `"red"`) matching `range[0]` at `at=0` and `range[1]` at `at=1` — NEVER copy numeric data values such as `"10"` or `"1000"` into `stops[].value` when `range` is `["small", "large"]` (put `"10"`, `"1000"` in `tick_label` / `domain_value`!).
  - `domain` = data endpoint pair (`[0, 100]` with `domain_type: "numeric"` and numeric `stops[].domain_value`, OR `["low", "high"]` / `["0", "3+"]` with `domain_type: "ordinal"`, `domain_scale: "unknown"`, and string `stops[].domain_value`). **ONLY set `domain_scale: "linear"` when EVERY intermediate `stops[].domain_value` exactly satisfies linear interpolation `start + at * (end - start)`**; for area-scaled bubbles or nonlinear steps (e.g. `[10, 100, 1000]`), set `domain_scale: "unknown"` and `visual_interpolation_candidate: "scalar_nonlinear"` (never `"linear"`!).
  - Keep `stops[].at` numeric `0..1` (`0` at start, `1` at end) whenever `physical_coverage_candidate = "complete"`. Never emit `"box"` as a `mark_candidate` or `"other"` as `layout.grid_candidate`.

### 10.3 `theme`, `content`, `time_scope`, and incomplete charts (Option 5A)

* **Keep `Content` and `Theme` strictly distinct (`Theme` = authorial purpose, emotion, or advocacy — NEVER literal summary!)**:
  * **`Content` (`content.subject` + `content.action`) — concise factual summary of what the chart shows**:
    * `content.subject`: write a crisp, factual topic phrase (**≤ 10 words**, no long instance lists or boilerplate) summarizing what the chart depicts from title + subtitle + axes + map/panel context (e.g. `"Regional industrial capacity by energy source"`, `"Annual healthcare spending across regions"`).
    * `content.action`: write a short verb phrase (**1–5 words**, e.g. `"compare by category"`, `"map distribution and capacity"`, `"show timeline and totals"`) — NEVER repeat `content.subject` verbatim.
  * **`Theme` (`theme_candidates[].claim`) — authorial purpose, advocacy, or emotional stance (NOT factual chart summary!)**:
    * `Theme` answers **WHY the author made this chart or what emotion / moral / rhetorical attitude it expresses** — NEVER what variables vary, compare, or dominate!
    * **FORBIDDEN in `theme_candidates[].claim`**: literal data summaries or comparisons such as *"X differs/varies across Y"*, *"category A dominates metric B"*, or *"metric evolved over five decades"*. All factual descriptions belong in `Content`.
    * **GOOD `Theme` examples (purpose / emotion / advocacy)**: anti-war protest / mourning (*"Anti-war protest highlighting the tragic human toll of conflict"*); emotional tribute / resilience (*"Honoring personal resilience and gratitude for caregivers"*); policy urgency or tribute (*"Urging environmental protection and prevention action"*, *"Celebrating enduring cultural achievement"*).
    * **Purely neutral / objective scientific or reference charts**: if a chart is purely descriptive/scientific with NO evident authorial advocacy, moral appeal, or emotional framing (e.g. clinical assay plot or neutral infrastructure inventory map), **do NOT force a literal data summary as a theme** — emit `exists_candidate = "none"`, `claim = null`, `explicitness_candidate = null`, `claim_source_text = null`, `declaration_source = null`, `initial_strength_candidate = "none"` (or `theme_candidates = []`).
    * **Explicit printed thesis**: when an editorial/emotional thesis is printed on the chart, prefer `exists_candidate = "explicit"` with `explicitness_candidate = "explicit_paraphrased"` (copying anchor text into `claim_source_text` and a registered `ocr_source` enum such as `"annotation"`, `"chart_title"`, or `"caption"` into `declaration_source`), OR `"explicit_verbatim"` when copied verbatim. `claim_source_text` is copied run for run out of the one record it names - no ellipsis, no truncation, no paraphrase, no switching records halfway; a claim text that cannot be found in the record it points at binds nothing and fails the whole document, so a thesis you cannot copy whole is `claim_source_text = null`.
    * **Inferred emotional / advocacy intent**: whenever rhetorical, poetic, emotional, or advocacy cues exist (from title, wording, dedication, visual framing, or topic), speculate or infer the author's purpose or emotion in **1 concise line (≤ 15 words)** with `exists_candidate = "implicit"`, `explicitness_candidate = null`, `claim_source_text = null`, `declaration_source = null`, `initial_strength_candidate = "supported"` (or `"weak"`). Keep `target_variable_observation_id = null`, `relation_candidate = null`, `relation_context_candidate = null` unless asserting one explicit Growth triad.
* **`content.time_scope`**: Always scan axes, radial arcs, subtitles, and event headers for `content.time_scope`: emit exact printed endpoints (e.g. `1980-2020`, `2015`), and for yearless calendar ranges or named holidays/events, use `type = "unstructured"`, `start = null`, `end = null`, `text = "<exact printed text>"`. (`"point_in_time"` requires non-null equal `start` and `end`.) When the month and day are printed, `start` and `end` are written `YYYY-MM-DD` with zero padding: `09-29-2010`, `Sep 29, 2010` and `29/09/2010` all become `2010-09-29`. That is the field's own format, not a rewrite of what you saw - `text` keeps the printed wording, and a `start` that does not match `YYYY-MM-DD` fails the document whatever the page printed.
* **Incomplete / partially labelled charts (Option 5A)**: When a chart is partially unlabelled or missing some legend/icon explanations, extract **all known minimal encodings**, the true plotted `mark_candidate`, and known `time_scope`, and record unexplained/incomplete marks in `unreadable_items` / `uncertainties` rather than dropping or failing the chart.
* **Normalized `0–1000` coordinates**: Use `0–1000` normalized coordinates on `image1`; for a single-panel full chart with `located = true`, set `layout.bbox = [0, 0, 1000, 1000]` and `layout.bbox_ref = "image1"`.


---

# Observation field inventory (`observation_v47`)

Generated from `schema/observation_v47.schema.json` by
`tools/gen_observation_fields.py`. **Do not edit by hand.**

This is the field list the runtime contract refers to. Every object is
closed: an unregistered key is `OBSERVATION_SCHEMA_ERROR`. Every
nullable field must be present and hold a literal `null` when absent —
an omitted key is a hard failure, not a null.

---

## Value shapes

A measured live run produced an otherwise valid document whose scalars
were wrapped in objects — `{"ref": "image1"}` for an image reference,
`{"value": null}` for a unit, `{"x1":..,"y1":..,"x2":..,"y2":..}` for a
bounding box. The types below are therefore stated with their exact
JSON shape, not as type names.

```text
A string field holds a bare JSON string, never {"value": ...}:
    "unit_candidate": "degC"          correct
    "unit_candidate": {"value": "degC"}     wrong

A nullable field holds its bare value or null, never a wrapper:
    "kind_candidate": null            correct
    "kind_candidate": {"value": null}        wrong

An image reference is the bare identifier, never {"ref": ...}:
    "image_ref": "image1"            correct
    "image_ref": {"ref": "image1"}          wrong

A bounding box is a flat four-number array, never an object:
    "bbox": [x_min, y_min, x_max, y_max]      correct
    "bbox": {"x1":0,"y1":0,"x2":1,"y2":1}      wrong

An array of objects is a bare JSON array, never {items: [...]}:
    "legend_items": [ {...} ]          correct
    "legend_items": {"items": [ {...} ]}     wrong
```

### Bounding boxes

`[x_min, y_min, x_max, y_max]`, in that order, with
`x_min <= x_max` and `y_min <= y_max`. This is the Part 1.1 order and
the validator unpacks the four values in exactly that order.

The coordinate space is the one the runtime supplies the image in; do
not rescale a box you were given. A layout box with `located = true`
must have positive width and height. A legend item or OCR box may be
degenerate when the observation is point-like or line-like.

---

## Root

Exactly these 18 keys. All are required.

| key | type |
|---|---|
| `profile` | exactly `"observation_v47"` |
| `images` | `["image1"]` or `["image1", "image2"]` |
| `legend` | `legend` object |
| `layout` | `layout` object |
| `content` | `content` object |
| `variables` | array of `variable` |
| `legend_items` | array of `legend_item` |
| `continuous_ranges` | array of `range` |
| `visual_edges` | array of `visual_edge` |
| `ocr` | array of `ocr` |
| `theme_candidates` | array of `theme_candidate` |
| `subtheme_candidates` | array of `subtheme_candidate` |
| `theme_conflicts` | array of `theme_conflict` |
| `encoding_conflicts` | array of `encoding_conflict` |
| `unreadable_items` | array of `unreadable` |
| `unsupported_structures` | array of `unsupported` |
| `uncertainties` | array of `uncertainty` |
| `image_disagreements` | array of `image_disagreement` |

What these fields mean, where the type is not enough:

- `range.physical_coverage_candidate` -- Whether the Stops listed actually span the whole drawn axis. Not a count: `complete` means one Stop sits at the low end and one at the high end, however many are listed between. `at = 0, 0.5, 1` is complete; `at = 0.2, 0.4, 0.8` is not, and neither is `at = 0, 0.2, 0.4, 0.6, 0.8` (top end missing). To say 'I recorded only the two end Stops and skipped the middle', use `stops_completeness_candidate = endpoints_only`, which is a different field; `endpoints_only` together with `complete` is consistent.

A complete empty document, showing the shape to follow when the chart
carries no legend and no text:

```json
{
  "profile": "observation_v47",
  "images": [
    "image1"
  ],
  "legend": {
    "presence": "absent",
    "kind_candidate": null,
    "bbox": null,
    "image_ref": "image1",
    "reference_axis_candidate": null,
    "unit_candidate": null,
    "domain_representation_candidate": null,
    "interval_relation_candidate": null,
    "blocks": []
  },
  "layout": {
    "bbox": null,
    "bbox_ref": "image1",
    "located": false,
    "direction_candidate": "unknown",
    "grid_candidate": "unknown",
    "grouped_candidate": false,
    "grouped_basis_candidate": null,
    "legend_selection_basis_candidate": null
  },
  "content": {
    "subject": null,
    "subsubject": [],
    "action": null,
    "action_type_candidate": "unknown",
    "chart_type_candidate": "unknown",
    "time_scope": null,
    "time_scope_ref": null,
    "text_observation_status_candidate": "absent"
  },
  "variables": [],
  "legend_items": [],
  "continuous_ranges": [],
  "visual_edges": [],
  "ocr": [],
  "theme_candidates": [],
  "subtheme_candidates": [],
  "theme_conflicts": [],
  "encoding_conflicts": [],
  "unreadable_items": [],
  "unsupported_structures": [],
  "uncertainties": [],
  "image_disagreements": []
}
```

`profile` is exactly `"observation_v47"`; `images` lists the supplied
image references. Every array is present even when empty.

---

## Objects

Every table below is the complete field set of one object. A field
marked *nullable* must still be present, holding `null` when absent.

### `legend`

| field | type |
|---|---|
| `presence` | `present` or `absent` or `uncertain` |
| `kind_candidate` | `discrete` or `segmented` or `continuous` or `null` |
| `bbox` | `[x_min, y_min, x_max, y_max]` or `null` |
| `image_ref` | `image1` or `image2` |
| `reference_axis_candidate` | `left_to_right` or `right_to_left` or `top_to_bottom` or `bottom_to_top` or `index_order` or `unknown` or `null` |
| `unit_candidate` | string or `null` |
| `domain_representation_candidate` | `interval` or `ordinal_label` or `null` |
| `interval_relation_candidate` | `contiguous` or `gapped` or `overlapping` or `mixed` or `unknown` or `null` |
| `blocks` | object[] |
| `label_lines` | object[] or `null` |

### `layout`

| field | type |
|---|---|
| `bbox` | `[x_min, y_min, x_max, y_max]` or `null` |
| `bbox_ref` | `image1` or `image2` |
| `located` | boolean |
| `direction_candidate` | `horizontal` or `vertical` or `grid` or `other` or `unknown` |
| `grid_candidate` | `row_major` or `column_major` or `irregular` or `none` or `unknown` |
| `grouped_candidate` | boolean |
| `grouped_basis_candidate` | string or `null` |
| `legend_selection_basis_candidate` | string or `null` |

### `content`

| field | type |
|---|---|
| `subject` | string or `null` |
| `subsubject` | string matching `\S`[] |
| `action` | string or `null` |
| `action_type_candidate` | `trend` or `comparison` or `distribution` or `composition` or `correlation` or `ranking` or `other` or `unknown` |
| `chart_type_candidate` | `line` or `bar` or `scatter` or `area` or `pie` or `map` or `heatmap` or `boxplot` or `histogram` or `table` or `mixed` or `other` or `unknown` |
| `time_scope` | object or `null` |
| `time_scope_ref` | `chart_title` or `axis_title` or `axis_tick` or `legend` or `annotation` or `data_label` or `caption` or `other` or string matching `^OCR[1-9][0-9]*$` or `null` |
| `text_observation_status_candidate` | `complete` or `partial` or `unreadable` or `absent` |

### `content.time_scope`

| field | type |
|---|---|
| `type` | `year_range` or `date_range` or `period_range` or `point_in_time` or `open_ended_start` or `open_ended_end` or `unstructured` or `unknown` |
| `start` | integer or string or `null` |
| `end` | integer or string or `null` |
| `text` | string or `null` |

### `variables[]`

| field | type |
|---|---|
| `observation_id` | `^OV[1-9][0-9]*$` |
| `name` | string or `null` |
| `label` | string or `null` |
| `role_candidate` | `nominal` or `ordinal` or `quantitative` or `unknown` |
| `source` | `legend` or `plot` or `both` or `unknown` |
| `image_ref` | `image1` or `image2` |
| `identity_hint` | string matching `\S` or `null` |

### `legend_items[]`

| field | type |
|---|---|
| `observation_id` | `^OI[1-9][0-9]*$` |
| `variable_observation_id` | `^OV[1-9][0-9]*$` or `null` |
| `sequence_hint` | string matching `\S` or `null` |
| `mark_candidate` | `point` or `bubble` or `circle` or `ring` or `petal` or `stem` or `line` or `bar` or `area` or `sector` or `region` or `section` or `subgraph` or `belt` or `ligature` or `symbol` or `triangle` or `square` or `diamond` or `star` or `cross` or `ellipse` or `hexagon` or `arc` or `icon` or `text` or `other` or `unknown` |
| `channels` | `color` or `hue` or `shape` or `size` or `height` or `radius` or `linestyle` or `texture` or `position` or `fullness` or `filledness` or `brightness` or `text`[] |
| `channel_values` | map of `channel` to string or `null` |
| `color_modifier_candidate` | string or `null` |
| `variable_label` | string or `null` |
| `channel_orderability_candidate` | `intrinsic` or `contextual` or `mixed` or `unknown` |
| `order_basis_candidate` | `lightness` or `saturation` or `size` or `position` or `linestyle_density` or `texture_density` or `fill_fraction` or `hue` or `mixed` or `null` |
| `segment_domain` | `null` or array of exactly 2 numbers or array of exactly 2 values, each string matching `\S` |
| `label` | string or `null` |
| `label_source_candidate` | `observed` or `inferred` or `unknown` or `null` |
| `bbox` | `[x_min, y_min, x_max, y_max]` or `null` |
| `image_ref` | `image1` or `image2` |
| `base_meaning_candidate` | string or `null` |
| `block_id` | string or `null` |
| `label_line_id` | string matching `^LN[1-9][0-9]{0,3}$` or `null`  (nullable) |

### `continuous_ranges[]`

| field | type |
|---|---|
| `observation_id` | `^OR[1-9][0-9]*$` |
| `variable_observation_id` | `^OV[1-9][0-9]*$` or `null` |
| `sequence_hint` | string matching `\S` or `null` |
| `mark_candidate` | `point` or `bubble` or `circle` or `ring` or `petal` or `stem` or `line` or `bar` or `area` or `sector` or `region` or `section` or `subgraph` or `belt` or `ligature` or `symbol` or `triangle` or `square` or `diamond` or `star` or `cross` or `ellipse` or `hexagon` or `arc` or `icon` or `text` or `other` or `unknown` |
| `channels` | `color` or `hue` or `shape` or `size` or `height` or `radius` or `linestyle` or `texture` or `position` or `fullness` or `filledness` or `brightness` or `text`[] |
| `order_basis_candidate` | `lightness` or `saturation` or `size` or `position` or `linestyle_density` or `texture_density` or `fill_fraction` or `hue` or `mixed` or `null` |
| `channel_orderability_candidate` | `intrinsic` or `contextual` or `mixed` or `unknown` |
| `range` | array of exactly 2 values, each string or `null` |
| `domain` | `null` or array of exactly 2 numbers or array of exactly 2 values, each string matching `\S` |
| `domain_type` | `numeric` or `temporal` or `ordinal` or `unknown` |
| `domain_scale` | `linear` or `log` or `unknown` |
| `visual_interpolation_candidate` | `rgb` or `hsl` or `perceptual` or `hue_uniform` or `scalar_linear` or `scalar_nonlinear` or `unknown` |
| `stops_completeness_candidate` | `complete` or `representative` or `endpoints_only` or `unknown` |
| `physical_coverage_candidate` | `complete` or `partial` or `unknown` |
| `path_structure_completeness_candidate` | `complete` or `partial` or `unknown` |
| `axis_observation` | object (see `continuous_ranges[].axis_observation`) |
| `stops` | object[] |
| `edges` | object[] |
| `image_ref` | `image1` or `image2` |

### `continuous_ranges[].stops[]`

| field | type |
|---|---|
| `at` | number or `null` |
| `value` | string or `null` |
| `tick_label` | string or `null` |
| `domain_value` | number or string or `null` |
| `mechanism_value_candidate` | string or `null` |

### `continuous_ranges[].edges[]`

| field | type |
|---|---|
| `start_index` | integer |
| `end_index` | integer |
| `order_basis_candidate` | `lightness` or `saturation` or `size` or `position` or `linestyle_density` or `texture_density` or `fill_fraction` or `hue` or `mixed` or `null` |
| `orderability_candidate` | `intrinsic` or `contextual` or `mixed` or `unknown` |
| `visual_direction_candidate` | `lighter` or `darker` or `more_saturated` or `less_saturated` or `larger` or `smaller` or `denser` or `sparser` or `rightward` or `leftward` or `upward` or `downward` or `outward` or `inward` or `clockwise` or `counterclockwise` or `unchanged` or `null` |

### `continuous_ranges[].axis_observation`

| field | type |
|---|---|
| `reference_axis` | `left_to_right` or `right_to_left` or `top_to_bottom` or `bottom_to_top` or `index_order` or `unknown` |
| `start_label` | string or `null` |
| `end_label` | string or `null` |

### `visual_edges[]`

| field | type |
|---|---|
| `observation_id` | `^OE[1-9][0-9]*$` |
| `sequence_hint` | string matching `\S` or `null` |
| `start_observation_id` | `^OI[1-9][0-9]*$` |
| `end_observation_id` | `^OI[1-9][0-9]*$` |
| `order_basis_candidate` | `lightness` or `saturation` or `size` or `position` or `linestyle_density` or `texture_density` or `fill_fraction` or `hue` or `mixed` or `null` |
| `orderability_candidate` | `intrinsic` or `contextual` or `mixed` or `unknown` |
| `visual_direction_candidate` | `lighter` or `darker` or `more_saturated` or `less_saturated` or `larger` or `smaller` or `denser` or `sparser` or `rightward` or `leftward` or `upward` or `downward` or `outward` or `inward` or `clockwise` or `counterclockwise` or `unchanged` or `null` |

### `ocr[]`

| field | type |
|---|---|
| `observation_id` | `^OCR[1-9][0-9]*$` |
| `source` | `chart_title` or `axis_title` or `axis_tick` or `legend` or `annotation` or `data_label` or `caption` or `other` |
| `text` | string matching `\S` |
| `bbox` | `[x_min, y_min, x_max, y_max]` or `null` |
| `image_ref` | `image1` or `image2` |

### `theme_candidates[]`

| field | type |
|---|---|
| `observation_id` | `^OT[1-9][0-9]*$` |
| `exists_candidate` | `explicit` or `implicit` or `none` |
| `explicitness_candidate` | `explicit_verbatim` or `explicit_paraphrased` or `null` |
| `kind_candidate` | `trend` or `comparison` or `distribution` or `composition` or `correlation` or `ranking` or `outlier` or `causal_claim` or `scientific_finding` or `other` or `null` |
| `kind_extension_candidate` | string or `null` |
| `kind_certainty_candidate` | number or `null` |
| `claim` | string or `null` |
| `claim_source_text` | string or `null` |
| `declaration_source` | `chart_title` or `axis_title` or `axis_tick` or `legend` or `annotation` or `data_label` or `caption` or `other` or `null` |
| `target_variable_observation_id` | `^OV[1-9][0-9]*$` or `null` |
| `relation_candidate` | `increase` or `decrease` or `stable` or `comparison` or `mixed` or `unknown` or `null` |
| `relation_context_candidate` | `encoding_mapping` or `plot_trend` or `comparison` or `other` or `null` |
| `semantic_relation_basis_candidate` | `numeric_endpoint_order` or `interval_endpoint_vector_order` or `observed_label_order` or `inferred_order` or `unknown` or `null` |
| `scope` | string or `null` |
| `initial_strength_candidate` | `declared` or `supported` or `weak` or `none` |
| `evidence_text` | string[] |
| `evidence_observation_refs` | object[] |
| `in_field_candidate` | object or `null` |
| `uncertainty` | string or `null` |

### `theme_candidates[].in_field_candidate`

| field | type |
|---|---|
| `domain` | string matching `\S` |
| `statement` | string matching `\S` |
| `verification_candidate` | `verified` or `unverified` or `unknown` |
| `verification_source_candidate` | string or `null` |

### `theme_candidates[].evidence_observation_refs[]`

| field | type |
|---|---|
| `source` | `ocr` or `legend_label` or `axis_tick` or `annotation` or `data_label` or `other_observed` or `model_inference` |
| `observation_id` | a registered observation id or `null` |
| `field` | `label` or `variable_label` or `channel_value` or `range.object` or `stop.value` or `stop.tick_label` or `stop.domain_value` or `axis.start_label` or `axis.end_label` or `edge.direction` or `ocr.text` or `null` |
| `stop_index` | integer or `null` |
| `text` | string or `null` |

`field`: For an OCR record the field is `ocr.text`, not `text`; for a Stop it is `stop.value` / `stop.tick_label` / `stop.domain_value`, never the bare part name.

### `subtheme_candidates[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OST[1-9][0-9]*$` |
| `parent_observation_id` | `^OT[1-9][0-9]*$` |
| `claim` | string or `null` |
| `kind_candidate` | `trend` or `comparison` or `distribution` or `composition` or `correlation` or `ranking` or `outlier` or `causal_claim` or `scientific_finding` or `other` or `null` |
| `evidence_text` | string[] |
| `evidence_observation_refs` | object[] |
| `uncertainty` | string or `null` |

### `theme_conflicts[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OTC[1-9][0-9]*$` |
| `description` | string matching `\S` |
| `source_a` | `claim` or `plot` or `ocr` or `other` |
| `source_b` | `claim` or `plot` or `ocr` or `other` |

### `encoding_conflicts[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OC[1-9][0-9]*$` |
| `description` | string matching `\S` |
| `source_a` | `image1` or `image2` |
| `source_b` | `image1` or `image2` |

### `unreadable_items[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OU[1-9][0-9]*$` |
| `reason` | `text_illegible` or `partially_occluded` or `visual_value_unreadable` or `legend_unclassifiable` or `legend_presence_ambiguous` or `other` |
| `description` | string matching `\S` |
| `related_observation_id` | a registered observation id or `null` |
| `field` | string matching `\S` or `null` |
| `bbox` | `[x_min, y_min, x_max, y_max]` or `null` |
| `image_ref` | `image1` or `image2` |

`field`: For an OCR record the field is `ocr.text`, not `text`; for a Stop it is `stop.value` / `stop.tick_label` / `stop.domain_value`, never the bare part name.

### `unsupported_structures[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OUS[1-9][0-9]*$` |
| `type` | `orthogonal_multivariable_legend` or `complex_layout` or `unrepresentable_encoding` or `other` |
| `description` | string matching `\S` |
| `bbox` | `[x_min, y_min, x_max, y_max]` or `null` |
| `image_ref` | `image1` or `image2` |

### `uncertainties[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OX[1-9][0-9]*$` |
| `description` | string matching `\S` |
| `related_observation_id` | a registered observation id or `null` |
| `field` | string or `null` |

`field`: For an OCR record the field is `ocr.text`, not `text`; for a Stop it is `stop.value` / `stop.tick_label` / `stop.domain_value`, never the bare part name.

### `image_disagreements[]`

| field | type |
|---|---|
| `observation_id` | string matching `^OID[1-9][0-9]*$` |
| `target_observation_id` | string matching `^(OID_LEGEND/OID_CONTENT/OI[1-9][0-9]*/OR[1-9][0-9]*/OV[1-9][0-9]*/OT[1-9][0-9]*)$` |
| `field` | string matching `^(legend\.(unit/kind/domain_representation)/content\.(chart_type/subject)/legend_item\.(label/segment_domain/channel_values\[(color/hue/shape/size/height/radius/linestyle/texture/position/fill/brightness)\])/range\.(domain/stops\[[0-9]+\]\.(value/tick_label/domain_value))/variable\.(name/label)/theme\.claim)$` |
| `values` | object[] |
| `resolution` | `unresolved` or `same` or `not_comparable` |

`field`: For an OCR record the field is `ocr.text`, not `text`; for a Stop it is `stop.value` / `stop.tick_label` / `stop.domain_value`, never the bare part name.

### `image_disagreements[].values[]`

| field | type |
|---|---|
| `image_ref` | `image1` or `image2` |
| `value` | any |

---

## Closed vocabularies

**`channel`**

```text
color | hue | shape | size | height | radius | linestyle | texture | position | fullness | filledness | brightness | text
```

Do not write `line_style` or `texture_pattern`; the channel is the bare `linestyle` or `texture`; the registered values are the ones above.

**`mark`**

```text
point | bubble | circle | ring | petal | stem | line | bar | area | sector | region | section | subgraph | belt | ligature | symbol | triangle | square | diamond | star | cross | ellipse | hexagon | arc | icon | text | other | unknown
```

**`variable_role`**

```text
nominal | ordinal | quantitative | unknown
```

**`aggregate_order_basis`**

```text
lightness | saturation | size | position | linestyle_density | texture_density | fill_fraction | hue | mixed | null
```

Do not write `texture` (the value is `texture_density`) or `linestyle` (the value is `linestyle_density`); the registered values are the ones above.

**`aggregate_orderability`**

```text
intrinsic | contextual | mixed | unknown
```

**`edge_visual_direction`**

```text
lighter | darker | more_saturated | less_saturated | larger | smaller | denser | sparser | rightward | leftward | upward | downward | outward | inward | clockwise | counterclockwise | unchanged | null
```

**`reference_axis`**

```text
left_to_right | right_to_left | top_to_bottom | bottom_to_top | index_order | unknown
```

**`ocr_source`**

```text
chart_title | axis_title | axis_tick | legend | annotation | data_label | caption | other
```

**`semantic_relation_basis`**

```text
numeric_endpoint_order | interval_endpoint_vector_order | observed_label_order | inferred_order | unknown
```

---

## Identifier prefixes

Observation identifiers are local to one document, must be unique
across the whole document, and are never canonical identifiers.

```text
OV[n]   variable          OI[n]   legend item
OR[n]   range             OE[n]   visual edge
OT[n]   theme candidate   OST[n]  subtheme candidate
OTC[n]  theme conflict    OC[n]   encoding conflict
OU[n]   unreadable        OUS[n]  unsupported
OX[n]   uncertainty       OCR[n]  OCR record
OID[n]  image disagreement
```

---

## Rules JSON Schema cannot express

These are enforced by Layer 1 in addition to the schema above.
Each one is stated by the schema itself as a `$comment`, so this
section cannot drift from what the validator checks.

| path | rule |
|---|---|
| `channel` | `text` is the channel a `text` mark carries: when the mark is the word itself, the word is what distinguishes the categories, and no other registered channel can carry it. 16 of the 20 stored items that wrote it had `mark_candidate: text` and the same word in `channel_values.text`; leaving it out made a legal mark impossible to encode (channels needs at least one entry). Appended last so no existing single-channel document changes order. |
| `channels` | Part 63.7 — canonical order and primary-channel containment are Layer 1 extras. |
| `edge_visual_direction` | Part 9: turning, mixed, and hue_path are aggregate directions and MUST NOT appear on a scalar Edge. outward/clockwise/inward/counterclockwise are directions around or along a radius - a radar, radial or donut layout has no straight axis, so the four compass words cannot describe it. Part 63.11 requires order_basis 'position' for these four. |
| `reference_axis` | Straight axes only. outward/inward/clockwise/counterclockwise describe a layout with no straight axis - a radar steps outward along a radius, a donut runs clockwise round the ring - and they live in $defs/edge_visual_direction, where they require order_basis 'position' (update_rule.md line 60; see that entry's $comment). A compass word written into this field is a reader error, not missing vocabulary: do not register one here. |
| `non_empty_trailing` | Part 63.6 — identity_hint and sequence_hint must be non-empty; the whitespace-only form is rejected by Layer 1 extras. |
| `label_line` | One readable line inside the legend region, as the engine returned it. The list is evidence, not prose: it is stored with the observation so the choice can be replayed when the engine's next answer differs. |
| `label_line.n` | Position in the list as it was handed to the model, one-based. Not a geometric rank: the engine's own order is kept, so LN<n> resolves to the same string it pointed at when the document was written. |
| `label_line.bbox` | The line's box in the same 0-1000 page space as every other box in this document, so a pointer can be checked against the picture and not only against the string. |
| `legend.blocks` | One entry per key block on the page. A chart with a single key carries one entry; a page with two keys in different corners carries two, and each legend_item names the block it was read from in `block_id`. |
| `legend.label_lines` | The line list this observation was asked to choose from, frozen as it was handed over. Null means no list was offered, which is every document written before the field existed. A label_line_id is only meaningful against this list, so the two travel together: the engine returns no line ids and its array order is not geometric (4 of 16 page readings are sorted by y), which makes an external line number unstable and this in-document index the only anchor that survives a re-read. |
| `legend` | Part 63.3 — absent nulls the whole legend view. |
| `legend` | Part 63.3 — uncertain nulls the same fields. |
| `legend` | Part 63.3 — a domain candidate exists only when a kind was classified. |
| `legend` | Part 63.3 — continuous candidates use Range edges, never Legend Items. |
| `content.time_scope_ref` | Part 45.2 — a source name that occurs exactly once, or a direct OCR[n] reference when several records share one source. |
| `content` | Part 63.4 — a null TimeScope implies no TimeScope reference. |
| `layout` | Part 63.5 — located=false requires a null BBox. |
| `legend_item.channel_values` | Part 63.7 — keys must equal `channels` exactly; checked in Layer 1 extras. |
| `legend_item.base_meaning_candidate` | The meaning carried by the mark itself, when a composite glyph draws several elements at one node and the mark denotes something the channel does not (a bar that is the subsidy, split by a fullness channel into plant and animal). Null when the mark carries no meaning of its own. |
| `legend_item.block_id` | Which legend.blocks entry this item was read from. Null only when the legend carries no block list. |
| `legend_item.label_line_id` | Which entry of legend.label_lines this label was taken from, by its `n`. Optional on purpose: every document written before the field existed lacks it, and requiring it would fail all of them in Layer 1, where cli_run returns before Layer 2 and the failure reads as silence. Three states, not two: absent = never asked, null = asked and no line carried the text, LN<n> = chosen. The prefix is LN because `legend_item_id` already owns L<n> in the canonical document. `label` stays authoritative and may correct the line it points at - on 164 measured labels 25.0% were a substring of their line, 18 because the reader dropped characters and 23 because the model wrote short, so forcing label to equal the line would fail a quarter of honest entries. |
| `legend_item` | Part 63.7 — label and label_source_candidate are both null or both non-null. |
| `continuous_edge` | Part 63.10 — ledger contiguity and edge_count = StopCount-1 are Layer 2 rules. |
| `continuous_edge` | Part 63.10 — a hue basis beside a concrete scalar direction is OBSERVATION_SCHEMA_ERROR. |
| `range.domain` | Part 63.8 — physical traversal order; the compiler MUST NOT sort. |
| `range` | Part 63.8 with Part 12.2 — an unknown domain type has no endpoints. |
| `range` | Part 12.3 — only numeric domains carry a known scale. |
| `visual_edge` | Part 63.11 — start_observation_id != end_observation_id cannot be expressed in JSON Schema and is a Layer 1 extra. |
| `in_field` | Part 50.1 by projection — verified requires a non-null source. |
| `evidence_ref` | Part 63.12 — model_inference is free text only. |
| `evidence_ref` | Part 63.12 — every other source resolves an Observation and carries no free text. |
| `evidence_ref` | Part 63.18.5.1a — stop_index is required exactly when field = stop.tick_label. |
| `theme_candidate.kind_candidate` | null = not judged; same reasoning as `theme_candidate.kind_candidate` (`update_rule.md:13`). |
| `theme_candidate.semantic_relation_basis_candidate` | null = not judged; same reasoning as `theme_candidate.kind_candidate` (`update_rule.md:13`). `unknown` stays available for a reader who looked and could not decide. |
| `theme_candidate` | Part 63.12 — an explicit candidate names its verbatim/paraphrased form; a non-explicit candidate carries none. |
| `theme_candidate` | Part 48.10 by projection — a 'none' Theme carries no claim. |
| `subtheme_candidate.kind_candidate` | null = not judged. `update_rule.md:13` states theme and context are not scored, so this block must not be the reason a document loses its scored `encoding_pairs`; `claim`, `relation_candidate` and `relation_context_candidate` in the same definition already accept null, and `other` is a registered type, not an abstention, so it must not be filled in for a reader who said nothing. |
| `theme_conflict` | Part 63.15 — source_a != source_b is a Layer 1 extra because JSON Schema cannot compare two fields. |
| `image_disagreement.field` | Part 63.16.2 — this pattern accepts every registered field path. The pattern is further restricted per target kind in Layer 1 extras, because JSON Schema cannot join target_observation_id to field. |
| `image_disagreement.values` | Part 63.16.3 — distinct image_ref values are checked in Layer 1 extras. |
| `image_disagreement` | Part 63.16.3 — 'same' needs at least two non-null, canonically equal values; equality is a Layer 2 rule. |
| `ocr_reference_id` | Part 45.2 — a direct reference to one Observation OCR record. The Observation form uses OCR#; the canonical form uses the 0-based index into in_chart_text. |
| `legend_block` | A key block: one bounded group of swatches that share a heading. Two blocks on one page are two keys, and their inks need not belong to the same mark family. |
| `$` | Part 63.3 — a continuous legend candidate carries at least one Range and no Legend Items. |
| `$` | Part 63.3 — a discrete legend candidate carries Legend Items (and may coexist with continuous ranges on mixed-channel charts). |
| `$` | Part 63.3 — a segmented legend candidate carries Legend Items and no Continuous Ranges. |
| `$` | Part 63.3 — an unclassified present/uncertain legend candidate carries neither Items nor Ranges nor Edges (absent legends may carry Rule-4 plot rules). |
| `$` | Part 63.3 — uncertain presence requires a legend_presence_ambiguous record. |
| `$` | Part 63.3 — present but unclassifiable requires a legend_unclassifiable record. |
| `$` | Part 63.4 — an absent text observation implies an empty OCR array. |
| `$` | Part 63.16.3 — a single-image Observation carries no image disagreements. |
| `$` | Part 63.15 — a single-image Observation carries no encoding conflict. |
| `$` | Part 75 — a key is present and an item was read from it, so the page names at least one key block. An empty block list with items present is the defect legend.blocks exists to prevent (v35 agnes-2 answered 9 items with blocks: []). An absent legend is exempt: Rule-4 plot rules carry no key. |

---

## Value formats the compiler will enforce

`canonical.schema.json` pins these dependently on `type`. This
Observation schema does not, so an observation that ignores them
compiles to a document its own schema rejects. Observed live:
`{"type": "period_range", "start": "1985"}` passed
observation validation and failed canonical validation.

| path | rule |
|---|---|
| `legend` | when `presence` is `absent` then `kind_candidate` is `null` and `bbox` is `null` and `reference_axis_candidate` is `null` and `unit_candidate` is `null` and `domain_representation_candidate` is `null` and `interval_relation_candidate` is `null` |
| `legend` | when `presence` is `uncertain` then `kind_candidate` is `null` and `reference_axis_candidate` is `null` and `unit_candidate` is `null` and `domain_representation_candidate` is `null` and `interval_relation_candidate` is `null` |
| `legend` | when `kind_candidate` is `null` then `domain_representation_candidate` is `null` and `interval_relation_candidate` is `null` |
| `legend` | when `kind_candidate` is `continuous` then `domain_representation_candidate` is `null` and `interval_relation_candidate` is `null` |
| `content` | when `time_scope` is `null` then `time_scope_ref` is `null` |
| `content` | when required: `time_scope_ref` then `time_scope` follows `time_scope` |
| `layout` | when `located` is `False` then `bbox` is `null` |
| `layout` | when `grouped_candidate` is `False` then `grouped_basis_candidate` is `null` |
| `legend_item` | when `label` is `null` then `label_source_candidate` is `null` |
| `legend_item` | when required: `label` then `label_source_candidate` is `observed` or `inferred` or `unknown` |
| `continuous_edge` | when `order_basis_candidate` is `hue` then `visual_direction_candidate` is `null` or `unknown` |
| `range` | when `domain_type` is `unknown` then `domain` is `null` and `domain_scale` is `unknown` |
| `range` | when `domain_type` is not `numeric` then `domain_scale` is `unknown` |
| `in_field` | when `verification_candidate` is `verified` then `verification_source_candidate` follows `non_empty_string` |
| `evidence_ref` | when `source` is `model_inference` then `observation_id` is `null` and `field` is `null` and `stop_index` is `null` and `text` follows `non_empty_string` |
| `evidence_ref` | when `source` is not `model_inference` then `observation_id` follows `any_observation_id` and `text` is `null` |
| `evidence_ref` | when `field` is `stop.tick_label` then `stop_index` is an integer |
| `evidence_ref` | when `field` is not `stop.tick_label` then `stop_index` is `null` |
| `theme_candidate` | when `exists_candidate` is `explicit` then `explicitness_candidate` is `explicit_verbatim` or `explicit_paraphrased` |
| `theme_candidate` | when `exists_candidate` is not `explicit` then `explicitness_candidate` is `null` |
| `theme_candidate` | when `exists_candidate` is `none` then `claim` is `null` and `claim_source_text` is `null` and `declaration_source` is `null` and `kind_certainty_candidate` is `null` and `initial_strength_candidate` is `none` |
| `edge` | when `orderability` is `none` then `order_basis` is `null` and `visual_direction` is `unknown` and `visual_change` is `unknown` |
| `edge` | when `order_basis` is `null` then `visual_direction` is `unknown` and `visual_change` is `unknown` |
| `edge` | when `order_basis` is `hue` then `visual_direction` is `unknown` and `visual_change` is `unknown` |
| `sequence` | when `channel` is not `position` then `position_axis` is `null` |
| `semantic_provenance` | when `source` is `numeric_derivation` then `rule_id` is `LOCAL_NUMERIC_SEGMENT_DIRECTION_V1` or `LOCAL_DISCRETE_INTERVAL_SEGMENT_DIRECTION_V1` and `evidence_source` is `null` |
| `semantic_provenance` | when `source` is `segment_evidence` then `rule_id` is `null` and `evidence_source` is `legend_labels` or `axis_ticks` or `annotations` or `data_labels` or `other_observed` or `model_inference` |
| `semantic_provenance` | when `source` is `parent_evidence` then `rule_id` is `null` and `evidence_source` is `legend_labels` or `axis_ticks` or `annotations` or `data_labels` or `other_observed` or `model_inference` |
| `semantic_provenance` | when `source` is `unknown` then `rule_id` is `null` and `evidence_source` is `null` |
| `segment` | when required: `semantic_provenance` then `semantic_evidence` is `null` and `evidence_strength` is `supported` |
| `segment` | when required: `semantic_provenance` then `semantic_evidence` follows `semantic_evidence` |
| `segment` | when required: `semantic_provenance` then `semantic_evidence` is `null` |
| `segment` | when required: `semantic_provenance` then `semantic_evidence` is `null` and `semantic_relation_basis` is `unknown` and `evidence_strength` is `unknown` |
| `segment` | when required: `hue_path` then `order_basis` is `hue` and `visual_change` is `unknown` |
| `growth` | when `monotonicity` is not `turning` then `anchor` is `null` |
| `growth` | when `monotonicity` is `turning` then `anchor` follows `growth_anchor` and `diagnostic` is `null` and `hue_path` is `null` |
| `growth` | when `monotonicity` is `piecewise` then `anchor` is `null` |
| `growth` | when `monotonicity` is `unknown` then `segments` is `null` and `anchor` is `null` and `hue_path` is `null` |
| `growth` | when `monotonicity` is `ordered_path` then `hue_path` follows `hue_path` and `visual_change` is `unknown` |
| `growth` | when required: `hue_path` then `monotonicity` is `ordered_path` |
| `growth` | when `order_basis` is `null` then `visual_change` is `unknown` |
| `layout` | when `located` is `True` then `bbox` follows `bbox` |
| `layout` | when `grouped` is `False` then `grouped_basis` is `null` |
| `encoding` | when `legend_kind` is `null` then `domain_representation` is `null` and `interval_relation` is `null` |
| `encoding` | when `legend_kind` is `continuous` then `domain_representation` is `null` and `interval_relation` is `null` |
| `encoding` | when `domain_representation` is `interval` then `interval_relation` is `contiguous` or `gapped` or `overlapping` or `mixed` or `unknown` |
| `encoding` | when `domain_representation` is not `interval` then `interval_relation` is `null` |
| `encoding` | when required: `conflicts` then `strength` is `conflicted` |
| `time_scope` | when `type` is `date_range` then `start` matches `^[0-9]{4}-[0-9]{2}-[0-9]{2}$` and `end` matches `^[0-9]{4}-[0-9]{2}-[0-9]{2}$` |
| `time_scope` | when `type` is `period_range` then `start` matches `^[0-9]{4}(-[0-9]{2}\|-Q[1-4])$` and `end` matches `^[0-9]{4}(-[0-9]{2}\|-Q[1-4])$` |
| `time_scope` | when `type` is `year_range` then `start` is an integer and `end` is an integer |
| `time_scope` | when `type` is `open_ended_start` then `start` is `null` |
| `time_scope` | when `type` is `open_ended_end` then `end` is `null` |
| `time_scope` | when `type` is `unstructured` then `start` is `null` and `end` is `null` and `text` follows `non_empty_string` |
| `time_scope` | when `type` is `unknown` then `start` is `null` and `end` is `null` |
| `in_field_evidence` | when `verification` is `verified` then `verification_source` follows `non_empty_string` |
| `theme` | when `kind_source` is `extension` then `kind` is `other` and `kind_extension` follows `non_empty_string` |
| `theme` | when `kind_source` is `preset` then `kind_extension` is `null` |
| `theme` | when `exists` is `none` then `initial_strength` is `none` and `strength` is `none` and `kind_certainty` is `null` and `guardrail3_status` is `not_applicable` |
| `theme` | when `exists` is not `explicit` then `exists` is `explicit` |
| `theme` | when `strength` is `weak` then `tentative` is `True` and `tentative_reason` follows `non_empty_string` |
| `theme` | when `tentative` is `True` then `strength` is `weak` and `tentative_reason` follows `non_empty_string` |
| `theme` | when `tentative` is `False` then `tentative_reason` is `null` |
| `theme` | when `exists` is `explicit` then `explicitness` is `explicit_verbatim` or `explicit_paraphrased` |
| `theme` | when `exists` is not `explicit` then `explicitness` is `null` |


---

# Field rules the model must get right — appendix to the runtime prompt

Three fields have strict rules that the main contract does not state, and every
one of them is checked by Layer 2. Getting them wrong fails an observation that
is otherwise visually perfect. This appendix is appended to the runtime prompt
in the same request, so the model sees it every time.

Measured on 92 real images before this appendix existed: 31 of 92 documents
failed Layer 2, and **every single failure** came from these three fields.

---

## A. `content.time_scope_ref` — null or the exact OCR id (B-OCR1)

RUNTIME RULE B-OCR1: `content.time_scope_ref` MUST be either `null` or the
exact `observation_id` of EXACTLY ONE OCR record in your own `ocr` array. The
non-null form is `OCR<n>` only. Never use a source name (`chart_title`,
`axis_title`, `axis_tick`, `annotation`, `other`, ...) as `time_scope_ref`,
even when that source occurs only once. Source names remain the values of
`ocr[].source`; they are not the reference. The schema/field inventory may list
the wider legal union (source name or OCR id); B-OCR1 deliberately narrows this
runtime choice to `null` or `OCR<n>`.

Choose it this way:

```text
find the one OCR record whose text establishes the time scope
  exactly one record can be named -> time_scope_ref = that record's observation_id (OCR<n>)
  no record / cannot pin one      -> time_scope_ref = null
```

The id must exist in your `ocr` array; an out-of-range id is an observation
error. Consumers resolve `OCR<n>` to `in_chart_text[n - 1]`, so array order
must match. Prefer `null` over a guessed reference. If `time_scope` is null,
`time_scope_ref` is null.

```json
// WRONG — source name, even if it happens to match one record
"content": {"time_scope": {"type": "year_range", "start": 2004, "end": 2018,
                           "text": "2004-2018"},
            "time_scope_ref": "chart_title"}

// WRONG — ambiguous source name
"content": {"time_scope_ref": "axis_tick"}

// RIGHT — the exact OCR record that prints the scope
"content": {"time_scope": {"type": "year_range", "start": 2004, "end": 2018,
                           "text": "2004-2018"},
            "time_scope_ref": "OCR15"},
"ocr": [{"observation_id": "OCR15", "source": "data_label", "text": "2018"}]

// RIGHT — no single OCR record establishes the scope
"content": {"time_scope": null, "time_scope_ref": null}
```

---

## B. `content.theme.claim_source_text` — must be contained in ONE OCR record

When the Theme is explicit, `claim_source_text` is quoted from the chart. The
rule:

```text
let candidates = [r for r in ocr if r.source == theme.declaration_source]
claim_source_text, after normalisation, must be a SUBSTRING of exactly ONE
of those candidates' text
```

Normalisation is: whitespace collapsed, case folded, leading/trailing space
trimmed. Nothing else.

The failure mode is **concatenation**: a title split across two lines or two
text objects gets joined into one claim, and then no single record contains it
(5 of 92).

```json
// WRONG — the claim spans OCR1 and OCR2, so no single record contains it
"ocr": [
  {"observation_id": "OCR1", "source": "chart_title",
   "text": "Spanish Congress", ...},
  {"observation_id": "OCR2", "source": "chart_title",
   "text": "Twitter Connections", ...}
],
"theme_candidates": [{
  "claim_source_text": "Spanish Congress Twitter Connections",
  "declaration_source": "chart_title",
  "claim": "Spanish Congress Twitter Connections"
}]
```

```json
// RIGHT — quote one record verbatim; the other becomes supporting evidence
"ocr": [
  {"observation_id": "OCR1", "source": "chart_title",
   "text": "Spanish Congress", ...},
  {"observation_id": "OCR2", "source": "chart_title",
   "text": "Twitter Connections", ...}
],
"theme_candidates": [{
  "claim_source_text": "Spanish Congress",
  "declaration_source": "chart_title",
  "claim": "Spanish Congress",
  "evidence_observation_refs": [
    {"source": "ocr", "observation_id": "OCR1", "field": "ocr.text",
     "stop_index": null, "text": null},
    {"source": "ocr", "observation_id": "OCR2", "field": "ocr.text",
     "stop_index": null, "text": null}
  ]
}]
```

### B.1 `explicit_verbatim` vs `explicit_paraphrased` vs `implicit`

When `explicitness_candidate` is `"explicit_verbatim"`, the canonical `claim`
must equal `claim_source_text` after the same normalisation. Do not paraphrase
the claim and still mark it verbatim; if you are paraphrasing, use
`"explicit_paraphrased"`.

```json
// WRONG — marked verbatim but the claim was reworded
{"explicitness_candidate": "explicit_verbatim",
 "claim_source_text": "Spanish Congress",
 "claim": "The Spanish Congress network"}

// RIGHT — verbatim means identical
{"explicitness_candidate": "explicit_verbatim",
 "claim_source_text": "Spanish Congress",
 "claim": "Spanish Congress"}

// RIGHT — paraphrased uses explicit_paraphrased (and an implicit synthesized theme uses null)
{"explicitness_candidate": "explicit_paraphrased",
 "claim_source_text": "Spanish Congress",
 "claim": "Twitter connections in the Spanish Congress"}
```

When `exists_candidate` is `"implicit"`, set `explicitness_candidate = null`,
`claim_source_text = null`, `declaration_source = null`, keep non-nullable
`semantic_relation_basis_candidate = "unknown"`, and include at least one
`evidence_observation_refs` pointer supporting the synthesized claim.

---

## C. `variables[].identity_hint` — must relate to that variable's own name

`identity_hint` is an assertion that two Observation Variables denote the same
underlying data variable. It is **not** a category label, not a chart-type tag,
and not a description of how the variable is drawn.

The rule:

```text
if identity_hint is not null, then after normalisation (lowercase, "_" -> " "):
    identity_hint must be a substring of the variable's canonical name,
    OR the canonical name must be a substring of identity_hint,
    OR identity_hint must be a substring of the canonical label,
    OR the canonical label must be a substring of identity_hint.
```

A hint that matches nothing makes the variable unbindable and fails Layer 2 (7
of 92). Measured on the same 92 documents: 55 variables carried a hint and 18
of those did not resemble their own name.

```json
// WRONG — "timeline_axis" appears in neither the name nor the label
{"observation_id": "OV1", "name": "Year",
 "label": "Year", "identity_hint": "timeline_axis"}

// WRONG — "gold_silver_bronze" is a category list, not an identity
{"observation_id": "OV1", "name": "medal_type",
 "label": "Medal", "identity_hint": "gold_silver_bronze"}

// RIGHT — the hint names the same thing the variable does
{"observation_id": "OV1", "name": "Year",
 "label": "Year", "identity_hint": "year"}

// RIGHT — null is always valid
{"observation_id": "OV1", "name": "medal_type",
 "label": "Medal", "identity_hint": null}
```

**Use `null` unless you can name the shared variable.** The hint exists to merge
two Observations of the same chart taken from two images. On a single-image
observation the honest answer is almost always `null`.

---

## D. `legend_items[].segment_domain` — only when the entry covers an interval

`segment_domain` states the numeric or textual interval a legend entry covers.

```text
discrete legend   entries are independent categories
                  -> segment_domain is normally null
segmented legend  entries partition one continuous domain
                  -> every entry SHOULD carry segment_domain
```

If you classify the legend as `discrete` and give every item `segment_domain:
null`, that is legal and the compiler derives `domain_representation = null`
(Part 77.1.1 V47-03).

What is **not** legal is mixing the two inside one Sequence: one item with a
number pair and another with a string pair is a hard failure (V47-07).

```json
// WRONG — one Sequence, mixed kinds
"legend_items": [
  {"observation_id": "OI1", "sequence_hint": "S1", "segment_domain": [0, 10]},
  {"observation_id": "OI2", "sequence_hint": "S1", "segment_domain": ["a", "b"]}
]

// WRONG — a reversed numeric pair is rejected at classification (V47-08)
{"observation_id": "OI1", "sequence_hint": "S1", "segment_domain": [10, 0]}

// RIGHT — a numeric interval, in ascending order
{"observation_id": "OI1", "sequence_hint": "S1", "segment_domain": [0, 10]}
```

---

## E. `unreadable_items` — required in three specific states

The legend states are not free choices: each one obliges a particular ledger.

```text
presence = "absent"
    -> kind_candidate = null (when NO Rule-4 plot encodings exist)
       OR "discrete" / "continuous" (when Rule-4 plot encodings exist)
    -> unreadable_items may be EMPTY (and the canonical document caps it at 0)

presence = "uncertain"
    -> kind_candidate = null
    -> unreadable_items MUST contain at least one record with
       reason = "legend_presence_ambiguous"

presence = "present" AND kind_candidate = null
    -> unreadable_items MUST contain at least one record with
       reason = "legend_unclassifiable"
```

This is checked at Layer 1, before anything else, and it is the cheapest failure
to avoid: the state itself tells you which record to write. A chart whose legend
you cannot classify is a perfectly good observation — but it is only a valid one
if you say so.

```json
// WRONG — says it cannot classify the legend, then registers nothing
{"legend": {"presence": "present", "kind_candidate": null, ...},
 "unreadable_items": []}

// RIGHT
{"legend": {"presence": "present", "kind_candidate": null, ...},
 "unreadable_items": [
   {"observation_id": "OU1", "reason": "legend_unclassifiable",
    "description": "Two variables sit on orthogonal legend axes, which is not "
                   "expressible as one discrete or continuous legend.",
    "related_observation_id": null, "field": "legend.kind_candidate",
    "bbox": [40, 715, 320, 915], "image_ref": "image1"}
 ]}
```

When the legend is absent, do NOT invent a record to fill the ledger: Part 4.6
caps it at zero.

---

## F. Self-check before answering

Run these over the document you are about to emit:

```text
1  For every non-null time_scope_ref: if it is a source name, count the OCR
   records whose source equals it. Exactly 1 is fine; more than 1 means you
   must name the record directly (e.g. "OCR15"); 0 means it must be null.
2  If the Theme is explicit, is claim_source_text a substring of ONE OCR
   record whose source equals declaration_source? If it spans two records,
   quote only one and put the rest in evidence_observation_refs.
3  If explicitness is explicit_verbatim, is claim identical to
   claim_source_text?
4  For every non-null identity_hint, does it share a substring with that
   variable's name or label? If not, set it to null.
5  Does any one Sequence mix numeric and string segment_domain values?
6  If presence is "uncertain", is there a legend_presence_ambiguous record?
   If presence is "present" and kind_candidate is null, is there a
   legend_unclassifiable record? If presence is "absent", is the ledger empty?
7  For every color/hue value (see section G): strip any leading shade, then is
   the remaining word one of the twelve names? Or an rgb… reading? If neither,
   map it per the G.3 table. Bare "dark" or bare "light" is never a value.
8  Is any color/hue value filed under a channel that is not color or hue?
   Those belong under their own channel, and a colour in a size row is not a
   colour anyone will read.
```

Any "no" answer is cheaper to fix here than downstream.

---

## G. `channel_values` colour — the closed vocabulary (B-COLOUR-VOCAB)

`color` and `hue` channels accept **only** the names below. Anything else is a
format violation, even when the chart really does use that colour. This rule is
checked at the canonical stage of Layer 1 as `NONCLOSED_COLOUR_VALUE`.

### G.1 The twelve names

```text
black  white  grey   red    orange  yellow
green  cyan   blue   purple pink    brown
```

That is the whole list. There is no `other`, no `beige`, no `teal`, no
`salmon`, no `chestnut`, no `magenta`.

### G.2 A shade may ride along

A name may carry at most one shade in front of it: `light`, `plain` or `dark`.

```text
light red     dark blue     plain grey
```

`light` / `plain` / `dark` are **not** names by themselves. Writing just
`dark` or just `light` into a colour slot is a violation. For `black`, `white`
and `grey`, write no shade at all — they are already achromatic.

### G.3 Map what you see, do not transcribe it

When the legend uses a word that is not on the list, record the closest name on
the list. Never invent a name and never keep the original word.

| you see | write |
|---|---|
| gray, silver, charcoal | `grey` |
| magenta, violet, lavender, lilac, indigo | `purple` |
| teal, turquoise, aqua, green | `cyan` |
| gold, amber, cream | `yellow` |
| navy, azure | `blue` |
| olive, lime, emerald | `green` |
| maroon, crimson, scarlet | `red` |
| salmon, rose, fuchsia | `pink` |
| beige, tan, chestnut | `brown` |
| pale …, very light …, pastel … | `light` + the name |
| deep …, very dark … | `dark` + the name |
| medium …, bright … | `plain` + the name |

**`teal` maps to `cyan`, not to `blue`.** **`beige` maps to `brown`, not to
`yellow`.** These two are the most common misses.

### G.4 Joins

Two names may be joined with `+` when the legend entry genuinely shows two:

```text
red+blue
```

Each side must itself be a name from G.1.

### G.5 Explicit rgb readings

An `rgb…` form is accepted **only** when the value is a real reading of the
bar or swatch, written in the canonical `rgb<r>-<g>-<b>` form:

```text
rgb189-76-72
```

If you are reading a colour name off the legend text, use G.1–G.4 instead. Do
not emit `rgb…` from a name, and do not emit a name when you actually measured
rgb. The two are different claims and must not be mixed.

### G.6 The row's `channel` decides which slot the colour belongs in

A detail row whose `channel` is `color` or `hue` carries its value under
`channel_values[<that channel>]`:

```json
{"channel": "color", "channel_values": {"color": "light red"}}
```

**Do not file a colour under a different channel.** A row that says
`"channel": "size"` is claiming a size encoding; putting a colour name in a
sibling key (`{"channel": "size", "channel_values": {"color": "salmon"}}`)
records a colour that no channel carries, and it will not be reported as one.

---


---

Runtime parameters:
{"execution_profile": "B"}

Image references: image1 is the chart. Emit exactly one observation_v47 JSON object and nothing else.
