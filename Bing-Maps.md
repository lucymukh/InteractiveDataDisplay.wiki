####IDD

How to add Bing Maps in a chart:

```HTML
<script type="text/javascript" src="http://ecn.dev.virtualearth.net/mapcontrol/mapcontrol.ashx?v=7.0"></script>
<body>
    <div id="chart" data-idd-plot="chart" style="width: 800px; height: 600px;">
        <div data-idd-plot="bingMaps"></div>
    </div>
</body>
```

####Chart Viewer

Bing Maps is automatically added in Chart Viewer, if property `x` has title `"lon"` and property `y` has title `"lat"`.
  