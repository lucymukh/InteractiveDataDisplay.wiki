Simply pass new data to plot with a same name.

For example:

```javascript
function getData(){
/*Some data generator*/
}

function polyline() { 
    var data = getData(); 
    InteractiveDataDisplay.asPlot('chart').polyline("p2", { x: data.x, y: data.y}); 
 
    setTimeout(polyline, 25); 
} 

```