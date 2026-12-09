# Jarvis — Erste Schritte (Deutsch)

> **Info · Nächstes Update (Roadmap)**
> - In Version 1.2.0 spricht Jarvis Englisch, Französisch und Chinesisch. Deutsch, Spanisch und Japanisch sind übersetzt
>   und kommen mit der nächsten Version; dieses Wiki gibt es schon in diesen Sprachen.
> - Ein „Wiki“-Knopf im Launcher, um dieses Wiki in deiner Sprache zu öffnen.
>
> Bis dahin: Stell Jarvis auf Englisch und sag die englischen Sätze, die in diesem Wiki **fett** stehen (in Klammern:
> was sie bedeuten). Jarvis antwortet dann auf Englisch.

Jarvis ist ein Sprachassistent für Dyson Sphere Program. Du sprichst während des Spiels mit ihm, und er antwortet laut:
Energie, was deine Fabrik bremst, eine Ader, die versiegt, der Dunkelnebel, der Kurs zu einem Planeten, deine Flotte…

- **Alles bleibt auf deinem PC**: Die Spracherkennung ist die von Windows, offline. Kein Konto, nichts zu bezahlen, nichts wird gesendet.
- **Er fliegt den Mech nicht**: Er setzt den Kurs und verwaltet die Routen (er setzt die Markierung des Spiels); du fliegst.
- **Er handelt nur auf deinen Befehl**, und bei allem, was dein Spiel verändert, fragt er zuerst („Shall I pave?“ = Soll ich betonieren?).
- **Kein Schummeln**: Er sagt nur, was deine Forschung dir zeigt. Ist eine Info verborgen, sagt er dir, welche Forschung fehlt.

Seiten dieses Wikis: **1 Erste Schritte** · **2 Befehle** · **3 Große Befehle** · **4 Versionen**.

## Was du brauchst

- Dyson Sphere Program 0.10.35, Windows 10 oder 11, ein Mikrofon (ein Headset ist besser).
- **Die Windows-Spracherkennung für die Sprache von Jarvis**: Windows-Einstellungen > Zeit und Sprache > Sprache und Region >
  die Sprache > Optionen > Spracherkennung. Für Version 1.2.0: Englisch hinzufügen, mit Spracherkennung.

## Installieren

Zwei Wege, nach Wahl. Der Mod ist derselbe; nur die Installation und der Launcher unterscheiden sich.

| | Mit r2modman (Thunderstore) | Mit GitHub |
|---|---|---|
| Was du herunterlädst | nichts von Hand: r2modman erledigt das | nur `Jarvis.Launcher.exe` |
| Wer installiert | r2modman | der Launcher: Er lädt BepInEx und Jarvis herunter, entpackt sie und installiert sie in einem Profil |
| Updates | r2modman | der Launcher: „Check for updates“ (nach Updates suchen), dann „Update“ |
| Spiel starten | „Start modded“ in r2modman, oder „Play“ im Launcher | „Play“ im Launcher, ohne r2modman |
| Internet | nur r2modman; sein Launcher geht nie ins Internet | der Launcher, nur wenn du klickst |
| Cortex (für eine KI) | noch nicht auf Thunderstore | Option „Jarvis + Cortex“ beim Installieren |

Auf beiden Wegen zeigt Windows beim ersten Mal vielleicht „Der Computer wurde durch Windows geschützt“: „Weitere Informationen“,
dann „Trotzdem ausführen“ (die Programme sind nicht signiert). Die Stimme startet und endet mit dem Spiel.

### Mit r2modman

1. Wähle in r2modman (oder im Thunderstore Mod Manager) Dyson Sphere Program und ein Profil.
2. Such **Jarvis Voice DSP** und installiere es (BepInEx kommt mit).
3. **Start modded**. Updates kommen über r2modman.

> **Jarvis Cortex** (der zweite Mod, um eine KI mit deinem Spiel zu verbinden) ist noch nicht auf Thunderstore:
> Vorerst lässt er sich nur mit dem GitHub-Launcher installieren. Jarvis funktioniert auch ohne ihn bestens.

### Mit GitHub

