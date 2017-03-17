* `iddEditorColorPalette` allows to set an instance of InteractiveDataDisplay.ColorPalette to InteractiveDataDisplay.ColorPaletteEditor.

### Example:

```html
<div class="paletteEditor" style="width:250px; margin-right: 10px; display:none" 
             data-bind="event: { paletteChanged: onPaletteChanged }, iddEditorColorPalette: colorPalette"></div>
```

```javascript
var viewModel = {
   colorPalette: ko.observable(InteractiveDataDisplay.ColorPalette.parse('blue,green,red')),
   onPaletteChanged: function(vm, event, newPalette){   
   }
};
```