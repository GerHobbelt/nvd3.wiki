## Core Functions
* [nv.log](nv.log)
* [nv.addGraph](nv.addGraph)

## Global Objects

### nv.utils: Utilities

* [nv.utils.windowResize](nv.utils.windowResize)

### nv.models

<!-- * [nv.models.tooltip](nv.models.tooltip)
* [nv.models.axis](nv.models.axis)
* [nv.models.bullet](nv.models.bullet)
* [nv.models.bulletChart](nv.models.bulletChart)
* [nv.models.cumulativeLineChart](nv.models.cumulativeLineChart)
* [nv.models.discreteBar](nv.models.discreteBar)
* [nv.models.discreteBarChart](nv.models.discreteBarChart)
* [nv.models.distribution](nv.models.distribution)
* [nv.models.historicalBar](nv.models.historicalBar)
* [nv.models.historicalBarChart](nv.models.historicalBarChart)
* [nv.models.indentedTree](nv.models.indentedTree)
* [nv.models.legend](nv.models.legend)
* [nv.models.line](nv.models.line)
* [nv.models.lineChart](nv.models.lineChart)
* [nv.models.linePlusBarChart](nv.models.linePlusBarChart)
* [nv.models.lineWithFocusChart](nv.models.lineWithFocusChart)
* [nv.models.linePlusBarWithFocusChart](nv.models.linePlusBarWithFocusChart)
* [nv.models.multiBar](nv.models.multiBar)
* [nv.models.multiBarChart](nv.models.multiBarChart)
* [nv.models.multiBarHorizontal](nv.models.multiBarHorizontal)
* [nv.models.multiBarHorizontalChart](nv.models.multiBarHorizontalChart)
* [nv.models.multiChart](nv.models.multiChart)
* [nv.models.ohlcBar](nv.models.ohlcBar)
* [nv.models.pie](nv.models.pie)
* [nv.models.pieChart](nv.models.pieChart)
* [nv.models.scatter](nv.models.scatter)
* [nv.models.scatterChart](nv.models.scatterChart)
* [nv.models.scatterPlusLineChart](nv.models.scatterPlusLineChart)
* [nv.models.sparkline](nv.models.sparkline)
* [nv.models.sparklinePlus](nv.models.sparklinePlus)
* [nv.models.stackedArea](nv.models.stackedArea) -->
* [nv.models.stackedAreaChart](nv.models.stackedAreaChart)

## Common Chart Functions

### chart.<b>margin</b>( {values} )  

Defines the margin (in pixels) around a chart. Pass an object containing keys and values.  

    chart.margin({top:10, right:10, bottom:10, left:10})  

### chart.<b>width</b>( value ) and chart.<b>height</b>( value )  

Defines the width or height of the chart (without margins) in pixels as rendered in the SVG document, not the width of the SVG document, itself.  

    chart.width(960)  
    chart.height(720)  

### chart.<b>color</b>( [values] )  

Defines the colors used for chart elements where <i>values</i> is an array of rgb, rgba, hex, or string color values. The colors will repeat if there are more chart elements than colors.