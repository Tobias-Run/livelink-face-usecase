# LiveLink Face — Use-Case-Experiment

Experiment mit **Unreal Engine** (Epic Games) und **Live Link Face** (iOS-App zur
ARKit-basierten Gesichts-Mocap): Echtzeit-Übertragung von Face-Tracking-Daten
(Blendshapes) von einem iPhone auf ein digitales Gesicht / einen MetaHuman in
Unreal.

> Status: **Setup / noch nicht gescoped.** Dieses Repo startet als Merker und
> Gerüst; konkretes Ziel und Umfang werden hier fortgeschrieben.

## Ziel (offen — bitte präzisieren)

- Konkreter Use Case: Demo · Prototyp · Produktion?
- Zielobjekt: MetaHuman oder eigenes Rig?
- Live (Echtzeit) und/oder Aufnahme (Take Recorder)?

## Voraussetzungen

- **iPhone/iPad mit TrueDepth-Kamera** (Face ID) + App **Live Link Face** (App Store, kostenlos)
- **Unreal Engine 5.x** mit den Plugins **Live Link** und **Apple ARKit Face Support**
- iPhone und Rechner im **selben Netzwerk** (Live Link Face sendet per Netzwerk an Unreals Live-Link-IP)
- Optional: **MetaHuman** (via Quixel Bridge / MetaHuman-Plugin) als Zielgesicht

## Grober Ablauf

1. In Unreal die Plugins *Live Link* und *Apple ARKit Face Support* aktivieren.
2. Rechner-IP ermitteln, in der Live-Link-Face-App als Ziel (Target) eintragen.
3. In Unreal *Live Link* öffnen → Source *Apple AR Kit Face* hinzufügen → iPhone-Subject erscheint.
4. Subject auf den Face-Anim-Blueprint des MetaHuman/Rigs mappen.
5. Play/PIE: Gesicht bewegt sich in Echtzeit. Optional Aufnahme über *Take Recorder*.

## Struktur

| Ordner | Inhalt |
|---|---|
| `docs/` | Notizen, Setup-Anleitungen, Entscheidungen |
| `unreal/` | Unreal-Projekt (nur Quelle: `Config/`, `Content/`, `Source/`, `.uproject`) |

## Lizenz / Hinweis

Privates Experiment. Unreal Engine, Live Link Face und MetaHuman sind Produkte
von Epic Games; hier nur genutzt, nicht enthalten.
