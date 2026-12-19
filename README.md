# Songbattle – Einrichtung

Songbattle ist eine Web-App (`index.html` + `icon.png`). **Alles läuft am iPhone:** Lieblingssongs laden,
Duelle abstimmen und die Songs abspielen. Den Mac brauchst du höchstens für die einmalige Einrichtung (Schritt 1).

Die Songs kommen direkt von deinem Spotify-Konto über die Spotify-Schnittstelle. Es ist egal, ob die
Spotify-App am Mac geöffnet ist.

## 1. App online stellen (einmalig, kostenlos, z. B. GitHub Pages)

Spotify verlangt für die Anmeldung eine HTTPS-Adresse.

1. github.com → Konto anlegen → **New repository** `songbattle` (Public).
2. **Add file → Upload files** → `index.html` und `icon.png` hochladen → *Commit*.
3. **Settings → Pages** → *Deploy from a branch* → `main` / `(root)` → *Save*.
4. Nach ca. 1 Minute: `https://<dein-github-name>.github.io/songbattle/`

## 2. Spotify-Developer-App (einmalig, geht auch am iPhone)

1. <https://developer.spotify.com/dashboard> → **Create app**.
2. **Redirect URI** = genau die Adresse aus Schritt 1 inkl. `/` am Ende.
3. **Web API** anhaken → Speichern.
4. **Settings → User Management** → deine Spotify-E-Mail eintragen.
5. **Client ID** kopieren.

## 3. Am iPhone

1. Adresse aus Schritt 1 in **Safari** öffnen → **Einrichten** → Client ID einfügen → *Speichern & anmelden*.
2. Bei Spotify zustimmen. Alle Lieblingssongs (z. B. 169) werden geladen.
3. **Teilen → Zum Home-Bildschirm**, dann startet Songbattle wie eine App.

## 4. Spielen

- **Modus „📊 Schweizer System“ (Standard):** Vorrunde mit Punkten – jede Runde treffen Songs mit gleicher Bilanz
  aufeinander (Sieger gegen Sieger), keine Wiederholungen, niemand fliegt nach einer Niederlage raus. Bei ungerader
  Anzahl bekommt pro Runde ein Song ein Freilos (= 1 Punkt). Gleichstand entscheidet die Buchholz-Wertung (Punkte der Gegner).
  Danach spielen die Besten (Top 8/16/32) eine gesetzte K.-o.-Endrunde. Bei 169 Songs, 3 Vorrunden + Top 32: **283 Duelle**.
  Mehr Vorrunden = genauere Rangliste (4 Runden: 367 Duelle).
- **Modus „⚔️ K.-o.“:** schnell (168 Duelle bei 169 Songs), aber nur der Sieger ist sicher.
- **Teilnehmer: „Alle“** nimmt alle Lieblingssongs. Ist die Zahl keine Zweierpotenz (z. B. 169), gibt es zuerst eine
  **Qualifikation**: 82 Songs spielen 41 Duelle, 87 ziehen per Freilos weiter. Ab dann geht es mit 128 Songs normal
  im K.-o.-System weiter (168 Duelle insgesamt).
- **Abspielen über:**
  - **📱 Spotify-App:** ganzer Song in der Spotify-App auf dem iPhone, Songbattle bleibt dabei im Vordergrund.
    Startpunkt wählbar (Anfang / 0:30 / 1:00 / Mitte). Braucht **Premium**.
    iOS legt Spotify schlafen, wenn es länger nichts spielt. Dann erscheint „Spotify-App aufwecken“:
    tippen, Spotify öffnet sich, oben links zurück zu Songbattle, und der Song startet.
  - **▶ Im Songbattle:** Spotify-Player direkt in der Karte, ohne App-Wechsel. Ist Safari nicht bei
    open.spotify.com angemeldet, hörst du nur eine 30-Sekunden-Vorschau.
- **Player in jeder Karte:** ▶/❚❚, **↺ 15 / 15 ↻** (15 Sekunden zurück/vor) und eine **Spulleiste** – alles direkt im Songbattle.
  Mit „📱 Spotify-App“ läuft der ganze Song (Premium); den Ton liefert die Spotify-App im Hintergrund, du bleibst im Songbattle.
