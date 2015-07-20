# Game Design Document
Inga Brehm, Benjamin Eder, Jens Fakesch, Christian Guerrero,  
Xaver Loeffelholz, Mai-Anh Nguyen, Bianka Roppelt 

Fertiges Spiel hier runterladen: https://drive.google.com/folderview?id=0BwwfW9jwaaXrRWdYODdoQTA2TzQ&usp=sharing#list

Musik: Dominik Aschenbrenner

## 1. Game Design Overview:

**Spielidee:** First Person Horror Adventure Game mit treibender Rahmenhandlung, die zu einem festgelegten Ende führt.

**Key Features:** Mit Hilfe von Eyetracking werden Ereignisse ausgelöst, beziehungsweise Interaktionen ermöglicht, je nachdem wohin der Spieler blickt. In manchen Situationen hilft es ihm zu überleben. (Schließt der Spieler die Augen bei feindlicher Annäherung eine Zeit lang, verschwindet der Feind)

**Genre:** First Person Horror Adventure
Zielgruppe: 16+, Interesse an Horror (Film, Spiel, Literatur)

## 2. Detailed Design Document:

**Kernmechanik:**
* _Kernmechanik_: Laufen (sich fortbewegen)
* _Abgeleitete Sekundäre Mechanik_: Erkunden
* _Fortschritt im Spiel_: Überleben
* _Kontext des Spiels_: Story aufdecken

**Game Mechanics:**
* _Space_: Zweistöckiges Haus mit begehbaren verbundenen Räumen, die nacheinander erkundet werden können. Haus kann nicht verlassen werden. 

![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/AufbauLevel.png)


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
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/StoryDiagramm.jpg)

**Story:**

Man spielt eine Frau, die nachts in ihrem Schlafzimmer aufwacht. Als Einführung weißer Text auf Schwarz: 
“I woke up that night and my husband was gone. I did not know why. I was angry that he suddenly left me alone… I was scared.”
Im Schlafzimmer sieht man sich um, neben dem Bett liegt ihr Handy das blinkt. Man kann darauf zugehen und es benutzen, eine Nachricht von ihm wird eingeblendet.
“I had to get out a bit, this place is driving me crazy.”
Man sieht sich etwas im Schlafzimmer um. Hier wird dem Spieler erklärt, wie er das Monster verschwinden lassen kann. Eine Spinne seilt sich von der Decke ab, der Spieler soll seine Augen schließen. Wenn er sie lang genug geschlossen hält, ist die Spinne verschwunden.

Wenn der Spieler den Flur betritt, sieht er eine Puppe vor dem Badezimmer stehen und kann ihr folgen. Dabei entdeckt er kleine Hinweise. Er fängt dadurch an die Wohnung zu erkunden. Dabei entdeckt er auch, dass es ein verschlossenes Zimmer gibt. Die Hinweise führen ihn zu dem Schlüssel des verschlossenen Raumes. Während des Spielverlaufs begegnet ihm ein “Monster”, welches ihn töten kann. Der Spieler kann, wie zuvor gelernt, überleben indem er die Augen lang genug geschlossen hält.

Nachdem alle Hinweise gesammelt wurden, kann nun die bisher verschlossene Tür geöffnet werden. Beim Hineinkommen sieht man die Puppe am Fensterbrett, dahinter eine Stuhl, mit dem sie hochklettert. Hinter ihr sieht man die nächtliche Stadt. Die Puppe fällt aus dem Fenster und man hört ein Kindergeschrei. Man erkennt, dass man sich in einem Kinderzimmer befindet, das ehemalige Zimmer des Kindes. Die Tür schließt sich. Kurz Ruhe. Dann hört man draußen wie jemand/etwas nach oben kommt. Man hört wie es sich der Tür langsam nähert. Es hämmert an der Tür und die Tür wird von außen plötzlich aufgeschlagen und das Monster kommt wieder auf den Spieler zu. Der muss die Augen schließen und warten bis der Herzschlag langsamer wird. Dann hört man die Stimme des Ehemannes: “Relax, you're hallucinating! It's just me, everything is alright.” 

## 3. Technical Design Document:

### Interaktionsgeräte: 

**Eye-Tracker:**

Augen bewusst schließen im **Monster-Modus**:
* geöffnete Augen lassen das Monster immer näher kommen bis man stirbt
* geschlossene Augen verhindern ein “sterben” des Spielers und Monster entfernt sich wieder langsam bzw. ist nach einer gewissen Zeit verschwunden
* zu früh geöffnete Augen lösen aus, dass das Monster plötzlich vor einem steht und man stirbt
* Blickpunkt löst Skript aus (z.B. Blick in ein kleines Loch in der Wand, löst aus, dass eine Kakerlake rausläuft)
* Bildbewegungen/-manipulationen im Peripheriebereich des Blickes (z.B. Bilder an der Wand werden mit Fratzen ausgetauscht falls in der Peripherie, werden aber wieder normal wenn der Spieler direkt darauf blickt. Bildet sich der Spieler das nur ein?)
* Um mit Objekten bewusst interagieren zu können muss man sie ansehen und Interaktionstaste (linke Maustaste) drücken (Beispielsweise Tür öffnen)

**Maus:**
* Allgemeine Blickrichtung
* Falls kein Eyetracking vorhanden:
Bereich um Bildmittelpunkt für Interaktion und das Auslösen von Skripten verwenden
Links/Rechtsklick: Ersatz für Eyetracker zum Schließen und Öffnen der Augen (Rechte Maustaste ist für Augen öffnen/schließen, Linke Maustaste ist für Interaktion mit Gegenständen)

**Tastatur:**
* WASD plus Leertase, Klassische First Person Steuerung (Laufen und Springen deaktiviert, da diese Funktionen im Spiel unnötig sind)
* Benutzen

**Optional: Gamepad**


## 4. Document der gewünschten Ästhetik:

**3D Spiel, First Person**

**Look des Levels:**
* Wir befinden uns nachts in einem Familienhaus
* Durchschnittliche Möbel, nicht rustikal oder sehr modern, Familie normalverdienend, der Spieler wohnt hier, kein verlassenes Haus, unaufgeräumt
* Allgemein düster, vereinzelte Lichtinseln
* Tapeten mit Mustern, teilweise verschimmelt
* Vorherrschende Farben: Grünblau und Orange
* Familienbilder an der Wand 
* Stromausfall hüllt später ganze Wohnung in Dunkelheit, Beleuchtung durch Taschenlampe

**Optische Filter:**
* leichtes Rauschen/schmutziger Film Effekt (subtil)
* Taschenlampe

**Mood:**

* Flur:
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/FlurMood.jpg)

* Schlafzimmer:
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/BedroomMood.jpg)

* Kinderzimmer:
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/ChildroomMood.jpg)

* Bilder an Wänden:
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/PicturesMood.jpg)

* Monster:
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/Slenderman.jpg)
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/MamaMood.jpg)
![](https://github.com/LMUOGWSS2015/Gruppe1/blob/master/Project_Gruppe1/Screenshots/MonsterMood.jpg)