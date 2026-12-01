# Fragebogen: Entropie-Analyse (entropy1.py)

Nach dem Ausführen von `entropy1.py` mit eigenem Text in `sampletext.txt`:

**Konsolenausgabe einfügen:** Nutze das Merge-Symbol in der Task-Card, um die Ausgabe aus `console_log.txt` hier einzufügen. Anschließend die Ausgabe **kommentieren**.

---

**1. Konsolenausgabe**

*(Wird per „Konsolenausgabe einfügen“ unten eingefügt. Danach bitte kommentieren.)*
Analyze the file:  C:\Users\harun\KT-course\lab_suite\labs\01_02_Informationstheorie\sidedata/sampletext.txt

-----File Contents:---------------------------------------------------
Mein Handy sendet Musik per Bluetooth an meine Box. Die Box spielt die Musik ab.
Number of characters: 80
Character Dictionary: {'M': 3, 'e': 10, 'i': 7, 'n': 5, ' ': 14, 'H': 1, 'a': 3, 'd': 3, 'y': 1, 's': 4, 't': 4, 'u': 3, 'k': 2, 'p': 2, 'r': 1, 'B': 3, 'l': 2, 'o': 4, 'h': 1, 'm': 1, 'x': 2, '.': 2, 'D': 1, 'b': 1}

-------Table of characters:----------------
       | cnt= 14    p=0.175   H=2.515 bit/char  H_av=0.440 bit/char
 e     | cnt= 10    p=0.125   H=3.000 bit/char  H_av=0.375 bit/char
 i     | cnt=  7    p=0.087   H=3.515 bit/char  H_av=0.308 bit/char
 n     | cnt=  5    p=0.062   H=4.000 bit/char  H_av=0.250 bit/char
 s     | cnt=  4    p=0.050   H=4.322 bit/char  H_av=0.216 bit/char
 t     | cnt=  4    p=0.050   H=4.322 bit/char  H_av=0.216 bit/char
 o     | cnt=  4    p=0.050   H=4.322 bit/char  H_av=0.216 bit/char
 M     | cnt=  3    p=0.037   H=4.737 bit/char  H_av=0.178 bit/char
 a     | cnt=  3    p=0.037   H=4.737 bit/char  H_av=0.178 bit/char
 d     | cnt=  3    p=0.037   H=4.737 bit/char  H_av=0.178 bit/char
 u     | cnt=  3    p=0.037   H=4.737 bit/char  H_av=0.178 bit/char
 B     | cnt=  3    p=0.037   H=4.737 bit/char  H_av=0.178 bit/char
 k     | cnt=  2    p=0.025   H=5.322 bit/char  H_av=0.133 bit/char
 p     | cnt=  2    p=0.025   H=5.322 bit/char  H_av=0.133 bit/char
 l     | cnt=  2    p=0.025   H=5.322 bit/char  H_av=0.133 bit/char
 x     | cnt=  2    p=0.025   H=5.322 bit/char  H_av=0.133 bit/char
 .     | cnt=  2    p=0.025   H=5.322 bit/char  H_av=0.133 bit/char
 H     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
 y     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
 r     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
 h     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
 m     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
 D     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
 b     | cnt=  1    p=0.013   H=6.322 bit/char  H_av=0.079 bit/char
-------------------------------------------

Average Entropy H = 4.127 bit/char
Total Entropy of 80 characters H=330.20 bit = 42.00 byte

---

**2. Deine Kommentierung:**

- Was fällt dir bei der Entropie deines Textes auf?  
  *[z. B. Vergleich mit anderen Texten, Zeichenverteilung, Redundanz]*
  
  Mein Text enthält 80 Zeichen und hat eine mittlere Entropie von 4,127 Bit pro Zeichen. Das Leerzeichen kommt 14-mal vor, „y“ nur einmal. Das häufigere Leerzeichen hat daher einen geringeren Informationsgehalt.
