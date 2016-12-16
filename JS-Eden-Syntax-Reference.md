# JS-Eden Grammar

```
T -> T' { < T' | <= T' | > T' | >= T' | == T' | != T' }
```
```
T' -> T'' { + T'' | - T'' | // T''}
```
```
T'' -> T''' { * T''' | / T''' | % T''' | ^ T'''}
```
```
T''' -> F E'''''
```
```
T'''' -> TA E''''''
```
```
STATEMENT''	->
    is EXPRESSION |
    in EXPRESSION .. EXPRESSION |
    = EXPRESSION |
    += EXPRESSION |
    -= EXPRESSION |
    /= EXPRESSION |
    *= EXPRESSION |
    ~> [ OLIST ] |
    ++ |
    -- |
    ( ELIST )
```