## Usage

```javascript

```

## Chart Variables

### <a name="var_dispatch" href="nv.models.discreteBar#wiki-var_dispatch">#</a> chart.<b>dispatch</b>

### <a name="var_options" href="nv.models.discreteBar#wiki-var_options">#</a> chart.<b>options</b>

### <a name="var_x" href="nv.models.discreteBar#wiki-var_x">#</a> chart.<b>x( [function(d) { ... }] )</b>

Sets/gets the accessor function for extracting the x-value from the datum. Defaults to `function(d) { return d.x; }`

### <a name="var_y" href="nv.models.discreteBar#wiki-var_y">#</a> chart.<b>y( [function(d) { ... }] )</b>

Sets/gets the accessor function for extracting the x-value from the datum. Defaults to `function(d) { return d.y; }`




## Events

### <a name="event_elementClick" href="nv.models.discreteBar#wiki-event_elementClick">#</a> <b>elementClick</b>

Dispatch is called with the following event object:

```javascript
{
  value:
  point:
  series:
  pos:
  pointIndex:
  seriesIndex:
  e:
}
```

### <a name="event_elementDblClick" href="nv.models.discreteBar#wiki-event_elementDblClick">#</a> <b>elementDblClick</b>

Dispatch is called with the following event object:

```javascript
{
  value:
  point:
  series:
  pos:
  pointIndex:
  seriesIndex:
  e:
}
```

### <a name="event_elementMouseover" href="nv.models.discreteBar#wiki-event_elementMouseover">#</a> <b>elementMouseover</b>

Dispatch is called with the following event object:

```javascript
{
  value: // the Y-value of the element being moused over
  point: // the datum corresponding to the element being moused over
  series:
  pos:
  pointIndex: // index of this element's datum
  seriesIndex: 
  e: // d3.event at the point of handling the mouseover event
}
```

### <a name="event_elementMouseout" href="nv.models.discreteBar#wiki-event_elementMouseout">#</a> <b>elementMouseout</b>

Dispatch is called with the following event object:

```javascript
{
  value: // the Y-value of the element being moused-out
  point: // the datum corresponding to the element being moused-out
  series:
  pointIndex: // index of the element's datum
  seriesIndex:
  e: // d3.event at the point of handling the mouseout event
}
```