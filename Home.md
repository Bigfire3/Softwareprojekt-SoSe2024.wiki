## Zielstellung

Erstellung einer Tutorial-Scene für das in Unity entwickelte Videospiel "Swipe":
Das Handyspiel Swipe ist ein 2D-Spiel, in welchem ein Spieler um Hindernisse herum steuern muss. Da die Spielmechanik bei erstmaligen öffenen nicth direkt offensichtlich ist, wollen wir eine kurze Spielanleitung planen, implemtieren und testen. Diese soll nur bei erstmaligen Öffnen der App erscheinen und dem Spieler interaktiv die Funktionen des Spiels erklären. Dabei werden kurze Aufgaben in einem Textfeld gestellt sowie eine kleine Animation angezeigt. Ein Script wartet auf die korrekte Ausführung der Aufgabe durch den Spieler. Bei Fehlversuchen muss die aktuelle Aufgabe wiederholt werden.

## Ablauf

- Konzept erstellen, d.h. konkrete Aufgaben gestalten
- Sprite/Grafik und kurze Animation erstellen
- Script schreiben, welches den Spieler durch das Tutorial leitet (kleine State Machine)
- im Simulator und auf einem physischen Endgerät testen

Die Version bei Projektstart kann hier für [Android](https://play.google.com/store/apps/details?id=com.NoNameCompany.DragBall&hl=de) und für [iOS](https://apps.apple.com/de/app/dragball-drag-game/id6450950742) heruntergeladen werden.


Dieses Repository entsteht im Rahmen der Veranstaltung "Softwareentwicklung" im Sommersemester 2024 an der TU Bergakademie Freiberg und wird bearbeitet von Fabian Zänker (ROB) und Noah Steiner (ROB).
