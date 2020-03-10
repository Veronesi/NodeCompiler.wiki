# Manejo de errores:

### durante la fase del analizador lexico:

```js
while(i < 10){
    readint(Elem);
    a =$ cons(Elem, A);
    i = i+1;
};
```

> ***LexicalError***: token no válido o inesperado '***$***' en linea ***3***

### durante la fase del analizador sintáctico:

```js
while(i < 10){
    readint(Elem);
    a = cons(Elem, A);
    i = i+1 [4, 3];
};
```

> ***SyntaxError***: token inesperado \' ***\[***\' en linea ***4***

***

```js
var1 = 4 + 5;
var2 = var1 + 2
```

> ***SyntaxError***: se esperaba un '***;***' en linea ***2***

### durante la fase del evaluador:

```js
var1 = 4 + 5;
var2 = var1 * var3 + 2;
```

> ***Uncaught ReferenceError***: ***var3*** no esta definida en linea ***2***