- **👑 Weiter** = Gewinner · ↶ = rückgängig.
- Ein laufendes Battle wird gespeichert und kann später fortgesetzt werden.

## 5. Top-Songs genauer ranken

Nach jedem Battle tippst du im Ergebnis auf **🎯 Top-Songs genauer ranken**. Dann treten die besten Songs noch einmal gegeneinander an:

- **Top 8 / 12 / 16 – Jeder gegen jeden:** Jedes Paar wird genau einmal verglichen (28 / 66 / 120 Duelle). Das ist die genaueste Methode. Gewertet wird nach Siegen, dann nach dem direkten Vergleich, dann nach der Stärke der geschlagenen Gegner, dann nach dem früheren Platz.
- **Top 24 / 32 – Schweizer System:** 6 Runden (72 / 96 Duelle).

Die Plätze dahinter werden aus dem vorherigen Battle übernommen. **Jedes fertige Battle bleibt unter „Gespeicherte Ergebnisse“ erhalten.** Es geht also nichts verloren, und du kannst jedes Ergebnis erneut verfeinern.

## 6. Schwache Songs aus den Lieblingssongs entfernen

Im Ergebnis tippst du auf **🧹 Schwache Songs aus Lieblingssongs entfernen**. Dort wählst du die Songs aus:

- **nach Niederlagen** (z. B. „mindestens 4× verloren“) oder
- **ab einem Platz**.

Jeden Song kannst du einzeln an- oder abwählen. Beim ersten Mal fragt Spotify noch einmal nach der Erlaubnis, deine Lieblingssongs zu ändern. Deine Ergebnisse bleiben dabei erhalten. Unter **„Zuletzt entfernt“** kannst du alles wiederherstellen. Nur das ursprüngliche Hinzufüge-Datum geht dabei verloren.

## Wie die Rangliste gewichtet

Im Schweizer System zählt nicht nur die Bilanz. Jeder Song bekommt eine **Wertung** (Bradley-Terry, ähnlich wie Elo). Wie stark ein Gegner ist, fließt stufenlos ein: Eine Niederlage gegen einen Top-Song kostet wenig, eine gegen einen schwachen Song viel. Bei einem Sieg ist es umgekehrt. Bei jedem Song siehst du seine Gegner mit deren Platz (✓ gewonnen, ✗ verloren). Wer welches Duell gewonnen hat, wird ab jetzt gespeichert. Bei älteren Ergebnissen wird es aus den Bilanzen abgeleitet (markiert mit *).

## Vorschau in der Rangliste

In der Rangliste am Ende hat jeder Song einen **▶**-Knopf. Tippst du darauf, erscheint unten ein Mini-Player mit Play/Pause, ±15 Sekunden und Spulleiste. Mit ✕ schließt du ihn.

## Neue Songs entdecken

Im Ergebnis tippst du auf **🔍 128 neue Songs nach diesem Ranking finden**. Oder direkt auf der **Startseite: 🔍 128 neue Songs finden** – der Knopf ist immer da, sobald deine Lieblingssongs geladen sind, auch wenn du noch kein Battle gespielt hast. Das nutzt **alle bisherigen Ergebnisse** zusammen (Lieblingssongs-, Entdecken- und verfeinerte Battles, Verfeinerungen zählen doppelt; ausgeschlossene Songs zählen negativ; schon gespielte Songs kommen nicht noch einmal, auch nicht als andere Version wie Remix, Live, Sped up oder feat.-Variante) und zeigt dir zuerst die Liste der gefundenen Songs. **Vor dem Start aussortieren:** Tippe Songs an, die du nicht willst (🚫, ausgegraut und durchgestrichen). Sie werden **disqualifiziert** (spielen nicht mit und stehen im Ergebnis als „🚫 disqualifiziert“ auf dem letzten Platz), aus dem Geschmacksprofil ausgeschlossen und nie wieder vorgeschlagen. Nochmal tippen nimmt sie wieder auf. Dann **⚔️ Battle mit X Songs starten**.

