# README 公式与表格视觉规范

本规范用于统一项目 README 中的数学公式、指标表格和数据对比表格，兼顾 GitHub 上的可读性、可访问性与内容可复制性。

## 1. 数学公式

- 行内变量使用单美元符号，例如：用户问题 $Q$、任务图 $G_i=(V_i,E_i)$。
- 独立公式使用成对的 `$$`，公式前后各留一个空行。
- 数学运算符使用 LaTeX 语义命令：指标名称用 `\\mathrm{}`，函数名称用 `\\operatorname{}`，下标中的文字用 `\\text{}` 或 `\\mathrm{}`。
- 公式后立即解释变量、集合、单位和统计口径；不要让读者仅凭上下文猜测符号含义。
- 保留公式的 Markdown/LaTeX 源码，不把公式只做成图片，以便搜索、复制和辅助技术读取。

示例：

```markdown
用户问题 $Q$ 被分解为有序意图序列：

$$
Q \\longrightarrow (I_1, I_2, \\ldots, I_n)
$$

其中，$I_i$ 表示第 $i$ 个意图，$n$ 表示意图数量。
```

## 2. 表格呈现

采用“SVG 视觉预览 + 可展开的原始 HTML 表格”双层结构：

1. SVG 负责快速浏览，统一宽度为 780 px。
2. 原始 HTML 表格放在 `<details>` 中，用户可展开、选择和复制内容。
3. HTML 表格是内容事实的主版本；更新数据时必须同步更新 SVG。
4. 中英文 README 使用相同的表格顺序、指标和数值，只翻译标题与说明，不改变实验口径。

可复用模板：

```html
<p align="center">
  <img src="assets/tables/zh-01-example.svg"
       width="780"
       alt="表格内容的简明文字说明">
</p>

<details>
<summary>查看原始表格（可复制）</summary>

<table>
  <thead>
    <tr><th align="left">指标</th><th align="center">结果</th></tr>
  </thead>
  <tbody>
    <tr><td align="left">示例指标</td><td align="center"><strong>98.33%</strong></td></tr>
  </tbody>
</table>

</details>
```

## 3. SVG 视觉参数

| 项目 | 规范 |
|---|---|
| 画布宽度 | 780 px |
| 表头高度 | 40 px |
| 表头底色 | `#f1f3f5` |
| 主文字 | `#24292f` |
| 表头文字 | `#30343a` |
| 次级说明 | `#656d76` |
| 外边界 | `#555b61` |
| 行分隔线 | `#d7dadd` |
| 表头字号 | 13.2 px，半粗体 |
| 正文字号 | 14 px |
| 网格 | 默认不绘制竖线，使用水平分隔线 |
| 字体 | Arial / Helvetica，并提供 Noto CJK 回退 |

指标概览可采用四列等宽布局，突出数值、指标名称和样本规模；普通表格使用浅灰表头、清晰列宽与适当换行。避免使用过多颜色、阴影或装饰图标。

## 4. 文件命名与维护

- 表格图片统一放在 `assets/tables/`。
- 文件名格式：`{语言}-{序号}-{主题}.svg`，例如 `zh-02-agent-roles.svg`、`en-02-agent-roles.svg`。
- 每张 SVG 应包含 `<title>` 与 `<desc>`；README 中的 `alt` 应概括表格的主题和核心信息。
- 不要在 SVG 中增加 HTML 原表没有的数据、结论或四舍五入后的新指标。
- 更新实验结果时，先核对原始 JSON/统计脚本，再同步更新中英文 HTML 表格和对应 SVG。
- 公式保持 Markdown 源码；表格保留 HTML 源码。SVG 只是视觉预览，不作为唯一数据来源。
