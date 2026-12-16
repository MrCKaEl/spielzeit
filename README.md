# Spielzeit

Kleine Spiele für Vertretungsstunden am iPad.

Zu zweit: Mühle, Dame, Viererreihe, Punkte und Kästchen, Reaktionsduell, Zauberschach (3D, auch gegen die KI; von einem Kollegen, Online-Modus entfernt).
Allein: Schach lernen (Grundkurs mit 11, Aufbaukurs mit 10 Lektionen), Denksport (7 Rätselarten), Abseitsfalle (Jump’n’Run), Blockpuzzle, Sudoku, Schiebepuzzle, Bio-Memory (auch zu zweit).
Online an zwei iPads: Viererreihe, Mühle, Dame (Beitritt per QR-Code), Schiffe versenken (auch gegen den Computer).
Gruppe und Teams: „Raus mit dir!“ (2 bis 4), Begriffe raten (2 Teams, eigene Wortlisten), Versteck in der Zelle (ganze Klasse, 3D-Zellverbund; Fachinhalt in `zelle-daten.js`, Welt in `zelle-welt.js`; über Supabase gehen nur Beitritt, Verstecke und Suchversuche).

Reine HTML-Seiten ohne Anmeldung und ohne Erhebung personenbezogener Daten.
Nichts wird von außen nachgeladen. Die Online-Spiele schicken nur Spielzüge über Supabase Realtime (Region Frankfurt, ohne Datenbanktabellen, ohne Login); Zugang in `supabase-config.js`, Verbindung in `netz.js` und `duell.js`. Spielstände und eigene Wortlisten bleiben nur lokal im Browser des Geräts.
Die Schrift Rubik ist lokal eingebunden (SIL Open Font License).
`spiel.css` und `spiel.js` sind der gemeinsame Rahmen der neueren Spiele.
`chess.js` (BSD-Lizenz, Jeff Hlywa) prüft die Schachregeln, Three.js r128 (MIT, `three.min.js`) zeichnet die 3D-Szenen in Zauberschach und Denksport.
Startseite: Knopf „QR-Code zeigen“ blendet einen großen QR-Code zur Seite ein (zum Beamen). `qrcode.js` (qrcode-generator, MIT) erzeugt ihn lokal, `supabase.js` ist supabase-js (MIT).
