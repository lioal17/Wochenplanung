# Projektbeschreibung – Lernwerkstatt Einteilungsplan (Wochenplanung)

> **Zweck dieses Dokuments:** Vollständige fachliche und technische Beschreibung der App,
> sodass das Tool auch ohne den Originalcode rekonstruiert werden könnte. Es ergänzt
> (ersetzt aber nicht) die Datei `index.html`, welche selbst die zuverlässigste
> Sicherung ist (reiner Text/HTML, einfach im Browser öffnen).
>
> Stand: 2026-07-10 (Details zu Zwischenständen siehe die datierten
> `PROJEKT-ZUSAMMENFASSUNG-*.md`-Dateien im Archiv unter `docs/archiv/`)

---

## 1. Überblick

**Wochenplanungs-Tool für das BASISJOB Motivationssemester** der Lernwerkstatt.
Verwaltet Teilnehmende, plant deren Wochen (Vormittag/Nachmittag-Einteilung in
Werkstätten/Schule/Sport), erfasst Abwesenheiten und eCase-Status und erzeugt
diverse PDF-Auswertungen.

- **Eine einzige Datei:** `index.html` (HTML + CSS + JavaScript inline, kein Build, kein Server).
- **Start:** Datei im Browser öffnen oder via GitHub Pages.
- **Daten:** ausschließlich lokal im Browser (`localStorage`). Es gibt **keine** Personendaten
  im Code. Sicherung der Daten erfolgt manuell per JSON-Export.

### Bibliotheken
**Lokal in die Datei eingebettet (funktionieren ohne Internet):**
- **jsPDF 2.5.1** + **jsPDF-AutoTable 3.8.2** – PDF-Erzeugung (Wochenplan, Teilnehmer-Rapport, Monatsrapport, Neophyt).
- **SheetJS (xlsx) 0.18.5** – Excel-Import.

**Weiterhin per CDN (nur für Dokument-Import nötig, brauchen Internet):**
- **PDF.js 3.11.174** – PDF-Import (Teilnehmerlisten).
- **Mammoth.js 1.6.0** – Word-(docx)-Import.

> **Offline-Betrieb:** App öffnen, planen, speichern, JSON Export/Import und **alle
> PDF-Exporte** laufen ohne Internet. Nur der PDF-/Word-Import (pdf.js/mammoth) benötigt
> eine Internetverbindung. Beide Bibliotheken werden erst beim ersten PDF- bzw.
> Word-Import geladen (`_ensurePdfJs`/`_ensureMammoth`), nicht beim Start: Der Start wartet
> nie auf das Internet, und im normalen Betrieb gibt es keinen CDN-Kontakt. SheetJS ist
> eingebettet, wird aber ebenfalls erst beim ersten Excel-Import ausgeführt (`_ensureXlsx`).
> Damit ist die Datei für die Weitergabe als eigenständige Offline-Anwendung geeignet.

---

## 2. Datenmodell

### 2.1 Globaler State
```js
let DB = { participants:[], plans:{}, rptNotes:{} };
```
- `participants` – Array von Teilnehmer-Objekten.
- `plans` – verschachteltes Objekt: `plans["YYYY-MM-DD"][participantId] = planEintrag`.
- `rptNotes` – freie Notizen pro Teilnehmer/Monat (für den **Monatsrapport**).

### 2.2 Teilnehmer-Objekt (`participant`)
| Feld | Typ | Bedeutung |
|------|-----|-----------|
| `id` | string | Eindeutige ID (`uid()`) |
| `vorname`, `nachname` | string | Name |
| `status` | string | `aktiv` (Lernwerkstatt), `schnupper`, `praktikum`, `lehrstelle`, `prklehr` (Praktikum+Lehrstelle) |
| `jobCoach` | `lio`\|`tom`\|`yvi` | zuständiger Jobcoach |
| `bewerbenJC` | string | Jobcoach für „Bewerben" (Fallback: `jobCoach`) |
| `stammwerkstatt` | string | Stammwerkstatt |
| `einsatzVon` | `YYYY-MM-DD` | **ZV von** (Eintritt). Datenfeld unverändert, nur die Beschriftung im Formular ist «ZV von» |
| `einsatzBis` | `YYYY-MM-DD` | **ZV bis** (Ende der Zielvereinbarung). Beschriftung «ZV bis» |
| `verlVon`, `verlBis` | `YYYY-MM-DD` | Einmalige **Verlängerung** (siehe §5.2a). Nur vollständig (beide Daten) gültig |
| `zvEntscheid` | string | `offen` \| `keine` (bewusst keine Verlängerung) \| `verlaengert` |
| `zvRef` | `YYYY-MM-DD`\|`null` | ZV bis, auf das sich Entscheid und Popup beziehen. `null` = Altbestand, wird beim Laden einmalig gesetzt |
| `zvPopup` | bool | Erinnerungs-Popup für dieses ZV bereits gezeigt |
| `iiz` | string | IIZ-Feld (`ja`/`nein`) |
| `f59d` | string | Feld «59d» (`ja`/`nein`), gleiche Regel wie `iiz`: im Teilnehmerformular gesetzt, als Spalte im Tagesplan und als Badge auf der Teilnehmerkarte sichtbar. Reine Kennzeichnung, keine Wirkung auf die Planung. Fehlt das Feld (alte Sicherung), gilt `nein`. |
| `wbRounds` | number | Anzahl abgeschlossener Wirkungsbericht-Runden (Zyklus ab `einsatzVon`; Default `0`) |
| `wbAgInformed` | bool | „Arbeitsagoge informiert" der **laufenden** WB-Runde (Ampel 🔴→🟡; wird bei Rundenabschluss/-reset auf `false` gesetzt) |
| `bemerkung` | string | Freitext |
| `schultage` | array | `[{typ, wochentag, zeit}]` – wöchentliche Schultage mit optionalem Zeitraum |
| `kurse` | array | `[{typ, erfasstAm, zeit}]` – manuell erfasste Kurse mit Zeitraum (kein Wochentag) |
| `sporttermine` | array | `[wochentag,…]` – fixe Sport-NM-Termine (max. 2/Woche) |

