# Dein Gesicht auf einen MetaHuman — Schritt für Schritt

Diese Anleitung bringt dein echtes Mienenspiel per iPhone live auf eine
digitale Figur (MetaHuman) in Unreal Engine. Du brauchst **keine
Unreal-Vorkenntnisse**.

> ## Status: für UE 5.8 geschrieben, noch nicht durchgeklickt
>
> **Zielversion: Unreal Engine 5.8.** Die Schritte stammen aus Epics offizieller
> 5.8-Dokumentation, sind aber **noch nicht am realen Setup nachgeklickt**.
> Alles mit **🔎** markierte ist beim ersten Durchlauf zu prüfen.
>
> **Getestet mit:** *(noch nichts — hier kommt die genaue Versionsnummer rein,
> sobald es einmal gelaufen ist)*
>
> ⚠️ **Wichtig, falls du parallel YouTube-Tutorials schaust:** In 5.8 läuft das
> deutlich einfacher als in älteren Versionen. Ältere Tutorials lassen dich die
> IP-Adresse des Rechners abtippen und eine *Message Bus Source* anlegen —
> **beides brauchst du hier nicht mehr.** Details in Teil 4.

---

## Was du brauchst

| | Was | Anmerkung |
|---|---|---|
| 📱 | **iPhone mit Face ID** | iPhone X oder neuer. Die Tiefenkamera vorne ist der Punkt — ein älteres iPhone ohne Face ID geht **nicht**. iPad Pro mit Face ID geht auch. Seit 5.8 wird übrigens auch Android unterstützt. |
| 📲 | App **Live Link Face**, Version **1.5.0 oder neuer** | Kostenlos im App Store, von Epic Games. Die Version ist wichtig — ältere können den 5.8-Weg nicht. |
| 💻 | **Unreal Engine 5.8** | Kostenlos über den Epic Games Launcher. Rechner sollte halbwegs spieletauglich sein (dedizierte Grafikkarte). |
| 📶 | **Ein gemeinsames WLAN** | iPhone und Rechner müssen im **selben** Netz sein. Das ist die häufigste Fehlerquelle überhaupt. |
| ⏱️ | **~1 Stunde** | Beim ersten Mal. Der größte Teil davon ist Warten auf Downloads. |

---

## Teil 1 — Unreal-Projekt anlegen

1. **Epic Games Launcher** öffnen → Reiter **Unreal Engine** → **Library** →
   bei Version **5.8** auf **Launch**.
2. Es öffnet sich der Projekt-Browser. Wähle **Games** → **Blank**
   (leeres Projekt).
3. Rechts bei den Einstellungen: **Blueprint** (nicht C++), Qualität und
   Starter Content sind egal.
4. Projektnamen vergeben, z. B. `LiveLinkFaceTest` → **Create**.
5. Warte, bis der Editor geladen hat. Du siehst eine leere 3D-Szene.

---

## Teil 2 — Die nötigen Plugins einschalten

Unreal kann Face-Tracking nicht ab Werk — mehrere Erweiterungen müssen an.

1. Oben im Menü: **Edit** → **Plugins**.
2. Suche nacheinander nach diesen Namen und setze jeweils den Haken:
   - ✅ **Live Link**
   - ✅ **Live Link Control Rig**
   - ✅ **Apple ARKit**
   - ✅ **Apple ARKit Face Support**
   - ✅ **MetaHuman** 🔎 *(exakte Bezeichnung in der 5.8-Plugin-Liste beim
     Durchlauf festhalten)*
3. Unreal fragt nach einem **Neustart** (Restart Now) → bestätigen.

> Ist ein Haken schon gesetzt, ist das Plugin bereits aktiv — einfach so
> lassen. Einige davon sind in 5.8 ab Werk an.

> **Nur falls du später Aufnahmen vom iPhone importieren willst:** Dafür gibt
> es zusätzlich das Plugin **LiveLinkFaceImporter**. Für unser Echtzeit-Ziel
> brauchst du es **nicht**.

---

## Teil 3 — Einen MetaHuman ins Projekt holen

Ein MetaHuman ist eine fertige, realistisch aussehende digitale Person. Du
musst keine bauen — es gibt fertige zum Herunterladen.

