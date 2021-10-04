
***test
# Python3 code für eine einfache Ceasar verschlüsselung
ABC = "ABCDEFGHIJKLMNOPQRSTUVWXYZ" <br>
OUT = "".split() <br>
KT = input ("Geben sie ihren Klartext ein: ") <br>
KEY = int (input ("Geben sie ihren Schlüssel an: ")) <br>
for i in range(len(KT)) : <br>
>    index = ABC.index(KT[i]) <br>
>   index += KEY <br>
>    index %= 26 <br>
>    OUT.insert(i , ABC[index] <br>
<br> 
OUTPUT = "".join(OUT) <br>
print(OUTPUT) <br>