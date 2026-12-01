# Fragebogen: Wort-Entropie (word_dictionary.py)

Nach dem Ausführen von `word_dictionary.py` mit eigenem Text in `sampletext.txt`:

**Konsolenausgabe einfügen:** Nutze das Merge-Symbol in der Task-Card, um die Ausgabe aus `console_log.txt` hier einzufügen. Anschließend die Ausgabe **kommentieren**.

---

**1. Konsolenausgabe**

*(Wird per „Konsolenausgabe einfügen“ unten eingefügt. Danach bitte kommentieren.)*
Total number of words:     15
Number of different words: 13

-------Table of words:-----------------------------------------
                          Musik | cnt=  2    p=0.133   H=2.907 bit/word   H_av=0.388 bit/word
                            Box | cnt=  2    p=0.133   H=2.907 bit/word   H_av=0.388 bit/word
                           Mein | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                          Handy | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                         sendet | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                            per | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                      Bluetooth | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                             an | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                          meine | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                            Die | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                         spielt | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                            die | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
                             ab | cnt=  1    p=0.067   H=3.907 bit/word   H_av=0.260 bit/word
-----------------------------------------------------------------

Average Entropy H = 3.640 bit/word
Total Entropy of 15 words H=54.603 bit (7 bytes)
Size of text file: 80 bytes

---

**2. Deine Kommentierung**

- Wie unterscheidet sich die Wort-Entropie von der Zeichen-Entropie (entropy1.py)?  
  *[kurz beschreiben]*
Die Wort-Entropie betrachtet ganze Wörter als Symbole. Mein Text enthält 15 Wörter, davon 13 verschiedene. „Musik“ und „Box“ kommen jeweils zweimal vor. Daraus ergeben sich 3,640 Bit pro Wort. Bei der Zeichenanalyse waren es 4,127 Bit pro Zeichen. Die beiden Werte beziehen sich also auf unterschiedlich große Einheiten.

- Was sagt die Entropie in Byte im Vergleich zur tatsächlichen Dateigröße aus?  
  *[kurz begründen]*
Für die Wortfolge ergibt sich ein theoretischer Informationsgehalt von rund 54,6 Bit, aufgerundet 7 Byte. Die Textdatei benötigt bei einer Speicherung ohne abschließenden Zeilenumbruch 80 Byte. Die 7 Byte sind ein theoretischer Wert für die Wortfolge. Für die vollständige Rekonstruktion müssten auch das Wörterbuch, die Leerzeichen und die Satzzeichen berücksichtigt werden.