# LiveLink Face — Use-Case-Experiment

Experiment mit **Unreal Engine** (Epic Games) und **Live Link Face** (iOS-App zur
ARKit-basierten Gesichts-Mocap): Echtzeit-Übertragung von Face-Tracking-Daten
(Blendshapes) von einem iPhone auf ein digitales Gesicht / einen MetaHuman in
Unreal.

> Status: **Gescoped, Umsetzung offen.** Die Anleitung in `docs/anleitung.md` ist
> bisher ein **Entwurf** und noch nicht am realen Setup verifiziert.

## Ziel

Das Experiment hat **zwei gleichwertige Ergebnisse**:

### 1. Das Experiment selbst — eigenes Gesicht auf einen MetaHuman

Face-Capture per **Live Link Face** (iPhone) **in Echtzeit** auf einen
**MetaHuman** in Unreal Engine 5 übertragen. Bewegt sich mein Gesicht, bewegt
sich der MetaHuman synchron mit.

- **Zielobjekt:** MetaHuman (kein eigenes Rig — der fertige MetaHuman-Face-Rig
  ist bereits auf die ARKit-Blendshapes ausgelegt, das hält den Aufbau schlank)
- **Modus:** **Echtzeit** ist das Kernziel. Aufnahme über den *Take Recorder*
  ist optionale Kür, kein Teil des Erfolgskriteriums.
- **Charakter:** **Demo/Lernexperiment** — es geht um „läuft und ist
  verstanden", nicht um Produktionsqualität (kein Kalibrierungs-Tuning, kein
  Retargeting-Feinschliff, keine Performance-Optimierung).

**Erfolgskriterium:** MetaHuman im Play-in-Editor folgt sichtbar und ohne
spürbare Verzögerung meiner Mimik (Mund, Augenbrauen, Blinzeln).

### 2. Die Anleitung — nachvollziehbar für andere

Eine **maximal einfache** Schritt-für-Schritt-Anleitung, mit der jemand das
Experiment nachbauen kann → **`docs/anleitung.md`**

Anspruch an die Anleitung:

- **Keine Unreal-Vorkenntnisse vorausgesetzt.** Jeder Klick wird benannt, statt
  „im Live-Link-Panel die Source hinzufügen" heißt es, wo dieses Panel liegt.
- **Kein übersprungener Schritt** — auch Selbstverständliches wie „beide Geräte
  ins selbe WLAN" steht drin.
- **Fehlerteufel dokumentiert:** Was schiefging und wie es zu lösen war, kommt
  in den Troubleshooting-Abschnitt. Genau das ist der Mehrwert gegenüber der
  offiziellen Doku.
- **Ehrlich versioniert:** Getestet mit *einer* konkreten UE-Version, und die
  steht dabei.

Die Anleitung wird **während** des Experiments geschrieben, nicht danach aus
dem Gedächtnis rekonstruiert.

## Nicht-Ziele (bewusst ausgeklammert)

- Body-/Hand-Tracking, Audio/Lipsync aus Ton, mehrere Darsteller gleichzeitig
- Eigenes Character-Rig oder Retargeting auf Nicht-MetaHumans
- Rendern/Export eines fertigen Films, Streaming-Setup, Produktions-Pipeline

## Voraussetzungen

- **iPhone/iPad mit TrueDepth-Kamera** (Face ID) + App **Live Link Face** (App Store, kostenlos)
- **Unreal Engine 5.x** mit den Plugins **Live Link** und **Apple ARKit Face Support**
- iPhone und Rechner im **selben Netzwerk** (Live Link Face sendet per Netzwerk an Unreals Live-Link-IP)
- Optional: **MetaHuman** (via Quixel Bridge / MetaHuman-Plugin) als Zielgesicht

## Grober Ablauf (Überblick — Details in `docs/anleitung.md`)

1. In Unreal die Plugins *Live Link* und *Apple ARKit Face Support* aktivieren.
2. Rechner-IP ermitteln, in der Live-Link-Face-App als Ziel (Target) eintragen.
3. In Unreal *Live Link* öffnen → Source *Apple AR Kit Face* hinzufügen → iPhone-Subject erscheint.
4. Subject auf den Face-Anim-Blueprint des MetaHuman/Rigs mappen.
5. Play/PIE: Gesicht bewegt sich in Echtzeit. Optional Aufnahme über *Take Recorder*.

## Struktur

| Pfad | Inhalt |
|---|---|
| `docs/anleitung.md` | **Ergebnis 2** — die Schritt-für-Schritt-Anleitung zum Nachbauen |
| `docs/notes.md` | Arbeitsnotizen, Entscheidungen, Beobachtungen während des Versuchs |
| `unreal/` | Unreal-Projekt (nur Quelle: `Config/`, `Content/`, `Source/`, `.uproject`) |

## Lizenz / Hinweis

Privates Experiment. Unreal Engine, Live Link Face und MetaHuman sind Produkte
von Epic Games; hier nur genutzt, nicht enthalten.
