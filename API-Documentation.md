##Global Object Functions

nv.<b>addGraph</b>( generator(), callback() )  
nv.<b>addGraph</b>( { generate: generator(), callback: callback() } )

Schedules a new graph to be rendered using the given generator method. The callback argument is optional.

**FIXME:** When is it called back? Does it get any arguments?

```javascript
nv.addGraph(function(){
  var chart = nv.models.lineChart();
  //...
  d3.select("svg").call(chart);
  return chart;
});
```

---

nv.utils.<b>windowResize</b>( callback() )

Executes the callback after the browser window has been resized

```javascript
nv.utils.windowResize(function(){ chart.update(); }); //Redraw chart when window resized
```

##General Chart Functions

chart.<b>margin</b>( {values} )  

Defines the margin (in pixels) around a chart. Pass an object containing the values  

    chart.margin({top:10, right:10, bottom:10, left:10})  
---
chart.<b>width</b>( value )

Defines the width of the chart (without margins) in pixels as rendered in the svg element, not the width of the svg element, itself.  

    chart.width(960)  
---
chart.<b>height</b>( value )  

see chart.width()  

---
chart.<b>color</b>( [values] )  

Defines the colors used for chart elements where <i>values</i> is an array of rgb, rgba, hex, or string color values. The colors will repeat if there are more chart elements than colors.

##Chart-specific information