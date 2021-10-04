# Python3 code für eine einfache Ceasar verschlüsselung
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