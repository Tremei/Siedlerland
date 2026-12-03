# 🏰 Siedlerland – Aufbau & Eroberung

Ein Aufbau- und Strategiespiel im Browser: Wirtschaftsketten, Träger, Militär, Eroberungen und Computergegner – alles in einer einzigen HTML-Datei ohne Abhängigkeiten.

## Auf GitHub Pages veröffentlichen
1. Repository anlegen (z. B. `siedlerland`) und `index.html`, `README.md`, `.nojekyll` hochladen.
2. **Settings → Pages**: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
3. Nach 1–2 Minuten: `https://<dein-name>.github.io/siedlerland/`

## Spielmodi
- **Kampagne** mit 8 Missionen (werden nacheinander freigeschaltet): vom ersten Holzfäller bis zur Eroberung der ganzen Insel gegen drei Völker.
- **Freies Spiel**: Kartengröße, 0–3 Computergegner, Schwierigkeit (friedlich / normal / aggressiv) und Startwaren wählbar.

## Baumeister
Für jede Baustelle kommt ein **Baumeister** (gelber Helm, Holzhammer) aus der Burg bzw. dem nächsten Lager. Träger liefern nur das Material – gebaut wird, so weit Material da ist und der Baumeister vor Ort hämmert. Danach geht er zurück und verschwindet in der Burg.

## Wirtschaft
Holzfäller + Förster → Sägewerk → Bretter · Steinbruch (Felsen oder Berge) → Stein ·
Fischer, Bauernhof → Mühle → Bäckerei → Nahrung für Minen ·
Kohle + Erz → Schmelzhütte → Eisen → Werkzeugschmiede (Werkzeug) bzw. Waffenschmiede (Schwerter) · Goldmine → Gold.

## Wirtschaft (erweitert)
- **Brunnen** → Wasser für Bäckerei, Brauerei und Schweinezucht
- **Jäger** jagen Wild (Rehe und Hasen ziehen durch die Wälder), **Schweinezucht** → **Metzgerei** → Fleisch
- **Brauerei** → Bier; die Kaserne braucht pro Soldat ein Schwert **und** ein Bier
- **Minen** essen Brot, Fisch oder Fleisch – Abwechslung macht sie 40 % schneller
- **Geologen schicken** wie im Klassiker: Berg im eigenen Gebiet anklicken, der Geologe klopft das Gestein ab und stellt Schilder auf (Kohle, Eisenerz, Gold oder nichts). Vorher sind keine Erze bekannt. Erze liegen nur in einzelnen Adern – der größte Teil des Gebirges ist taubes Gestein; Vorkommen erschöpfen sich
- **Drei Völker:** Wikinger (bauen mit viel Stein), Römer (Stein und Holz ausgeglichen), Asiaten (viel Holz) – mit eigenen Häusern, Burgen, Kleidung und Waffen
- **Mehr Felsen** auf der Karte, damit Stein nicht zum Engpass wird
- **Versorgungspriorität** (niedrig / normal / hoch) pro Gebäude

## Klassische Straßen (Standard)
- Waren reisen **von Fahne zu Fahne**; jeder Wegabschnitt hat einen **eigenen Träger**, den das Lager schickt
- **🚩 Fahne setzen** teilt Wege in Abschnitte – mehr Fahnen = mehr Durchsatz; lange Wege bekommen automatisch Fahnen
- Bei Stau tauschen Träger Waren an vollen Fahnen; auf stark befahrenen Wegen hilft ein **Esel** (aus der **Eselzucht**)
- Nur Gebäude mit Straßenanschluss werden beliefert. Im freien Spiel alternativ „Straßenpflicht (vereinfacht)“ oder „Nur schneller laufen“

