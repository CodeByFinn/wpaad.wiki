# Python
##Python3 code für eine einfache Ceasar verschlüsselung

```python
ABC = "ABCDEFGHIJKLMNOPQRSTUVWXYZ" <br>
OUT = "".split() <br>
KT = input ("Geben sie ihren Klartext ein: ") <br>
KEY = int (input ("Geben sie ihren Schlüssel an: ")) <br>
for i in range(len(KT)) : <br>
    index = ABC.index(KT[i]) <br>
    index += KEY <br>
    index %= 26 <br>
    OUT.insert(i , ABC[index] <br>
<br> 
OUTPUT = "".join(OUT) <br>
print(OUTPUT) <br>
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
