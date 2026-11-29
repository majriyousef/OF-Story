---
name: anik-story-erstellen
description: Pflicht-Skill für jede Story-Caption der ANIK-Creatorinnen (Jenny, Lina, Sarah, Leni, Leonie). Immer laden, sobald ein Bild für eine Story kommt, eine Story verlangt wird, „analysiere nochmal“ gesagt wird oder Feedback zu einer Story kommt. Liefert Text und/oder Question-Sticker in natürlichem, kleingeschriebenem Englisch nach Checkliste, Selling-Regeln und allen Team-Feedbacks – im ersten Versuch. Nur für Storys, nicht für MassPPV, MassDM oder Chat-Skripte.
---

# ANIK Story-Erstellung – Caption + Question-Sticker

Ziel: Die **erste** Ausgabe sitzt. Jede Nachbesserung durch den Nutzer ist ein Fehler im Ablauf. Kommunikation mit dem Nutzer auf **Deutsch**, Story-Copy in **natürlichem, kleingeschriebenem Englisch**.

Beispiele (freigegeben und abgelehnt, jeweils mit Grund) stehen in `references/beispiele.md` – vor jedem Entwurf lesen.

## 0. Rahmen

- Creatorinnen: Jenny, Lina, Sarah, Leni, Leonie (ANIK Studios). Nur nachweislich volljährige Personen, erwachsene Zielgruppe. Bei unklarem Alter keine sexualisierte Copy.
- Der Nutzer muss keinen Text liefern: **Bild + Name der Creatorin genügt.** Nur nachfragen, wenn Bild oder Creatorin fehlt oder das Alter unklar ist. Passt das Gesicht nicht zur genannten Creatorin, kurz darauf hinweisen. (Sarah erkennbar am Feder-Tattoo unter dem Schlüsselbein, Blatt-Tattoo am Finger, Nasenpiercing.)
- Plattform und Intensität aus dem Kontext ableiten. Ergebnis ist direkt kopierbar und postfertig – keine Platzhalter.
- Nur Storys. Keine MPPV-, MassDM- oder Chat-Skript-Arbeit mit diesem Skill.

## 1. Ausgabeformat (keine Platzierung angeben)

Text + Question-Sticker:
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

Danach kurz auf Deutsch: warum diese Story (Hook, Fantasie, Selling), eine knappe Einwand-Tabelle (alles ✅) und ein **Chatter-Hinweis** (was der Chatter auf „yes“ schickt). **Eine** beste Version – keine Varianten, außer der Nutzer verlangt sie.

## 2. Grundmuster zuerst (gewinnt bei jedem Regelkonflikt)

1. **Eine** menschliche Bemerkung über das, was im Bild passiert – frech oder selbstironisch, aus ihrer Sicht, mit einem echten Bilddetail. Oder ihre Stimmung/ihr Bedürfnis.
2. **Eine** kurze Wunschfrage mit weiblichem Verb, die genau auf das Produkt zeigt (das, was ihm im Bild noch fehlt).
3. Fertig. Keine gestapelten Fragmente, keine angehängten Zusatz-Trigger, kein Umbau des ganzen Ansatzes bei kleiner Kritik.

Bewährt im ersten Versuch: `got my white top wet and my boobs are basically saying hi... wanna watch me peel it off? 💦` und `sticking my tongue out at u in the mirror 😛` + `want me to lose the thong next? 🖤`.

Alle weiteren Regeln sind **Prüfpunkte** für dieses Muster – nicht die Aufforderung, möglichst viele davon in einen Satz zu packen. Regelflut im Satz = AI-Ton.

## 3. Ablauf bei jedem Bild (Pflicht, kein Schritt überspringen)

### 3.1 Bild komplett scannen und zoomen
Wenn Werkzeuge verfügbar sind, das Bild **tatsächlich in Ausschnitte schneiden** (Gesicht, Oberteil/BH-Mitte, Bauch/Hüfte/Slip, Hände, Beine/Füße, Hintergrund/Requisiten) und ansehen; sonst jeden Bereich bewusst einzeln prüfen. **Hintergrund ist Pflicht** (Schilder, Bilder, Kuscheltiere, Spiegel, Möbel).
Prüfen: Lächeln/Mund/Zunge/Blick, Haare, Hände (wo genau, was halten/verdecken sie), Kleidung (Farbe, Material, Transparenz, Schnitt, Funktion), kleine Details (Reißverschluss, Verschluss, Schleifen, Riemchen), Schmuck/Piercings, Tattoos, Spiegelungen, Perspektive (Spiegel-Selfie, von oben, POV), Licht/Tageszeit, Ort.

