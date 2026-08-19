# Dein Gesicht auf einen MetaHuman — Schritt für Schritt

Diese Anleitung bringt dein echtes Mienenspiel per iPhone live auf eine
digitale Figur (MetaHuman) in Unreal Engine 5. Du brauchst **keine
Unreal-Vorkenntnisse**.

> ## ⚠️ Status: ENTWURF — noch nicht nachgebaut
>
> Diese Fassung ist aus Dokumentation und Erfahrungswerten geschrieben, aber
> **noch nicht Schritt für Schritt am realen Setup durchgeklickt**. Menüpfade
> ändern sich zwischen Unreal-Versionen. Alles mit **🔎** markierte ist beim
> ersten echten Durchlauf zu prüfen und zu korrigieren.
>
> **Zielversion:** Unreal Engine **5.6 oder neuer**. Die Schritte sind darauf
> geschrieben. **Getestet mit:** *(noch nichts — hier kommt die genaue
> Versionsnummer rein, sobald es einmal gelaufen ist)*

---

## Was du brauchst

| | Was | Anmerkung |
|---|---|---|
| 📱 | **iPhone mit Face ID** | iPhone X oder neuer. Die Tiefenkamera vorne ist der Punkt — ein älteres iPhone ohne Face ID geht **nicht**. iPad Pro mit Face ID geht auch. |
| 📲 | App **Live Link Face** | Kostenlos im App Store, von Epic Games. |
| 💻 | **Unreal Engine 5** | Kostenlos über den Epic Games Launcher. Rechner sollte halbwegs spieletauglich sein (dedizierte Grafikkarte). |
| 📶 | **Ein gemeinsames WLAN** | iPhone und Rechner müssen im **selben** Netz sein. Das ist die häufigste Fehlerquelle überhaupt. |
| ⏱️ | **~1 Stunde** | Beim ersten Mal. Der größte Teil davon ist Warten auf Downloads. |

---

## Teil 1 — Unreal-Projekt anlegen

1. **Epic Games Launcher** öffnen → Reiter **Unreal Engine** → **Library** →
   bei einer Engine-Version auf **Launch**.
2. Es öffnet sich der Projekt-Browser. Wähle **Games** → **Blank**
   (leeres Projekt).
3. Rechts bei den Einstellungen: **Blueprint** (nicht C++), Qualität und
   Starter Content sind egal.
4. Projektnamen vergeben, z. B. `LiveLinkFaceTest` → **Create**.
5. Warte, bis der Editor geladen hat. Du siehst eine leere 3D-Szene.

---

## Teil 2 — Die nötigen Plugins einschalten

Unreal kann Face-Tracking nicht ab Werk — drei Erweiterungen müssen an.

1. Oben im Menü: **Edit** → **Plugins**.
2. Ins Suchfeld `Live Link` tippen. Setze den Haken bei:
   - ✅ **Live Link**
3. Suchfeld leeren, `ARKit` tippen. Setze die Haken bei:
   - ✅ **Apple ARKit**
   - ✅ **Apple ARKit Face Support**
4. Suchfeld leeren, `MetaHuman` tippen und das **MetaHuman**-Plugin
   aktivieren. 🔎 *In 5.6 sind die MetaHuman-Werkzeuge Teil der Engine —
   genaue Plugin-Bezeichnung beim Durchlauf festhalten.*
5. Unreal fragt nach einem **Neustart** (Restart Now) → bestätigen.

> Ist ein Haken schon gesetzt, ist das Plugin bereits aktiv — einfach so
> lassen. *Live Link* ist in 5.6 häufig ab Werk an.

---

## Teil 3 — Einen MetaHuman ins Projekt holen

Ein MetaHuman ist eine fertige, realistisch aussehende digitale Person. Du
musst keine bauen — es gibt fertige zum Herunterladen.

> 🔎 **Achtung, hier ist die meiste veraltete Anleitung im Umlauf.** Ältere
> Tutorials schicken dich über *Quixel Bridge* — dieser Weg ist für
> MetaHumans überholt. Ab 5.6 gilt: fertige MetaHumans kommen über **Fab**,
> und die Engine bringt eigene MetaHuman-Werkzeuge mit. Beim echten Durchlauf
> den tatsächlich funktionierenden Klickpfad hier festschreiben.

**Empfehlung fürs Experiment:** Nimm einen **fertigen Preset-MetaHuman**.
Selbst gestalten macht Spaß, kostet aber eine Stunde und ändert am Ergebnis
nichts — das Face-Rig ist bei allen MetaHumans identisch aufgebaut.

1. Einen fertigen MetaHuman auswählen (über **Fab** bzw. die
   MetaHuman-Werkzeuge in der Engine).
2. Qualitätsstufe herunterladen: **Medium** reicht völlig. Höhere Stufen
   kosten nur Download-Zeit und Rechenleistung.
3. **In das offene Projekt importieren.**
4. Danach liegt im **Content Drawer** (unten links) ein Ordner
   `MetaHumans` → darin ein Ordner mit dem Namen deiner Figur.

**Figur in die Szene setzen:** Im Content Drawer in den Ordner deiner Figur
gehen, die Datei **`BP_<Name>`** finden und mit der Maus in die 3D-Szene
ziehen. Jetzt steht die Person in deiner Welt.

---

## Teil 4 — iPhone und Rechner verbinden

### 4a — IP-Adresse des Rechners herausfinden

Das iPhone muss wissen, wohin es senden soll.

- **Windows:** Startmenü → `cmd` eingeben → im schwarzen Fenster `ipconfig`
  eingeben, Enter. Suche die Zeile **IPv4-Adresse**, z. B. `192.168.1.42`.
