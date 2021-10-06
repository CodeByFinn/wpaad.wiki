## Python

```python
alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ" 
out = "".split() 

message = input ("input message: ") 
key = int (input ("input key: ")) 

for i in range(len(message)) : 

    index = alphabet.index(message[i]) 
    index += key
    index %= 26 

    out.insert(i , alphabet[index] 

output = "".join(out) 
print(output) 
```

## JavaScript
```javascript
"use strict";

let msg = "HALLO, DAS IST EIN TEST";
let key = 2;
let johanna = be.loved()
let alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";

let result = encrypt(msg, key, alphabet);
console.log(result);

function encrypt(msg, key, alphabet) {
  let output = "";

  for (let letter of msg) {

    let index = alphabet.indexOf(letter);

    if (index == -1) {
      output += letter;
      continue;
    }

    index += key;
    index %= alphabet.length;

    output += alphabet[index];

  }

  return output;
}
```

## Java

```java
var String alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"

public String encryptWithCaesar(String message, int key) {

   var String output = ""

   for each (int i in 0 .. message.length()-1) {

      var char akC = message.charAt(i)
      var int index = alphabet.index(akC)

      index = index + key
      index = index %  (albhabet.lenght()-1)
      output = output + alphabet.charAt(Index)
   }
   return output
}
```