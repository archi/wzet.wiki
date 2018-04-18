# Allgemein
Wir planen einen Hackathon um das Tool zu verbessern.

## Datum

**Vorläufiges Datum: 15 und 16. Juni**

Es wird wahrscheinlich nicht jeder non-stop können (es wurden bereits Geburtstage angekündigt), aber ich denke, man muss ja nicht 48h ohne Pause am Tool arbeiten.
Das Datum ist diskutabel, bei mir klappen die Wochenenden im Juni alle etwa gleich gut.

## Teilnehmer

Hackathon Teilnehmer müssen sich mental darauf vorbereiten, evtl anderer Leute Vorschläge implementieren zu müssen - wer also keine Ideen hat, aber programmieren will, ist auch gerne gesehen.

Es kommen:

1. @archi: Sollte als principal maintainer da sein ;)
1. Go: Hatte die Idee
1. bd: Hat zumindest noch nicht laut widersprochen

Wären wohl nicht verkehrt:

1. @triqueon
1. @wherget
1. @12erCodebohrer

# Brainstorming

Wir sollten hier Features sammeln, die man noch zusätzlich einbauen könnte.
Dazu darf gerne jeder einfach eine eigene Liste anlegen; doppeltes/widersprüchliches/... ist okay.

**Dieses wiki ist ein git! Wer es nicht klonen möchte und für jede Änderung einen machen möchte, der kann mich aber auch einfach anmailen*

## archi
1. Umbau der DB auf ERM
1. Die UI sollte auch anzeigen, wofür man als Teilnehmer eingetragen wurde
1. Rollback von Einträgen
1. Dispute Funktion, falls mal jemand nicht da war (resolve via vote?)
1. Jemand hatte mal vorgeschlagen, dass man auch Rezept-Link(s) setzen können könnte
1. Nutzer "ghosten"

## Go
1. Möglichkeit, für den eigenen Account festzulegen "default da", "default nicht da", "no default", ggf. sogar mit +X, also "default da mit +1" für z.B. Pascal
2. Zwei rollierende Datensätze für letztes und nächstes Essen mit der Möglichkeit, für jede Person festzulegen "da", "nicht da", "noch unklar", mit +X
3. Rollieren am Donnerstag gegen 22 Uhr, d.h. impliziter "Drop" der ehemals letzten (jetzt vorletzten) Woche, kopieren der aktuellen Daten über die der letzten Woche ("Shift"), übernahme der Defaults aus 1 für das nächste Essen ("Init")
4. Möglichkeit, festzulegen, wer einkaufen fährt bzw. wer bezahlt. Nervmails an nur diese Person ab Freitag abends, bis Einkauf von letzter Woche eingetragen wird.
5. Übernahme des jeweils aktuellen Stands für das nächste Essen gemäß Punkt 2 in die bestehenden Reminder-Mails
6. Übernahme des aktuellen Stands für das letzte Essen gemäß Punkt 2 als Vorkonfig beim Eintragen des Einkaufs. Dadurch "Crowdsourcing", weniger Arbeit für den Eintragenden.
7. In Reminder-Mails passende links zu "hier kannst du dich eintragen"
8. Bzgl. Archis Punkt zu Rezepten: Evtl. ein Rezept-Dump-Place für Dinge, die wir neu probiert haben und die sich als lecker erwiesen haben. Prio low. Weil macht doch kaum jemand, selbst wenn es den Platz dann mal geben sollte.