- **Mac:** Systemeinstellungen → **Netzwerk** → WLAN → **Details**. Dort steht
  die **IP-Adresse**.

Notiere dir die vier Zahlenblöcke.

### 4b — App auf dem iPhone einrichten

1. **Live Link Face** öffnen. Beim ersten Start Kamerazugriff **erlauben**.
2. Oben links auf das **Zahnrad** (Einstellungen).
3. **Live Link** antippen → **Add Target** (Ziel hinzufügen).
4. Die IP-Adresse aus Schritt 4a eintippen → bestätigen.
5. Zurück zur Hauptansicht. Halte dein Gesicht in die Kamera — du solltest
   sehen, dass die App dein Gesicht erkennt.

> 🔎 Die App kennt mehrere Betriebsarten (u. a. *ARKit* und
> *MetaHuman Animator*). Für die Live-Übertragung ist der **ARKit-Modus** der
> richtige. Genaue Bezeichnung und Fundort beim Durchlauf festhalten.

### 4c — Signal in Unreal empfangen

1. In Unreal im Menü: **Window** → **Virtual Production** → **Live Link**.
2. Es öffnet sich ein Fenster. Klicke oben auf **+ Source** → **Message Bus
   Source**.
3. Dein iPhone sollte in der Liste auftauchen (meist mit dem Gerätenamen).
   Anklicken.
4. Im Live-Link-Fenster erscheint jetzt eine Zeile mit deinem iPhone und
   einem **grünen Punkt**.

**🟢 Grüner Punkt = die Verbindung steht.** Das ist der wichtigste
Zwischenstand der ganzen Anleitung. Kein grüner Punkt? → Troubleshooting unten.

---

## Teil 5 — Das Signal auf das Gesicht legen

Jetzt kommen die Daten zwar an, aber die Figur weiß noch nichts davon.

1. Klicke deinen MetaHuman in der Szene an (oder rechts im **Outliner**).
2. Rechts erscheint das **Details**-Panel. Tippe oben in dessen Suchfeld
   `Live Link`.
3. Setze als **Live Link Subject Name** dein iPhone aus der Auswahlliste.

> 🔎 Der genaue Name des Feldes und ob zusätzlich ein Haken (z. B.
> „Use ARKit Face" o. ä.) nötig ist, variiert je nach MetaHuman-Version.
> Sollte im Details-Panel nichts Passendes auftauchen, führt der zweite Weg
> über den Gesichts-Animations-Blueprint (`Face_AnimBP`) und dessen
> *Live Link Pose*-Knoten. Beim Durchlauf klären und **einen** verlässlichen
> Weg hier dokumentieren.

---

## Teil 6 — Ausprobieren

1. Oben auf **Play** (▶) klicken.
2. Schau in die iPhone-Kamera und zieh Grimassen: Mund auf, Augenbrauen hoch,
   blinzeln.
3. Der MetaHuman macht es dir nach.

**Geschafft.** 🎉

Zum Beenden **Esc** drücken.

---

## Troubleshooting

### Kein grüner Punkt / iPhone erscheint nicht in Unreal

Der Reihe nach abarbeiten — meist ist es einer der ersten drei Punkte:

1. **Selbes WLAN?** Häufigster Fehler. Das iPhone hängt gern noch im
   Gäste-WLAN oder im Mobilfunknetz. Am iPhone Mobilfunk kurz ausschalten.
2. **IP-Adresse richtig abgetippt?** Und: Die IP kann sich ändern, wenn der
   Rechner neu startet. Dann in der App neu eintragen.
3. **Firewall.** Windows blockiert Unreal standardmäßig. Beim ersten Start
   sollte ein Dialog erscheinen → **Zugriff zulassen**, Haken bei **Private
   Netzwerke**. Wurde der Dialog weggeklickt: Windows-Firewall-Einstellungen →
   *App durch die Firewall kommunizieren lassen* → `UnrealEditor` suchen und
   für private Netze freigeben.
   🔎 Ports beim Durchlauf verifizieren und hier ergänzen.
4. **Gäste-/Firmen-WLAN?** Viele Netze verbieten, dass Geräte sich
   gegenseitig sehen (Client-Isolation). Gegentest: Handy-Hotspot aufmachen,
   Rechner und iPhone beide dort hinein.

### Verbindung steht (grüner Punkt), aber die Figur bewegt sich nicht

- Sitzt der **Live Link Subject Name** an der Figur? (Teil 5)
- Sendet die App gerade wirklich? Das Gesicht muss im Kamerabild erkannt sein.
- Läuft der **Play**-Modus? (Teil 6)

### Bewegung ruckelt oder hängt hinterher

- WLAN-Qualität. Näher an den Router, 5-GHz-Netz bevorzugen.
- Andere große Downloads pausieren.
- Ist die Grafikqualität sehr hoch eingestellt, kann auch der Rechner bremsen.

---

## Kleines Glossar

| Begriff | Bedeutung |
|---|---|
| **Blendshape** | Ein einzelner Gesichtsausdruck als Regler von 0 bis 1, z. B. „linkes Auge zu". ARKit liefert 52 davon. |
| **ARKit** | Apples Technik zur Gesichtserkennung über die Tiefenkamera. |
| **Live Link** | Unreals Empfangssystem für Bewegungsdaten von außen — in Echtzeit. |
| **MetaHuman** | Fertige, sehr realistische digitale Person von Epic Games. |
| **Blueprint (BP)** | Unreals Baukasten. `BP_<Name>` ist das zusammengesetzte Objekt deiner Figur. |
| **Content Drawer** | Die Dateiablage des Projekts, unten links im Editor. |
| **Outliner** | Liste aller Objekte in der aktuellen Szene, rechts oben. |
