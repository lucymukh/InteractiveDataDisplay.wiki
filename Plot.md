Plot is represented as `InteractiveDataDisplay.Plot` object which is a prototype for all other kinds of plots.

Plot maintains a _coordinate transform_ which is a composition of a _data transform_ and a _plot transform_. Data transform function is applied to a data point `(xd,yd)` and produces a plot plane point `(xp, yp)`.
For instance, if the data transform is `xp = log(xd), yp = yd`, the x-axis is logarithmic and y-axis is linear. 

The _plot transform_ then maps a plot plane point to a screen pixel `(xs, ys)`. The _plot transform_ also determines a visible region in a plot plane with given screen size. 

Plot is hosted in a DIV element (only one plot can be hosted in a single DIV element) which is used as a visual output of the plot. It determines the screen region for the plot. Plot can place `canvas` or `svg` element into the DIV and render in it, or it can place any DOM element within the DIV and position it in the plot plane.

Plot can have `children plots`. Top level plot called a `master plot`. DIV elements of children plots must belong to the DIV element of their master plot, but may have tree-structure with the constraints:
- Only DIVs included to another DIV (but not any other HTML element) can be considered as children.
- Inner DIV element can be marked as a master plot; in this case it is not considered as a child of the outer plot.

Children plots can be grouped into a DIV element; in this case they can be shown/hidden/animated altogether.

Master plot layouts its children plots so that they all have same output screen region. 

[[Figure|Figure]] plot is a plot with predefined layout which contains children plots and axes with user-defined placement.

All children plots have same plot transform as their master, but may have different data transforms. 
Each plot (if needs) should an individual canvas element so that it could be updated separately from others, if only its data changes.

Properties of a plot are listed in the table.
