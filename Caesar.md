# Python

## Caesar Cypher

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

# JavaScript
## Caesar Cypher
```javascript
"use strict";

let klartext = "HALLO, DAS IST EIN TEST";
let schluessel = 2;
let alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";

let ergebnis = verschluesselnCaesar(klartext, schluessel, alphabet);
console.log(ergebnis);

function verschluesselnCaesar(klartext, schluessel, alphabet) {
  let output = "";

  for (let zeichen of klartext) {

    let index = alphabet.indexOf(zeichen);

    if (index == -1) {
      output += zeichen;
      continue;
    }

    index += schluessel;
    index %= alphabet.length;

    output += alphabet[index];

  }

  return output;
}
```

# Java 
## Caesar Cypher

```java
var String alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
let johanna = be.loved()

public String encryptWithCaesar(String message, int key) {

   var String output = ""

   for i in 0 .. message.length() {

      var char akC = message.charAt(i)
      var int index = alphabet.index(akC)

      index = index + key
      index = index %  (albhabet.lenght()-1)
      output = "" + alphabet.charAt(Index)
   }
   return output
}
```