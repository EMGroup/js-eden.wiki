# JS-Eden Grammar

### Expressions
```
EXPRESSION ->
    EBASE with SCOPE |
    EBASE :: SCOPE |
    EBASE
EBASE -> T { && T | || T }
E''''' -> # | epsilon
E'''''' ->
    ? EXPRESSION : EXPRESSION |
    if EXPRESSION else EXPRESSION |
    epsilon
```
### Terms
```
T -> T' { < T' | <= T' | > T' | >= T' | == T' | != T' }
T' -> T'' { + T'' | - T'' | // T''}
T'' -> T''' { * T''' | / T''' | % T''' | ^ T'''}
T''' -> FACTOR E'''''
T'''' -> TA E''''''
```
### Factor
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
### Primary (symbol)
```
PRIMARY -> observable {\{ EXPRESSION \}} PRIMARY' | ` EXPRESSION ` PRIMARY'
PRIMARY' ->
    ( ELIST ) PRIMARY''
    | . PRIMARY
    | [ EXPRESSION ] PRIMARY'''
    | epsilon
PRIMARY'' ->
    ( ELIST ) PRIMARY''
    | [ EXPRESSION ] PRIMARY''
    | epsilon
PRIMARY''' ->
    . PRIMARY
    | ( ELIST ) PRIMARY''
    | [ EXPRESSION ] PRIMARY''
    | epsilon
```
### Scope (with)
```
SCOPE -> ( SCOPE' ) | SCOPE'
SCOPE' ->
    observable is EXPRESSION SCOPE'''
    observable in EXPRESSION SCOPE'''
    observable = EXPRESSION SCOPE'''
SCOPE''' ->
    .. EXPRESSION SCOPE'' |
    SCOPE''
SCOPE'' -> , SCOPE' | epsilon
SCOPEPATTERN -> observable {[ EXPRESSION ]}
```
### Expression List
```
ELIST -> EXPRESSION ELIST' | epsilon
ELIST' -> , EXPRESSION ELIST' | epsilon
```
### Observable List
```
OLIST -> observable OLIST'
OLIST' -> , observable OLIST' | epsilon
```
### Declarations
```
PARAS -> para OLIST ; PARAS | epsilon
LOCALS ->
    auto OLIST ; LOCALS
    | local OLIST ; LOCALS
    | epsilon
```
### Proc
```
ACTION -> observable : OLIST FUNCBODY
```
### If
```
IF -> ( EXPRESSION ) STATEMENT IF'
IF' -> else STATEMENT | epsilon
```
### While
```
WHILE -> ( EXPRESSION ) STATEMENT
```
### For
```
FOR ->
    ( STATEMENT'_OPT ; EXPRESSION_OPT ; STATEMENT'_OPT ) STATEMENT
    | ( observable in RANGE ) STATEMENT
RANGE ->
    EXPRESSION .. EXPRESSION |
    EXPRESSION
```
### Do
```
DO ->
    CODESELECTOR DO';
    \{ SCRIPT \} DO';
DO' ->
    with SCOPE
    | :: SCOPE
    | epsilon
```
### Switch
```
SWITCH -> ( EXPRESSION ) \{ SCRIPT \}
CASE -> STRING : | NUMBER : | CHARACTER :
```
### Func
```
FUNCTION -> observable FUNCBODY
FUNCBODY -> \{ PARAS LOCALS SCRIPT \}
```
### When
```
WHEN -> ( EXPRESSION ) STATEMENT WHEN'
WHEN' ->
    with SCOPE |
    :: SCOPE |
    epsilon
```
### Import
```
IMPORT -> name IMPORT'
IMPORT' -> / IMPORT | IMPORT''
IMPORT'' -> enabled IMPORT'' | disabled IMPORT'' | local IMPORT'' |
    remote IMPORT'' | rebase IMPORT'' | readonly IMPORT'' |
    ;
```
### List Operations
```
INSERT -> LVALUE , EXPRESSION , EXPRESSION ;
DELETE -> LVALUE , EXPRESSION ;
APPEND -> LVALUE , EXPRESSION ;
SHIFT -> LVALUE ;
```
### Wait
```
WAIT -> EXPRESSION ;
```
### Lvalue
```
LVALUE ->
    observable LVALUE'' |
    * PRIMARY LVALUE' |
    ` EXPRESSION ` LVALUE'
LVALUE' -> [ EXPRESSION ] LVALUE' | . observable LVALUE' | epsilon
LVALUE'' ->
    \{ EXPRESSION \} LVALUE''
    | observable LVALUE''
    | epsilon
```
### Statement
```
STATEMENT ->
    { SCRIPT } |
    when WHEN |
    proc ACTION |
    func FUNCTION |
    action NAMEDSCRIPT |
    for FOR |
    while WHILE |
    switch SWITCH |
    case CASE |
    default : |
    if IF |
    return EOPT ; |
    continue ; |
    break ; |
    ? CODESELECTOR ; |
    insert INSERT |
    delete DELETE |
    append APPEND |
    shift SHIFT |
    require REQUIRE |
    after AFTER |
    import IMPORT |
    LVALUE STATEMENT'' ; |
    local LOCALS ; |
    auto LOCALS ; |
    wait EXPRESSION ; |
    epsilon
STATEMENT' -> LVALUE STATEMENT''
STATEMENT''	->
    is EXPRESSION |
    in RANGE |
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
### Scripts
```
NAMEDSCRIPT -> observable \{ SCRIPT \}
SCRIPT -> STATEMENT SCRIPT | epsilon
```