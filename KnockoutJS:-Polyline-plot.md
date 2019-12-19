# Polyline

![polylineplot](https://github.com/predictionmachines/InteractiveDataDisplay/raw/gh-pages/images/polyline.PNG)

You may want to read about general approach to the KnockoutJS support in IDD [here](KnockoutJS-support).
This page is about specific plot type.

To create polyline you must create a plot with `data-idd-plot="polyline"` attribute and two mandatory bindings.

Mandatory bindings:
* iddX (number array) - horizontal coordinates data series
* iddY (number array) - vertical coordinates data series

_Remark: Length of iddX and iddY must be the same. The plot will not be drawn until the length is the same._

Optional bindings:
* iddStroke (string) - a color of the polyline (e.g. "red","#FF0000",...)
* iddThickness (nymber) - a thickness of the polyline
* iddLineCap (string) - the shape of polyline ends

    Allowed values:
    * "butt"
    * "round"
    * "square"

* iddLineJoin (string) - the visual form of joints between different polyline segments

    Allowed values:
    * "bevel"
    * "round"
    * "miter"

You may try to open and explore the interactive sample at the bottom of the page to see the visual difference between the options presented above.

**Source code: View**

```html
    <div id="chart" data-idd-plot="chart">
        <div data-idd-plot="polyline" data-bind="iddX: X, iddY: Y, iddiddStroke: ActiveColour, iddLineJoin: 'round'" />
    </div>
```

**Source code:View Model**

```js
    ko.applyBindings({
        X: ko.observable([1,2,3]),
        Y: ko.observable([2,3,1]),
        ActiveColour: "Red"
    });
```

**[Interactive sample](https://predictionmachines.github.io/InteractiveDataDisplay/samples/samples/KO.Polyline.html)**