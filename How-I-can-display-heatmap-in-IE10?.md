To display heatmap in IE10 you should write the path of the file `idd.heatmapworker.js` in a global variable `InteractiveDataDisplay.HeatmapworkerPath`.
 
For example:

The path of the file `idd.heatmapworker.js` is `/dist/idd.heatmapworker.js`.
```javascript
InteractiveDataDisplay.HeatmapworkerPath = '/dist/';
InteractiveDataDisplay.asPlot('chart').heatmap("heatmap", { x: data.x, y: data.y, values: data.values}); 
```