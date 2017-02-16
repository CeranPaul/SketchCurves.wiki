An Arc can defined by: center point, start point, finish point, and a flag to indicate whether the smaller or larger possible path should be used.  Three points in a line don't carry sufficient information for precisely half of a circle since there is no way to determine the plane of the arc.   Similarly, a center point and coincident end points would provide the same shortfall if you wanted a full circle.  Use the other initializer for those cases.

![](http://www.cerandm.com/SketchCurves/illus/BadArcs.png)

To determine the direction of the arc axis (or the normal to the plane in which it lies), vectors are created from the center to each of the end points.  The cross product of those two will define the axis.  But notice in the illustration below that the respective axes are in opposite directions.  The arcs shown will each have a positive sweep angle that is between 0 and pi.  Using the larger arc would have a sweep angle between -2 * pi and 0.

![](http://www.cerandm.com/SketchCurves/illus/ArcDirection.png)