1. Lade **[Jarvis.Launcher.exe](https://github.com/Zikfreed-Mods/Jarvis-DSP/releases/latest/download/Jarvis.Launcher.exe)**
   herunter (Versionsseite: [Releases](https://github.com/Zikfreed-Mods/Jarvis-DSP/releases)) und starte es.
2. **Install Jarvis** (Jarvis installieren): Wähle das Mod-Profil (gibt es keins, wird ein Profil „Jarvis“ angelegt), dann
   „Jarvis only“ (nur Jarvis) oder „Jarvis + Cortex“, und **Install**. Bei geschlossenem Spiel: Der Launcher schließt sich
   ein paar Sekunden zum Installieren und kommt dann zurück.
3. **Play** (Spielen). Später wird derselbe Knopf zu **Update**.

![Der GitHub-Launcher](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/launcher-github-de.png)

![Die Installation](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/installation-de.png)

## Die Stimme einrichten

Der **Jarvis Launcher** (im Ordner des Mods, oder sag **„Jarvis, settings“**). Das ist der von r2modman; der von GitHub
hat zusätzlich den Knopf zum Installieren und Aktualisieren.

![Der Jarvis Launcher](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/launcher-de.png)

- **Sprache** von Jarvis: oben (Erkennung und Antworten).
- **Play** (Spielen): startet das Spiel mit diesem Profil, ohne r2modman zu öffnen.
- **Set up Jarvis** (Jarvis einrichten), **Settings** (Einstellungen) und **How to use** (Anleitung): siehe unten.

**Set up Jarvis**: sein Name, seine Stimme, der Funkeffekt und ein Mikrofontest mit ein paar Sätzen. Einmal machen:
Die Erkennung gewöhnt sich bei diesem Test an deine Stimme. Es wird nichts aufgenommen.

![Set up Jarvis](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/configurer-de.png)

**Settings** (Einstellungen):
- **Combat orders by voice** (Kampfbefehle per Stimme): abwählen, wenn er die Flotte nicht anfassen soll.
- **Open the launcher when the game starts** (Launcher beim Spielstart öffnen; außer wenn du mit „Play“ gestartet hast).
- **Resume the last game at launch** (letzten Spielstand fortsetzen): 10 s Countdown auf „Fortsetzen“, Abbruch mit einer Taste.
- **Open the command manual at each launch** (Handbuch bei jedem Start öffnen).
- **I play with a headset** (Ich spiele mit Headset): Du kannst „yes“ oder „no“ sagen, ohne auf den Piepton zu warten.
- **Desktop shortcut** (Verknüpfung auf dem Desktop), die das Spiel direkt starten kann (mit gedrückter Umschalttaste: öffnet den Launcher).
- **Check for updates when this window opens** (beim Öffnen nach Updates suchen): nur der GitHub-Launcher (er fragt GitHub).

![Settings](https://raw.githubusercontent.com/wiki/Zikfreed-Mods/Jarvis-DSP/images/parametres-de.png)

## Mit Jarvis sprechen

- Sag **„Jarvis“**, warte auf den kurzen Piepton, dann deinen Satz: **„Jarvis, power status“** (Energiestatus).
  Sprich normal, du musst nicht schreien. Du kannst auch alles in einem Zug sagen.
- **Tasten** (ganz unten in den Tasteneinstellungen des Spiels): **Sprechen** (halten, um ohne „Jarvis“ zu sprechen),
  **An** und **Aus**. Standard: Maustaste „Zurück“ = Sprechen, „Vor“ = Aus, dann An.
  Wenn er aus ist, funktioniert „Sprechen“ trotzdem: Er hört dann nur zu, solange du drückst.
- **Fragen**: Antworte **„yes“** oder **„no“**, ohne seinen Namen zu wiederholen. Mit Headset hake in den Settings
  „I play with a headset“ an: Dann kannst du antworten, während er spricht.
- **„Jarvis, stop“** lässt ihn verstummen. **„Jarvis, pause“**: Er wartet nur noch auf **„Jarvis, wake up“**
  (praktisch, um mit jemand anderem zu reden).
- **„Jarvis, open the manual“**: alle Befehle in deinem Browser, mit Suche.

## Ansagen

Jarvis spricht auch ungefragt. Welche, wählst du in den Spieloptionen, Reiter **Jarvis** (wesentliche, wichtige oder alle).
- **Alarme des Spiels**: Angriff am Boden oder im All, ankommendes Relais, Planetenschild gefallen, Seed im Anflug,
  Gebäude zerstört, Ader oder Ölquelle erschöpft.
- **Flug**: Warp gestartet und Flugzeit, Ladestopps, Ankunft, Gefahr auf der Route, Treibstoff des Mechs.
- **Kampf**: feindliche Flotte unterwegs und Zeit bis zum Kontakt, Ende des Angriffs, kurzer Bericht, Verluste, erledigte Ziele
  („What do we attack?“ = Was greifen wir an?), Flotte an Bord.
- **Seeds**: ein Seed startet, in Reichweite, verpasst, zerstört, und die Pieptöne zum Abschalten des Warps.
- **Aufräumen**: Planet gesäubert, System gesäubert, nächstes Ziel der Säuberung.
- **Baustellen**: Produktion läuft, Betonieren fertig oder gestoppt.

## Einstellungen und Dateien

- **Spieloptionen, Reiter Jarvis**: Lautstärke, Ansagen, erschöpfte Adern, Kampfbefehle, ein Knopf zum Fenster der Stimme.
- **Launcher**: Stimme und Mikrofon (Set up Jarvis), Settings (siehe oben).
- Deine Dateien: `%APPDATA%\Jarvis DSP` (Einstellungen, Protokolle, Handbuch). Es wird nie Ton aufgenommen.
  `08 Réglages.txt` dort enthält alle Einstellungen, auch die ohne Knopf (Protokoll führen, Erkennungsschwelle…).

## Ein Problem?

- **Er versteht nichts**: Mach den Mikrofontest noch einmal (Set up Jarvis), sprich näher am Mikrofon, prüfe, dass die
  Windows-Spracherkennung für die gewählte Sprache installiert ist. Mit Headset hört er sich nicht selbst.
- **Er antwortet gar nicht**: Wurde das Spiel mit dem Profil gestartet, in dem Jarvis ist?
- **„Der Computer wurde durch Windows geschützt“**: siehe Installieren, oben.
- **Einen Fehler melden**: Öffne ein Issue auf [GitHub](https://github.com/Zikfreed-Mods/Jarvis-DSP/issues) mit
  `JarvisVoix.log` und dem Protokoll des Tages (`Historique\<Spiel>\Commandes <Tag>.txt`), beide in `%APPDATA%\Jarvis DSP`.
  Schreib ruhig auf Deutsch.
