How to use:

HTML
````html
<div data-idd-axis="numeric" data-idd-placement="bottom" data-bind="iddAxisSettings:XLabels"></div>
````
Type of `XLabels` : 
````
type iddAxisSettings = {
 type: string, //"labels" or "numeric"
 ticks?: number[],
 labels?: string[],
 attachGrid?: boolean ,
 rotate?: boolean // true for vertical axis
}
````