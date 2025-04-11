# 🎈 Bubble Charts

A **bubble chart** is a variation of a scatter plot where each data point is represented by a circle (bubble) instead of a simpler marker. It is used to visualize relationships between three numerical variables: two determining the bubble’s position on the x and y axes, and the third controlling the bubble’s size. This allows for an additional dimension of data representation, making bubble charts useful for comparing multiple data points simultaneously.

 - **Usage**: 🔍 Comparison ⏱️ Date-Over-Time ↔️ Distribution 🧵 Pattern ⚖️ Proportions 🆚 Relationship

> 💡 See the [js-chart-examples](https://github.com/wrathtafarian/js-chart-examples/charts/bubble%20charts.md) repo for many detailed examples of how to use and customize (style) different types of **bubble charts**.

## Example Bubble Chart - `darkweb` Style Template

![image](https://github.com/user-attachments/assets/ec91aba1-a72b-4a10-8c5f-c91f38cc8d66)

## Example Bubble Chart - `default` Style Template

![image](https://github.com/user-attachments/assets/e97489bc-ca2c-457e-a480-6a5f1559d566)

## ⚠️ Required Files

**Bar Charts**, **Stacked Bar Charts** and **100% Stacked Bar Charts** require the following files to render correctly.

| Filename | Purpose |
|----------|---------|
| js/js-chart-common.js | JavaScript source code file containing config and common functions. |
| js/js-chart-scatter.js | JavaScript source code file containing functions specific for bubble charts. |
| css/js-chart-common.css | Cascading Style Sheet file containing common styling. |
| css/js-chart-scatter.css | Cascading Style Sheet file containing styling specific to bubble charts. |

## ⚙️ Chart Attributes

Bubble charts accept the following chart attributes.

[🧱 class](Chart-Attributes#-class)
 | [🗂️ type](Chart-Attributes#%EF%B8%8F-type)
 | [🕒 version](Chart-Attributes#-version)
 | [📋 template](Chart-Attributes#-template)
 | [↔️ width](Chart-Attributes#%EF%B8%8F-width)
 | [↕️ height](Chart-Attributes#%EF%B8%8F-height)
 | [📄 title](Chart-Attributes#-title)
 | [📄 ytitle](Chart-Attributes#-ytitle)
 | [📄 xtitle](Chart-Attributes#-xtitle)
 | [📏 xscalemin](Chart-Attributes#-xscalemin)
 | [📏 xscalemax](Chart-Attributes#-xscalemax)
 | [📏 yscalemin](Chart-Attributes#-yscalemin)
 | [📏 yscalemax](Chart-Attributes#-yscalemax)
 | [🔄 swapaxis](Chart-Attributes#-swapaxis)
 | [🚫 limitdata](Chart-Attributes#-limitdata)
 | [🔲 showborder](Chart-Attributes#-showborder)
 | [🏷️ showlabels](Chart-Attributes#%EF%B8%8F-showlabels)
 | [📘 showlegend](Chart-Attributes#-showlegend)
 | [🎮 showcontrols](Chart-Attributes#-showcontrols)
 | [🗂️ showdatatable](Chart-Attributes#%EF%B8%8F-showdatatable)
 | [#️⃣ showgridlines](Chart-Attributes#%EF%B8%8F%E2%83%A3-showgridlines)
 | [➖ showzeroline](Chart-Attributes#-showzeroline)
 | [📍 showmarkers](Chart-Attributes#-showmarkers)
 | [📲 showwidget](Chart-Attributes#-showwidget)

## 🧱 Input Data

### Points (Quantitative Data): 🎯 js-x-points, 🎯 js-y-points & 🎈 js-s-points

Bubble charts (or bubble plots) are used to visualize relationships between three numerical variables: two determining the bubble’s position on the x and y axes, and the third controlling the bubble’s size.

 - `js-x-points' sets a **comma-separated list of numeric values** that define the *x-points* to visualize on a chart's x-axis.
 - `js-y-points' sets a **comma-separated list of numeric values** that define the *y-points* to visualize on a chart's y-axis.
 - `js-s-points' sets a **comma-separated list of numeric values** that define the *point's value* to visualize on a chart.


```
<div class="js-x-points">1, 1, 5, 6, 0, 2, 3, 8, 6, 0</div>
<div class="js-y-points">3, 4, 5, 1, 1, 0, 9, 5, 6, 3</div>
<div class="js-s-points">6, 20, 6, 0, 22, 2, 16, 3, 24, 6</div>
```

### 🖌️ Style Directives

Every chart is customized (or styled) using one of the supported **style templates**.

**Style directives** are used to override the customization applied by the style template to each chart.

Bubble charts support the following style directives.

[🖼️ js-canvas-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90canvas%E2%80%90*)
 | [📊 js-chart-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90chart%E2%80%90*)
 | [🎨 js-color-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90color%E2%80%90*)
 | [🖱️ js-control-button-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90control-button%E2%80%90*)
 | [🏷️ js-datalabel-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90datalabel%E2%80%90*)
 | [🗂️ js-datatable-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90datatable%E2%80%90*)
 | [🦶 js-footer-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90footer%E2%80%90*)
 | #[️⃣ js-grid-line-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90grid-line%E2%80%90*)
 | [📘 js-legend-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90legend%E2%80%90*)
 | [📍 js-marker-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90marker%E2%80%90*)
 | [🎮 js-options-menu-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90options-menu%E2%80%90*)
 | [📏 js-scale-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90scale%E2%80%90*)
 | [📄 js-title-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90title%E2%80%90*)
 | [➖ js-zero-line-*](https://github.com/wrathtafarian/js-charts/wiki/Style-Directives:-js%E2%80%90zero0line%E2%80%90*)

> 💡 See the [👀 js-chart-examples](https://github.com/wrathtafarian/js-chart-examples) repo for many detailed examples of how to use the **style directives** to customize a chart.

## 👀 Examples

> 💡 See the [js-chart-examples](https://github.com/wrathtafarian/js-chart-examples/charts/bubble%20charts.md) repo for many detailed examples of how to use different types of **bubble charts**.

### Example: Bubble Chart

The example below renders a **bubble chart**, showing **two data series**.

```
<div class="js-chart" type="bubble" title="Chart title">
    <div class="js-x-points">46.121, -35.366, -33.821, 15.75, 44.121, 23.173, 42.168, -25.193, -27.046, 24.052, -39.882, 34.963, 14.813, 26.912, 9.053, 21.83, 34.889, 29.981, -46.911, 45.61, -26.67, -25.61, 20.135, -10.081, 7.419</div>
    <div class="js-y-points">5.445, 14.34, 2.653, 19.196, -20.849, -23.449, -19.316, -21.855, 35.41, 5.142, -40.091, 11.093, -18.731, -16.996, 30.107, -19.531, -15.21, -7.736, -27.036, -17.887, 5.202, -35.885, -39.255, 46.258, 32.896</div>
    <div class="js-s-points">-10.87, -29.568, -5.621, -27.036, 0.217, 12.972, 18.516, -20.73, 18.925, -12.378, -13.318, -45.284, 24.342, 29.762, 24.691, 27.51, 41.813, -36.869, 5.143, 30.471, -30.967, 32.016, -33.962, -3.439, -43.729</div>

    <div class="js-x-points">20</div>
    <div class="js-y-points">20</div>
    <div class="js-s-points">50</div>

    <div class="js-marker-width">75px</div>
    <div class="js-marker-height">75px</div>
</div>
```

#### Explained

##### Data Series: 🎯 js-x-point, 🎯 js-y-points & 🎈 js-s-points

 - `js-x-points' sets a **comma-separated list of numeric values** that define the *x-points* to visualize on a chart's x-axis.
 - `js-y-points' sets a **comma-separated list of numeric values** that define the *y-points* to visualize on a chart's y-axis.
 - `js-s-points' sets a **comma-separated list of numeric values** that define the *point's value* to visualize on a chart.

##### Customization: 🖌️ Style Directives

 - The `js-marker-width` and `js-marker-height` sets the **base dimensions** for the bubble. If no base dimensions are set, the bubble chart will utomatically determine the best base dimension size to use.

> 💡 See the [js-chart-examples](https://github.com/wrathtafarian/js-chart-examples/charts/bar%20charts.md) repo for many detailed examples of how to use different types of **bubble charts**.