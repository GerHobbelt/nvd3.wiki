Creates a [Stacked Area Chart](http://nvd3.org/ghpages/stackedArea.html).

## Usage
```javascript 
    chart = nv.models.stackedAreaChart()
            .x(function(d) { return d[0] })
            .y(function(d) { return d[1] })

    d3.select('#chart svg')
        .datum(input) // Should be an array of objects in the form {key:keyname, values:[]}
        .call(chart);
``` 

