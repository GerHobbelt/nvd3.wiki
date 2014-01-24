# nv.addGraph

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