An InteractiveDataDisplay plot which dispays information as straight line segments connecting a series of data points. If a variable that determines the position on the vertical axis is uncertain, bands corresponding to the quantiles of the uncertain values are displayed instead of line segments.

See a [sample](http://predictionmachines.github.io/InteractiveDataDisplay/sample-line.html) of the line plot.

## API 

### HTML
In HTML, a polyline plot is indicated by the attribute ``data-idd-plot="polyline"``. 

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
In JavaScript, use `InteractiveDataDisplay.Plot.polyline(name, data)` or
`InteractiveDataDisplay.Polyline.draw(data)`.

The `Plot.polyline` function returns `Polyline` which allows to update values using `Polyline.draw` function.
Still it is possible to call `Plot.polyline` many times with same `name`, so that the first call creates the polyline plot and
subsequent calls update the existing plot. The `name` allows to identify the plot in code and also it is displayed in a tooltip
and a legend.

The following example adds `"polyline"` plot to the `chart`; `x` and `y` are numeric arrays determining position of line.

```JavaScript
chart.polyline("line", { x: [-4,0,4], y: [-2,0,5], values: [[1,2,-3],[5,1,2],[-2,4,3]], colorPalette: "green,blue" });
```

### ChartViewer

When building ChartViewer, use `Plot.line(plotInfo)`:

```Javascript
ChartViewer.show(chartDiv, {
    "line": Plot.line({ x: [0,3,7], y: [0,6,8], stroke: "blue", thickness: 3 })
});
```
See [ChartViewer](https://github.com/predictionmachines/InteractiveDataDisplay/blob/master/ChartViewer.md#line) for more details.

### Uncertain Data