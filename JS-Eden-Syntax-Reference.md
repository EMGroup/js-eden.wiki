# JS-Eden Grammar

```
E''''' -> # | epsilon
```
```
E'''''' ->
    ? EXPRESSION : EXPRESSION |
    if EXPRESSION else EXPRESSION |
    epsilon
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
    << observable string observable |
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
    | epsilon
```
```
PRIMARY'' ->
    ( ELIST ) PRIMARY''
    | [ EXPRESSION ] PRIMARY''
    | epsilon
```
```
PRIMARY''' ->
    . PRIMARY
    | ( ELIST ) PRIMARY''
    | [ EXPRESSION ] PRIMARY''
    | epsilon
```
```
SCOPE -> ( SCOPE' ) | SCOPE'
```
```
SCOPE' ->
    observable is EXPRESSION SCOPE'''
    observable in EXPRESSION SCOPE'''
    observable = EXPRESSION SCOPE'''
```
```
SCOPE''' ->
    .. EXPRESSION SCOPE'' |
    SCOPE''
```
```
SCOPE'' -> , SCOPE' | epsilon
```
```
SCOPEPATTERN -> observable {[ EXPRESSION ]}
```
```
ELIST -> EXPRESSION ELIST' | epsilon
```
```
ELIST' -> , EXPRESSION ELIST' | epsilon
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