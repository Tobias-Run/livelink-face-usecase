# Arbeitsnotizen

Laufendes Protokoll zum Experiment. Beobachtungen, Entscheidungen, Sackgassen.

## Offene Punkte aus dem Anleitungs-Entwurf

Diese Stellen sind in `anleitung.md` mit **🔎** markiert und müssen beim ersten
echten Durchlauf verifiziert werden:

**Zielversion steht fest: UE 5.8** (2026-09-04, installiert). Die Anleitung ist
gegen Epics offizielle 5.8-Doku geschrieben — noch nicht durchgeklickt.

- [ ] **Genaue Versionsnummer festhalten** — Kopf der Anleitung („Getestet mit")
- [ ] **MetaHuman-Bezugsweg** (Teil 3) — konkreter Klickpfad in 5.8
      (Fab bzw. engine-eigene MetaHuman-Werkzeuge). Volatilster Teil.
- [ ] **MetaHuman-Plugin** (Teil 2) — exakte Bezeichnung in der Plugin-Liste
- [ ] **Mapping-Weg** (Teil 5) — reicht das Details-Panel, oder ist der
      `Face_AnimBP` nötig? **Einen** verlässlichen Weg festlegen.
- [ ] **Firewall-Ports** (Troubleshooting) — konkret nachtragen

## Ideen für später (nicht im Scope)

- Aufnahme über Take Recorder als Beleg-Clip
- Screenshots/GIF in die Anleitung, sobald sie einmal verifiziert ist

## Korrekturen am ersten Entwurf (2026-09-04)

Recherche in Epics 5.8-Doku hat drei Annahmen des ersten Entwurfs widerlegt.
Alle drei stammen aus älteren Tutorials und kursieren weiterhin breit:

| Entwurf (falsch für 5.8) | Tatsächlich in 5.8 |
|---|---|
| IP-Adresse des Rechners ermitteln und in der App eintippen | **Entfällt.** Unreal findet das Gerät selbst; Host/Port füllen sich automatisch. |
| `Add Source` → **Message Bus Source** | `Add Source` → **Live Link Face** (eigener Eintrag), dann *Server* → *Mobile Device* → **Connect** |
| App im **ARKit**-Modus | **Capture Mode: MetaHuman Animator** + **Realtime Animation** an. Das Gerät solved die Animation selbst. |

Zusätzlich neu aufgenommen: Berechtigung **„Lokales Netzwerk"** auf dem iPhone
(ohne sie findet Unreal das Gerät nicht — vermutlich der häufigste Stolperstein
in 5.8), App-Mindestversion **1.5.0**, Plugin **Live Link Control Rig**.

## Protokoll

*(Datum · was probiert · was passiert ist)*
