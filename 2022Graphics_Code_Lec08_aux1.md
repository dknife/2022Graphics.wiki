[수업으로 돌아가기](https://github.com/dknife/2022Graphics)

``` python
def drawCircle (r) :
    glColor3f( 1.0, 1.0, 1.0 )
    glBegin(GL_LINE_LOOP)
    for i in range ( 50 ) :
        glVertex3f(r*math.cos( 6.28*float(i) / 50.0 ) , 
                   0 , 
                   r*math.sin( 6.28*float(i) / 50.0 ) )
    glEnd()
```