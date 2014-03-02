## Usage

```javascript

```

## Events

### <a name="event_elementClick" href="nv.models.discreteBar#wiki-event_elementClick">#</a> <b>elementClick</b>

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