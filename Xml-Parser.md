# 1 Aufgaben des Parsers
Der Parser liest eine XML-Datei `word/document.xml` aus dem OOXML-Verzeichnis. Er liest iterativ jedes XML-Element aus und trägt es, sofern es von Relevanz ist, in eine Instanz von fString ein. Zu letzt vereint er die fString Instanzen in einer Paragraph-Klasse.

# 2 Ablauf beim Parsen

![Aktivitätsdiagramm Parser](https://i.imgur.com/RkS30LQ.png)

An diesem Bild soll veranschaulicht werden, wie der Parser einen Absatz des Xml-Dokuments durchläuft:

 <ul>
  <li>Orange : Der Parser liest Elemente, bis er auf den Beginn eines Absatzes stößt. Eventuell sollte ein Abbruch erfolgen, wenn er das Ende des Dokuments erreicht</li>
  <li>Grün : Der Parser liest, bis ein Run beginnt. Bemerkt er in dieser Zeit, dass eine List deklariert wird, erklärt er den Paragraphen zu einer Liste</li>
  <li>Pink : Der Parser liest, bis er das Ende eines Runs erreicht. Trifft er auf Text, wird dieser dem Rückgabewert hinzugefügt. Ansonsten wird versucht, eine Property aus dem Element zu lesen</li>
</ul> 