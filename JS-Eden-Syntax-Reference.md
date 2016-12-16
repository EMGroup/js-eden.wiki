# JS-Eden Grammar

```
E''''' -> # | epsilon
```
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
F ->
    ( EXPRESSION ) |
    - FACTOR |
    number |
    string |
    << OBSERVABLE string OBSERVABLE |
    boolean |
    character |
    JAVASCRIPT |
    $ # |
    $ NUMBER |
    [ ELIST ] |
    & LVALUE |
    @ |
    * FACTOR |
    ! FACTOR |
    PRIMARY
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