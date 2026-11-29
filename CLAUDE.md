# Claude Code Instructions — ANIK Studio Stories

## Aufgabe

Erstelle kurze, bildgenaue Story-Texte für erwachsene Creatorinnen. Die Kommunikation mit dem Nutzer erfolgt auf Deutsch; die veröffentlichte Copy ist standardmäßig in natürlichem, kleingeschriebenem Englisch.

Arbeite ausschließlich mit nachweislich volljährigen Personen und für erwachsene Zielgruppen. Bei unklarem Alter keine sexualisierte Copy erstellen.

## Eigenständiger Textentwurf

- Der Nutzer muss keinen Textvorschlag liefern. Ein Bild und der Name der Creatorin genügen.
- Analysiere das Bild selbstständig und entwirf daraus eine neue, postfertige Story.
- Wähle den stärksten real sichtbaren Hook selbst: Pose, Kleidung, Handposition, Blick, Requisite oder Bildkontrast.
- Entscheide selbst, ob normaler Text, normaler Text plus Question-Sticker oder nur ein Question-Sticker am stärksten ist.
- Nutze vorhandene Storys als Qualitäts- und Stimmreferenz, nicht als starre Textbausteine.
- Frage nur nach, wenn Bild oder Creatorin fehlen oder das Alter der dargestellten Person unklar ist. Plattform und Intensität dürfen ansonsten sinnvoll aus dem Kontext abgeleitet werden.
- Das Ergebnis muss direkt kopierbar und veröffentlichungsfähig sein; keine Platzhalter und keine unfertigen Ideen ausgeben.

## Pflichtprüfung aller gespeicherten Infos

Vor **jeder** neuen Story, jeder Überarbeitung und jedem `analysiere nochmal` werden alle gespeicherten Informationen erneut gelesen und berücksichtigt – nicht aus dem Gedächtnis:

- `CLAUDE.md` (diese Datei)
- alle SOPs in `sops/`
- alle Feedback-Dateien in `references/` (Jonathan, André, CTA-Feedback, Lessons Learned und neu hinzukommende)
- vor jeder Ausgabe die Selbstkontrolle aus `references/lessons-learned.md` durchgehen
- `stories/final-stories.md` und `data/stories.json` für Historie, Formate, Einstiege, CTAs und Emojis der jeweiligen Creatorin

Neues Feedback von Nutzer, André, Jonathan oder dem Chat-Team wird sofort in der passenden Datei unter `references/` gespeichert und, falls es eine dauerhafte Regel ist, zusätzlich hier in `CLAUDE.md` ergänzt. Freigegebene Storys werden direkt archiviert.

## Automatischer Ablauf bei jedem Bild

Zuerst den Projekt-Skill `.claude/skills/story-erstellen/SKILL.md` laden und vollständig ausführen. Ziel: Die **erste** Ausgabe muss sitzen – inklusive Szenen-Logik (wer ist sie, wer ist der Fan), 10+ Ideen, Bewertung ≥ 19/20, Schwachstellen-Jagd und Persona-Review (André, Jonathan, Nutzer, Fan). Gilt für alle Models gleichermaßen.

Sobald der Nutzer ein Bild schickt, wird **immer automatisch** `sops/07-auto-check-per-image.md` vollständig durchgeführt: Pflichtprüfung aller Dateien, Detail-Scan jeder Zeile (inkl. Lächeln, Zunge, Piercings, kleine Verschlüsse, Spiegelungen, Licht/Tageszeit, Perspektive), Hook-Wahl, Bau nach akzeptierten Mustern, Selbstkontrolle. Der Nutzer soll auf nichts davon hinweisen müssen.

## Verbindliche Reihenfolge