`schultage[].typ` ∈ `S`, `DAZ`, `DAZ-VM`, `DAZ-NM`, `FöA`, `FöA-VM`, `FöA-NM` (manuell wählbar).
Einheitliches Schema: **Basis-Code = ganzer Tag**, `-VM` = Vormittag, `-NM` = Nachmittag.
Importe schreiben zusätzlich `DK-VM`/`IKPC-VM` (bzw. `-NM`) in `schultage` (½ Tag, unverändertes
Verhalten). `wochentag`: 1=Mo … 5=Fr.

**Schultage** gelten an einem Datum nur, wenn **beides** zutrifft: das Datum liegt auf dem
hinterlegten `wochentag` **und** innerhalb eines erfassten Zeitraums (`zeit`, geprüft über
`schultagAktiv`). Der Einsatzzeitraum (`einsatzVon`/`einsatzBis`) ist **kein** Schulbeginn
mehr – vor dem ersten Zeitraum wird keine Schule rückwirkend gerechnet.

- `zeit: [{von, bis}, …]` – **ein** Zeitraum je Eintrag über die Oberfläche; mehrere
  Zeiträume werden als **mehrere Einträge** derselben Kombination Typ + Wochentag erfasst
  (rechnerisch identisch, da `getBlocks` über alle Einträge läuft).
- **Ohne Zeitraum** gilt der Schultag unbefristet wöchentlich – wie vor der Umstellung.
  Damit bleiben Altbestand und importierte Schultage unverändert gültig.
- Halboffene Zeiträume sind erlaubt: nur „Von" = ab diesem Datum unbefristet,
  nur „Bis" = bis zu diesem Datum.

**Kurse** (`kurse`) sind ein **eigener Bereich** im Fenster „Teilnehmer bearbeiten"
(analog Sporttermine), ausschließlich **manuell** erfasst. `kurse[].typ` ∈ `DK`, `DK-VM`, `DK-NM`,
`IKPC`, `IKPC-VM`, `IKPC-NM` (Basis = ganzer Tag, `-VM`/`-NM` = halber Tag). **Kein Wochentag** –
der Kurs gilt an jedem Werktag (Mo–Fr) innerhalb seiner
aktiven Zeiträume; der Rapport zählt die DK-Lektionen entsprechend pro Werktag. Jeder Eintrag trägt:
- `erfasstAm: 'YYYY-MM-DD'` – Erfassungsdatum (= Standard-Startdatum).
- `zeit: [{von, bis}, …]` – **ein** Zeitraum je Eintrag über die Oberfläche (Von/Bis je
  `YYYY-MM-DD`); mehrere Zeiträume werden als mehrere Kurs-Einträge erfasst. Das Feld bleibt
  ein Array, ältere Einträge mit mehreren Zeiträumen wirken unverändert weiter.

Gültigkeit eines Kurses an einem Datum (`schultagAktiv`):
- **Kein Zeitraum gesetzt** → gilt ab `erfasstAm` unbefristet (Vergangenheit bleibt unberührt).
- **Nur „Von"** → ab diesem Datum unbefristet. **„Von"+„Bis"** → nur in diesem Zeitraum.
- Aktiv, sobald das Datum in **einen** der Zeiträume fällt; sonst ist der Slot frei planbar.