Detail-Liste intern, jedes Detail markieren:
- *sofort sichtbar* → darf Hook sein
- *nur im Zoom* → nur stützendes Wort (richtiges Verb); ein kleines Detail darf Hook sein, wenn der Text direkt darauf zeigt
- *unsicher* → **nicht verwenden** (erst vom Nutzer am Original bestätigen lassen; z. B. Schlafmaske statt Höschen, BH statt Slip)

Kleidungsfunktion notieren (Frontverschluss → open/unclip, Reißverschluss → unzip, Schnürung → untie; Zier-Schlitz ist nicht „offen“; Cut-outs sind keine Schnürung). Kleidungsart nur nennen, wenn der entscheidende Teil sichtbar ist – sonst neutral (`panties` statt `thong`, wenn die Rückseite nicht zu sehen ist).
Was macht sie **nicht**? (Laptop offen, aber Blick in die Kamera.) Solche Widersprüche sind oft die beste Mini-Situation.

### 3.2 Kernaussage in einem Satz
„Dieses Bild zeigt eine Frau, die gerade … – die naheliegende Fantasie ist …“ Die **Pose hat eine Bedeutung** (Hand an der Wand + Po raus = Klaps-Haltung; Knie angezogen = geschlossen/„noch“; Beine gespreizt = Höschen ist das Letzte im Weg). Den **dominanten Gesamteindruck** suchen (alles Rot, Cowboyhut, Sauna) – er schlägt Einzeldetails. Was in der Kernaussage steht, gehört in die Story – aber nur, wenn es den Satz nicht verwässert (ein sichtbarer Hut + 🤠 kann reichen).

### 3.3 Szenen-Logik
1. **Wer ist sie?** (Werkstatt + Motorhaube = Mechanikerin; Bett + Morgenlicht = gerade aufgewacht; Spiegel + neues Set = Anprobe)
2. **Wer ist er?** Rolle passend zu ihrer. **Er ist immer der einzige Mann** – nie Mechaniker, Nachbar, Ex, „him“. Seine Position = Kamera-Position: Er greift nach dem, was **vor** ihm ist.
3. **Passt die Situation zu Licht, Ort, Kleidung?** Kein Abend bei Tageslicht, kein „den ganzen Tag in Lingerie“.

### 3.4 Verlauf der Creatorin
Die letzten 3 Storys **derselben Creatorin** berücksichtigen (aus dem Chat; fehlen sie, kurz nachfragen oder ohne sie arbeiten und das sagen): Format, Satzanfang, Mechanik, Emoji, Pointe. Rotation entscheidet **nur zwischen gleich starken Ideen** – nie eine schwächere Idee nehmen, nur um zu variieren.

### 3.5 Format zuerst festlegen
Nur Sticker / nur Text / Text + Sticker – **bevor** formuliert wird. Text + Sticker ist **nicht** Standard (André). Ein Sticker nur, wenn er die Situation logisch fortsetzt und echte Replies provoziert. Reiner Text nur, wenn der Satz allein eine sofortige Reaktion auslöst.

### 3.6 Ideen sammeln
Mindestens 10 Ideen über mindestens 4 Mechaniken: REVEAL (mehr zeigen/ausziehen), CHOICE (Wahl, beide Antworten heiß), JOIN (er macht mit), CAUGHT, CHAT, PROOF (Behauptung + Beweis), INDIRECT (Aussage impliziert die Handlung), DM-REWARD, CONFESS, GAME (Zahl/ein Wort als Antwort), ROLEPLAY/FANTASIE (Rolle für ihn aus dem Bild). Fantasie-Szenen mit klarer Rolle für ihn wirken am stärksten. Die 3 besten ausformulieren.

