How to use:

HTML
```html
<div data-idd-axis="numeric" data-idd-placement="bottom" data-bind="iddAxisSettings:XLabels"></div>
```
Type of `XLabels` : 

```typescript
type iddAxisSettings = {
 type: string, //"labels" or "numeric"
 ticks?: number[],
 labels?: string[],
 attachGrid?: boolean ,
 rotate?: boolean // true for vertical axis
}
```

If `type` is `numeric`, the only additional property is `attachGrid`; other properties will be ignored.

If `type` is "labels", the `ticks` are mandatory and `labels` are optional. If number of labels is less by one than number of ticks, the labels are displayed between the ticks.