> **Importe** schreiben nie in `kurse`. Importierte Schultage tragen keinen Zeitraum und
> gelten damit unbefristet – ihr Verhalten bleibt unverändert. Ersetzt ein Dokument-Import
> die Schultage eines TN, hält `_mergeSchZeit()` die von Hand erfassten Zeiträume je
> Kombination Typ + Wochentag fest (mehrere Einträge werden dabei zu einem Eintrag mit
> allen Zeiträumen zusammengeführt).

### 2.3 Plan-Eintrag (`plans[date][pid]`)
| Feld | Bedeutung |
|------|-----------|
| `vm` | Werkstatt-Einteilung Vormittag (z. B. `Metall`, `Bewerben`, `Sport`, …) |
| `nm` | Werkstatt-Einteilung Nachmittag |
| `abwesenheit` | Absenz-Code (siehe unten) oder `''` |
| `abwesenheitText` | Freitext-Bemerkung zur Absenz |
| `ecaseEntered` | bool – wurde Absenz in eCase erfasst? |
| `sw` | Schnupper-Flag: `S.LW` (Schnupperwoche Lernwerkstatt) oder `S.EX` (Schnupperlehre extern, ganze Woche) |
| `bemerkung` | Freitext |

### 2.4 Persistenz (localStorage-Keys)
- `lw_db_v3` – Hauptdatenbank (`DB`). Beim Laden über `sanitizeDB()` strukturell
  validiert (Feld-Whitelist, Typkoersion, ID-Format).
- `lw_lastsave` – Zeitstempel der letzten manuellen Sicherung.
- Optionaler File-System-Access-Handle (IndexedDB `lw_fh`) für „Speichern ohne Dialog".
- Vollständiges Löschen der lokalen Daten erfolgt über die **Browser-Einstellungen**
  (Websitedaten für die Seite entfernen) – es gibt bewusst keinen In-App-Löschknopf.

---

## 3. Konstanten / Codes

