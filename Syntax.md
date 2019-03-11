These syntax guidelines are to be followed-

- **Functions**: Every function calls must use parentheses for arguments such that a function call will be similar to -> function(arguments) 
    > Valid syntax: `simplify(sin(x) = Log(x) + 2), addition(cos(2) + sin(2))` <br/>
    > Invalid syntax: `simplify(sinx = Logx + 2), addition(cos2 + sin3)`

- Each open parenthesis must have a corresponding close parenthesis
    > Valid syntax: `simplify(x^2 + 2*(x+3) + 5 = (x + 4))` <br/>
    > Invalid syntax: `simplify(x^2 + 2*(x+3 + 5 = (x + 4))`

- Decimal point must be preceded by an integer
    > Valid syntax: `simplify(0.2*2 + 0.5)` <br/>
    > Invalid syntax: `simplify(.2*2 + 0.5), simplify(0.2*2 + .5) or simplify(.2*2 + .5)`