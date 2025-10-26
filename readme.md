# JavaScript Assignment 10

## Create the below patterns using JavaScript

### 1. Square star pattern

```js

* * * * * 
* * * * *
* * * * *
* * * * *
* * * * *

```

**Ans.** 

```js

let str = ""
for(i=1;i<=5;i++){
    for(j=1;j<=5;j++){
        str+="*"
    }
    str+="\n"
}
console.log(str);

```

### 2. Left triangle pattern

```js

* 
* *
* * *
* * * *
* * * * *

```

**Ans.**  

```js

let str =""
for(i=1;i<=5;i++){
    for(j=1;j<=i;j++){
        str+="* "
    }
    str+="\n"
}
console.log(str);

```

### 3. Inverted left triangle pattern

```js

* * * * * 
* * * *
* * *
* *
*

```

**Ans.**

```js

let str =""
let n = 5
for(i=1;i<=n;i++){
    for(j=1;j<=n-i+1;j++){
        str+="* "
    }
    str+="\n"
}
console.log(str);

```

### 4. Right angle pattern

```js

        * 
      * *
    * * *
  * * * *
* * * * *

```

**Ans.**

```js

let str =""
let n = 5
for(i=1;i<=n;i++){
    for(k=1;k<=n-i;k++){
        str+="  "
    }
    for(j=1;j<=i;j++){
        str+="* "
    }
    str+="\n"
}
console.log(str);

```

### 5. Inverted right angle pattern

```js

* * * * * 
  * * * *
    * * *
      * *
        *

```

**Ans.**

```js

let str =""
let n = 5
for(i=1;i<=n;i++){
    for(k=1;k<=i-1;k++){
        str+="  "
    }
    for(j=1;j<=n-i+1;j++){
        str+="* "
    }
    str+="\n"
}
console.log(str);

```

### 6. Pyramid

```js

    * 
   * *
  * * *
 * * * *
* * * * *

```

**Ans.**

```js

let str =""
let n = 5
for(i=1;i<=n;i++){
    for(k=1;k<=n-i;k++){
        str+=" "
    }
    for(j=1;j<=i;j++){
        str+="* "
    }
    str+="\n"
}
console.log(str);

```

### 7. Inverted pyramid

```js

* * * * * 
 * * * *
  * * *
   * *
    *

```

**Ans.**

```js

let str =""
let n = 5
for(i=1;i<=n;i++){
    for(k=1;k<=i-1;k++){
        str+=" "
    }
    for(j=1;j<=n-i+1;j++){
        str+="* "
    }
    str+="\n"
}
console.log(str);

```

### 8. Square number pattern

```js

1 1 1 1 1 
2 2 2 2 2
3 3 3 3 3
4 4 4 4 4
5 5 5 5 5

```

**Ans.**

```js

let str = ""
for(i=1;i<=5;i++){
    for(j=1;j<=5;j++){
        str+=i+" "
    }
    str+="\n"
}
console.log(str);

```

### 9. Square number pattern

```js

1 2 3 4 5 
1 2 3 4 5
1 2 3 4 5
1 2 3 4 5
1 2 3 4 5

```

**Ans.**

```js

let str = ""
for(i=1;i<=5;i++){
    for(j=1;j<=5;j++){
        str+=j+" "
    }
    str+="\n"
}
console.log(str);

```

### 10. Hollow square pattern

```js

* * * * * 
*       *
*       *
*       *
* * * * *

```

**Ans.**

```js

let str =""
let n = 5
for(i=1;i<=n;i++){
    for(j=1;j<=n;j++){
        if(i===1||i===n||j===1||j===n){
            str+="* "
        }else{
            str+="  "
        }
    }
    str+="\n"
}
console.log(str);

```
