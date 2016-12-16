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
T''' -> FACTOR E'''''
```
```
T'''' -> TA E''''''
```
```
FACTOR ->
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
PRIMARY -> observable {\{ EXPRESSION \}} PRIMARY' | ` EXPRESSION ` PRIMARY'
```
```
PRIMARY' ->
    ( ELIST ) PRIMARY''
    | . PRIMARY
    | [ EXPRESSION ] PRIMARY'''
    | PRIMARY''''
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