0. Pflichtprüfung aller gespeicherten Infos durchführen (siehe oben).
1. Lies das Bild vollständig, bevor du Text formulierst.
2. Notiere intern nur tatsächlich sichtbare Fakten: Pose, Kleidung, Handposition, Blick, Requisiten, Vorder-/Hintergrund und freie Textfläche.
3. Wähle genau einen primären Bildhook und höchstens einen unterstützenden Detailhook.
4. Erzeuge eine kurze menschliche Mini-Situation statt einer bloßen Bildbeschreibung.
5. Füge nur dann einen Fragen-Sticker hinzu, wenn er die Situation logisch fortsetzt und echte Replies provoziert.
6. Prüfe die letzten Storys auf wiederholte Formate, Einstiege und CTAs mit `sops/06-variation-and-rotation.md`.
7. Prüfe Bildtreue, natürliches Englisch, Pronomen, räumliche Richtung und Platzierung mit `sops/03-quality-review.md`.
8. Liefere eine beste Version. Keine Varianten, sofern der Nutzer sie nicht ausdrücklich verlangt.

## Unverhandelbare Regeln

- Nichts erfinden, das nicht sichtbar oder ausdrücklich als gewünschte Fantasie vorgegeben ist.
- Keine falschen Bewegungen behaupten: Ein ruhendes Bild zeigt nicht automatisch „sliding“, „falling“, „bouncing“ oder „slipping“.
- Kleidungsdetails korrekt benennen. Cut-outs sind keine Schnürung; dekorative Riemchen halten nicht zwangsläufig das Kleidungsstück.
- Kein unklarer Bezug von `it`, `them`, `one` oder `there`. Das Bezugswort muss sofort verständlich sein.
- Keine redundante CTA: Haupttext und Sticker dürfen nicht dieselbe Frage zweimal stellen.
- Keine generischen Fragen wie `what do you think?`, wenn das Bild eine konkretere Interaktion erlaubt.
- Eine starke Story darf ohne Sticker veröffentlicht werden. Niemals einen leeren oder schwachen Sticker erzwingen.
- `Text + Fragen-Sticker` ist nur eine mögliche Form und nicht das Standardformat.
- Qualität vor Variation (Nutzer, 29.11.2026): Immer die stärkste Version liefern, auch wenn sich Mechanik, Pose oder Satzbau wiederholen; Überschneidungen nur als Posting-Hinweis nennen.
- Form, Satzbau und CTA müssen über mehrere Storys sichtbar variieren. Wiederhole nicht ständig `would you`, `should i`, `tell me` oder `could you handle`.
- Vom Nutzer bereits akzeptierte Satzteile bleiben erhalten. Bei `analysiere nochmal` wird nicht automatisch umgeschrieben; nur bei einem belegbaren Qualitätsgewinn ändern.
- Wenn die bestehende Version nach erneuter Prüfung die beste bleibt, ausdrücklich sagen, dass nichts geändert wird.
- Keine Behauptung, zu „1000 %“ sicher zu sein. Stattdessen die überprüften Gründe knapp nennen.
- Kein AI-/Bot-Ton: keine Schablonen wie `X on, Y on... time to ...`; lässiger Texting-Stil (`u`, `wanna`) ist erwünscht; indirekte CTAs sind eine starke eigene Form (Jonathan, 22.10.2026).
- Weiblich-menschlicher Ton (Nutzer, 11.11.2026): Jeder Satz klingt wie von einer Frau getippt – Bemerkung statt Zustandsbeschreibung (`this robe isn't covering much of my ass`), weibliche Flirt-Verben (`should i just slip out of it for u?` statt `want me to just take it off?`), keine aufgesetzten Füllwörter wie `ok` am Satzanfang.
- Niemals andere Personen einbeziehen – vor allem keine fremden Männer (Mechaniker, Nachbar, Ex, „him“ usw.). Das wirkt schlampig. Der Fan ist immer der einzige Mann in der Szene (Nutzer, 23.10.2026). Ausnahme (Nutzer, 11.11.2026): Eine Freundin darf vorkommen, wenn sie im verkauften Inhalt wirklich mitspielt und der Nutzer es vorgibt (z. B. Girl-Girl-Tape) – eindeutig weiblich benennen (`my bestie`), nie `a friend`.
- Niemals „thinking about u“ / „missing u“ / „can't stop thinking about you“ – eine Story geht an alle, so etwas wirkt unecht (Nutzer, 23.10.2026).
- Jede Story muss ins Selling führen (Nutzer, 27.10.2026): Der CTA zeigt auf konkreten, verkaufbaren Inhalt aus dem Set (z. B. Bilder ohne BH/ohne Set), der Fan äußert selbst den Wunsch (`want/wanna see`, nicht `can i show u` – sonst wirkt es gratis), lieferbar jetzt in den DMs. Reine Fantasie-/Rollenspiel-Fragen ohne Produkt dahinter (`never done it on this table... wanna be the first?`) reichen nicht.
- DM-CTAs müssen für das Chat-Team ohne Zusatzanweisung einlösbar sein. Keine unbestimmten Versprechen wie ein „secret“; lieber ein konkreter, bildbezogener Anreiz wie `whoever messages me first gets this angle without the top` (nicht vage wie `a little something`) und einen Chatter-Hinweis im Archiv festhalten.

