# Python

## Caesar Cypher

```python
ABC = "ABCDEFGHIJKLMNOPQRSTUVWXYZ" 
OUT = "".split() 
KT = input ("Geben sie ihren Klartext ein: ") 
KEY = int (input ("Geben sie ihren Schlüssel an: ")) 
for i in range(len(KT)) : 
    index = ABC.index(KT[i]) 
    index += KEY 
    index %= 26 
    OUT.insert(i , ABC[index] 

OUTPUT = "".join(OUT) 
print(OUTPUT) 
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