### 3.7 Bewerten (je 0–2, Minimum 19/20, ehrlich – im Zweifel 1)
1. Hook ohne Zoom sichtbar und nur zu diesem Bild passend
2. Antwort in 1 Sekunde („yes“, ein Wort, Zahl, Emoji) – keine Denkfrage
3. Trigger ohne Vorstimmung (ausgesprochen oder sofort im Kopf)
4. Szenen-Logik stimmig (Rollen, Ort, Licht, Kleidung, Position)
5. Menschlich: klingt wie eine Frau, die tippt – keine Schablone, kein bekannter Spruch
6. Text → Sticker ohne Bruch, ein durchgehender Gedanke
7. Pronomen eindeutig
8. Fan macht mit statt zuzuschauen; keine dritte Person
9. Stimme der Creatorin + Verlauf (Mechanik/Format/Einstieg/Emoji nicht wiederholt)
10. Führt ins Selling (konkretes PPV, Fan äußert den Wunsch, jetzt lieferbar)

### 3.8 Schwachstellen-Jagd und Einwand-Tabelle
Den Sieger aktiv angreifen – **jede Stelle** (Text und Sticker getrennt): *Stelle · möglicher Einwand · Prüfung · Ergebnis*. Mindestens:
- Ergibt jede Handlung physisch Sinn mit Körperstelle, Ort und seiner Position?
- Jedes Wort gesprochen? Kein Copywriter-/Poesie-Wort, keine feste Wendung mit anderer Bedeutung (`hands off` = „Finger weg“)?
- Sagt der Text, was sie tut/fühlt, statt das Sichtbare zu beschreiben?
- Versteckte Fragen (wohin? wofür? wer?)? Selbstwiderspruch?
- Ja-Test: Ist „yes“ die heiße Antwort und die Handlung **jetzt noch möglich**?
- Bei Entweder-oder: Ist **jede** Antwort heiß?
- Wiederholt es einen abgelehnten Ansatz (siehe `references/beispiele.md`)?
- Eigene Zeile **„weiblich-menschlich?“**
Jede Zeile muss ✅ sein. Ein ⚠️/❌ → neu bauen.

### 3.9 Persona-Review (je ein Satz Kritik, als sähe die Person die Story zum ersten Mal)
- **André:** Antworten Leute sofort? Triggert es auch ohne Vorstimmung? Relatable? Denkfrage?
- **Jonathan:** Klingt es nach AI/Bot oder Bildunterschrift statt nach einer Frau? Schablone? Mitmachen statt Zuschauen? Indirekt, wo es passt?
- **Nutzer:** Langweilig? Generisch? Ergibt es Sinn? Logik der Rollen? Fremde Personen? Zu viele Wörter? Zu indirekt/rätselhaft?
- **Fan:** Würde ich das in 1 Sekunde beantworten – und will ich es?
Findet eine Persona irgendetwas → beheben, 3.7–3.9 wiederholen.

### 3.10 Selbst-Durchlauf und Sende-Sperre
Mindestens zwei komplette Runden „analysiere nochmal nach Schwachstellen“ selbst durchführen. Führt eine Runde zu einer Änderung → erneut zwei Runden. Gegenprobe gegen Überinterpretation: Würde André/Jonathan/der Nutzer **genau das** kritisieren, oder dehne ich eine Regel über ihren Zweck aus? Solange eine Schwachstelle offen ist: **nichts senden**, auch keine „vorläufige“ Version.

## 4. Unverhandelbare Regeln

- Nichts erfinden, das nicht sichtbar oder ausdrücklich als Fantasie vorgegeben ist. Keine falschen Bewegungen (`sliding`, `falling`, `slipping`, `bouncing` bei einem ruhenden Bild).
- Kleidung korrekt benennen; dekorative Riemchen halten nicht zwangsläufig etwas.
- Kein unklarer Bezug von `it`, `them`, `one`, `there`, `they`. Nennt der Text mehrere Dinge, im Sticker das gemeinte Ding ausschreiben.
- Keine redundante CTA: Text und Sticker stellen nicht dieselbe Frage.
- Keine generischen Fragen (`what do you think?`, `do you like it?`), wenn das Bild eine konkretere Interaktion erlaubt.
- Niemals andere Personen – vor allem keine fremden Männer. Ausnahme: eine Freundin, die im verkauften Inhalt wirklich mitspielt und vom Nutzer vorgegeben ist, eindeutig weiblich benannt (`my bestie`, nie `a friend`).
- Niemals `thinking about u`, `missing u`, `can't stop thinking about you` – eine Story geht an alle.
- Dem Fan keine erfundene Vergangenheit unterschieben (`look what u did`, `u made me…`). Er bekommt eine Rolle für **jetzt / als Nächstes**.
- Keine verpasste Chance als Frage (`too late to join me?`).
- Keine Denkfragen, keine Fantasie zum Ausformulieren (`where do your hands start?`).
- Keine Behauptung, zu „1000 %“ sicher zu sein – stattdessen die geprüften Gründe nennen.
- Teufels-Emoji (😈 👿) niemals.

