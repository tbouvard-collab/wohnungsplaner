# Wohnungsplaner

Eine Web-App, mit der man eine Wohnung plant: Grundriss laden, Massstab setzen, Wände und Räume erfassen und Möbel in echten Massen platzieren. Dazu gibt es eine 3D-Ansicht, einen Rundgang, ein Video, einen PDF-Plan 1:50 und eine Zügelliste.

Die App läuft im Browser auf Windows, Mac, iPhone, iPad und Android. Man braucht kein Konto und keine Anmeldung. **Alle Daten bleiben auf dem eigenen Gerät**, im Speicher des Browsers. Nichts wird an einen Server geschickt.

## Installieren

Öffne die Adresse der App, zum Beispiel `https://<benutzername>.github.io/wohnungsplaner/`.

| Gerät | So geht's |
|---|---|
| Windows / Mac (Chrome, Edge) | In der Adresszeile auf das Symbol «App installieren» klicken, oder im Menü ⋮ › «App installieren». |
| Mac (Safari) | Menü «Ablage» › «Zum Dock hinzufügen». |
| iPhone / iPad (Safari) | Teilen-Knopf › «Zum Home-Bildschirm». |
| Android (Chrome) | Menü ⋮ › «App installieren» oder «Zum Startbildschirm hinzufügen». |

Nach dem ersten Öffnen funktioniert die App auch ohne Internet.

## Erste Schritte

1. Die App startet mit einer **Beispielwohnung** samt eingerichteten Möbeln. Damit kann man alles ausprobieren.
2. **Eigene Wohnung:** Oben links in der Auswahl «Wohnung» auf «Neue Wohnung …» gehen. Dort Name, Grundriss (PDF oder Bild), Massstab und Raumhöhe angeben.
3. Danach führt ein grünes Band durch die Schritte:
   1. Massstab prüfen
   2. Wände zeichnen
   3. Räume benennen
   4. Einbauten setzen
   5. Möbel platzieren
4. **Inventar:** Hier stehen die eigenen Möbel, gemeinsam für alle Wohnungen. Pro Möbel gibt es einen Status: mitnehmen, verkaufen, entsorgen oder neu kaufen.
5. **Teilen & Export** (Menü oben rechts):
   - PDF-Plan 1:50
   - Bild
   - Zügelliste
   - Liste zum Kaufen und Verkaufen
   - Video vom Rundgang

## Bildqualität und externe Programme

- **Ansichten:** Oben links wählst du 2D, 3D oder «Rundgang ▾». Im Rundgang-Menü wählst du direkt den Raum, in dem du startest.
- **3D und Rundgang:** Unten links stellst du die «Tageszeit» ein (bis 23 Uhr, mit Nachtbeleuchtung). In 3D gibt es dort die «Wandhöhe», im Rundgang den «Sichtwinkel» (auch mit dem Mausrad). Damit die Sonne aus der richtigen Richtung kommt, trägst du unter «Wohnung › Grundriss einrichten» bei «Norden im Plan» ein, wo im Plan Norden liegt.
- **3D-Ansicht als Bild (PNG)** (unter «Teilen & Export»): speichert die aktuelle Ansicht als PNG in Full HD.
- **3D-Modell für Blender (GLB)** und **Blender-Skript** (unter «Teilen & Export › Für Profis»): Damit öffnest du die ganze Wohnung samt Kamerafahrt in [Blender](https://www.blender.org/) und renderst sie fotorealistisch mit Cycles. So geht's:
  1. Das Skript in Blender im Reiter «Scripting» öffnen.
  2. Im Skript den Pfad zur GLB-Datei eintragen.
  3. Das Skript ausführen.
  4. «Render Animation» starten.
- Die GLB-Datei lässt sich auch in **Twinmotion** oder **D5 Render** öffnen. Beide sind für Privatpersonen gratis.

## Daten sichern und übertragen

Die Daten liegen nur im Browser des jeweiligen Geräts. Löscht man die Browserdaten, sind sie weg. Deshalb:

- **Teilen & Export › «Sicherung speichern»** legt eine Datei `Wohnungsplaner_Sicherung_JJJJ_MM_TT.json` ab.
- **Teilen & Export › «Sicherung laden»** spielt sie wieder ein, auch auf einem anderen Gerät.

## Selbst veröffentlichen (GitHub Pages)

1. Alle Dateien dieses Ordners in ein GitHub-Repository legen.
2. Im Repository auf *Settings › Pages* gehen, unter *Source* «Deploy from a branch» wählen, dann Branch `main` und Ordner `/ (root)`.
3. Nach ein bis zwei Minuten ist die App unter `https://<benutzername>.github.io/<repository>/` erreichbar.

## Technik

- Eine einzige HTML-Datei, ohne Build-Schritt.
- 3D mit [three.js](https://threejs.org/), PDF-Grundrisse mit pdf.js, PDF-Export mit jsPDF. Alle drei werden von einem CDN geladen.
- `beispiel.json` enthält die Beispielwohnung, `sw.js` sorgt für den Offline-Betrieb.