Nach einem Entdecken-Battle findest du im Ergebnis **🔍 128 weitere neue Songs finden**. Grundlage sind immer deine Lieblingssongs plus alle bisherigen Battles. Songs, die du ausgeschlossen (🚫) oder im letzten Battle schwach bewertet hast, ziehen ihre Künstler nach unten: Künstler ausgeschlossener Songs werden **nie wieder** vorgeschlagen, auch nicht als Feature oder Remix, es sei denn, du magst sie insgesamt (z. B. weil viele ihrer Songs in deinen Lieblingssongs sind). Bremst Spotify wegen zu vieler Anfragen, wartet die App kurz; bei längerer Sperre gibt es erst einmal die bis dahin gefundenen Songs, und „↻ Neu suchen“ holt später mehr.

So geht Songbattle vor:

1. Aus deinen Ranglisten entsteht ein Geschmacksprofil: Künstler weit oben bekommen Pluspunkte, Künstler weit unten Minuspunkte.
2. Von deinen Top-Künstlern aus wächst ein **Künstler-Netz**: Künstler, mit denen sie zusammenarbeiten (und deren Partner), Remixer ihrer Songs und, falls Spotify sie liefert, Künstler aus denselben Genres. Je weiter weg, desto schwächer die Gewichtung.
3. **Etwa die Hälfte** der 128 Songs stammt von Künstlern, die noch nicht in deinen Lieblingssongs sind (höchstens 2 Songs pro neuem, 3 pro bekanntem Künstler).
4. Neue Künstler, die dir im Entdecken-Battle gefallen, werden selbst zum Ausgangspunkt. Das Netz lernt also mit.
5. Jede Suche blättert bei Spotify weiter, Gespieltes fällt raus. So gehen die Songs nicht aus.

**🧭 Geschmacksprofil anpassen** (im Ergebnis und unter Entdecken): Hake Songs an (🚫), die nicht als Vorbild dienen sollen. Sie zählen dann wie ein letzter Platz. Ihre Künstler werden nicht mehr gesucht und eher aussortiert. Über das Suchfeld findest du Songs schnell. Die Auswahl gilt für alle künftigen Suchen, deine Lieblingssongs und das Ranking ändern sich dadurch nicht. **🔍 Mit diesem Profil neue Songs finden** startet sofort eine neue Suche.

Schon **während eines Battles** geht das: Der 🚫-Knopf neben „👑 Weiter“ **disqualifiziert** den Song. Er verliert das Duell sofort, ist danach **ganz aus dem Battle raus** (er wird nicht mehr ausgelost, und **es rückt kein anderer Song nach**) und landet als „🚫 disqualifiziert“ auf dem letzten Platz. Kampflose Siege zählen nicht in die Wertung. Das gilt auch, wenn du einen Song im Geschmacksprofil ausschließt, während ein Battle läuft: Er verschwindet sofort aus dem Battle. Beim **Verfeinern** werden ausgeschlossene Songs weggelassen; die Top 8 werden dann z. B. mit nur 6 Songs gespielt, statt Platz 9 und 10 nachrücken zu lassen. Gleichzeitig wird er aus dem Geschmacksprofil ausgeschlossen und **nie wieder als neuer Song vorgeschlagen**, auch nicht als Remix oder andere Version. **↶ Rückgängig** hebt die Disqualifikation und den Ausschluss wieder auf.

Danach kannst du:
- jeden Song mit ▶ anhören,
- **⚔️ ein Battle mit den 128 Songs** spielen,
- sie als **private Spotify-Playlist** speichern.

Im Ergebnis des Entdecken-Battles übernimmst du mit **❤️ Top-Songs zu Lieblingssongs hinzufügen** die Gewinner direkt: In der Liste hakst du jeden Song einzeln an oder ab (▶ spielt eine Vorschau), die Schnellauswahl Top 3/8/16/32 setzt die Haken auf einmal. Songs, die schon in deinen Lieblingssongs sind, tragen ein ❤️.

## Lieblingssongs verwalten

Tippe auf der Startseite oben auf **❤️ … Lieblingssongs**:

