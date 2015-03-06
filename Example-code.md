This code will demonstrate the core function pathParallel and generate a file "test.eps".

`

    import PathStroke.PathParallel
    import math
    from pyx import *
    import cProfile
    
    unit.set(defaultunit='pt')
    
    CircleConstant = 4.0 / 3.0 * (math.sqrt(2) - 1)
    
    cc = CircleConstant * 100
    
    P=[path.moveto(40, 40),
       path.lineto(80, 80),
       path.curveto(90, 250, 190, -50, 200, 100),
       path.curveto(210, -120, 200, 230, 300, 100),
       path.curveto(300, 200 - cc,
                    400 - cc, 200,
                    400, 200),
       path.curveto(490, 100, 430 , 0, 400, -20),
       path.curveto(490, -100, 130 , 0, 100, -10),
       path.curveto(70, 10, 50, 20 ,40, 40),
       path.closepath()]
    
    
    p = path.path()
    
    y = 0
    
    c = canvas.canvas()
    
    for a in P:
        p.append(a)
    
        c.stroke(p.transformed(trafo.translate(0,y)), [color.rgb(0, 0, 0)])
    
        u = PathStroke.PathParallel.pathParallel(p, 10, 'round', c)
        c.stroke(u.transformed(trafo.translate(0,y)), [color.rgb(0, 0.5, 0)])
    
        u = PathStroke.PathParallel.pathParallel(p, -10, 'round', c)
        c.stroke(u.transformed(trafo.translate(0,y)), [color.rgb(1, 0, 0)])
    
        y += 300
    
    
    c.writeEPSfile('test')

`