## Straßen (weitere Hinweise)
- **Straße bauen**: Werkzeug „🛤️ Straße bauen“ wählen, Startfeld und Ziel anklicken (Shift = am Endpunkt weiterbauen). Straßen sind kostenlos, Bäume, Felsen, Felder und Gebäude blockieren sie.
- Auf Straßen laufen Siedler und Soldaten **1,7× so schnell**; Wege mit viel Verkehr werden automatisch **gepflastert (2,2×)**.
- **Auto-Anschluss** verbindet neue Gebäude selbstständig mit dem Netz (abschaltbar). Im Infofeld eines Gebäudes siehst du den Anschluss und kannst ihn nachholen.
- **Straßenpflicht** (Option im freien Spiel): Nur Gebäude, die per Straße mit einem Lager verbunden sind, werden beliefert und abgeholt – wie im Klassiker. Die Computergegner bauen ebenfalls Straßen.

## Militär
- **Moral** 🎖️: Das **Bordell** verbraucht Bier und Gold und hebt die Moral der Soldaten – hohe Moral = treffsicherer und stärker im Zweikampf; ohne sinkt sie langsam
- **Kaserne**: Siedler + Schwert → Soldat. Soldaten warten im Hauptquartier/Lagerhaus.
- **Wachturm** (2 Soldaten, Radius 7), **Festung** (5, Radius 9), **Burg** (10, Radius 12) erweitern das Gebiet, sobald sie besetzt sind. Besatzungsstärke pro Gebäude einstellbar.
- **Beförderung**: Gold im Militärgebäude macht Rekruten zu Kriegern ⭐ und Rittern ⭐⭐.
- **Angriff**: feindliches Militärgebäude anklicken → Anzahl wählen → „Angreifen“. Soldaten aus eigenen Militärgebäuden im Umkreis von 20 Feldern kämpfen Mann gegen Mann. Leere Gebäude werden erobert; Gebäude, die dabei in fremdes Land geraten, brennen ab. Ein gefallenes Hauptquartier wird zerstört.
- **Lagerhäuser**: pro Ware „bevorzugt einlagern“ ⬇ oder „auslagern“ ⬆.

## Taktik & Erkundung
- **Nebel des Krieges**: unbekanntes Land ist schwarz; Gebäude, Soldaten und die **Späherhütte** decken es auf (im freien Spiel abschaltbar)
- **Verstärkung**: Wird ein Militärgebäude angegriffen, eilen Soldaten aus Gebäuden bis 11 Felder Entfernung zu Hilfe
- **Katapult**: beschießt feindliche Besatzungen in 12 Feldern Umkreis (verbraucht Steine)

## Atmosphäre & Komfort
- **Jahreszeiten** (8 Min. pro Jahr): Frühlingsblüte, Herbstlaub, Schnee im Winter – im Winter wachsen keine Felder, Bäume langsamer
- **Tag und Nacht** mit leuchtenden Fenstern
- **Geräusche** (Axt, Spitzhacke, Säge, Hammer, Vögel, Schwertkampf, Alarmhorn) und **Musik** – alles im Browser erzeugt, oben ein- und ausschaltbar
- **📈 Statistik** mit Verlaufskurven für alle Völker, **🏘️ Gebäudeliste** mit Status und Sprungfunktion
- **Meldungen mit ➜** anklicken, um zum Ort zu springen

## Steuerung
Q / E oder ⟲ ⟳ = Karte drehen · R = Gebäude beim Bauen drehen · Ziehen / WASD = Karte bewegen · Mausrad = Zoom · Leertaste = Pause · 1/2/3 = Tempo · Esc = abbrechen · X = zum letzten Angriff springen.

## Speichern & Laden
- **💾** öffnet die Spielstandverwaltung: beliebig viele benannte Spielstände mit Vorschaubild, Datum und Kurzinfo; überschreiben und löschen möglich
- **F6** = Schnellspeichern, **F9** = Schnellladen, **automatische Speicherung** alle 2 Minuten und beim Schließen
- Spielstände werden komprimiert (etwa 85 % kleiner) und lassen sich als **.sav-Datei herunterladen** und **importieren** – z. B. für einen anderen Rechner
- Alte Spielstände werden beim ersten Öffnen übernommen