- **🏆 Gesamt-Ranking:** Alle Lieblingssongs in einer Reihenfolge aus allen gespeicherten Ergebnissen. Jeder Platz zählt von +1 (erster) bis −1 (letzter), verfeinerte Ranglisten doppelt, Entdecken-Battles halb, ein Ausschluss aus dem Geschmacksprofil −1. Songs mit wenigen Battles rücken zur Mitte. Unter jedem Song steht der Wert und in welchen Battles er welchen Platz hatte.
- Sortieren nach Gesamt, Neueste, Titel oder Künstler; Suche in deinen Lieblingssongs; ▶ Vorschau.
- **Entfernen:** Songs per Checkbox auswählen → 🗑 entfernen (mit Rückfrage). Unter „Zuletzt entfernt“ kannst du sie wiederherstellen.
- **➕ Song hinzufügen:** Song oder Künstler bei Spotify suchen und mit ➕ zu den Lieblingssongs hinzufügen.
- **💡 Vorschlag für dich:** Darunter schlägt Songbattle einen neuen, passenden Song nach dem anderen vor (▶ zum Reinhören). Du entscheidest: **🚫 Ausschließen** (aus dem Geschmacksprofil, kommt nie wieder), **⏭ Überspringen**, **📌 Vormerken** oder **❤️ Hinzufügen** (direkt in die Lieblingssongs). Neue Vorschläge werden automatisch nachgeladen.
- **📌 Vorgemerkt:** Auf der Startseite unter „Neues Battle“ gibt es den Reiter **📌 Vorgemerkt (N)**. Dort stehen alle vorgemerkten Songs (✕ entfernt einen, „➕ Weitere Songs vormerken“ führt zu den Vorschlägen). Mit **⚔️ Battle mit N vorgemerkten Songs starten** spielen sie gegeneinander; danach sind sie nicht mehr vorgemerkt.
- In jeder Rangliste markiert ❤️ die Songs, die schon in deinen Lieblingssongs sind; „❤️ Songs zu Lieblingssongs hinzufügen“ gibt es bei jedem Ergebnis.

## Sicherung in Spotify (nichts geht verloren)

Songbattle sichert automatisch in deinem Spotify-Konto, damit Ergebnisse auch nach „Verlauf löschen“, einem neuen iPhone oder einem anderen Browser erhalten bleiben:

- Jedes fertige Battle wird eine **private Playlist** „Songbattle · Name · Datum“ mit den Songs in Ranglisten-Reihenfolge. Die Eckdaten (Plätze, Gleichstände, Disqualifikationen, Verfeinerung) stehen in der Beschreibung. Du kannst dir die Playlist also auch einfach anhören.
- „Songbattle · Ausgeschlossen“ enthält die aus dem Geschmacksprofil ausgeschlossenen Songs, „Songbattle · Schon gespielt“ alle Songs aus Entdecken-Battles (damit keiner doppelt kommt).
- Nach dem Löschen einfach neu anmelden: Songbattle findet die Playlists und stellt alles wieder her („☁️ … Ergebnisse aus deiner Spotify-Sicherung wiederhergestellt“).
- Auf der Startseite steht „☁️ In Spotify gesichert · Datum“. Wer sich vor dieser Funktion angemeldet hat, tippt einmal auf **☁️ Sicherung einschalten** (neue Erlaubnis: private Playlists lesen).
- Nicht gesichert werden die einzelnen Duelle (die Rangliste aber vollständig) und ein laufendes, noch nicht fertiges Battle. Lösche die „Songbattle · …“-Playlists nicht, sonst ist die Sicherung weg.

## Häufige Probleme

| Meldung | Lösung |
|---|---|
| „Spotify-App aufwecken“ | Wie oben beschrieben einmal Spotify öffnen und zurückkommen. |
| „Fernsteuerung braucht Premium“ | Songbattle schaltet automatisch auf „Im Songbattle“ um. |
| „… nicht als Nutzer eingetragen“ | E-Mail im Developer-Dashboard unter *User Management* ergänzen. |
| `Invalid redirect URI` | Redirect URI muss exakt der Adresse in Safari entsprechen (inkl. `/`). |
