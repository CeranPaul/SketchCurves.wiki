This gets thrown in response to bad init parameters.
![Illustration of error case](http://www.cerandm.com/SketchCurves/illus/ArcError.png)
Points A and B need to be be equidistant from the center (as shown in the upper part of the illustration) to make a legitimate arc.  When points are NOT equidistant from the center (lower half), the init detects this, and throws the error. 

A 'CoincidentPointsError' can also get thrown if the three input points are not unique.
