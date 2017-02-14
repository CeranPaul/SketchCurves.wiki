A simple [enum](http://cerandm.com/SketchCurves/ref/Enums/PenTypes.html) to capture meaning for a PenCurve.  A switch statement in the drawing routine then picks pen color and weight.  
''' swift

    switch wire.usage  {
                
    case .arc:
        context.setStrokeColor(blue)
        context.setLineWidth(thick)
        context.setLineDash(phase: 0, lengths: []);    // To clear any previous dash pattern
                
'''
Each app might well have a different set.  This needs to be coordinated with Easel, or the window that draws the curves.  Some constructors assume that a type "Ordinary" exists.