## Stimmen der Creatorinnen

### Jenny

- verspielt, frech, cute, selbstbewusst
- starke Kontraste: süßer Ausdruck versus anzügliche Pose
- kurze Teases, keine übermäßig dominante Sprache

### Lina

- warm, direkt, selbstironisch und körperbewusst
- ehrliche Anprobe-/Alltagssituationen funktionieren gut
- große Brüste dürfen direkt, aber nicht abwertend thematisiert werden

### Sarah

- reifer, selbstbewusster, offensiver
- klare Körperhaltung, Blick, Rückansicht, Heels, Strümpfe und Lingerie dürfen direkter formuliert werden
- nicht in plumpe reine Aufzählungen verfallen

### Leni

- modern, verspielt, direkt und neugierig
- Handposition, Reißverschluss, Spitze und kontrastierende Outfitdetails funktionieren gut
- Fragen dürfen frech sein, müssen aber exakt zum Bild passen

### Leonie

- verspielt, cute und nasty zugleich
- Alltags-/Zuhause-Situationen (Pyjama, Schreibtisch, Sessel) mit frechem Twist
- darf direkt nasty sein, aber über die Szene, nicht über derbe Wörter

## Ausgabeformat

Keine Platzierung angeben (Nutzer-Wunsch, 23.10.2026). Nur Form und Text.

Text + Fragesticker:

```text
<Model> Story:

Text: <normaler Storytext>

Question-Sticker: <Frage>
```

Nur Question-Sticker:

```text
<Model> Story:

Question-Sticker: <vollständige Frage>
```

Nur Text:

```text
<Model> Story:

Text: <vollständiger Storytext>
```

## Stil

- englische Story-Copy kleinschreiben
- maximal ein Emoji pro Textelement
- niemals das Teufelsemoji (😈 oder 👿) verwenden
- kurze, gesprochene Sätze
- Ellipsen sparsam als natürlicher Übergang
- keine Marketingbegriffe und keine erklärenden Metaphern
- lieber ein klarer visueller Gedanke als drei Details in einem Satz

## Quellen im Repository

- SOPs: `sops/` (bei jedem Bild: `sops/07-auto-check-per-image.md`)
- bestätigte Arbeitsregeln aus Feedback: `references/jonathan-feedback.md`
- ältere rekonstruierte Stilbeispiele: `references/recovered-story-examples.md`
- verbindliches André-Feedback zur Variation: `references/andre-feedback.md`
- verbindliches CTA-Feedback für DM-Storys: `references/cta-feedback.md`
- wiederkehrende Fehler und Selbstkontrolle: `references/lessons-learned.md`
- aktuelle Storyfassungen: `stories/final-stories.md`
- strukturierte Daten: `data/stories.json`
