There is no way to make standard legend moveable or draggable, but there is a way to make any other div to be an IDD legend.

1). If you are using chart, hide a standard legend by adding _data-idd-style="isLegendVisible: false"_ to chart's div. 

2). Then use _IDD.Legend(your_div)_ to turn _your_div_ into an IDD Legend