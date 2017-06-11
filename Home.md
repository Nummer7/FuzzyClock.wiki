Eine ungewoehnliche Uhr 

Vor einiger Zeit sah ich ein Bild das von 9gag.com zu stammen scheint (wahrscheinlich aber woanders herkam, weil es Orginelles definitiv nicht bei 9gag gibt,...)


Eine ungenaue und ungewoehnliche Uhr.
Ich hatte noch nie eine Affinität fuer Uhren, ungewoehnliche Modelle fallen mir dennoch auf wie z.B. Uhren bei denen sich das Zifferblatt dreht anstatt die Zeiger oder Uhren die sich nativ nach links statt nach recht drehen.

Abgesehen davon passt dieses Modell gut in die Zeit. Ich muss die Uhrzeit nicht genau auf die Minute wissen. Wenn ich sie brauche dann in solchen groben Angaben. Soweit ich weis gibt es in diversen Linuxsystemen eine Einstellung fuer genau diese Angabe der Zeit (Welche genau faellt mir im Moment nicht ein.)

Der Schlachtplan: Die Fuzzyclock
Ein Plan musste her. Doch zuerst brauchte das ganze einen coolklingenden Projektnamen, die Fuzzyclock.

Aus welchen Komponenten besteht eine moegliche Variante dieser Uhr?
Welche Komponenten sind Bereits vorhanden?
Welche Komponenten fehlen?
Welche Schritte muessen fuer die Entwicklung der einzelnen Komponenten getaetigt werden?
1. Aus welchen Komponenten besteht die Fuzzyclock?
Die Fuzzyclock besteht (aus meiner Sicht) aus einem Frame der auf der Rueckseite (wahrscheinlich) LED Streifen besitzt, die je nach Uhrzeit ein und ausgeschaltet werden.

Der Frame besteht aus Holz an der Unterseiteist ein Anschluss fuer ein Kaltgeraetekabel. Die Einzelnen Kammern (z.B. "One", "Two",...) sind voneinander getrennt.

Frame
Elektronische Ansteuerung
Leuchtmittel/Fassungen, Kabel etc,.
Steuerung und Software
2. Welche Komponenten sind bereits vorhanden?
Bei dieser Frage warf ich einen Blick in meine Schatzkiste und nahm dieses gute Stueck hervor.


Eine leicht demolierte "ADR"-Modulkarte der Firma M+F Technologies GmbH für die Hauseigene Verladekontrollerreihe MFX.
Dieses "ADR"-Modul ist eine Relaiskarte auf leistungselektronischer Basis, sogenannte Solid Satate Relais (SSR). Die linke Seite bietet Anschluesse fuer 8x 24V/1.2A. Die rechte Seite kann aehnlich hohe Leistungen bedienen jedoch schaltet diese Wechselstrom ein und aus. Auf der Wechselstromseite is auch genau zu erkennen warum sie in meinem besitzt ist. Es war Modul das das im Schrott landete durch Abdichtungsmasse, die sich an den Kontakten festgesetzt hatte (und definitiv nicht mehr entfernt werden konnte).
Die Leistungselektronik der SSR Karte wird durch einen PCA9685 IC gesteuert. Dieser IC war urspruenglich fuer die Steuerung und Dimmung (PWM) von LED-Leuchten gedacht und kommuniziert via I2C nach aussen.

Fuer die Steuerung des der SSR Karten und sonstige Aufgaben nehme ich das Gnublin LAN Board (das zufaellig hier war), mit abgespektem ARM basiertem Linux. Dieses Board besitzt I2C und SPI Schnittstellen und einige GPIOs, welche sich durch intern bereits vorhandene Skripte relativ gut testen lassen.

3. Welche Komponenten fehlen?
Der Abmessungen und Design des Frames in dem alles eingebettet wird, die Software zur Steuerung der SSR-Karte und die Leuchtmittel bzw. Fassungen fuer Leuchtmittel fehlen.

4. Welche Schritte muessen fuer die Entwicklung der einzelnen Komponenten getaetigt werden

Der Frame muss festgelegt und entworfen werden. Ich werde das mit Google Sketchup machen. Dieser Frame legt die Abmessungen fest die dann auch bestellt werden.

Ich muss mich fuer ein oder zwei Leuchtmittel und ihre Befestigung entscheiden.

Die Software muss Stueck fuer Stueck programmiert werden. Zuerst stehen Tests mit der vorhandenen SSR Karte an. Diese wird unter Gnublin angesteuert werden.

Dann wollen wir mal...