# Game Design Document
Inga Brehm, Benjamin Eder, Jens Fakesch, Christian Guerrero,  
Xaver Loeffelholz, Mai-Anh Nguyen, Bianka Roppelt 


## 1. Game Design Overview:

**Spielidee:** First Person Horror Adventure Game mit treibender Rahmenhandlung, die zu einem festgelegten Ende führt.

**Key Features:** Mit Hilfe von Eyetracking werden Ereignisse werden ausgelöst beziehungsweise Interaktionen ermöglicht, je nachdem wohin der Spieler blickt. In manchen Situationen hilft es ihm, zu überleben. (Schließt der Spieler die Augen bei feindlicher Annäherung eine Zeit lang, verschwindet der Feind)

**Genre:** First Person Horror Adventure
Zielgruppe: 16+, Interesse an Horror (Film, Spiel, Literatur)

## 2. Detailed Design Document:

**Kernmechanik:**
* _Kernmechanik_: Laufen (sich fortbewegen)
* _Abgeleitete Sekundäre Mechanik_: Erkunden
* _Fortschritt im Spiel_: Überleben
* _Kontext des Spiels_: Story aufdecken

**Game Mechanics:**
* _Space_: Zweistöckiges Haus mit begehbaren verbundenen Räumen, die nacheinander erkundet werden können. Haus kann nicht verlassen werden. Grobe Skizzen mit Ideen für einzelne Räume im Anhang.
![Grundriss](https://docs.google.com/document/d/1ZGh6fDYMltkd3FTANGYSa6viP3tpZADZhf1BLZRA-f0)


* _Objects, Attributes, States_: 
Inventar des Hauses: teilweise interaktiv, Interaktion hat stattgefunden oder nicht (z.B.Tür offen/geschlossen)
Puppe: führt durchs Spiel und hilft, keine direkte Interaktion, führt nur, anwesend/nicht anwesend
Monster/Feind: Bedrohung für den Spieler, greift an, Interaktion (Abwehr) durch Augen schließen, anwesend, angreifend, rückziehend, nicht anwesend
Hints: als Einführung und Storyelemente, Interaktion durch lesen/finden/ansehen, gefunden/nicht gefunden

* _Actions/Dynamics_:
Operative Actions: Fortbewegung über die Pfeiltasten/WASD, Umschauen über die  Maus, Interaktion mit Mausklick + Fokus des Blicks, dem Monster entkommen durch Augen schließen

* _Skill_:
Physikalische und mentale: Sollte mit Maus und Tastatur umgehen können, schnell reagieren können und dem Horror Genre nicht abgeneigt sein (mentale Stärke ;) )

* _Chance_:
Teilweise das Erscheinen des Monsters
Jump Scare wenn man die Augen öffnet

