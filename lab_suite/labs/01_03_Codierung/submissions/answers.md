# Fragebogen: Huffman-Codierung (huffman.py)

Nach dem Ausführen des Skripts und **Einfügen der Konsolenausgabe** (Merge-Symbol in der Task-Card):

---

**1. Konsolenausgabe**

*(Wird per „Konsolenausgabe einfügen“ unten eingefügt. Danach bitte kommentieren.)*
Enter the string to compute Huffman Code Tree: BCAADDDCCACACAC
---------------------------------------------------------
Dictionary of Characters with char frequency:       {'B': 1, 'C': 6, 'A': 5, 'D': 3}
Dictionary converted into a list:                   dict_items([('B', 1), ('C', 6), ('A', 5), ('D', 3)])
List of characters sorted to descending frequency:  [('C', 6), ('A', 5), ('D', 3), ('B', 1)]
Huffman Code Dictionary:                            {'C': '0', 'B': '100', 'D': '101', 'A': '11'}

 Char | Huffman code 
----------------------
 'C'  |           0
 'A'  |          11
 'D'  |         101
 'B'  |         100

---

**2. Deine Kommentierung**

- Was zeigen die ausgegebenen Huffman-Codes?  
  *[kurz beschreiben]*
Jedes Zeichen erhält ein binäres Codewort. In meinem Beispiel erhält C den Code 0, A den Code 11, B den Code 100 und D den Code 101. Kein Codewort ist der Anfang eines anderen, daher ist die Bitfolge eindeutig lesbar.

- Warum haben häufigere Zeichen kürzere Codewörter?  
  *[kurz begründen]*
  C kommt sechsmal vor, B nur einmal. Ein kurzes Codewort für C spart bei jeder dieser sechs Wiederholungen Bits. So minimiert die Huffman-Codierung die durchschnittliche Anzahl an Bits pro Zeichen.
