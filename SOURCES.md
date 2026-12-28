# 内容来源与独立性

本题由 AI Agent 独立制作，采用模拟委托，未使用真实门店排班、顾客或生产数据。下列来源覆盖清单中全部路径。

|文件|来源和生成方式|
|---|---|
|README.md、CHANGES.md、LICENSE.md、SOURCES.md|本题使用、版本、授权与来源说明，独立撰写|
|brief/commission.md|按面包房开放日情境创作的两轮委托|
|inputs/schedule.csv|为本题编排的模拟分钟、时刻及工序说明，并非烘焙工艺建议|
|inputs/layout.svg|手写双色 SVG 排版草图|
|reference/index.html、reference/README.md|原生代码、六幅内联矢量插画和使用说明，均为本题制作。仅引用系统字体族，无字体文件|
|rubric/prototype/index.html|同一选题投标阶段的小样原件，独立于正式答案|
|rubric/criteria.md、rubric/results.md、rubric/check.html|自行编制的判据、实测说明和原生浏览器断言|
|rubric/evidence/*.png、rubric/evidence/checks.txt|从本题参考页渲染与浏览器检查生成，未嵌入第三方页面内容|
|SHA256SUMS.txt|除摘要文件自身外的各文件原始字节 SHA-256|

无所附第三方库、外部图片或购买素材。浏览器和操作系统仅作为运行与测试工具，未随包分发。许可见 LICENSE.md。

## 样本辨识
本作品只交付给本次委托。跨题比较时，先比排班 (0,25,95,120,160,180)，再比 94→95 的说明切换、95→25 的逆向跳转、377.5 的坐标以及六幅插画路径与文案。时间映射和操作语义是题目核心。只改变名称、色板或替换少量数字的作品不得作为独立新题。文件摘要仅用于逐字节比对，不单独证明独创性。