* _Regel-/Ablaufdiagramm_:
![Story Diagramm](https://docs.google.com/drawings/d/1VIV3N77pM_74BTqh97zb8_LgiYS53yew7fDSkPMiZ74/edit?usp=drive_web)

**Story:**

Wir spielen eine Frau, die nachts in ihrem Schlafzimmer aufwacht. Als Einführung weißer Text auf Schwarz: “I woke up that night and my husband was gone. I did not know why. I was angry that he suddenly left me alone… I was scared.”  
Im Schlafzimmer sieht man sich um, neben dem Bett liegt ihr Handy das blinkt. Man kann darauf zugehen und es benutzen, eine Nachricht von ihm wird eingeblendet.
“I had to get out a bit, this place is driving me crazy.”
Man sieht sich etwas im Schlafzimmer um. Hier wird dem Spieler erklärt, wie er das Monster verschwinden lassen kann. Eine Spinne seilt sich von der Decke ab, der Spieler soll seine Augen schließen. Wenn er sie lang genug geschlossen hält, ist die Spinne verschwunden.

Die geschlossene Zimmertür wird von der Puppe von außen geöffnet und macht dem Spieler deutlich, dass er ihr folgen soll. Der Spieler geht dann auf den Flur. Man fängt an die Wohnung zu erkunden. Dort wird deutlich, dass es ein verschlossenes Zimmer gibt. Im Laufe des Spiels entdeckt der Spieler Hinweise, die im ganzen Haus verteilt sind. Diese Hinweise führen ihn zu dem Schlüssel des verschlossenen Raumes. Während des Spielverlaufs begegnet ihm ein “Monster”, welches ihn töten kann. Der Spieler kann, wie zuvor gelernt, überleben indem er die Augen lang genug geschlossen hält.

Nachdem alle Hinweise gesammelt wurden, kann nun die bisher verschlossene Tür geöffnet werden. Beim Hineinkommen sieht man die Puppe am Fensterbrett, dahinter eine Stuhl, mit dem sie hochgeklettert ist. Hinter ihr sieht man die nächtliche Stadt. Man hört aus der Erinnerung der Frau Schreie: “How did you get up there? Be careful! Nooo!” Die Puppe fällt aus dem Fenster. Man erkennt, dass man sich in einem Kinderzimmer befindet, das ehemalige Zimmer des Kindes. Das Licht geht aus und die Tür schließt sich. Kurz Ruhe. Dann hört man draußen wie jemand/etwas die Haustür öffnet und nach oben kommt. Man hört wie es sich der Tür nähert. Wenn möglich könnte man unter der Tür das Licht durchscheinen lassen, man sieht wie jemand dahinter steht. Dann wird effektvoll die Tür geöffnet, und das Monster springt dem Spieler entgegen. Der muss die Augen schließen und warten bis der Herzschlag langsamer wird. Dann hört man eine Stimme “Hey, it’s me, everything is okay.” 

## 3. Technical Design Document:

### Interaktionsgeräte: 

**Eye-Tracker:**
Augen bewusst schließen im **Monster-Modus**:
geöffnete Augen lassen das Monster immer näher kommen bis man stirbt
geschlossene Augen verhindern ein “sterben” des Spielers und Monster entfernt sich wieder langsam bzw. ist nach einer gewissen Zeit verschwunden
zu früh geöffnete Augen lösen aus, dass das Monster plötzlich vor einem steht, schreit und man stirbt
Blickpunkt löst Skript aus (z.B. Blick in ein kleines Loch in der Wand, löst aus, dass eine Kakerlake rausläuft)
Bildbewegungen/-manipulationen im Peripheriebereich des Blickes (z.B. Schatten huscht vorbei, Bilder an der Wand werden mit Fratzen ausgetauscht falls in der Peripherie, werden aber wieder normal wenn der Spieler direkt darauf blickt. Bildet sich der Spieler das nur ein?)
Um mit Objekten bewusst interagieren zu können muss man sie ansehen und Interaktionstaste drücken (Beispielsweise Tür öffnen)

**Maus:**
* Allgemeine Blickrichtung
* Falls kein Eyetracking vorhanden:
Bereich um Bildmittelpunkt für Interaktion und das Auslösen von Skripten verwenden
Links/Rechtsklick: Ersatz für Eyetracker zum Schließen und Öffnen der Augen

**Tastatur:**
* WASD plus Leertase, Klassische First Person Steuerung mit Laufen und Springen
* Benutzen
* Optional: Ducken

**Optional: Gamepad**


## 4. Document der gewünschten Ästhetik:

**3D Spiel, First Person**

**Look des Levels:**
* Wir befinden uns in dem Haus einer Familie 
nachts
* Durchschnittliche Möbel, nicht rustikal oder sehr modern, Familie normalverdienend
der Spieler wohnt hier, kein verlassenes Haus
unaufgeräumt
* Allgemein düster, vereinzelte Lichtinseln
* Tapeten mit Mustern, teilweise verschimmelt
* Vorherrschende Farben: Grünblau und Orange
* Familienbilder an der Wand 
* Stromausfall hüllt später ganze Wohnung in Dunkelheit, Beleuchtung durch Taschenlampe

**Optische Filter:**
* leichtes Rauschen/schmutziger Film Effekt (subtil)
* Taschenlampe
* Optische Verzerrungen (Brennweitenveränderung suggeriert Schwindelgefühl, Vertigo-Effekt beim Durchlaufen des Gangs)


## 5. Anhang:
![Flur](https://drive.google.com/open?id=1JaOfKpfQMPzBiSUqTScswBbRMKHUky5qNR6PJKLwu60&authuser=0)