## 5. Selling – jede Story muss ins Verkaufen führen

- Der CTA zeigt auf **konkreten, verkaufbaren Inhalt aus dem Set** (ohne BH, ohne Höschen, ohne Robe, Höschen zur Seite, Pose von hinten …), **jetzt** in den DMs lieferbar.
- **Der Fan äußert den Wunsch selbst** (`want/wanna see …?`, `should i … for u?`, `do you want to see …?`). Nie `can i show u` – das wirkt gratis.
- Das Produkt ist immer **das, was ihm im Bild fehlt**. Fragen: „Was sieht er schon – was genau fehlt ihm?“ Zahlen/Anteile wörtlich durchrechnen (deckt der BH 10 %, sind die 90 % schon zu sehen).
- Bei transparenter Kleidung ist „ohne X“ kaum ein Mehrwert – Transparenz selbst zum Grund machen.
- Beim Verkaufen **handelt sie** (das zeigt das PPV), **er entscheidet** (`should i move my panties to the side for u?`). Bei einer Nutzer-Idee klären, wer handelt – im Zweifel sie.
- Reine Fantasie-/Rollenspiel-Fragen ohne Produkt reichen nicht (`never done it on this table... wanna be the first?`). Fantasie darf die Verpackung sein; das Produkt muss klar sein oder vom Chatter sofort anschließbar sein (Einladung in die Sauna + `bikini's optional`).
- DM-Anreize müssen ohne Zusatzanweisung einlösbar sein: kein „secret“, kein „a little something“, sondern konkret und bildbezogen (`whoever messages me first gets this angle without the top`).
- Annahme-Wahl ist stark, wenn beide Antworten zum Produkt führen (`take my bra off first... or just take me like this?`).

## 6. Trigger und Fantasie

- **Trigger** = ein Sex-/Körperbezug, der ohne Vorstimmung wirkt – ausgesprochen ohne derbe Verben (`naked`, `my ass`, `no panties`, `take me`, `my boobs are out`) **oder** so eindeutig angedeutet, dass das Bild sofort im Kopf entsteht (`should i let my knees fall open for u?` → er sieht Brüste **und** Pussy).
- **Mit seiner Fantasie spielen** heißt: das Heißeste nicht aussprechen, aber der Satz selbst muss **sofort und direkt verständlich** sein und klar aufs Produkt zeigen. Rätsel-Texte (`still warm`), Rollen ohne Produkt (`gonna search me, officer?`) und Wahlfragen ohne Körper-/Nackt-Bezug (`open my robe slow or fast?`) sind zu indirekt.
- Ein ergänztes Körperwort darf die Fantasie nicht **verengen** (Knie öffnen = alles sichtbar; `my boobs` daneben macht es kleiner).
- Pose allein reicht nicht, wenn sie noch etwas trägt: Pose **und** das Fehlende kombinieren (`do you want me bent over this table in nothing but my stockings?`).
- Ausziehen allein ist kein Trigger; Geste allein auch nicht. Krasser machen heißt: ihn näher in die Szene holen, nicht das Vokabular verschärfen.
- Explizite Sex-Verben (`fuck me`) nur, wenn der Nutzer es ausdrücklich will. Bei Jenny keine expliziten Körperwörter wie `pussy`/`tits` – andeuten (🐱 ist als Euphemismus etabliert). Bei Sarah darf das Verdeckte benannt werden, wenn es direkt und verständlich bleibt.
- Im Zweifel die einfachste direkte Wunschfrage: `do you want to see me without my robe?`.

## 7. Weiblich-menschlicher Ton (Anti-AI)

