## Core Functions
* [nv.log](nv.log)
* [nv.addGraph](nv.addGraph)

## Global Objects

### nv.utils: Utilities

* [nv.utils.windowResize](nv.utils.windowResize)

### [[nv.models|Models]]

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

### <a name="chart_color" href="API-Documentation#wiki-chart_color">#</a> chart.<b>color</b>( [values] )  

Defines the colors used for chart elements where <i>values</i> is an array of valid CSS or SVG color values. These may be rgb(), rgba(), hsl(), hsla(), hex, or string color values. The colors will repeat if there are more chart elements than colors.

###  <a name="chart_height" href="API-Documentation#wiki-chart_height">#</a> chart.<b>height</b>( value )  

See [chart.width](#wiki-chart_width)
### <a name="chart_margin" href="API-Documentation#wiki-chart_margin">#</a> chart.<b>margin</b>( {values} )  

Defines the margin (in pixels) around a chart. Pass an object containing keys and values.  

    chart.margin({top:10, right:10, bottom:10, left:10})  

### <a name="chart_options" href="API-Documentation#wiki-chart_options">#</a> chart.<b>options</b>({key: value})

Accepts an object of settings as its sole parameter. Settings correspond to chart functions. Example usage:

```javascript
var options = {
    showControls: true,
    showLegend: false
}
chart.options(options);
```
### <a name="chart_showXAxis" href="API-Documentation#wiki-chart_showXAxis">#</a> chart.<b>showXAxis</b>( true | false )

Accepts a boolean `true` or `false` value. Shows or hides values and tick marks along the _X_ or horizontal axis.

### <a name="chart_showYAxis" href="API-Documentation#wiki-chart_showYAxis">#</a> chart.<b>showYAxis</b>( true | false )

Accepts a boolean `true` or `false` value. Shows or hides values and tick marks along the _Y_ or vertical axis.

### <a name="chart_width" href="API-Documentation#wiki-chart_xaxis">#</a> chart.<b>xAxis</b>( value )

Defines x-axis options.

### <a name="chart_width" href="API-Documentation#wiki-chart_yaxis">#</a> chart.<b>yAxis</b>( value )

Defines y-axis options.
 
### <a name="chart_width" href="API-Documentation#wiki-chart_width">#</a> chart.<b>width</b>( value )

Defines the width (or height in the case of `chart.height`) of the chart (without margins) in pixels as rendered in the SVG document, not the width of the SVG document, itself.  

    chart.width(960)  
    chart.height(720)  

## Events

Key to modern data visualisation is not only the static visual representation, but also the ability to interact with the data. **nvd3.js** makes extensive use of **d3.js**'s `dispatch` event model, providing key entry points enabling interactive charts.

### <a name="chart_dispatch" href="API-Documentation#wiki-chart_dispatch">#</a> chart.<b>dispatch</b>

Charts and components of charts that emit events support the `chart.dispatch` attribute. This provides the necessary hook to enable developers to listen to the desired events.

Different components emit different events (or none at all) depending upon the interactions that are appropriate. Events used within **nvd3.js** are listed below.

### <a name="event_stateChange" href="API-Documentation#wiki-event_stateChange">#</a> <b>stateChange</b>

Where a component holds state (e.g.: a series being enabled/disabled) and through interaction the state is changed, this event will fire. 

The parameter passed will be an object representing the new state. The state object is specific to the emitting component.

### <a name="event_legendClick" href="API-Documentation#wiki-event_legendClick">#</a> <b>legendClick</b>

* only used by `legend` component

### <a name="event_legendMouseover" href="API-Documentation#wiki-event_legendMouseover">#</a> <b>legendMouseover</b>

* only used by `legend` component

### <a name="event_legendMouseout" href="API-Documentation#wiki-event_legendMouseout">#</a> <b>legendOut</b>

* only used by `legend` component

### <a name="event_elementClick" href="API-Documentation#wiki-event_elementClick">#</a> <b>elementClick</b>

Emitted when clicking on a data element (e.g.: a bar in the `discreteBar` component)

* event parameters vary according to the component

### <a name="event_elementDblClick" href="API-Documentation#wiki-event_elementDblClick">#</a> <b>elementDblClick</b>

Emitted when double clicking on a data element (e.g.: a bar in the `discreteBar` component)

* event parameters vary according to the component

### <a name="event_elementMouseover" href="API-Documentation#wiki-event_elementMouseover">#</a> <b>elementMouseover</b>

Emitted when mouse starts hovering over a data element (e.g.: a bar in the `discreteBar` component)

* event parameters vary according to the component

### <a name="event_elementMouseout" href="API-Documentation#wiki-event_elementMouseout">#</a> <b>elementMouseout</b>

Emitted when mouse stops hovering over a data element (e.g.: a bar in the `discreteBar` component)

* event parameters vary according to the component
