# 📊 Bar Charts

**Bar charts** can be simple or grouped, depending on the nature of the data. A simple bar chart displays one set of data, with each bar representing a single category. A grouped bar chart shows multiple data series side by side for each category, allowing for comparisons between different groups. Bar charts are widely used in various fields, including business, education, and social sciences, to compare frequencies, percentages, or other measures across categories.

 - **Usage**: 🧵 Patterns 🔍 Comparison
 - **Types**:
   - **Clustered Bar Chart** compares individual values across categories.
   - **Stacked Bar Chart** compares both the total value and the breakdown of categories.
   - **100% Stacked Bar Chart** focuses on the percentage contribution of each sub-category, normalizing each bar to 100%.

## Stacked Bar Chart

![image](https://github.com/user-attachments/assets/36147c95-5ce2-441a-bf66-2604b6b8268d)

## 100% Stacked Bar Chart

![image](https://github.com/user-attachments/assets/9ddabb9e-0f25-4ff3-ad31-c6c4e534d103)

> 💡 See the [js-chart-examples](https://github.com/wrathtafarian/js-chart-examples/charts/bar%20charts.md) repo for many detailed examples of how to use and customize (style) different types of **bar charts**.

## ⚠️ Required Files

**Bar Charts**, **Stacked Bar Charts** and **100% Stacked Bar Charts** require the following files to render correctly.

| Release | Filename | Purpose |
|---------|----------|---------|
| Latest | /latest/js-chart-common.min.js | JavaScript source code file containing config and common functions. |
| Latest | /latestjs/js-chart-bar.min.js | JavaScript source code file containing functions specific for bar charts. |
| Latest | /latestcss/js-chart-common.min.css | Cascading Style Sheet file containing common styling. |
| Latest | /latestcss/js-chart-bar.min.css | Cascading Style Sheet file containing styling specific to bar charts. |
| Development | /development/js/js-chart-common.js | JavaScript source code file containing config and common functions. |
| Development | /development/js/js-chart-bar.js | JavaScript source code file containing functions specific for bar charts. |
| Development | /development/css/js-chart-common.css | Cascading Style Sheet file containing common styling. |
| Development | /development/css/js-chart-bar.css | Cascading Style Sheet file containing styling specific to bar charts. |

## ⚙️ Chart Attributes

Bar charts accept the following chart attributes.

[🧱 class](Chart-Attributes#-class)
 | [🗂️ type](Chart-Attributes#%EF%B8%8F-type)
 | [🕒 version](Chart-Attributes#-version)
 | [📋 template](Chart-Attributes#-template)
 | [↔️ width](Chart-Attributes#%EF%B8%8F-width)
 | [↕️ height](Chart-Attributes#%EF%B8%8F-height)
 | [📄 title](Chart-Attributes#-title)
 | [📄 ytitle](Chart-Attributes#-ytitle)
 | [📄 xtitle](Chart-Attributes#-xtitle)
 | [📏 scalemin](Chart-Attributes#-scalemin)
 | [📏 scalemax](Chart-Attributes#-scalemax)
 | [🔄 swapaxis](Chart-Attributes#-swapaxis)
 | [🔽 sortdata](Chart-Attributes#-sortdata)
 | [🚫 limitdata](Chart-Attributes#-limitdata)
 | [🔲 showborder](Chart-Attributes#-showborder)
 | [🏷️ showlabels](Chart-Attributes#%EF%B8%8F-showlabels)
 | [📘 showlegend](Chart-Attributes#-showlegend)
 | [🎮 showcontrols](Chart-Attributes#-showcontrols)
 | [🗂️ showdatatable](Chart-Attributes#%EF%B8%8F-showdatatable)
 | [#️⃣ showgridlines](Chart-Attributes#%EF%B8%8F%E2%83%A3-showgridlines)
 | [➖ showzeroline](Chart-Attributes#-showzeroline)
 | [📲 showwidget](Chart-Attributes#-showwidget)

## 🧱 Input Data

### Category: 🏷️ js-labels

The `js-labels` input container sets the labels that anchors each cluster on the axis (e.g., different months, regions, or items).

The container accepts a **comma-separated list of text values**.

```
<div class="js-labels">label-0, label-1, label-2, ..., label-n</div>
```

The example below sets the category labels on a chart to the months of the year.

```
<div class="js-labels">Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec</div>
```

### Data Series: 📋 js-values

The `js-values` input container sets the individual data series (or data sets) on a chart.

The container accept a **comma-separated list of numeric values**.

```
<div class="js-values">10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120</div>
```

The `js-values` input container accepts a `title` attribute that is used to set a name or short description for the data series (or data set).

```
<div class="js-values" title="Sales revenue 2024">10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120</div>
```

> ℹ️ A **title** will automatically be assigned to each data series (or data set) if no `title` attribute is assigned to the `js-values` container.

**Clustered data series** (or **multiple data series**) can be set by specifying multiple `js-values` input containers. Each container represents a single data series (or data set).

```
<div class="js-values" title="Sales revenue 2024">20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130</div>
<div class="js-values" title="Sales revenue 2023">15, 25, 35, 45, 55, 65 75, 85, 95, 105, 115, 125</div>
<div class="js-values" title="Sales revenue 2022">10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120</div>
```

### 🖌️ Style Directives

Every chart is customized (or styled) using one of the supported **style templates**.

**Style directives** are used to override the customization applied by the style template to each chart.

Bar charts support the following style directives.

[🖼️ js-canvas-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90canvas%E2%80%90*)
 | [📊 js-chart-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90chart%E2%80%90*)
 | [🎨 js-color-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90color%E2%80%90*)
 | [🖱️ js-control-button-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90control%E2%80%90button%E2%80%90*)
 | [🏷️ js-datalabel-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90datalabel%E2%80%90*)
 | [🗂️ js-datatable-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90datatable%E2%80%90*)
 | [🦶 js-footer-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90footer%E2%80%90*)
 | #[️⃣ js-grid-line-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90grid%E2%80%90line%E2%80%90*)
 | [📘 js-legend-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90legend%E2%80%90*)
 | [🎮 js-options-menu-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90options%E2%80%90menu%E2%80%90*)
 | [📏 js-scale-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90scale%E2%80%90*)
 | [📄 js-title-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90title%E2%80%90*)
 | [🧱 js-value-bar-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90value%E2%80%90bar%E2%80%90*)
 | [➖ js-zero-line-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90zero%E2%80%90line%E2%80%90*)

> 💡 See the [👀 js-chart-examples](https://github.com/wrathtafarian/js-chart-examples) repo for many detailed examples of how to use the **style directives** to customize a chart.

## 👀 Examples

> 💡 See the [js-chart-examples](https://github.com/wrathtafarian/js-chart-examples/charts/bar%20charts.md) repo for many detailed examples of how to use different types of **bar charts**.

### Example: Clustered Bar Chart: Monthly Revenue Comparison

The example below renders a **clustered bar chart**, showing **Quarterly Sales** of **three product lines** (e.g., in a retail business).

```
<div class="js-chart" type="100% stacked bar" template="darkweb" title="Quarterly Sales by Product Line" ytitle="Product Lines" xtitle="Sales (USD)">
	<div class="js-labels">Q1, Q2, Q3, Q4</div>

	<div class="js-values" title="Clothing (USD)">15000, 17500, 14000, 19000</div>
	<div class="js-values" title="Accessories (USD)">8000, 9200, 10500, 11000</div>
	<div class="js-values" title="Home Decor (USD)">6500, 7000, 6800, 7400</div>

	<div class="js-color-palette">Orange, SteelBlue, CadetBlue</div>
	<div class="js-datalabel-font-size">14px</div>
	<div class="js-datalabel-font-weight">600</div>
	<div class="js-datalabel-text-color">white</div>
	<div class="js-value-bar-series-margin">10px</div>
</div>
```

#### Explained

##### Category: 🏷️ js-labels

The `js-labels` input container sets the labels that anchor each cluster on the axis. In this example, each cluster represents one quarter in the year.

##### Data Series: 📋 js-values

There are three `js-values` input containers. Each container represents one data series (or data set) on the chart. In the example, each container represents one product line.

##### Customization: 🖌️ Style Directives

 - The `js-color-palette` style directive sets a list of three colors to be used on the chart. Each color is assigned to a data series (or data set) in a round robin rotation assignment.
 - The `js-datalabel-font-size` sets a font-size of `14px` for all data labels on the chart.
 - The `js-datalabel-font-weight` sets a font-weight of `600` for all data labels on the chart.
 - The `js-datalabel-text-color` sets a foreground color of `white` for all data labels on the chart.
 - The `js-value-bar-series-margin` sets a gap of `10px` between each bar on the chart.

> 💡 See the [js-chart-examples](https://github.com/wrathtafarian/js-chart-examples/charts/bar%20charts.md) repo for many detailed examples of how to use different types of **bar charts**.