'String that contains variable$' **.vars(** *Object{Variable:'String' }* **)**

Interpolates [[String]] that contains variables like **VariableName$**

You can use **₺,₸,₼,$** symbols to define variable
 

```javascript
let Say="Welcome to Otag name₺ lastname$".vars({
    name:'Kapgan'
    ,lastname:'Khan'
});

```

Say: Welcome to Otag Kapgan Khan