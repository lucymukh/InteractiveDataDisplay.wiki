An InteractiveDataDisplay plot which dispays a colored band between two scalar grid functions. The space between lines `y1[i](x[i])` and `y2[i](x[i])` is filled with a solid color; the boundaries are not stroked.

## API 

### HTML
In HTML, an area plot is indicated by the attribute ``data-idd-plot="polyline"``. 

```HTML
<script type="text/javascript">
    $(document).ready(function () {
        var chart = InteractiveDataDisplay.asPlot($("#chart"));
    });
</script>

<div id="chart" data-idd-plot="chart" style="width: 800px; height: 600px;">    
  <div id="polyline" data-idd-plot="polyline" data-idd-style="stroke: rgb(89,150,255), thickness: 3">
  x y   
  0 0 
  3 6 
  7 8 
  </div>
</div>
```
### JavaScript
In JavaScript, use `InteractiveDataDisplay.Plot.area(name, data)` or
`InteractiveDataDisplay.Area.draw(data)`.

The `Plot.area` function returns `Area` which allows to update values using `Area.draw` function.
Still it is possible to call `Plot.area` many times with same `name`, so that the first call creates the polyline plot and
subsequent calls update the existing plot. The `name` allows to identify the plot in code and also it is displayed in a tooltip
and a legend.

The following example adds `"area"` plot to the `chart`; `x`, `y1` and `y2` are numeric arrays determining position of band.

```JavaScript
chart.area("band", { x: [0,3,7], y1: [0,6,8], y2: [2,8,12], fill: "green" });
```

See the sample page [Dynamic Area](https://github.com/predictionmachines/InteractiveDataDisplay/blob/master/samples/DynamicArea.html).
### ChartViewer

When building ChartViewer, use `Plot.band(plotInfo)`:

```Javascript
ChartViewer.show(chartDiv, {
    "band": Plot.band({ x: [0,3,7], y1: [0,6,8], y2: [2,8,12], fill: "green"})
});
```
See [ChartViewer](https://github.com/predictionmachines/InteractiveDataDisplay/blob/master/ChartViewer.md#band) for more details.

### Properties

Mandatory properties:
- `y1` is an array of numbers.
- `y2` is an array of numbers.

Optional properties:
- `x` is an array of numbers.
- `fill` is a string color parsed as CSS color [value] (https://developer.mozilla.org/en-US/docs/Web/CSS/color_value); default value is `'rgba(0,0,0,0.2)'`.