> 🔎 **Achtung, hier ist die meiste veraltete Anleitung im Umlauf.** Ältere
> Tutorials schicken dich über *Quixel Bridge* — dieser Weg ist für
> MetaHumans überholt. In 5.8 kommen MetaHumans über **Fab** bzw. über die
> **MetaHuman-Werkzeuge in der Engine** (MetaHuman Creator ist inzwischen Teil
> von Unreal). Beim echten Durchlauf den funktionierenden Klickpfad hier
> festschreiben.

**Empfehlung fürs Experiment:** Nimm einen **fertigen Preset-MetaHuman**.
Selbst gestalten macht Spaß, kostet aber eine Stunde und ändert am Ergebnis
nichts — das Face-Rig ist bei allen MetaHumans identisch aufgebaut.

1. Einen fertigen MetaHuman auswählen.
2. Qualitätsstufe herunterladen: **Medium** reicht völlig. Höhere Stufen
   kosten nur Download-Zeit und Rechenleistung.
3. **In das offene Projekt importieren.**
4. Danach liegt im **Content Drawer** (unten links) ein Ordner
   `MetaHumans` → darin ein Ordner mit dem Namen deiner Figur.

**Figur in die Szene setzen:** Im Content Drawer in den Ordner deiner Figur
gehen, die Datei **`BP_<Name>`** finden und mit der Maus in die 3D-Szene
ziehen. Jetzt steht die Person in deiner Welt.

---

## Teil 4 — iPhone und Unreal verbinden

> **Gute Nachricht:** Du musst **keine IP-Adresse abtippen**. In 5.8 sucht
> Unreal das iPhone selbst im Netzwerk. Du wählst es nur noch aus einer Liste.

### 4a — App auf dem iPhone einrichten

1. **Live Link Face** installieren (Version **1.5.0+**) und öffnen.
2. **EULA akzeptieren.** Danach fragt die App nach Berechtigungen — **alle drei
   erlauben**:
   - **Kamera**
   - **Mikrofon**
   - **Lokales Netzwerk** ← die wird gern übersehen und ist genau die, ohne die
     Unreal dein iPhone später nicht findet.
3. In den **Einstellungen** der App:
   - **Capture Mode** auf **MetaHuman Animator** stellen.
   - **Realtime Animation** **einschalten**. Erst dadurch erzeugt die App
     laufend Animationsdaten und sendet sie.

> **Warum dieser Modus?** In 5.8 rechnet das iPhone die Gesichtsanimation
> selbst aus und schickt fertige Animationsdaten an Unreal — nicht bloß rohe
> Messwerte. Das ist der Grund, warum so wenig Einrichtung nötig ist.

4. Halte dein Gesicht in die Kamera — die App sollte es erkennen.

### 4b — Quelle in Unreal hinzufügen

1. In Unreal im Menü: **Window** → **Virtual Production** → **Live Link**.
2. Im Live-Link-Fenster oben auf **Add Source** klicken → **Live Link Face**
   auswählen.
3. Klicke die neu entstandene Quelle an. Rechts erscheinen ihre
   **Einstellungen**.
4. Im Abschnitt **Server** dein iPhone unter **Mobile Device** auswählen.
   → **Host** und **Port** füllen sich **automatisch**.
5. Vergib einen **Subject Name** (Name des Datenstroms), z. B. `iPhoneFace`.
   **Merk ihn dir — du brauchst ihn in Teil 5.**
6. Auf **Connect** klicken.

**Jetzt läuft der Datenstrom** und im Live-Link-Fenster steht dein Subject.

Kein iPhone in der Liste? → Troubleshooting unten.

---

## Teil 5 — Das Signal auf das Gesicht legen

Die Daten kommen an, aber die Figur weiß noch nichts davon. Du verbindest jetzt
den **Subject Name** aus Teil 4 mit deinem MetaHuman.

1. Klicke deinen MetaHuman in der Szene an (oder rechts im **Outliner**).
2. Rechts erscheint das **Details**-Panel. Tippe oben in dessen Suchfeld
   `Live Link`.
3. Setze als **Live Link Subject Name** den Namen aus Teil 4 (`iPhoneFace`).

> 🔎 Genaue Feldbezeichnung und ob zusätzlich ein Haken nötig ist, beim
> Durchlauf festhalten. Sollte im Details-Panel nichts Passendes auftauchen,
> führt der zweite Weg über den Gesichts-Animations-Blueprint (`Face_AnimBP`)
> und dessen *Live Link Pose*-Knoten. **Einen** verlässlichen Weg
> dokumentieren.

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

