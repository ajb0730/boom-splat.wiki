# Expressions

Logic around [[Commands|Commands]] that a [[Bot|Bot]] is controlled with.

```
code : expression
     | code expression
     ;

expression : WHILE boolean-expression expression
           | IF boolean-expression expression
           | IF boolean-expression expression ELSE expression
           | command
           | random
           | ( code )
           ;

boolean-expression : expression EQUALS expression
                   | expression LESS_THAN expression
                   | expression LESS_THAN_OR_EQUAL expression
                   | expression GREATER_THAN expression
                   | expression GREATER_THAN_OR_EQUAL expression
                   | NOT expression
                   ;

command : MOVE_FORWARD // return true if successful, false if blocked
        | TURN_LEFT    // return true
        | TURN_RIGHT   // return true
        | BOOM         // return true if successful, false if blocked
        | WAIT         // return true
        ;

random : RAND
       | RAND NUMBER
       ;
```