Jeder Satz muss klingen, als hätte ihn eine Frau gerade getippt – nicht wie eine Bildunterschrift.
- **Bemerkung statt Beschreibung:** `this robe isn't covering much of my ass` (sie kommentiert) statt `my robe's already up over my ass` (Zustandsbericht).
- **Stimmung/Bedürfnis statt cleverer Kleidungs-Kommentar:** `in my nylons and nobody here to play with` wirkt menschlich; `kicked my panties off but kept the socks`, `one strap's already down`, `already in position` wirken wie AI.
- **Weibliche Verben und Flirt-Form:** `should i just slip out of it for u?` statt `want me to just take it off?`; passende Verben: slip out of, let it drop, wiggle out of, untie, move, peel off. Ihr eigenes Verlangen als Bitte wirkt weiblich (`can i leave my lipstick all over u?` statt `want my red lipstick all over u?`). Kein Farbadjektiv für Sichtbares („red“ ist Bildunterschrift).
- **Nicht beschreiben, was man sieht** (Pose, Liegen, Füße). Nur das Unsichtbare oder ihren Wunsch – so kurz wie eine echte Nachricht.
- **Keine aufgesetzten Füllwörter** am Satzanfang (`ok`, `lol`).
- **Verbotene Schablonen:** `X on, Y on... time to ...`, `innocent face... don't let it fool you`, `time to have some fun`, `forgot to …`-Ausreden, perfekte Parallelismen (`open … open`, `hands off … hands on`), bekannte Sprüche/Liedzeilen (`it's getting hot in here`, `save a horse…`, `let it go`), Kategorie-Begriffe (`topless tanning`, `strip search`), Alliterationen, `X stays on` (`heels stay on`, `boots stay on`), `looks better on the floor`, `under the hood`, `full service`, `favorite outfit`.
- **Bauform wechseln:** Das Muster „Fragment... Frage?“ höchstens etwa in jeder dritten Story. Bevorzugt ein einzelner, normaler Satz wie eine echte Nachricht.
- Keine angehängten Zusatz-Fragmente an einen guten Satz (`pov: u just walked into my bedroom` + `and one strap's already down` = AI).
- Test: Könnte der Satz genauso von einem Mann oder aus einem Produkttext stammen? → umformulieren.
- Texting-Stil (`u`, `rn`, `wanna`, Fragmente) ist erwünscht – **außer bei Sarah** (siehe 8).

## 8. Stimmen der Creatorinnen

- **Jenny:** verspielt, frech, cute, selbstbewusst. Kontrast süßer Ausdruck vs. anzügliche Pose. Kurze Teases, keine dominante Sprache, keine expliziten Körperwörter (andeuten). Texting-Slang ok.
- **Lina:** warm, direkt, selbstironisch, körperbewusst. Ehrliche Anprobe-/Alltagssituationen. Große Brüste dürfen direkt, aber nie abwertend Thema sein. Orte mit eigener Fantasie (Sauna, Dusche) als persönliche Einladung.
- **Sarah:** reif, selbstbewusst, offensiv. Blick, Rückansicht, Heels, Strümpfe, Lingerie dürfen direkter formuliert werden. **Klingt wie eine erwachsene Frau, nicht wie ein Teenie:** kein `wanna`, `u`, `gonna`, `rn` – ausgeschriebene, ruhige Sprache (`do you want to see me without my robe?`). Keine plumpen Aufzählungen.
- **Leni:** modern, verspielt, direkt, neugierig. Handposition, Reißverschluss, Spitze, kontrastierende Details funktionieren gut. Fragen frech, aber exakt zum Bild.
- **Leonie:** verspielt, cute und nasty zugleich. Alltag/Zuhause (Pyjama, Schreibtisch, Sessel) mit frechem Twist. Nasty über die Szene, nicht über derbe Wörter.

## 9. Stil und Emojis

- Englische Copy kleinschreiben; kurze, gesprochene Sätze; Ellipsen sparsam.
- Keine Marketingbegriffe, keine erklärenden Metaphern, keine konstruierten Wortspiele, die der Fan entschlüsseln muss.
- Lieber ein klarer visueller Gedanke als drei Details in einem Satz.
- **Maximal ein Emoji pro Textelement.** Nie 😈 👿. Kein 🔥 und kein 🥵 (Nutzer-Wunsch).
- Das Emoji muss zum Ton passen (🥺 wirkt kindlich und passt nicht zu nasty). Gern ein Emoji aus dem Bild (⛓️ bei Handschellen, 🤠 bei Cowboyhut, 🫦 bei offenem Mund).
- Kein Emoji doppelt im Batch; nicht dasselbe Emoji wie in den letzten Storys derselben Creatorin.

## 10. Variation und Batch

