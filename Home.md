Welcome to Otag!

![Otag Logo](https://ilgilenio.github.io/Otag/img/otag.svg)


Getting Started
-----
```javascript
var Wlc='Welcome'.set('Hello name$!',{name:'World'})
Wlc.val // {name:"World"};

O.ready.then(b=>b.append(Wlc)); //Append to document body
```

```html
<div class="Welcome">Hello World!</div>
```

```javascript
Wlc.val= {name:"Developer"}
```

```html
<div class="Welcome">Hello Developer!</div>
```
- - - -

To understand example above :

| | | | | | | |
|-|-|-|-|-|-|-|
| [[Element]] | [Creating element](String.init) | [[.set]] | [[.val]] | [[.append]] | [[O]] | [[O.ready]] |

Sample Projects:
-----
1. [📙 **Atasözleri**](https://github.com/ilgilenio/ilgilenio.github.io/blob/master/Otag/ornekler/Atasozleri/README.md) Turkish example to understand basic Otag methods and O.Page(paging backbone)
2. 👉🏼 [Insert your project here]