
    import PathStroke.PathStroke
    import PathStroke.CurveParallel
    import PathStroke.PenStroke
    import PathStroke.Splines
    import math
    from pyx import *
    import cProfile
    import copy
    
    unit.set(defaultunit='pt')
    
    curve = (80.0,80.0,90.0,120.0,170.0,60.0,200.0,200.0)
    curve2 = (200.0,200.0,190.0,0.0,300.0,300.0,300.0,100.0)
    curve3 = (300.0,100.0,300.0,0.0,350.0,0.0,350.0,100.0)
    
    c = canvas.canvas()
    
    an = []
    
    c.stroke(path.curve(*curve))
    c.stroke(path.curve(*curve2))
    c.stroke(path.curve(*curve3))
    
    p = path.curve(*curve) << path.curve(*curve2) << path.curve(*curve3)
    
    (c2,c3) = PathStroke.PenStroke.penStroke(p,
                                             [0, -1, 0, 0],10)
    
    c.stroke(c2,[color.rgb(1,0,0)])
    
    c.stroke(c3,[color.rgb(0,0.5,0)])
    
    c.writeEPSfile('test')