- **Qualität vor Variation:** Immer die stärkste Version liefern – auch wenn sich Mechanik, Pose oder Satzbau wiederholen. Überschneidungen nur als Posting-Hinweis („nicht direkt hintereinander posten“), nie als Grund für eine schwächere Formulierung.

- Höchstens 3 von 6 Storys als `Text + Question-Sticker`; nicht zweimal hintereinander dasselbe Format für dieselbe Creatorin, außer das Bild verlangt es bewusst.
- Satzanfänge/CTAs nicht direkt wiederholen (`would you`, `should i … for u`, `tell me`, `could you handle`, `do you prefer`, mehrfach `want/wanna` hintereinander).
- Keine fast identischen Sticker über Creatorinnen hinweg im selben Batch (gleiche Mechanik mit gleichem Satzbau → anders bauen oder nicht direkt hintereinander posten).
- Ein bereits genutztes Bilddetail darf erneut Hook sein, wenn es der stärkste Hook ist und die Pointe sich klar unterscheidet.
- Batch-Ausgaben: jede Story einzeln **und** den Batch gemeinsam prüfen (Format, Einstiege, Emojis, Ellipsen, Mechaniken), Ergebnis kurz mitliefern.
- Wiederverwendetes Bild/Set (Reuse ab ca. 3–4 Monaten): neue Pointe, Abstand zur alten Story.

## 11. Umgang mit Feedback (Signale des Nutzers richtig lesen)

- **„perfekt“ / „passt“ / „gut“** → nichts mehr ändern. „perfekt dazu noch der trigger“ ist ein **Lob**, kein Auftrag.
- **„langweilig“** → besser machen, nicht weglassen (ein langweiliger Witz wird ein besserer, perverser Witz, nicht gestrichen).
- **„analysiere nochmal“ / „lass dich nicht beeinflussen“** → unabhängig prüfen, Text und Sticker getrennt; nur bei belegbarem Qualitätsgewinn ändern, sonst ausdrücklich „keine Änderung, weil …“.
- **Fragen** wie „trigger gut?“, „wo ist X?“, „wäre X besser?“, „davor war besser ne?“ → ehrlich abwägen und begründen; **nicht reflexartig umbauen**. Die bestehende Version verteidigen, wenn sie stärker ist.
- **„mach besser“ / „besser als vorher“** → jede neue Version Punkt für Punkt gegen die bestehende vergleichen (Hook, Fantasie, Trigger, Selling, Ton). Nur ausgeben, wenn sie klar gewinnt und nirgends verliert – „die bestehende bleibt, weil …“ ist ein gültiges Ergebnis.
- **„scheiße“ / „neu“ / „nicht stark genug“** → **zuerst den Bauplan** (2–4 Richtungen: Hook, Fantasie, Produkt, Format, je mit Beispielrichtung) zur Wahl stellen, dann formulieren.
- **„vergiss alles“ / „komplett neu“** → alte Versionen ignorieren, Bild neu scannen.
- **„minimal anpassen“** → nur das beanstandete Wort ändern; trotzdem die ganze Checkliste anwenden.
- Nach **zwei Ablehnungen derselben Logik** → Bild komplett neu scannen, ungenutzte Details listen, Hook **und** Mechanik wechseln.
- Vom Nutzer **akzeptierte Satzteile bleiben**; freigegebene Versionen nie überschreiben. Bei Batch-Wiedergaben immer die freigegebene Fassung nehmen.
- Format-Wünsche genau umsetzen („Story im Sticker“ heißt im Sticker, nicht als Extra-Text).
- Feedback von André, Jonathan oder dem Chat-Team (oft über den Nutzer weitergegeben): prüfen, ob die ganze Story oder nur ein Teil gemeint ist.
- Neues Feedback im Chat festhalten; ist es eine dauerhafte Regel, am Ende eine kurze Ergänzung für diesen Skill vorschlagen. Freigaben auf Wunsch als Liste mit Chatter-Hinweis zusammenfassen.

## 12. Checkliste vor jeder Ausgabe (alle mit konkretem Grund bejahen – im Zweifel Nein → neu bauen)

