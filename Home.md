## Overview

Interactive Data Display for JavaScript (or IDD for short) is a set of extensible JavaScript/HTML5 for adding interactive visualization of dynamic data to your web pages. It allows to create line plots, bubble charts, heat maps and other complex 2D plots. IDD integrates well with Bing Maps control to show data on a geographic map in latitude/longitude coordinates. Charts can be declared in HTML or created and operated programmatically.

### Supported browsers

Interactive Data Display has cross-browser compatibility. Supported browsers are: Microsoft Internet Explorer 9 (with restrictions), Microsoft Internet Explorer 10/11, Edge, Google Chrome 23.0, Mozilla Firefox 16.0, Safari 5.1 and higher. If the heatmap plot is used in the Internet Explorer 9, it is replaced with the message that the plot is not supported by this browser. All other features are still available.

Interactive Data Display can be used in Windows Store applications and supports multitouch on Surface and iPad devices. 

Also there are versions of Interactive Data Display for [WPF](http://dynamicdatadisplay.codeplex.com/)
and [Silverlight](http://research.microsoft.com/en-us/um/cambridge/groups/science/tools/d3/dynamicdatadisplay.htm) as well.

### How to start?

1. Get the IDD release scripts. See [README](https://github.com/predictionmachines/InteractiveDataDisplay/blob/master/README.md) file about how to get IDD using bower. 

    To use IDD in a global namespace, add references to idd.css and idd.js files; for example:

    ```html
    <link rel="stylesheet" type="text/css" href="../src/css/idd.css" />
    <script src="https://cdnjs.cloudflare.com/ajax/libs/modernizr/2.8.3/modernizr.min.js"></script> 
    <script src="https://code.jquery.com/jquery-2.1.4.min.js"></script> 
    <script src="https://cdnjs.cloudflare.com/ajax/libs/rxjs/3.1.2/rx.lite.min.js"></script> 
    <script src="scripts/idd.js"></script> 
    ```

2. Add a `<div>` element to the page which should be turned to a IDD plot; add the attribute `data-idd-plot` to the `<div>` (see more details on the attribute in the section Plot, Figure and Chart) and set its width and height as follows:

    ```html
    <div id="myplot" data-idd-plot="chart" style="width: 800px; height: 600px;">
    ```

3. Initialize the plot in JavaScript code by calling the `InteractiveDataDisplay.asPlot()` function with the `<div>` passed as a parameter (either its id or DOM element) after the document is loaded:

    ```javascript
    InteractiveDataDisplay.asPlot(“myplot”);
    ```

## Plot, Figure and Chart

The basic object of IDD is a **plot**. Plot is a ready to use control that provides algorithms to layout and render graphic elements. Plot is hosted in a `<div>` element (only one plot can be hosted in a single `<div>` element) used as a visual output of the plot. This `<div>` element determines the screen region for the plot. 

A root plot that has children plots is called **master**, and its children are called dependent plots. Therefore plots can have tree-structure, but all children consider the root plot as their master. Each master plot layouts its children plots so that they all have the same output screen region.

Plot is hosted in a `<div>` element which must be marked with the attribute `data-idd-plot`. Its value is specific according to particular plot type (e.g. `chart`, `plot`, `polyline` etc). Then the element is passed to the `InteractiveDataDisplay.asPlot()` method which turns the `<div>` to the particular plot and initializes it.

The following sample code renders a polyline with data and style defined in the HTML:

```html
<script type="application/javascript">
    $(document).ready(function () {
	InteractiveDataDisplay.asPlot($("#plot"));
    }
</script>
…
<div id="plot" data-idd-plot="polyline" data-idd-style="thickness:3; stroke:green" style="width: 400px; height: 300px">
y 
-0.2
0.2
0
-0.3
</div>
```

There are predefined values that can be used as value of the attribute `data-idd-plot`. 

The value `figure` defines a **figure** plot. It is a master plot and it maintains and layouts a number of `div` elements with user-defined placement. Figure overrides the default plot layout algorithm and makes a layout of inner plots, axes and other elements in accordance with the `data-idd-placement` attribute set in HTML or `placement` argument in imperative API. Placement is set when initializing and it cannot be changed later. Supported placement values are: left, right, top, bottom, and center. All other elements are positioned by default within the host element of the figure.
Plots are placed in the center of a figure, axes and titles are placed in the side slots. Figure object provides two-pass algorithm that prevents well-known loop occurring on resize of figure with fixed aspect ratio: figure resize forces update of plot-to-screen transform which adjusts labels on the axes. Change of label size may result in change of central part size which again updates plot-to-screen transform which in turn leads to axes label updates and so on.
Besides the get method of plot, figure has special method to find particular axis by its placement: getAxes(placement). If parameter is undefined then the method will return all axes added to the figure.
Chart element is prepackaged figure with horizontal and vertical axes, grid lines, legend and title. All chart elements (axes, plots and grid) uses shared data transform. If chart’s data transform is changed, it is automatically propagated.
Several plots located on one page can be bound. That means binging of their visible rectangles, i.e. if one of the plot is navigated, the bound plot shows the same visible rectangle. Note that screen sizes of the plots may differ, only visible rectangle in plot coordinates is the same. Binding is always two-way, to make it one-way navigation at one of the plots can be disabled. It is possible to bind just vertical or horizontal ranges of the visible rectangles or full plot region.
An example of binding creation is below. The filter parameter is optional and can be one of the following values: “vh”, “v”, “h”. Default value is “vh”.
 
Only master plots can be bound. In case of attempting to bind dependent plot, its master plot is used instead. Method destroy() is called to remove the binding.


## Available Plots

**Markers** plot displays data as a collection of points, each having the value of one data series determining the position on the horizontal axis and the value of the other data series determining the position on the vertical axis. Also data series can be bound to marker size and color, and other appearance settings. [Read more...](https://github.com/predictionmachines/InteractiveDataDisplay/wiki/Markers)