### Unreal findet das iPhone nicht (keine Auswahl unter *Mobile Device*)

Der Reihe nach abarbeiten — meist ist es einer der ersten drei Punkte:

1. **Berechtigung „Lokales Netzwerk" erteilt?** Der häufigste Fehler in 5.8.
   Ohne sie darf die App sich im Netz nicht zeigen. Prüfen unter:
   iPhone **Einstellungen** → **Live Link Face** → **Lokales Netzwerk** muss an
   sein. War sie aus: App **komplett schließen und neu starten**.
2. **Selbes WLAN?** Das iPhone hängt gern noch im Gäste-WLAN oder im
   Mobilfunknetz. Am iPhone Mobilfunk kurz ausschalten.
3. **Läuft die App im Vordergrund** und ist **Realtime Animation** an?
4. **Firewall.** Windows blockiert Unreal standardmäßig. Beim ersten Start
   sollte ein Dialog erscheinen → **Zugriff zulassen**, Haken bei **Private
   Netzwerke**. Wurde der Dialog weggeklickt: Windows-Firewall-Einstellungen →
   *App durch die Firewall kommunizieren lassen* → `UnrealEditor` suchen und
   für private Netze freigeben.
5. **Gäste-/Firmen-WLAN?** Viele Netze verbieten, dass Geräte sich
   gegenseitig sehen (Client-Isolation). Gegentest: Handy-Hotspot aufmachen,
   Rechner und iPhone beide dort hinein.
6. **App-Version zu alt?** Muss **1.5.0 oder neuer** sein.

### Verbindung steht, aber die Figur bewegt sich nicht

- Stimmt der **Subject Name** an der Figur exakt mit dem aus Teil 4 überein?
  (Groß-/Kleinschreibung!)
- Wurde in Teil 4b auf **Connect** geklickt?
- Ist das Gesicht im Kamerabild der App erkannt?
- Läuft der **Play**-Modus? (Teil 6)

### Bewegung ruckelt oder hängt hinterher

- WLAN-Qualität. Näher an den Router, 5-GHz-Netz bevorzugen.
- Andere große Downloads pausieren.
- Ist die Grafikqualität sehr hoch eingestellt, kann auch der Rechner bremsen.

---

## Kleines Glossar

| Begriff | Bedeutung |
|---|---|
| **Live Link** | Unreals Empfangssystem für Bewegungsdaten von außen — in Echtzeit. |
| **Subject / Subject Name** | Ein benannter Datenstrom in Live Link. Über diesen Namen findet die Figur „ihre" Daten. |
| **Capture Mode** | Betriebsart der iPhone-App. *MetaHuman Animator* = das iPhone rechnet die Animation selbst. |
| **MetaHuman** | Fertige, sehr realistische digitale Person von Epic Games. |
| **Blendshape** | Ein einzelner Gesichtsausdruck als Regler von 0 bis 1, z. B. „linkes Auge zu". |
| **ARKit** | Apples Technik zur Gesichtserkennung über die Tiefenkamera. |
| **Blueprint (BP)** | Unreals Baukasten. `BP_<Name>` ist das zusammengesetzte Objekt deiner Figur. |
| **Content Drawer** | Die Dateiablage des Projekts, unten links im Editor. |
| **Outliner** | Liste aller Objekte in der aktuellen Szene, rechts oben. |

---

## Quellen

- [Using a Live Link Face Source — MetaHuman Documentation](https://dev.epicgames.com/documentation/metahuman/using-a-live-link-face-source)
- [Installing Live Link Face on iOS — MetaHuman Documentation](https://dev.epicgames.com/documentation/metahuman/installing-live-link-face-on-ios)
- [Live Link Face Application for MetaHuman Animator in Unreal Engine](https://dev.epicgames.com/documentation/metahuman/live-link-face-app)
- [MetaHuman 5.8 Release Notes in Unreal Engine](https://dev.epicgames.com/documentation/metahuman/metahuman-5-8-release-notes-in-unreal-engine)
- [Unreal Engine 5.8 ist da — Übersicht](https://www.unrealengine.com/news/unreal-engine-5-8-is-now-available)
