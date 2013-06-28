##General Chart Functions

---
chart.<b>margin</b>({values})  

Defines the margin (in pixels) around a chart. Pass an object containing the values  

    chart.margin({top:10, right:10, bottom:10, left:10})  
---
chart.<b>width</b>(value)

Defines the width of the chart (without margins) in pixels as rendered in the svg element, not the width of the svg element, itself.  

    chart.width(960)  
---
chart.<b>height</b>(value)  

see chart.width()  

---
chart.<b>color</b>([values])  

Defines the colors used for chart elements where <i>values</i> is an array of rgb, rgba, hex, or string color values. The colors will repeat if there are more chart elements than colors.

##Chart-specific information