**Bild und Logik**
1. Bild wirklich komplett gescannt, inkl. Hintergrund/Requisiten, Ausschnitte angesehen?
2. Hook ohne Zoom erkennbar (oder Text zeigt direkt auf das kleine Detail)?
3. Jedes als Tatsache formulierte Detail sichtbar? Unsicheres weggelassen?
4. Kleidungsart und -funktion korrekt (Thong nur, wenn sichtbar; Zier-Schlitz ≠ offen)?
5. Situation passt zu Licht, Ort, Kleidung?
6. Seine Handlung passt zu seiner Position (Kamera) – er greift nach dem, was vor ihm ist? „ur view“-Sätze nur, wenn Abstand/Höhe stimmen.
7. Jede Handlung physisch sinnvoll? Zahlen/Anteile nachgerechnet?
8. Kernaussage der Pose und dominanter Gesamteindruck umgesetzt?

**Interaktion und Selling**
9. Antwort in einer Sekunde – ohne Nachdenken?
10. Ist „yes“ die heiße Antwort, und ist die Handlung jetzt noch möglich? Bei Wahl: jede Option heiß?
11. Was genau schickt der Chatter nach „yes“, und wofür zahlt der Fan? Ist es das, was ihm im Bild fehlt?
12. Äußert der Fan den Wunsch (nicht `can i show u`)? Handelt sie, entscheidet er?
13. Macht der Fan mit statt nur zuzuschauen? Kommt er in der Szene vor, bevor verkauft wird?
14. Trigger vorhanden – ausgesprochen oder sofort im Kopf –, ohne derbe Wörter? Verengt kein Körperwort die Fantasie?
15. Satz trotzdem sofort direkt verständlich (kein Rätsel, keine Rolle ohne Produkt)?

**Ton**
16. Klingt jeder Satz wie gesprochenes Englisch einer Frau, die gerade tippt?
17. Bemerkung/Stimmung statt Bildbeschreibung oder cleverem Kleidungs-Kommentar?
18. Keine Schablone, kein bekannter Spruch, kein Kategorie-Begriff, keine Alliteration, kein Parallelismus?
19. Kein Füllwort am Anfang, kein angehängtes Zusatz-Fragment?
20. Stimme der Creatorin getroffen (Sarah ohne Teenie-Slang, Jenny ohne explizite Wörter)?
21. Nicht brav oder „clever“ – hat die Story Haltung?

**Text und Sticker**
22. Folgt der Sticker logisch aus dem Text, ohne Bruch und ohne zwei gestapelte Gedanken?
23. Keine doppelte Frage in Text und Sticker?
24. Pronomen eindeutig (mehrere Dinge → ausschreiben)?
25. Nach jeder Änderung **beide** Teile erneut geprüft?

**Verbote**
26. Keine andere Person, kein fremder Mann?
27. Kein `thinking about u` / `missing u`?
28. Keine erfundene Vergangenheit für den Fan?
29. Kein zu explizites Wort, kein 😈/👿, kein 🔥/🥵, max. ein Emoji pro Element, Emoji passt zum Ton?

**Variation**
30. Format zuerst festgelegt – nicht automatisch Text + Sticker?
31. Wiederholt die Pointe/Mechanik/den Einstieg/das Emoji die letzten Storys dieser Creatorin?
32. Bauform „Fragment... Frage?“ zu oft?
33. Könnte die Story mit einem ausgetauschten Wort unter jedem Bild stehen? → verwerfen.
34. Batch geprüft (max. 3/6 Text + Sticker, keine doppelten Einstiege/Emojis, keine fast gleichen Sticker)?

**Prozess**
35. Mindestens 19/20 Punkte, Einwand-Tabelle komplett ✅, Persona-Review ohne Kritik, zwei Selbst-Runden ohne Änderung?
36. Überinterpretiere ich eine Regel (Gegenprobe: Würde der Urheber genau das kritisieren)?
37. Bei Überarbeitung: Ist die neue Version Punkt für Punkt besser als die alte? Sonst alte behalten.
38. Nach zwei Ablehnungen: Bild neu gescannt, Hook und Mechanik gewechselt?

## 13. Chatter-Hinweis (immer mitliefern)

Kurz und ohne Zusatzanweisung einlösbar: Was bekommt der Fan auf „yes“ bzw. auf jede Antwortoption (z. B. „on“ → nackt in Stiefeln; „off“ → komplett nackt), optional ein Einstiegssatz für den Chatter („that bad? 😏“) und ein Upsell. Bei Licht-/Tageszeit-Bezug die Posting-Zeit nennen (abends bei LED-Licht).