### 3.1 Werkstätten (`WS`)
`Holzwerkstatt, Bewerben, Metall, Metallverpacken, Crea, Lernstück, Loli, Neophyten, Feldeinsatz, Textil, Reinigung, Lernen` (+ `Sport` nur im NM-Slot, + „Anderes…" Freitext).

**Kürzel (`WS_ABBR`):** Holzwerkstatt=H, Bewerben=BW, Metall=M, Metallverpacken=MV,
Crea=Crea, Lernstück/Lernstücke=LS, Loli=Loli, Neophyten=NEO, Feldeinsatz=FL,
Textil=Text, Reinigung=Rein, Lernen=Lernen, Sport=Sport.

### 3.2 Schul-Codes (Bereich „Schultage")
Einheitliches Schema (wie Absenz-Codes): **Basis = ganzer Tag**, `-VM` = Vormittag, `-NM` = Nachmittag.
- `S` = Schule (ganzer Tag).
- `DAZ` / `DAZ-VM` / `DAZ-NM` = Deutsch als Zweitsprache (ganzer Tag / Vormittag / Nachmittag).
- `FöA` / `FöA-VM` / `FöA-NM` = Förderatelier (ganzer Tag / Vormittag / Nachmittag).

### 3.2a Kurs-Codes (Bereich „Kurse", manuell, mit Zeiträumen)
- `DK` = Deutschkurs Migros **ganzer Tag** (blockiert VM **und** NM), **8 Lektionen**.
- `DK-VM` = ½ Tag VM, blockiert VM, **4 Lektionen**. `DK-NM` = ½ Tag NM, blockiert NM, **4 Lektionen**.
- `IKPC` / `IKPC-VM` / `IKPC-NM` = Informatik/PC (ganzer Tag / Vormittag / Nachmittag),
  keine eigene Rapport-/Lektionen-Zeile.

> Beim **Import** entstehen Schul-Codes weiterhin als Halbtag im Feld `schultage`
> (Standard `-VM`, „Nachmittag" → `-NM`; `DMA` → `S` Ganztag). Verhalten unverändert.
> Die Zeitraum-Logik gilt für **beide** manuell befüllten Bereiche – „Schultage"
> (`schultage`) und „Kurse" (`kurse`). Importierte Einträge tragen keinen Zeitraum und
> bleiben damit unbefristet gültig.
>
> **Migration (einmalig, automatisch beim Laden):** Bisher bedeutete der Basis-Code
> `DAZ`/`FöA`/`DK`/`IKPC` „½ Tag VM". Alte Einträge werden auf `…-VM` umgeschrieben und
> behalten so exakt ihre bisherige Wirkung (`DK` in `kurse` war bereits Ganztag → bleibt).
> Neue Einträge nutzen das einheitliche Schema (Basis = ganzer Tag).

### 3.3 Absenz-Codes (`ABS`)
`BA`, `BA-NM`, `BA-VM`, `BA-W` (Bezahlte Absenz / -Nachmittag / -Vormittag / ganze Woche),
`FE`, `FE-W` (Ferien / Ferien ganze Woche), `INFO` (Information),
`KR`, `KR-NM`, `KR-VM`, `KR-W` (Krank / halbtags / ganze Woche),
`MI` (Militär/Zivilschutz), `PA` (Praktikum), `SL` (Schnupperlehre),
`UA`, `UA-NM`, `UA-VM`, `UA-W` (Unbezahlte Absenz / halbtags / ganze Woche),
`UN`, `UN-NM`, `UN-VM`, `UN-W` (Unfall / halbtags / ganze Woche), `ZS` (Zu spät).

- **Kein eCase-Auftrag:** `SL` (Schnupperlehre/-tag), `PA` (Praktikum) und `INFO` (Information) erzeugen
  **keinen** offenen eCase-Eintrag (weder im Tages-/Wochenplan, im Badge noch im Monatsplan).

- **eCase-Badges (global, seit 10.07.2026):** Wochenplan **und** Monatsübersicht speisen ihr
  „⚠️ N eCase-Einträge offen"-Badge aus der **gemeinsamen** Quelle `collectOpenEcase()`
  (Regel `isOpenEcase`), die **alle** offenen Einträge über **alle Monate** sammelt → beide
  zeigen stets dieselbe Zahl/Liste; Quittieren (Feld `ecaseEntered`) wirkt sofort in beiden.
  Der **Monatsrapport** hat **kein** interaktives eCase-Dropdown mehr – dort erscheint eCase
  nur als Kennzahl-Kachel: **Gesamtzahl offener Einträge des gewählten TN über alle Monate**
  (identisch zum Badge, nach TN gefiltert). Quittiert wird ausschließlich im Wochenplan bzw.
  in der Monatsübersicht.

- **Halbtags-Absenzen** (`SOFT_ABS`): ZS, INFO, UA-VM/NM, KR-VM/NM, BA-VM/NM, UN-VM/NM –
  Werkstatt-Einteilung des nicht betroffenen Slots bleibt möglich.
- **Anwesend-Codes** (`PRESENT_ABS`): `ZS` und `INFO` – TN ist da, beide Slots bleiben planbar,
  keine Absenz-Stunden. `INFO` erscheint im Monatsrapport nur in den Bemerkungen
  («Bemerkung · Information»), ohne Absenz-Code, ohne Kachel, ohne eCase.
- **Abwesenheits-Bemerkung** (`abwesenheitText`) erscheint auf der PDF-Tagesübersicht
  (Wochenplan S. 2) auch ohne Code und bricht um statt abgeschnitten zu werden.
- **Wochencodes** BA-W / FE-W / KR-W / UA-W / UN-W: nur am **Montag** einsteuerbar, füllen
  automatisch Mo–Fr (5 Tage); Entfernen löscht die ganze Woche. Nur `UA`/`UA-W` gelten im
  Monatsrapport als **unbezahlt** – `UA-VM`/`UA-NM` (Halbtag) sowie alle übrigen Absenz-Codes
  (inkl. `UN`-Familie) zählen als **bezahlt**.

### 3.4 Jobcoaches
`lio`→Lio, `tom`→Tom, `yvi`→Yvi (jeweils eigene Farbe).

### 3.5 Feiertage
`tgHolidays(jahr)` berechnet Feiertage/Brückentage (inkl. Ostern via `easterSunday`).
An diesen Tagen ist die LW geschlossen → fallen **nicht** in Auswertungen/Rapporte.

---

## 4. Navigation / Views

Top-Navigation (`show(view)`):
1. **📅 Wochenplan** (`plan`) – Tages-/Wocheneinteilung VM/NM pro Teilnehmer.
2. **📊 Monatsübersicht** (`monthly`) – Matrix aller TN × Tage des Monats (VM/NM-Zellen).
3. **📄 Monatsrapport** (`rapport`) – pro Monat, mit Freitext-Notizen, PDF-Export.
4. **👥 Teilnehmer** (`person`) – Teilnehmer-Verwaltung (anlegen/bearbeiten/löschen).
5. **📥 Dokument-Import** (`import`) – Teilnehmerlisten aus PDF/Excel/Word einlesen.
6. **🌱 Neophyt** – direkter PDF-Export (Anzahl Teilnehmende pro Tag mit KW & Datum).
7. **👥 TN-Statistik** – direkter PDF-Export mit Teilnehmer-Kennzahlen (siehe §7).
8. **🔔 ZV** (`zv`) – offene Entscheide über Verlängerungen (siehe §5.2a), mit Zähler-Badge.

Zusätzlich: **Teilnehmer-Rapport** (Modal, siehe §6) und diverse Speicher-/Import-Knöpfe.

---

## 5. Kernlogik

### 5.1 `getBlocks(p, date)` → `{vmB, nmB, fullB, vmL, nmL}`
Bestimmt „gesperrte" Slots (Schule/Sport/Praktikum), die nicht frei einteilbar sind:
- Status `praktikum` → ganztags `PA`; `prklehr` → ganztags `PA+LS`.
- `sw==='S.EX'` (Schnupperlehre) → ganztags `SL`.
- Einheitliche Auflösung über Helfer `applyBlk(typ)` (für Schultage **und** Kurse):
  - `typ==='S'` → ganzer Tag (`vmB=nmB=fullB=true`, Label `S`).
  - Suffix `-VM` → nur VM-Slot · Suffix `-NM` → nur NM-Slot (Label = Basis-Code).
  - **Basis-Code ohne Suffix** (z. B. `DAZ`, `DK`, `IKPC`) → VM **und** NM (ganzer Tag,
    Label = Basis-Code; `fullB` bleibt `false`, nur `S` setzt `fullB`).
- Aus `p.schultage` (gefiltert nach Wochentag **und** `schultagAktiv(s,date)`; ohne
  erfassten Zeitraum unbefristet gültig): `applyBlk(s.typ)`.
- Aus `p.kurse` (gefiltert nur über `schultagAktiv(k,date)` – kein Wochentag; gilt an jedem
  Werktag im Zeitraum; außerhalb gültiger Zeiträume zählt der Kurs **nicht**): `applyBlk(k.typ)`.
- Aus `p.sporttermine` → NM-Slot Label `Sport`.

### 5.2 `isActiveOnDay(p, date)`
`false`, wenn `date` vor `einsatzVon` liegt. Nach `einsatzBis` nur noch aktiv, wenn eine Verlängerung
gespeichert ist und `date` im Zeitraum `verlVon … verlBis` liegt (Tage dazwischen sind inaktiv).

### 5.2a Zielvereinbarung (ZV), Verlängerung, Erinnerung, Archiv
- **Archiv ist abgeleitet** (`isArchived`), es gibt kein gespeichertes Archiv-Flag. Damit gibt es nichts,
  was verpasst oder doppelt ausgeführt werden könnte; wird die App später geöffnet, gilt der Stand sofort.
  - Verlängert: archiviert ab dem Tag nach `verlBis`. `einsatzBis` löst dann nichts mehr aus.
  - Nicht verlängert: archiviert ab dem Tag nach `einsatzBis`, **aber nur wenn der Entscheid «keine
    Verlängerung» vorliegt**. Ein offener Entscheid hält die Person aktiv (Teamsitzung am Montag).
  - Status `schnupper`: keine ZV-Logik, Archivierung wie bisher am Tag nach `einsatzBis`.
  - Kein `einsatzBis`: nie archiviert.
- **Erinnerung:** fällig am Montag, der `einsatzBis` am nächsten liegt (`zvMontag`: Mo–Do zurück zum Montag,
  Fr–So vor zum nächsten Montag), solange der Entscheid offen ist. Wird die App später geöffnet, wird
  nachgeholt. Das Popup erscheint je Person und ZV genau einmal (`zvPopup`); offene Entscheide bleiben im
  Reiter «🔔 ZV» sichtbar. Prüfung beim Start und beim Zurückkehren in den Tab (`zvCheck`).
- **Aktionen:** «Verlängern» (öffnet die Maske mit freigeschalteten Verl.-Feldern), «Nicht verlängern»
  (setzt `zvEntscheid='keine'`, nach Rückfrage), «Später entscheiden» (schliesst nur das Popup).
- **Verlängerung höchstens einmal.** Einziger Schreibpfad ist `applyVerl(p,von,bis)`: `verlVon > einsatzBis`,
  `verlBis > verlVon`, nur wenn `kannVerlaengern(p)`. Die Maske ignoriert Verl.-Felder, wenn sie nicht
  freigeschaltet sind, `sanitizeDB` verwirft unvollständige Verlängerungen. Nach dem Speichern sind die
  Daten sichtbar, aber nicht mehr änderbar (Rückfrage vor dem Speichern).
- **`zvSync`:** Ändert sich `einsatzBis` (Maske, Import) oder ist es Altbestand, wird der Entscheid neu
  gesetzt: ZV bis in der Vergangenheit = bewusst beendet (`keine`, damit bleibt «manuell archivieren» durch
  ein vergangenes Enddatum erhalten), sonst `offen` mit neuem Erinnerungsdatum. Altbestand mit bereits
  abgelaufenem ZV bis gilt damit als entschieden und bleibt archiviert, ohne Erinnerung.
- Datum = Schweizer Datum (`heuteCH`, `Europe/Zurich`). Rapport-Ende, Rapport-Auswahl und WB-«Austritt»
  rechnen mit `zvEnde(p)` (= `verlBis`, sonst `einsatzBis`).

### 5.3 Slot-Priorität bei der Darstellung
**Absenz (je Halbtag) > manueller Tages-Eintrag (`plan.vm`/`plan.nm`, Schule- oder
Werkstatt-Code) > geplanter Block (Schule/Sport) > Lernwerkstatt (Default).**
Ganztags-Absenzen sperren beide Slots. D. h. ein fixer Sporttermin (oder Schultag) wird
angezeigt, **nur solange** für diesen Halbtag keine Absenz und keine manuelle Einteilung
vorliegt – die Tagesplanung hat immer Vorrang vor dem hinterlegten Sporttermin.
**Ausnahme Schule vor Sport:** Ein manuell gespeichertes `Sport` im NM-Slot übersteuert
**keinen** geplanten Schul-Nachmittag (S, DAZ, FöA, DK, IKPC). `slotPlan()` blendet es beim
Lesen aus (Ansichten, PDFs, Monatsrapport, Zählung); auf Schul-Nachmittagen fehlt die
Sport-Option im Dropdown. In `getBlocks()` hat Schule ohnehin Vorrang vor dem Sporttermin.

### 5.4 Weitere Helfer
- `neoCountForDay` – zählt Neophyten-Einteilung max. 1× pro TN/Tag.
- `copyPrev` – Vorwoche kopieren. `clearCurrentDay` – Tag leeren.
- **WB-TN (Wirkungsberichte)** – eigener Bereich (`renderWBTN`, Button „📅 WB-TN"). Übersicht
  aller aktiven TN, sortiert nach nächstfälligem Wirkungsbericht. Termine deterministisch ab
  `einsatzVon`: `WB(r) = Eintritt + 10W + (r-1)×12W`; `InputAG(r) = WB(r) − 2W`, anschliessend
  per `toMonday()` auf den **Montag derselben Woche** gelegt (passend zur Montags-Teamsitzung;
  Vorlauf bis zum WB bleibt ≥ 2 Wochen). **Ampel** (`wbStatus`): 🔴 = `heute ≥ InputAG` und
  Arbeitsagoge offen · 🟡 = `wbAgInformed` gesetzt, Job Coach offen · 🟢 = nicht fällig.
  **Aktionen:** `wbInformAG` (Toggle 🔴↔🟡), `wbMarkDone` schliesst die Runde ab
  (`wbRounds++`, `wbAgInformed=false`) und startet automatisch die nächste; der
  **„Runde X."-Button** (`wbResetRound`) setzt den Zyklus des TN mit Sicherheitsabfrage auf
  **Runde 1** zurück (`wbRounds=0`, `wbAgInformed=false`) – danach rechnet alles wieder ab
  Eintritt. **Badge** am WB-TN-Nav-Button (`wbUpdateBadge`) = Anzahl **roter** Einträge
  (offene Arbeitsagoge-WBs); 🟡 zählt nicht mit. `wbCheckReminders`
  zeigt beim App-Start ein Erinnerungs-Pop-up für Yvi, sobald der Input Arbeitsagoge fällig ist
  (Buttons „Erledigt" / „Später erinnern"). **Kein Mailversand, keine Mailvorlage.**

---

## 6. Teilnehmer-Rapport (zentrale Auswertung)

**Modal** „Teilnehmer-Rapport": Teilnehmer wählen → `genRapportPDF()` erzeugt ein PDF.

- **Ein einziger Gesamtrapport** pro Teilnehmer (keine Monats-/Zeitraumfilter).
- **Zeitraum:** automatisch von `einsatzVon` (bzw. erstem Plan-Eintrag) **bis und mit heute**
  (Generierungstag). Zukünftige, nur geplante Tage werden **nicht** mitgezählt.
- Wochenenden und Feiertage werden ausgeschlossen; Absenzen sperren die betroffenen Slots.
- Schul-Codes werden sowohl aus **fixen Schultagen** (Blocks) als auch aus **Tages-Einteilungen**
  (`plan.vm`/`plan.nm`) gezählt – damit stimmt der Rapport mit der Monatsübersicht überein.

### 6.1 Berechnungsregeln (Faktoren)

**SCHULE (Ausgabe in Lektionen):**
| Position | Regel |
|----------|-------|
| Schultage (S) | 1 ganzer Schultag (VM+NM) = **8** Lektionen (VM 4h + NM 4h) |
| DAZ / DAZ-VM / DAZ-NM | je ½-Tag (VM oder NM) = **4** Lektionen; ganzer Tag = 2× = **8** |
| FöA / FöA-VM / FöA-NM | je ½-Tag (VM oder NM) = **4** Lektionen; ganzer Tag = 2× = **8** |
| DK-VM / DK-NM | je ½-Tag = **4** Lektionen |
| DK (ganzer Tag, manuell) | = DK-VM + DK-NM = **8** Lektionen |
| **Total Schul-Lektionen** | Summe S + DAZ + FöA (+ DK) |

> Die Lektionen-Zählung läuft über das **Label** (`vmL`/`nmL` = Basis-Code) je Slot: ein
> Ganztags-Code zählt automatisch beide Halbtage (2× 4 = 8). `IKPC` hat keine eigene Lektionen-Zeile.

**LERNWERKSTATT (Ausgabe in Lektionen):**
| Position | Regel |
|----------|-------|
| Sport | je Einsatz = **2** Lektionen |
| Bewerben (BW) | je Einsatz = **4** Lektionen |

**ABWESENHEITEN (Ausgabe in Tagen bzw. Vorkommnissen):**
| Code | Regel |
|------|-------|
| Unbezahlte Absenz (UA) | ganzer Tag = 1; VM/NM = 0.5 |
| Bezahlte Absenz (BA) | ganzer Tag = 1; VM/NM = 0.5 |
| Krankheit (KR) | ganzer Tag = 1; VM/NM = 0.5; KR-W = 5 (je Wochentag 1) |
| Zu spät (ZS) | Anzahl Vorkommnisse (×) |

**SCHNUPPERLEHRE (Ausgabe in Tagen):**
| Position | Regel |
|----------|-------|
| Schnuppertag | je `SL`-Tag = 1 Tag |
| Schnupperlehre (ganze Woche) | je `S.EX`-Tag = 1 (volle Woche = 5 Tage) |

> **Ferien/Militär/Unfall im Teilnehmer-Rapport:** `FE` (Ferien), `MI` (Militär/
> Zivilschutz) und `UN` (Unfall) erscheinen im Abwesenheiten-Block **als eigene
> Zeile** – `FE`/`MI` jedoch **nur, wenn ihr Total > 0 ist** (sonst ausgeblendet, um
> die Tabelle kurz zu halten); `UN` wird immer angezeigt, auch bei 0. `FE-W` zählt
> dabei wie die anderen Wochencodes 5 Tage (Mo–Fr), `SL` (Schnupperlehre) läuft
> separat im Abschnitt SCHNUPPERLEHRE (siehe unten), nicht unter ABWESENHEITEN.

### 6.2 Darstellung
Zwei-Spalten-Tabelle **Bereich · Total**; pro Abschnitt nur die **Endzahl** mit Einheit
(z. B. „Schule 168 Lektionen", „Sport 14 Lektionen", „Bewerben 68 Lektionen").
Halbe Tage als `.5`, ganze Zahlen ohne Dezimalstelle. Kopf: Name, Jobcoach, Zeitraum.
Dateiname: `Rapport_<Nachname>_<Vorname>_Laufzeit.pdf`.

---

## 7. Weitere PDF-Exporte
- **`genWeekPDF`** – Wochenplan: Seite 1 Wochenübersicht, Seite 2 Tagesübersicht,
  Seite 3 Monatsübersicht (Querformat, Monat der berichteten Woche), Seite 4 Legende.
- **`genPDF` / `buildRpt`** – Monatsrapport (BASISJOB-Format, inkl. Freitext-Notizen).
- **`genAllRapportsPDF`** – alle Monatsrapporte eines Monats in **einem** PDF.
- **`genBasisjobZIP`** – «Monatsrapporte für Sekretariat»: je TN ein **eigenes** PDF,
  gebündelt als ZIP `Monatsrapporte_Basisjob_<Monat>_<Jahr>.zip` mit Einträgen
  «Vorname Nachname Monat.pdf» (ohne Unterordner). Nutzt dieselbe Rapport-Logik
  (`drawRapportPage` + `pdfFoot`) und denselben Teilnehmerkreis
  (`monthlyOrderedParticipants`) wie das Sammel-PDF. Der ZIP-Writer (`_zipStore`,
  Verfahren STORE, mit `_crc32`) ist bewusst selbst gebaut: keine externe Bibliothek,
  kein Netzwerkzugriff, CSP unberührt. Dateinamen UTF-8 (Flag 0x0800) wegen Umlauten.
  Kein Versand, kein E-Mail – nur Download.
- **`genNeophytPDF`** – Liste „Anzahl Teilnehmende pro Tag" (KW, Datum) übers ganze Jahr.
- **`genTNPDF`** (Berechnung in `tnStats`) – «Teilnehmer-Statistik LERNWERKSTATT» als PDF,
  A4 quer: sechs Kennzahlen oben, darunter die Teilnehmerübersicht (eine Zeile je Person,
  «Vorname Nachname», sortiert nach Vorname, Tabellenkopf und Seitenzahl auf jeder Seite). Alles wird bei jedem Export
  neu aus `DB.participants` berechnet.
  - **Bezugsmenge:** Teilnehmerliste ohne Archiv (`isArchived`, Ende ZV vor dem Erstellungstag),
    unabhängig vom Eintrittsdatum. Identifikation per `id`; doppelte IDs und Einträge ohne
    Namen werden ausgelassen. Bei gleichem Namen mit verschiedener ID erscheint ein Hinweis.
  - **Programmstatus:** `aktiv`/`praktikum`/`lehrstelle`/`prklehr` → Aktiv, `schnupper` →
    Schnuppern, jeder andere Wert → «Status unklar» (sichtbar, in keiner Kennzahl gezählt).
  - **Kennzahlen:** Total = Aktiv + Schnuppern (Schnupper-Personen sind aktiv) · IIZ = Aktiv
    oder Schnuppern mit `iiz==='ja'` · Lehrstelle = `lehrstelle` + `prklehr` · Praktikum =
    `praktikum` + `prklehr` · Lehrstelle und Praktikum = `prklehr` · «Davon in der
    Schnupperwoche» = Programmstatus Schnuppern (Teilmenge des Totals). Mehrfachzuordnung
    möglich, die Summe kann das Total übersteigen. Alle Zahlen werden aus denselben
    Listenzeilen gezählt.
  - **Bekannte Grenze:** `sanitizeDB` macht aus leerem Status `aktiv`; ein fehlender Status ist
    danach nicht mehr erkennbar. Das Wochenplan-Flag `S.LW` fliesst nicht ein.
  - **Datenschutz:** Die PDF enthält erstmals Namen. Lokaler Download, `*.pdf` ist in
    `.gitignore`. Nie in Repo, Chat oder an Dritte weitergeben.

---

## 8. Speichern, Sicherung, Import

- **Auto-Save** in `localStorage` bei jeder Änderung; `dirty`-Flag warnt beim Schließen.
- **Manuelles Speichern** (`manualSave`) als JSON-Datei mit Datum/Zeitstempel im Namen.
  Via **File System Access API** (`showDirectoryPicker`) wird **einmalig ein Ordner**
  gewählt (`changeSaveLocation`, 📁-Knopf); das Ordner-Handle wird in IndexedDB
  abgelegt (`fhStore`/`fhLoad`). Danach legt jede Sicherung **ohne Fenster** eine neue
  Zeitstempel-Datei in diesem Ordner ab. Der Browser fragt aus Sicherheitsgründen nach
  jedem Neuladen der Seite **einmalig** nach der Schreib-Erlaubnis (nicht abschaltbar);
  innerhalb der Sitzung danach stumm. **Wochenplan generieren** (`genWeekPDF`) erzeugt
  das PDF und löst zugleich diese Sicherung aus.
- **JSON-Import** (`doImportFSA`/`processImportJSON`): über das klassische Dateifeld
  (nicht `showOpenFilePicker`, das Dateien aus geschützten Ordnern lautlos ablehnt) oder
  per Drag & Drop einer `.json` auf die Seite; mit **Vorschau der Änderungen**
  vor dem Überschreiben; schützt bestehende Daten (Abweichungen nur auf Bestätigung).
  Importierte Daten laufen durch `sanitizeDB()` (Whitelist/Typprüfung), bevor sie
  in der Vorschau erscheinen und übernommen werden.
- **Dokument-Import** (`handleDocUpload` → `parseDocText`): liest Teilnehmerlisten aus
  PDF/Excel/Word, erkennt Klassen-Codes (z. B. `FöA-Do-…`, `DMA-Mo-…`), Jobcoach,
  Eintritt/Ende-ZV; legt fixe Schultage & Sporttermine an. Eintritt/Ende-ZV landen
  in `einsatzVon`/`einsatzBis` (nicht im Namen).

---

## 9. Wiederherstellung

**Schnellster Weg:** Datei `index.html` zurückspielen (sie ist vollständige Klartext-App).
**Daten:** separat über den JSON-Export sichern und via „Import" wieder einspielen –
die App-Datei enthält selbst keine Teilnehmerdaten.

Falls nur dieses Dokument vorliegt: Die App lässt sich anhand der Abschnitte §2–§8
als einzelne `index.html` (HTML+CSS+JS, CDN-Libs aus §1) neu aufbauen.

---

## 10. Änderungshistorie dieser Session (Teilnehmer-Rapport)
1. Filter (Zeitraum/Monat) entfernt → Gesamtrapport; Modal-Titel „Teilnehmer-Rapport";
   BA-Zeile ergänzt; Halbtags-Logik (VM/NM = 0.5); Tabelle auf 2 Spalten vereinfacht.
2. Schule (FöA/DAZ/DK) auch aus Tages-Einteilung zählen (Abgleich mit Monatsübersicht).
3. Stichtag „heute": zukünftige Tage ausgenommen; `S` auch als Tages-Einteilung.
4. BW-Faktor von 4.5 → **4** Lektionen.
