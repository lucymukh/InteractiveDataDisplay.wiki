There is no way to remove all of child plots at once, but it is possible to use plot's .remove() method for removing one by one.
For example:

```javascript
var plot =  InteractiveDataDisplays.asPlot("idd");

var polyline1 = plot.polyline();

polyline1.remove();
```