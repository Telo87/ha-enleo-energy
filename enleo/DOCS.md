# ENLEO-Energy – Dokumentation

> 🧪 **Testphase:** ENLEO-Energy prognostiziert, plant und empfiehlt – es **steuert den Speicher noch nicht**.
> Die automatische Steuerung folgt, sobald die Auswertungen über einen längeren Zeitraum zeigen, dass Prognose
> und Planung verlässlich sind. Bis dahin ändert das Add-on nichts an deiner Anlage.

ENLEO-Energy sammelt PV-Prognosen mehrerer Wetterdienste, vergleicht sie mit der tatsächlichen Erzeugung deiner
Anlagen und lernt daraus eine eigene Prognose. Zusammen mit der Verbrauchsprognose und den dynamischen
Strompreisen entsteht ein Fahrplan für den Heimspeicher; jede Empfehlung wird festgehalten und mit den Messwerten
nachgerechnet.

## Erste Schritte

Am einfachsten mit dem **Einrichtungsassistenten**: Bei einer neuen Installation startet er über „Einrichtung starten“
auf der Übersicht, später jederzeit unter Einstellungen › System. Er führt Schritt für Schritt durch Sensoren und
Standort, PV-Anlagen, Strompreis, Batterie und – mit Lizenz – die Steuerung. Jeder Schritt ist die Einstellungsseite
selbst, darüber steht, was dieser Schritt braucht; erledigte Schritte sind abgehakt, und „Weiter“ speichert, was
geändert wurde. Zum Schluss zeigt er, was noch fehlt, und das Ergebnis der Systemprüfung.

Von Hand geht es so:

1. Add-on starten und **Web-UI öffnen**.
2. Unter **Einstellungen › PV-Anlagen** für jeden Messsensor, meist einen Wechselrichter, eine Anlage anlegen:
   - **Messsensor:** Sensor des Wechselrichters, z. B. die AC-Leistung (W) oder der Energiezähler (kWh).
   - **Teilflächen:** eine Zeile pro Ausrichtung mit Leistung (kWp), Neigung (0° = flach, 90° = senkrecht) und Ausrichtung (Ost, Süd, West … oder genau in Grad, 90° = Ost, 180° = Süd, 270° = West).
3. Unter **Strompreis** die festen Preisbestandteile deines Tarifs eintragen (siehe unten).
4. Optional unter **Sensoren & Standort** Hausverbrauch, Netzleistung und Batterie auswählen.
   Meldet ein Wechselrichter seine Leistung nur selten, lässt sich unter **PV-Anzeige** ein schneller meldender
   Sensor der gesamten PV-Leistung wählen. Er gilt nur für den PV-Kreis im Energiefluss der Übersicht; die Zeilen
   daneben, Tagesertrag, Prognosen und Planung nutzen weiter die Sensoren der Anlagen.

Nach dem Speichern lädt ENLEO-Energy im Hintergrund:

- die **Messwerte der letzten 90 Tage** aus der Langzeitstatistik von Home Assistant,
- das **Prognose-Archiv** der Wettermodelle für denselben Zeitraum.

Die Seite **Prognosegüte** zeigt damit schon nach wenigen Minuten, welche Quelle bei dir am
genauesten ist. Er muss nicht erst wochenlang Daten sammeln.

## Systemprüfung

Die Seite **Systemprüfung** (unter Verwaltung) prüft, ob alles vorhanden und plausibel ist, und verlinkt zur
passenden Einstellung. Geprüft werden unter anderem:

- ob die gewählten Sensoren existieren, die richtige Einheit und eine Langzeitstatistik haben und aktuelle Werte liefern,
- ob die gemessenen Stundenwerte jeder PV-Anlage zur eingetragenen kWp-Leistung passen: nach oben gemessen an den kWp,
  nach unten an dem, was bei klarem Himmel in den letzten 30 Tagen möglich gewesen wäre – im Winter und bei Ost- oder
  Westdächern ist das weit weniger als die kWp,
- ob die **Vorzeichen** stimmen: bei großem PV-Überschuss muss die Netzleistung Einspeisung zeigen und die Batterie laden,
- ob Aufschlag, Mehrwertsteuer, Einspeisevergütung und Batteriedaten in einem üblichen Bereich liegen,
- ob die **Energiebilanz** der letzten 14 Tage aufgeht: PV + Netzbezug − Einspeisung − Hausverbrauch muss
  ungefähr dem entsprechen, was in den Akku ging, plus dessen Verluste – im Mittel also leicht positiv.
  Geht sie nicht auf, misst ein Sensor zu viel oder zu wenig oder hat Lücken.
- mit Lizenz die **Steuerung**: ob die Automatik eingeschaltet ist oder im Probebetrieb läuft, ob jede Betriebsart,
  die der Plan braucht, Aktionen hat, ob deren Entitäten existieren und erreichbar sind, ob Option oder Wert zur
  Entität passen (Auswahlmöglichkeiten, Mindest- und Höchstwert, Ladeleistung in W, nicht kW), ob Schaltungen der
  letzten 24 Stunden fehlgeschlagen sind (eine Schaltung mit ihren Wiederholungen zählt einmal) oder der Speicher einen
  Wert abgelehnt hat und ob Fehler an ein Gerät gemeldet werden.

Gibt es Probleme, zeigt das Menü deren Anzahl und die Übersicht einen Hinweis.

**Diagnose-Export** (oben auf der Seite Systemprüfung) lädt eine ZIP-Datei herunter: die Datenbank des
Add-ons (alle Prognosen, Messwerte, Preise und die festgehaltenen Empfehlungen), die Einstellungen ohne Solcast-Schlüssel und
den aktuellen Zustand (Plan mit Erklärung, Live-Werte, gelernte Gewichte, Status der Datenquellen). Damit lässt
sich alles außerhalb von Home Assistant nachrechnen, etwa für eine ausführliche Fehlersuche. Es gibt ihn in zwei
Fassungen: **anonymisiert – für den Support** (Standort auf etwa 10 km gerundet, Namen der Anlagen, Sensoren und
Benachrichtigungsziele ersetzt, ohne Seriennummer) und **vollständig**. Beide enthalten stündliche Verbrauchs- und
Erzeugungswerte – die vollständige Fassung auch den genauen Standort; nur weitergeben, wem du das anvertraust.

## Messsensor

Der Sensor braucht eine **Langzeitstatistik**, also ein Attribut `state_class`. Die
Die meisten Wechselrichter-Integrationen setzen das automatisch. Im Auswahlfeld sind Sensoren
ohne Statistik markiert. Unterstützt werden:

- Leistung in W oder kW (ENLEO-Energy nutzt den Stundenmittelwert),
- Energie in Wh oder kWh (Zählerstand, ENLEO-Energy nutzt die Änderung pro Stunde).

### Status-Sensor des Wechselrichters (optional)

Je PV-Anlage lässt sich zusätzlich der Sensor wählen, mit dem der Wechselrichter meldet, wie es ihm geht – etwa
„In Betrieb“, „Standby“ oder „Fehler“ (Fronius, SolarEdge, Huawei, SMA, GoodWe, Kostal …), bei Balkonkraftwerken über
OpenDTU, AhoyDTU oder Anker Solix oft ein Ein/Aus-Sensor wie „Producing“. Jeder Hersteller nutzt eigene Worte;
ENLEO-Energy ordnet gängige Worte vorab ein und lernt an der gleichzeitig gemessenen Leistung, was jeder Zustand an
dieser Anlage bedeutet: Zeigt der Wechselrichter einen Zustand nur ohne Leistung, ruht er; mit Leistung läuft er.
Störungen und Warnungen werden nur an ihren Worten erkannt und nie weggelernt. Dann:

- zeigt die Übersicht einen Hinweis und die Systemprüfung einen Fehler, solange ein Wechselrichter eine Störung meldet;
- kommt nach 10 Minuten auf Wunsch eine Benachrichtigung (Anlass „Wechselrichter-Störung“);
- gilt ein ruhender Wechselrichter nicht als Problem – auch an trüben Tagen, an denen er erst spät startet.

### Ost-West-Anlagen und mehrere Ausrichtungen an einem Wechselrichter

Zeigt ein String nach Osten und einer nach Westen, der Wechselrichter meldet aber nur einen
Gesamtwert, legst du **eine** Anlage mit diesem Sensor an und trägst **zwei Teilflächen** ein
(Ost und West, jeweils mit ihrer kWp-Leistung). ENLEO-Energy rechnet jede Teilfläche einzeln und
vergleicht die Summe mit dem Sensor. Die Wechselrichter-Grenze (Erweitert) gilt dabei für die Summe.

Liefert der Wechselrichter die Strings einzeln (z. B. Spannung und Strom je MPPT-Eingang), kannst du
in Home Assistant je String einen Leistungssensor anlegen und daraus zwei getrennte Anlagen machen.
Dann zeigt die Prognosegüte sogar, welches Modell Osten und Westen jeweils besser trifft.

## Prognosequellen

| Quelle | Kosten | Zeitraum | Archiv |
|---|---|---|---|
| Open-Meteo: DWD ICON-D2, ICON-EU, ECMWF, GFS, Météo-France, KNMI Harmonie, DMI Harmonie, UK Met Office, „Auto“ | kostenlos | bis 3 Tage | ja |
| Forecast.Solar | kostenlos (12 Abrufe/Stunde, ein Abruf je Teilfläche) | heute + morgen | nein |
| Solcast (Hobby-Zugang) | kostenlos mit Anmeldung (10 Abrufe/Tag) | 3 Tage | nein |

Bei den Open-Meteo-Modellen berechnet ENLEO-Energy die PV-Leistung selbst. Die Global- und
Diffusstrahlung wird auf die Modulebene umgerechnet (Hay-Davies-Modell, Sonnenstand in
10-Minuten-Schritten), danach werden Temperaturverluste und der Systemwirkungsgrad abgezogen. Wenn du
die Teilflächen einer Anlage änderst, berechnet ENLEO-Energy alle gespeicherten Prognosen
sofort neu.

Standardmäßig sind alle Modelle außer UK Met Office aktiv – dessen Feinmodell deckt nur Großbritannien ab.
KNMI Harmonie und DMI Harmonie rechnen wie ICON-D2 mit 2 km Auflösung und decken Mitteleuropa bzw.
Nordwesteuropa ab. Welches Modell an deinem Standort am besten trifft, zeigt die Prognosegüte; schwache
Modelle kannst du abschalten, das Lernmodell gewichtet sie ohnehin nach ihrem bisherigen Fehler.

**Solcast einrichten:** Unter Einstellungen › Prognosequellen führt der Knopf „Anleitung“ durch die
Anmeldung (Hobby-Zugang, kostenlos, bis 2 Dachflächen) und zeigt für jede Anlage die Werte, die du bei
Solcast einträgst – mit dem Azimut schon in der Zählweise von Solcast (Norden 0°, Osten −90°, Westen 90°,
Süden 180°). Danach die Resource-ID bei der PV-Anlage und den API-Schlüssel bei den Prognosequellen eintragen.

### Prognose-Horizonte

Jede Prognose wird für jede Stunde in zwei Varianten gespeichert:

- **Vortag:** die letzte Prognose, die vor Mitternacht vorlag. Auf ihr beruht die Planung für den nächsten Tag, z. B. ob die Batterie nachts günstig aus dem Netz geladen wird.
- **Kurz vorher:** die letzte Prognose, bevor die Stunde begann.

## Eigene Prognose „ENLEO-Energy (lernend)“

ENLEO-Energy baut aus allen Quellen eine eigene Prognose je Anlage:

1. **Gewichtung:** Jede Quelle zählt umso mehr, je kleiner ihr Fehler bei dieser Anlage in den letzten
   30 Tagen war – getrennt nach erwarteter Wetterlage.
2. **Schatten nach Sonnenstand:** ENLEO-Energy lernt aus den sonnigen Stunden, aus welcher Richtung und unter
   welcher Höhe die Sonne verdeckt ist – etwa von einem Nachbarhaus oder Baum – und wie viel des Ertrags dann
   fehlt. Was die Sonne bei 30° Höhe verdeckt, verdeckt sie auch bei 20°: Im Herbst wird der Schatten deshalb
   schon erwartet, während die Sonne Woche für Woche sinkt. Genutzt wird der gelernte Schatten nur, wenn er die
   letzte Woche besser vorhergesagt hätte als die Prognose ohne ihn; eine Anlage ohne Schatten behält keinen.
   Zu sehen unter Prognosegüte › „So rechnet die eigene Prognose“. Einstellen muss man nichts.
3. **Korrektur je Uhrzeit, getrennt für Sonne und Wolken:** was danach noch systematisch abweicht –
   Fehler der Wettermodelle zeigen sich auch bei Bewölkung, Abregelung oder Verschmutzung nur bei Sonne.
4. **Trübe Stunden:** Viele Wettermodelle liegen an trüben Tagen auf ihre eigene Weise daneben. Trübe Stunden
   bekommen deshalb eine eigene Gewichtung der Quellen und ein eigenes Niveau – genutzt nur, wenn das die trüben
   Stunden der letzten Woche genauer getroffen hätte als die Korrektur, die für alle Stunden ohne Sonne gilt.
5. **Spanne (80 %):** aus der Verteilung der bisherigen Fehler in derselben Wetterlage – so eingestellt, dass
   die Erzeugung in 8 von 10 Stunden innerhalb des grauen Bandes liegt (an echten Daten nachgeprüft).

Gelernt wird **jede Stunde neu** und rückwirkend Tag für Tag nur aus den Tagen davor. In der Prognosegüte
tritt sie daher fair gegen die Wetterdienste an.

### Live-Korrektur

Die gemessene PV-Leistung wird mit der Prognose verglichen. Die Abweichung korrigiert die laufende Stunde
(40 %), die nächste (20 %) und die übernächste (10 %). Für jede Anlage wird aus ihren eigenen Messwerten gelernt,
ob die **letzte Viertelstunde** oder die **letzte Stunde** besser vorhersagt und wie stark die nächsten Stunden
folgen sollen (halb bis doppelt so stark – oder gar nicht, wenn Abweichungen dort nicht lange anhalten). Ohne
genug gemessene Stunden bleibt es bei den Werten oben. Die Systemprüfung zeigt, was gilt. In der Prognosegüte
erscheint sie unter „kurz vorher“ als „ENLEO-Energy (live korrigiert)“; der Planer rechnet damit.

### Schnee auf den Modulen

Liegt laut Wetterdienst Schnee (oder ist in den letzten zwei Tagen welcher gefallen) und liefert die Anlage in
mindestens zwei hellen Stunden weniger als ein Viertel der Prognose, nimmt ENLEO-Energy an, dass die Module bedeckt
sind: Die PV-Prognose wird auf das gemessene Verhältnis gesenkt – für heute und für die Stunden, in denen laut
Wetterdienst noch Schnee liegt. Sobald eine Stunde wieder mehr als 60 % liefert, gilt die Prognose wieder. Die
Planung und die Seite Übersicht zeigen das an. Die Stunden unter Schnee lernen die eigenen Prognosen nicht – sonst
hielten sie den Schnee für einen Fehler der Wetterdienste und lägen danach tagelang zu tief.

### Ausrichtung prüfen

Unter Einstellungen › PV-Anlagen berechnet „Ausrichtung prüfen“ aus den klaren Stunden (Sonnenhöhe über
20°), welche Ausrichtung und Neigung am besten zur gemessenen Tageskurve passen – verglichen wird nur die
Form, nicht die Höhe. Eine falsch eingetragene Ausrichtung macht alle Wetterdienst-Prognosen ungenauer;
der Vorschlag lässt sich mit einem Klick übernehmen.

Die Prüfung läuft außerdem **automatisch einmal pro Woche** für jede Anlage mit Messsensor. Das Ergebnis steht in
der Liste unter der Anlage und in der Systemprüfung; ein Hinweis erscheint nur, wenn die Messwerte zu einer anderen
Ausrichtung deutlich besser passen (mindestens 5 % weniger Abweichung). Übernommen wird nichts von selbst.

Nicht jede Anlage lässt sich so prüfen: Bei manchen Belegungen – vor allem flach und zu gleichen Teilen nach Ost und
West – ändert eine Drehung die Tageskurve kaum, die Messwerte passen dann zu vielen Ausrichtungen gleich gut. In
diesem Fall steht dort „Ausrichtung aus den Messwerten nicht bestimmbar“; die eingetragenen Werte bleiben, und der
Systemwirkungsgrad wird trotzdem verglichen.

**Wechselrichter-Grenze:** Die Systemprüfung sieht sich die höchsten Stundenwerte des Jahres an (Home Assistant hält
für jede Stunde den höchsten gemeldeten Wert). Stauen sie sich an einer Leistung – an mindestens zehn Stunden und vier
Tagen bis auf 1,5 % gleich, und häufiger als knapp darunter –, regelt dort der Wechselrichter oder eine
Einspeisebegrenzung ab. Ist unter „Wechselrichter AC“ nichts oder etwas anderes eingetragen, schlägt sie diesen Wert
vor. Ohne Grenze werden die höchsten Werte nach oben hin seltener (Wolkenrand, Modultemperatur) – dann sagt sie nichts.

Dieselbe Prüfung vergleicht den **Systemwirkungsgrad**: wie hoch die gemessene Kurve in klaren Stunden gegenüber
der berechneten liegt. Der Wert fasst alle Verluste zwischen Modul und Zähler zusammen (Wechselrichter, Kabel,
Verschmutzung, Alterung) – und auch Abweichungen der eingetragenen Leistung oder des Wettermodells. Er lässt sich
deshalb nur auf einige Prozentpunkte genau bestimmen; ein Hinweis erscheint ab 5 Punkten Abweichung. Die lernende
Prognose gleicht einen unpassenden Wert ohnehin aus – mit dem passenden liegen aber auch die einzelnen Wettermodelle
näher an der Messung.

## Verbrauchsprognose

Aus Hausverbrauch minus E-Auto minus Heizstab (Einstellungen › Sensoren) ergibt sich der
**Grundverbrauch**. Er wird nach Uhrzeit für Werktage und für Wochenenden/Feiertage gelernt (bundesweite
Feiertage des in Home Assistant eingestellten Landes), jüngere Wochen zählen mehr; hängt der Verbrauch
erkennbar von der Außentemperatur ab, wird das berücksichtigt. Zusätzlich folgt die Prognose zur Hälfte dem
Verbrauchsniveau der letzten drei Tage – etwa wenn Besuch da ist oder ein neues Gerät läuft.

Drei Verfeinerungen probiert ENLEO-Energy für jede Installation an den eigenen Messwerten aus und nutzt sie nur, wenn
sie die Prognose dort genauer gemacht hätten (die Systemprüfung zeigt, welche):

- ein **Profil je Wochentag** statt nur Werktag / Wochenende – etwa bei einem festen Waschtag,
- die **Temperatur jeder Stunde** statt des Tagesmittels – etwa eine Wärmepumpe, die in der frostigen Nacht mehr
  braucht als am milden Nachmittag,
- das **Nachführen im Tagesverlauf**: Liegen die letzten drei gemessenen Stunden über oder unter der Prognose, folgen
  die nächsten sechs Stunden abnehmend – so stark, wie es an den vergangenen Tagen geholfen hätte. E-Auto und
Heizstab sind steuerbar und werden später gezielt eingeplant. Vergleichsmaßstab in der Prognosegüte
(Auswahl „Grundverbrauch“) ist „Wie vor einer Woche“.

## Planung

Ganz oben auf der Übersicht steht der Tag auf einen Blick: wie viel PV heute noch erwartet wird, was diesen Monat
gespart wurde und wann der Strom in den nächsten 24 Stunden am günstigsten ist.

Die Zeitleiste der Übersicht zeigt die nächsten 12 Stunden, ab 16 Uhr bis 8 Uhr am nächsten Morgen – so ist die Nacht,
in der Laden und Halten entschieden werden, ganz zu sehen. Unter den Uhrzeiten steht der Ladestand des Akkus laut Plan:
jetzt, bei jedem Wechsel der Betriebsart und am Ende. Kleine Symbole zeigen die Bewölkung laut Wetterprognose (Sonne,
teils bewölkt, bedeckt, nachts Mond).

Die Farben bedeuten auf allen Seiten dasselbe:

- **Energie:** PV orange, Akku grün, Netz grau, Haus und Verbrauch violett.
- **Betriebsarten:** Normalbetrieb grün, „Akku halten“ orange und schraffiert, „Aus dem Netz laden“ blau.
- **Strompreise:** das günstigste Drittel eines Tages grün, das teuerste rot, dazwischen blau.

Die Werte eines Diagramms zeigt der Mauszeiger, auf dem Handy ein Tippen (ein zweites Tippen auf dieselbe Stelle
öffnet den Tag), mit der Tastatur die Pfeiltasten, nachdem das Diagramm mit der Tabulatortaste gewählt wurde.

Die Seite **Planung** rechnet alle 5 Minuten den günstigsten Fahrplan für den Heimspeicher bis zum Ende
der bekannten Strompreise (die Preise für morgen erscheinen gegen 13 Uhr). **„Warum dieser Plan?“** erklärt
jede Entscheidung aus dem aktuellen Plan: was ohne Eingriff passieren würde (wann der Akku leer wäre und was
Netzstrom danach kostet), für welche Stunden gehaltene oder gekaufte Energie aufgehoben wird und was das je
kWh bringt – oder, wenn der Akku im Normalbetrieb bleibt, warum sich kein Eingriff lohnt. Im Stundenplan
steht die Begründung beim Überfahren einer Stunde. Geplant wird im **Preisraster des Tarifs**
(Einstellungen › Strompreis: stündlich, halbstündlich oder viertelstündlich, siehe [Strompreis](#strompreis)).
Für jeden Planschritt gibt es drei Möglichkeiten:

| Modus | Bedeutung |
|---|---|
| Normalbetrieb | Der Akku arbeitet wie gewohnt: PV-Überschuss laden, Verbrauch decken |
| Akku halten | Der Akku wird nicht entladen – die Energie wird für spätere, teurere Stunden aufgespart |
| Aus dem Netz laden | Günstiger Netzstrom wird eingespeichert, weil er später teureren Netzstrom ersetzt |

Grundlage sind die genaueste PV-Prognose, die Verbrauchsprognose (ohne E-Auto und Heizstab), der
aktuelle Ladestand, die Akku-Daten (Einstellungen › Akku) und die Strompreise. Energie, die am
Ende noch im Akku ist, wird mit einem vorsichtigen Preis bewertet, damit der Plan den Akku nicht
künstlich leerfährt. Umgeschaltet wird nur, wenn es über den ganzen Zeitraum mindestens den Wert unter **Halten oder Laden erst ab**
spart (Einstellungen › Akku, voreingestellt 5 ct, im Folgenden „Mindestnutzen“). Kleinere Vorteile liegen innerhalb der
Prognoseungenauigkeit; der Akku bleibt dann im Normalbetrieb. Wer weniger Eingriffe möchte, stellt den Wert höher.

Mit der Einstellung **Vorsicht beim PV-Ertrag** (Einstellungen › Akku) rechnet der Planer mit weniger Sonne, als die eigene
Prognose sagt. Wie viel, lernt ENLEO-Energy aus ganzen Tagen: „Hoch“ nimmt den Tagesertrag an, der nur an einem
von zehn Tagen unterschritten wird, „Mittel“ die Hälfte dieses Abschlags. Der Abschlag gilt für den ganzen Tag, weil
sich Abweichungen einzelner Stunden über den Tag weitgehend ausgleichen – die Summe der unteren Stundengrenzen wäre
ein Tag, den es praktisch nie gibt. Für heute und morgen wird er getrennt bestimmt (die Prognose für heute ist
genauer). Solange weniger als 14 vergleichbare Tage vorliegen, gilt die untere Grenze der Stundenspanne. So bleibt der
Akku eher für den Abend gefüllt, wenn der Tag trüber wird als erwartet.

Die **Reichweite** zeigt, wie lange der Akku beim aktuellen Hausverbrauch bis zum Mindest-Ladestand reicht, und
wann er laut Prognose (mit PV-Erzeugung) leer bzw. wieder voll ist.

Ohne Lizenz ist der Plan eine Empfehlung, die du in der Oberfläche siehst; mit Lizenz kann ENLEO-Energy den Akku
danach schalten (siehe [Automatisch steuern](#automatisch-steuern)). Entitäten in Home Assistant legt ENLEO-Energy nicht an.

### Eingriffe bei unsicherer Prognose

Ob sich Halten oder Laden lohnt, hängt an der Prognose von Verbrauch und PV – und die liegt über ein paar Stunden
typisch um einige Prozent daneben. Wie weit, lernt ENLEO-Energy aus den eigenen Messwerten der letzten Wochen (der
Fehler der Summe über vier Stunden, das 75-%-Quantil). Jeder geplante Eingriff wird zusätzlich mit weniger Bedarf
(weniger Verbrauch, mehr PV) und mehr Bedarf durchgerechnet; er bleibt nur, wenn er den Mindestnutzen im Mittel über
alle drei Fälle bringt. Ein Halten, das nur aufgeht, wenn der Abend genau wie vorhergesagt kommt, entfällt so – eine
Ladung mit großem Preisabstand bleibt. Vor einer Woche mit Messwerten plant ENLEO-Energy wie bisher nur mit der
Prognose. Die gelernten Werte stehen in der Systemprüfung, weggelassene Eingriffe unter „Warum?“ in der Planung.

**Wie vorsichtig, lernt ENLEO-Energy aus den eigenen Entscheidungen.** Einmal am Tag spielt es die letzten 14 Tage
Stunde für Stunde nach: mit der Prognose, die es damals hatte, ausgeführt auf den Messwerten – in mehreren Stufen, von
der strengen Regel oben bis zu „die Eingriffe zusammen bewerten, ohne Zuschlag für Prognoseabweichungen“. Eine
mutigere Stufe nimmt es nur, wenn sie über die zwei Wochen mehr gespart hätte, auf den älteren Tagen die beste war und
auf den neuesten Tagen nicht schlechter ist als die strenge Regel. Bei flachen Preisen kommt der Gewinn oft in vielen
kleinen Stücken, die einzeln den Mindestnutzen nicht erreichen – zusammen schon. Spart die gewählte Stufe nicht mehr,
kehrt ENLEO-Energy von selbst zur strengeren Regel zurück. Die Planung nennt unter „Warum?“, was gelernt wurde.

## Kosten

Die Seite **Kosten** rechnet aus dem gemessenen Netzbezug und den Preisen die tatsächlichen Stromkosten – pro Tag
und Monat, plus anteilige Grundgebühr, abzüglich Einspeisevergütung (Einstellungen › Strompreis). Bei einem
stündlichen Tarif gilt der Preis der Stunde. Bei einem **halb- oder viertelstündlichen Tarif** wird wie beim Anbieter
jede Viertelstunde mit ihrem Preis abgerechnet: ENLEO-Energy holt dafür laufend die 5-Minuten-Werte der Netz-Zähler
aus Home Assistant (dort bleiben sie etwa zehn Tage) und speichert sie. Was der Kauf in den günstigen Viertelstunden
gegenüber dem Mittel der Stunde gespart hat, steht beim Ø bezahlten Preis. Dazu:

- **Eigene Einspeisevergütung je Anlage** (bei der PV-Anlage, optional): Hängen Anlagen mit unterschiedlicher
  Vergütung an einem Zähler, wird die eingespeiste Energie aufgeteilt – nach Anlagenleistung (kWp, wie es
  Netzbetreiber meist tun) oder nach der gemessenen Erzeugung jeder Anlage in der jeweiligen Stunde
  (Einstellungen › Strompreis › „Einspeisung aufteilen“).

- **Ø bezahlter Preis** gegenüber dem Durchschnitt aller Viertelstunden: liegt er darunter, wird eher in
  günstigen Stunden gekauft – genau das sollen Akku und Planung bewirken.
- **Vergleich mit einem anderen Tarif**, wahlweise:
  - **Festpreis** mit Arbeits- und Grundpreis, oder
  - **Flat mit Freistrom**: Grundgebühr, Freistrom-Kontingent pro Jahr, Preis über dem Kontingent,
    eigene Einspeisevergütung und Beginn des Abrechnungsjahres. Das Kontingent wird ab Beginn des
    Abrechnungsjahres fortlaufend mit dem gemessenen Netzbezug verbraucht; für Tage ohne Messwerte wird der
    anteilige Freistrom als verbraucht angesetzt. Die Kosten-Seite zeigt, wie viel davon schon verbraucht ist
    und wie lange der Rest voraussichtlich reicht.
- **Autarkie** (Anteil des Hausverbrauchs aus eigener Erzeugung) und **Eigenverbrauch** (Anteil der
  PV-Erzeugung, der nicht eingespeist wird).

Am genauesten wird es mit eigenen Sensoren für **Netzbezug** und **Einspeisung** (Einstellungen ›
Sensoren – viele Speicher und Smartmeter liefern beide Werte getrennt). Mit nur einer Netzleistung mit
Vorzeichen heben sich Bezug und Einspeisung innerhalb einer Stunde gegenseitig auf.

## Wirkungsgrad des Speichers

Der Wirkungsgrad „Laden + Entladen“ sagt, wie viel von einer geladenen kWh wieder herauskommt. Er entscheidet,
ab welchem Preisunterschied sich Laden aus dem Netz lohnt. Datenblätter nennen oft den besten Fall; im Alltag
liegt der Wert meist niedriger, weil der Speicher selbst Strom braucht.

Ist ein Sensor für die Akku-Leistung eingetragen, misst ENLEO-Energy den Wert selbst: geladene gegen entladene
Energie der letzten bis zu 90 Tage, sobald das 15-Fache der Kapazität durch den Akku gegangen ist. Was am Ende mehr
(oder weniger) im Akku ist als am Anfang, wird dabei mitgerechnet. Den Ladestand zur vollen Stunde nimmt
ENLEO-Energy aus der Statistik von Home Assistant. Das Ergebnis
steht unter Einstellungen › Akku neben dem Feld und in der Systemprüfung. Übernommen wird es nicht von selbst.

Genauso misst ENLEO-Energy die **nutzbare Kapazität**: wie viel Energie für 100 % Ladestand hineingeht und wie viel
wieder herauskommt, aus den Stunden, in denen sich der Ladestand deutlich bewegt hat. Der Wert erscheint, sobald der
Akku zusammen etwa dreimal geladen und entladen wurde. Ist die eingetragene Kapazität zu hoch, hält der Akku im Plan
länger als in Wirklichkeit.

## Regelung des Speichers

Kein Speicher folgt dem Haus ohne Verzögerung. Während der Akku das Haus versorgt, bleibt ein kleiner Netzbezug
(oft 20–50 Wh pro Stunde), und ein wenig fließt ins Netz – umso mehr, je höher und unruhiger der Verbrauch ist.
Während er aus dem PV-Überschuss lädt, geht ein kleiner Teil an ihm vorbei ins Netz.

ENLEO-Energy lernt das selbst aus den Messwerten der letzten zwei Wochen, getrennt für beide Fälle: aus den Stunden
ohne PV, in denen der Akku im Normalbetrieb lief, für die ganze Stunde reichte und dabei entladen hat, und aus den
Stunden, in denen der Überschuss den noch nicht vollen Akku geladen hat. Für jeden Fall entsteht ein Grundwert und ein
Anteil, der mit der Energie wächst, die der Akku gerade liefert oder aufnimmt. Stunden, in denen das E-Auto lädt, und
Stunden, in denen ENLEO-Energy den Akku gehalten oder aus dem Netz geladen hat, bleiben außen vor – dann versorgt das
Netz das Haus, und das sagt nichts über die Regelung.

Das Gelernte steht im Plan (Netzbezug in den Stunden, in denen der Akku arbeitet) und in der Nachrechnung auf der
Seite Ersparnis. An den Empfehlungen ändert es nichts, weil es mit und ohne Plan gleich anfällt. Zeigt die Anlage
weniger als 5 Wh pro Stunde oder gibt es weniger als zwölf passende Stunden, nimmt ENLEO-Energy nichts an –
einstellen muss man dafür nichts.

## Eigenverbrauch des Speichers

Viele Speicher brauchen selbst etwas Strom – Elektronik, Bereitschaft, Selbstentladung –, den der Hauszähler nicht
sieht. Dann ist der Akku früher leer, als die Rechnung erwartet, und der Netzzähler zeigt etwas mehr Bezug.

ENLEO-Energy lernt diesen Eigenverbrauch aus den Tagen der letzten vier Wochen, an denen der Plan nicht eingegriffen
hat: Es rechnet den Normalbetrieb mit den gemessenen Werten von PV und Verbrauch nach und probiert dabei 0 bis 200 W
Eigenverbrauch. Der Wert, der an den älteren Tagen am besten zum Netzzähler passt, wird nur verwendet, wenn er auch
die jüngsten Tage besser trifft als gar keiner – sonst bleibt es bei 0. Dafür braucht es mindestens sechs Tage ohne
Eingriff. Plan, Reichweite und die Nachrechnung auf der Seite Ersparnis rechnen dann damit; die Systemprüfung zeigt den
gelernten Wert. Einstellen muss man nichts.

## Heizstab mit Überschuss-Regelung

Ein Heizstab mit eigener Regelung, der nur PV-Überschuss nutzt (Einstellungen › Sensoren & Standort), nimmt nie
Strom aus Akku oder Netz – an den Empfehlungen für den Akku ändert er nichts. Er verringert aber die Einspeisung.
ENLEO-Energy lernt aus den Messwerten der letzten zwei Wochen, welchen Anteil des Überschusses er zu welcher Tageszeit
aufnimmt (bis zur eingetragenen maximalen Leistung), und zieht diesen Anteil im Plan von der Einspeisung ab. Wann
der Pufferspeicher voll ist, steckt damit in den Messwerten; ein Temperaturfühler ist nicht nötig.

## Rekorde

Die Seite **Rekorde** (im Menü unter Rückblick) zeigt die Bestwerte eines Jahres – oben in der Auswahl jedes Jahr mit
Messwerten oder **Insgesamt** über alle Jahre:

- **Das Jahr in Zahlen:** PV-Ertrag, Verbrauch, Autarkie (Anteil des Verbrauchs, der nicht aus dem Netz kam – nur über
  die Stunden, für die es Verbrauchs- und Netzwerte gibt) und die autarken Tage (höchstens 2 % des Verbrauchs gekauft;
  fast jeder Speicher lässt beim Regeln ein wenig Netzbezug übrig). Kam ein Zähler erst im Lauf des Jahres dazu, steht
  darunter, seit wann er misst.
- **Erzeugung:** die höchste Leistung jeder PV-Anlage (der höchste Wert, den der Sensor in einer Stunde gemeldet hat –
  kurze Spitzen am Wolkenrand eingeschlossen; „Wechselrichter am Limit“, wenn er dort abregelt), beste Stunde, bester
  Tag, bester Monat.
- **Verbrauch und Netz:** höchster und niedrigster Verbrauch, autarkster Tag, meiste Einspeisung, höchster Netzbezug –
  nur ganze Tage.
- **Strompreis:** günstigster und teuerster Preis (inklusive Aufschlägen) und die Stunden mit negativem Börsenpreis,
  seit ENLEO-Energy Preise sammelt.

Grundlage ist die Langzeitstatistik von Home Assistant, die über Jahre zurückreicht; ohne sie das, was ENLEO-Energy
selbst gespeichert hat.

## Energiefluss

Die Seite **Energiefluss** (im Menü unter Rückblick) zeigt als Sankey-Diagramm, woher der Strom kam (PV, Netz, Akku)
und wohin er ging (Haus, Akku, Netz) – für heute, gestern, die letzten 7 Tage, den Monat, das Jahr oder insgesamt.
Die Breite jedes Bandes entspricht der Energie. Darunter Autarkie, Eigenverbrauch, Einspeisung und Netzbezug.

Gerechnet wird Stunde für Stunde: Der Hausverbrauch ist, was übrig bleibt (PV plus Bezug plus Entladung, minus
Einspeisung und Ladung). Netzbezug und Einspeisung zählen wie gemessen, auch wenn in einer Stunde beides vorkam: Gekauftes
ging ins Haus, der Akku deckt das Haus, bevor er einspeist, und PV deckt den Rest des Hauses, dann den Akku, der Rest
geht ins Netz. Gebraucht werden Netzbezug und Einspeisung (oder die Netzleistung mit Vorzeichen), für den Akku der Sensor
der Batterie-Leistung. Die letzten Tage kommen aus den Messwerten von ENLEO-Energy, Jahr und Insgesamt aus der
Langzeitstatistik von Home Assistant.

## Akku

Die Seite **Akku** zeigt je Monat, wie viel geladen und entladen wurde, die Vollzyklen (Entladung geteilt durch die
eingetragene Kapazität), den Wirkungsgrad (was herauskam gegen das, was hineinging – der Füllstand am Monatsanfang und
-ende ist herausgerechnet) und die nutzbare Kapazität aus der Energie je Prozent Ladestand. So wird sichtbar, ob der
Speicher über die Jahre nachlässt. Ein Monat ohne Wert hatte dafür zu wenig Bewegung.

- **Kapazitätssprung:** Liegen zwei Monate in Folge 5 % oder mehr unter dem Mittel der sechs Monate davor, zeigt die Seite
  einen Hinweis – mit Monat, Kapazität vorher und nachher. Die Systemprüfung nennt ihn ebenfalls, und auf Wunsch kommt
  eine Benachrichtigung (Anlass „Akku-Zustand“). Langsames Altern von Monat zu Monat ist kein Sprung.
- **Angaben des Speichers:** Unter Einstellungen › Sensoren › Batterie lassen sich optional die Sensoren wählen, mit
  denen der Speicher selbst meldet, wie es um ihn steht: Akkuzustand (SOH), installierte nutzbare Kapazität und
  Ladezyklen. Aus Akkuzustand und installierter Kapazität rechnet die Seite Akku die Kapazität von heute und stellt sie
  neben die eigene Messung. Ein Sensor „verbleibende Kapazität“ ist bei vielen Speichern der aktuelle Energieinhalt –
  er gehört nicht hierher.
- **Bericht für den Hersteller:** fasst Zusammenfassung, Angaben des Speichers, die Kapazität als Verlauf, die Werte je
  Monat und die Methode zusammen – als PDF-Datei zum Speichern und Weitergeben, auch auf dem Handy; an Geräten mit Maus
  auch zum Drucken. Die Monate gibt es zusätzlich als CSV.

## Wirtschaftlichkeit

Die Seite **Wirtschaftlichkeit** rechnet aus, was PV und Akku je Monat wert waren – gegenüber dem Fall, dass alles aus
dem Netz gekauft worden wäre:

- **Direkt genutzt:** PV-Strom, der gleich im Haus verbraucht wurde, zum Preis der jeweiligen Stunde.
- **Durch den Akku:** was der Akku ins Haus abgegeben hat, zum Preis der Stunde, abzüglich dessen, was er aus dem Netz
  geladen hat. Daneben steht, wie viel der in den Akku geladene PV-Strom als Einspeisung gebracht hätte.
- **Einspeisung:** die Vergütung für den Strom, der ins Netz ging.

Die Börsenpreise aller Jahre mit Messwerten holt ENLEO-Energy nach und nach im Hintergrund nach (Energy-Charts);
für die Aufschläge gilt der heute eingetragene Tarif. Stunden ohne gespeicherten Preis werden mit dem Durchschnitt
bewertet (≈ am Monat). Unter **Insgesamt** stehen die Jahre im Vergleich: Wert der Anlage, aufgeteilt nach direkt
genutzt, Akku und Einspeisung, PV-Ertrag und Autarkie. Unter **Anschaffung** lassen sich
die Kosten von PV-Anlage und Akku und das Datum der Inbetriebnahme eintragen; dann zeigt die Seite, wie viel schon
zurückgekommen ist und – im Tempo der letzten zwölf Monate – wann sich die Anlage bezahlt hat.

## Was wäre wenn

Die Seite **Was wäre wenn** rechnet die letzten zwölf Monate mit den gemessenen Stunden von PV und Verbrauch neu durch:
mit einem anderen Akku, mehr PV oder einem Festpreis statt des Preises der jeweiligen Stunde. Fertige Varianten (ohne
Akku, Akku 5 und 10 kWh größer, PV +25 % und +50 %, der Festpreis der Kostenseite) stehen in einer Tabelle; eine eigene
Variante lässt sich oben eintragen oder per Klick auf eine Zeile übernehmen.

Jede Variante läuft gleich: Der Akku nimmt den Überschuss und gibt ihn ab, wenn das Haus mehr braucht, als die Sonne
liefert – mit dem eingetragenen Wirkungsgrad und der Leistung des heutigen Akkus. „Wie heute“ ist deshalb gerechnet und
nicht die tatsächliche Rechnung; die Planung von ENLEO-Energy steckt in keiner Variante. Die **Bilanz** ist die
Einspeisevergütung minus die Kosten des Strombezugs, ohne Grundgebühren – positiv heißt: Die Einspeisung bringt mehr,
als der Bezug kostet.

## Wann starten?

Die Übersicht zeigt, wann ein großes Gerät am günstigsten läuft – Waschmaschine, Spülmaschine, Trockner oder ein
eigenes Gerät mit Energie je Lauf und Laufzeit. Grundlage ist der aktuelle Plan: Strom, den der Plan einspeisen würde,
zählt nur mit der Einspeisevergütung, der Rest mit dem Preis der Stunde. Daneben steht, was ein sofortiger Start kosten
würde.

## Plan gegen Messung

*Zu finden unter **Auswertung** – die vier Reiter Prognosegüte, Plan gegen Messung, Ersparnis und Kosten stehen dort unter der Kopfzeile.*

Vergleicht für einen Tag den Plan mit der Wirklichkeit: Was ENLEO-Energy zu Beginn jeder Stunde erwartet hat
(Prognose für PV und Grundverbrauch und was daraus für Akku und Netz folgt) gegen das, was in der Stunde gemessen
wurde. Für PV-Erzeugung, Grundverbrauch, Netzbezug, Einspeisung und Akku-Ladestand gibt es je ein Diagramm
(Balken = gemessen, Linie = Plan) und oben die Tagessummen mit Abweichung. Verglichen werden nur vollständige
Stunden. Stunden, in denen der Plan den Akku pausiert („Akku halten“) oder aus dem Netz lädt, sind in den
Diagrammen farbig hinterlegt.

Mit **„Plan vom“** wählst du, wie weit im Voraus der Plan gemacht wurde: zu Beginn jeder Stunde, kurz nach
Mitternacht für den ganzen Tag („vom Tagesbeginn“) oder am Vortag, sobald der Plan den Tag zum ersten Mal enthielt
(meist gegen 13 Uhr, wenn die Preise für morgen kommen). Je weiter im Voraus, desto größer die Abweichung – das
zeigt, wie verlässlich die Planung über Nacht und für den nächsten Tag ist. „vom Tagesbeginn“ und „vom Vortag“ gibt es
ab dem ersten Tag nach der Einrichtung.

Der Plan kennt den Grundverbrauch und den üblichen Anteil eines Überschuss-Heizstabs; das E-Auto ist nicht planbar.
Lädt das Auto oder läuft der Heizstab anders als üblich, weichen Netzbezug, Einspeisung und Akku vom Plan ab; die gemessenen Mengen stehen in der
Erklärung auf der Seite. Solange ENLEO-Energy den Akku nicht steuert, zeigt der Plan bei „Akku halten“ und „Aus dem
Netz laden“, was passiert wäre, wenn die Empfehlung befolgt worden wäre.

## Ersparnis

*Zu finden unter **Auswertung** – die vier Reiter Prognosegüte, Plan gegen Messung, Ersparnis und Kosten stehen dort unter der Kopfzeile.*

Jede Stunde hält ENLEO-Energy fest, was es zu Beginn der Stunde empfohlen hat – mit Preis, PV- und
Verbrauchsprognose sowie geplantem und gemessenem Ladezustand. Sobald die Messwerte der Stunde da sind,
rechnet es für jeden Tag drei Stromrechnungen aus den **echten** Werten:

| Rechnung | Bedeutung |
|---|---|
| ohne ENLEO-Energy | Akku im Normalbetrieb – so, wie er tatsächlich lief |
| mit ENLEO-Energy | die Empfehlungen, die aus den Prognosen entstanden, wären befolgt worden |
| optimal | im Nachhinein bestmöglicher Fahrplan mit perfektem Wissen |

„Mit ENLEO-Energy gespart“ kann auch negativ sein, wenn Prognosen danebenlagen. Liegt der Wert über einige Tage
nahe an „optimal“ (Anteil „davon erreicht“ hoch), sind Prognosen und Planung verlässlich genug, um
ENLEO-Energy die Steuerung zu überlassen. Gerechnet wird mit dem gesamten gemessenen Hausverbrauch
einschließlich E-Auto. Ein Heizstab, der nur mit PV-Überschuss läuft (Einstellung beim Heizstab-Sensor),
bekommt in der Nachrechnung seine gemessene Energie zuerst aus dem Überschuss der jeweiligen Stunde oder
Viertelstunde, erst der Rest geht in den Akku. Zur Kontrolle steht daneben die gemessene Rechnung aus Netzbezug und
Einspeisung.

Die gemessene Rechnung liegt meist etwas neben der gerechneten – auch an Tagen, an denen ENLEO-Energy gar nicht
eingegriffen hat. Das ist die Genauigkeit der Nachrechnung (etwa Verluste des Speichers), kein Effekt von ENLEO-Energy:
Die Kachel „Stromkosten gemessen“ nennt sie, geprüft an den Tagen ohne Eingriff, sobald es genug solche Tage gibt.
„Gespart“ vergleicht deshalb immer Gerechnetes mit Gerechnetem. Jeder Tag wird dabei mit dem Regelverhalten des Speichers
gerechnet, das aus den zwei Wochen um ihn herum gelernt wurde. Den Eigenverbrauch des Speichers rechnet ENLEO-Energy mit,
sobald es ihn gelernt hat (siehe „Eigenverbrauch des Speichers“).

**Warum nicht mehr gespart?** Das Tagesdetail (Tag antippen) erklärt den Abstand zwischen „gespart“ und „möglich“.
Dafür plant ENLEO-Energy den Tag beim Öffnen noch einmal nur mit der Prognose, die es damals zu jeder Stunde hatte, ohne
Mindestnutzen, und sieht nach, wie viel diese Prognose versprach:

- Hat ein Eingriff Geld gekostet, steht das so da – mit dem, was anders kam als vorhergesagt.
- Versprach die Prognose weniger als die Hälfte des Möglichen, lag es an der **Prognose** – etwa weniger PV als
  vorhergesagt oder ein E-Auto, das keine Prognose kennt.
- Versprach sie es, lag es an den **Regeln des Plans**: Der Eingriff hätte laut Prognose weniger als den
  Mindestnutzen gebracht, oder er hätte sich bei der üblichen Abweichung von Verbrauch und PV nicht sicher gelohnt.

Dazu steht, was im Nachhinein am besten gewesen wäre (z. B. „3 Std. aus dem Netz laden“). Die Ersparnis vergleicht deshalb
nur Gerechnetes mit Gerechnetem. Solange die Steuerung im Probebetrieb läuft, ist sie ausdrücklich ein „wäre“.

## Gelernt

Die Seite **Gelernt** (Menü, unter Rückblick) fasst zusammen, was ENLEO-Energy aus den Messwerten dieser Installation
gelernt hat – jeweils in einem Satz und mit dem, woran es gemessen wird. Sie ist in PV-Anlage, Verbrauch, Planung und
Akku gegliedert:

- **PV-Prognose:** wie weit die Prognose für morgen im Mittel neben der Tagessumme lag (letzte 30 Tage), verglichen mit
  der besten einzelnen Wetterquelle; je Anlage die stärksten Quellen und trübe Stunden; dazu Live-Korrektur und
  Viertelstunden.
- **Lernfortschritt:** die Genauigkeit der eigenen Prognose Woche für Woche (bis zu 13 Wochen) neben der besten
  Wetterquelle. Wächst der Vorsprung deutlicher, als die Wochen ohnehin schwanken, steht „lernt dazu“ – dasselbe Urteil
  wie in der Prognosegüte.
- **Wetterquellen:** je Anlage, welchen Anteil jede Quelle bei Sonne, wechselhaftem und trübem Wetter hat.
- **Korrektur nach Tageszeit:** je Anlage als Kurve, um wie viel Prozent ENLEO-Energy die Wettermodelle zu jeder
  Uhrzeit korrigiert, getrennt für Sonne und Wolken.
- **Verschattung:** für jede Anlage mit gelerntem Schatten ein Bild – der Schatten nach Himmelsrichtung und Höhe, darüber
  die Sonnenbahn von heute, vom 21. Juni und vom 21. Dezember –, dazu, wann die Anlage heute im Schatten liegt und wie
  viel Leistung dann fehlt. Schatten wird ab 21 Tagen mit Messwerten gesucht und nur genutzt, wenn er die Prognose
  genauer macht.
- **Ausrichtung:** je Teilfläche die eingetragene Richtung und Neigung und – wenn die Messwerte deutlich besser zu einer
  anderen passen – diese mit der Abweichung in Grad. Geprüft wird einmal pro Woche an klaren Stunden.
- **Schnee:** wann in den letzten 12 Monaten Schnee auf den Modulen erkannt wurde und ob gerade welcher liegt.
- **Verbrauchsprognose:** wie weit sie neben dem Tagesverbrauch lag, verglichen mit „wie vor einer Woche“, und welche
  Verfeinerungen (Wochentag, Temperatur, Tagesverlauf) hier genauer gemacht haben.
- **Tagesverlauf des Verbrauchs:** der gelernte Grundverbrauch je Stunde an Werktagen und an freien Tagen, die ruhigste
  Stunde (Grundlast), die Spitzen und – wenn gelernt – wie viel ein Grad kälter am Tag ausmacht.
- **Wie sicher die Prognosen sind:** die typische Abweichung über ein paar Stunden, mit der der Plan prüft.
- **Vorsicht beim Planen:** die gelernte Stufe, was jede Stufe beim Nachspielen der letzten 14 Tage gegenüber dem Akku
  allein gespart hätte, dasselbe je Tag als Balken und welche Stufe seit wann gilt.
- **Akku:** gemessene Kapazität, Wirkungsgrad, Eigenverbrauch des Speichers und Regelverhalten.
- **Wechselrichter:** was die Meldungen bedeuten (nur mit Status-Sensor).

Was noch nicht gelernt ist, sagt, was dafür fehlt. Gelerntes nutzt ENLEO-Energy nur, wenn es nachweislich genauer ist
als ohne.

## Prognosegüte

*Zu finden unter **Auswertung** – die vier Reiter Prognosegüte, Plan gegen Messung, Ersparnis und Kosten stehen dort unter der Kopfzeile.*

| Kennzahl | Bedeutung |
|---|---|
| Genauigkeit | 100 % minus mittlerer Stundenfehler relativ zur Erzeugung |
| Tagesabweichung Ø | mittlerer Fehler beim Tagesertrag relativ zum Tagesertrag |
| Tendenz | systematische Abweichung: + = Prognose zu hoch, − = zu niedrig |
| Größter Tagesfehler | der schlechteste Tag im Zeitraum |

**Nach Wetterlage** teilt die Tage anhand der gemessenen Erzeugung im Verhältnis zu einem
wolkenlosen Tag ein: sonnig ≥ 60 %, wechselhaft 30–60 %, trüb < 30 %. So sieht man, welches Modell
bei welchem Wetter am besten liegt.

**Entwicklung über die Zeit** zeigt die Genauigkeit der eigenen Prognose Woche für Woche neben dem besten
Wettermodell (PV) bzw. „Wie vor einer Woche“ (Verbrauch) auf denselben Stunden. Weil das Wetter bestimmt,
wie schwer eine Woche vorherzusagen ist, zählt der **Vorsprung**: Wächst er, lernt ENLEO-Energy dazu, schrumpft
er, wird die eigene Prognose schlechter. Ein Urteil erscheint nur, wenn die Veränderung deutlich größer ist als
die Schwankung von Woche zu Woche. Vergangene Wochen sind mit dem heutigen Verfahren nachgerechnet – jeweils
nur mit den Daten, die damals vorlagen.

Mit **Nur gemeinsame Stunden** werden alle Quellen auf denselben Stunden verglichen. Das ist fair,
wenn Quellen unterschiedlich lange Daten haben, z. B. Forecast.Solar ohne Archiv.

Eine Quelle bekommt erst dann einen Platz in der Rangliste, wenn sie mindestens 60 % der Tage abdeckt, die die am
besten abgedeckte Quelle hat. Bis dahin steht sie mit „–“ unter den übrigen: Sie wurde an anderen Tagen gemessen und
ist noch nicht vergleichbar. Auch der Plan wählt seine PV-Prognose nur unter den platzierten Quellen.

## Strompreis

In den Preisdiagrammen (Übersicht, Strompreise, Tagesverlauf) sind die Balken nach dem jeweiligen Tag eingefärbt:
grün das günstigste Drittel, rot das teuerste, dazwischen hell. Hinterlegt sind die Zeiten, in denen der Plan
den Akku hält oder aus dem Netz lädt.

Dynamische Stromtarife geben den Börsenpreis (EPEX Day-Ahead, seit Oktober
2025 in Viertelstunden) weiter. ENLEO-Energy lädt ihn von Energy-Charts (Fraunhofer ISE) mit
aWATTar als Ersatzquelle und rechnet den Endpreis so:

```
Endpreis = (Börsenpreis + Aufschlag netto) × (1 + MwSt)
```

Der Aufschlag netto ist die Summe aus Netzentgelt, Umlagen, Stromsteuer und dem Aufschlag des
Anbieters, jeweils in ct/kWh ohne Mehrwertsteuer. Die Werte stehen im Vertrag bzw. auf der Rechnung.

**Preisraster deines Tarifs:** wie oft sich dein Strompreis laut Vertrag ändert – stündlich, halbstündlich oder
viertelstündlich (voreingestellt: stündlich). Viele Anbieter geben die Viertelstundenpreise nur mit Smart Meter
weiter. Planung und Steuerung arbeiten in diesen Schritten: Bei viertelstündlichen Preisen lädt ENLEO-Energy z. B.
nur in den günstigsten Viertelstunden einer Stunde oder hält den Akku 45 Minuten statt der ganzen Stunde. Bei
stündlichen Preisen wird der Mittelwert der Viertelstunden einer Stunde verwendet. Unter der Auswahl steht, in welchem
Raster die Preisquelle gerade liefert. PV- und Verbrauchsprognose sind stündlich: Der Verbrauch wird gleichmäßig auf
die Schritte einer Stunde verteilt, die PV-Erzeugung nach dem Sonnenstand (morgens bekommt die letzte Viertelstunde
einer Stunde mehr als die erste, abends umgekehrt) – oder nach den **Viertelstunden der Wetterprognose**
(Open-Meteo, in Mitteleuropa echte 15-Minuten-Werte), wenn diese die gemessenen Viertelstunden der Anlage genauer
getroffen haben.

**Preise schätzen, solange die von morgen fehlen** (voreingestellt an): Vor etwa 13 Uhr sind die Preise für morgen
nicht veröffentlicht, der Plan würde um Mitternacht enden. Mit dieser Einstellung rechnet er bis zum Ende von morgen
mit geschätzten Preisen: der Median derselben Stunde an den letzten Tagen gleicher Art (Werktag / Wochenende),
verschoben um das Preisniveau des letzten Tages – wie weit, wird an den vergangenen Tagen geprüft. Geschätzte Preise
stehen in der Planung mit „≈“; sobald die echten Preise da sind, rechnet der Plan neu. Geschaltet wird immer zum
echten Preis der laufenden Stunde. Wie lange die Rechnung des Plans auf deinem Gerät dauert, zeigt
die Systemprüfung. Die Kosten rechnen je Viertelstunde mit ihrem Preis, ebenso die Rechnungen auf der Seite
Ersparnis, wo Hausverbrauch und PV je Viertelstunde gemessen sind (aus der 5-Minuten-Statistik von Home Assistant,
die es etwa zehn Tage hält – ENLEO-Energy speichert sie laufend); die Betriebsart einer Viertelstunde ist dabei die
ihrer Stunde im Plan-Protokoll. „Plan gegen Messung“ rechnet in ganzen Stunden.

Einfacher geht es mit **„Aufschlag aus einem Preis berechnen“**: einen oder mehrere Gesamtpreise aus der
App des Stromanbieters (viertelstündlicher Preis) mit Tag und Uhrzeit eintragen. ENLEO-Energy
rechnet `Preis ÷ (1 + MwSt) − Börsenpreis` für jede Viertelstunde aus und übernimmt den Mittelwert.

## Menü sortieren

Unter Einstellungen › Darstellung › **Menü** lässt sich jeder Eintrag mit den Pfeilen innerhalb seines Bereichs (Heute,
Rückblick, Verwaltung) nach oben oder unten schieben; „Standard“ stellt die ursprüngliche Reihenfolge wieder her. Die
Reihenfolge gilt auf allen Geräten. Die Liste zeigt nur die Seiten, die man öffnen darf – Seiten mit Lizenz nur mit
aktiver Lizenz. Ihre Position bleibt gespeichert, auch wenn sie gerade nicht angezeigt werden. Die Leiste unten am
Handy zeigt weiter Übersicht, Planung, Strompreise und Tagesverlauf.

## Als App auf dem Handy (Direktzugriff)

Über Home Assistant bleibt dessen Kopfzeile mit dem Menü immer sichtbar. Wer ENLEO-Energy wie eine eigene
App nutzen möchte, schaltet den Direktzugriff ein (die Anleitung mit dem Stand der einzelnen Schritte steht auch
unter Einstellungen › Handy-App):

1. Add-on › **Konfiguration**: ein **Passwort für den Direktzugriff** eintragen.
2. Auf derselben Seite unter **Netzwerk** in das leere Feld neben „8099/tcp“ eine freie Portnummer eintragen
   (z. B. 8199) und speichern; das Add-on startet neu. Meldet Home Assistant „port … is already in use“, ist die
   Nummer belegt und das Add-on startet nicht – dann eine andere Zahl eintragen und das Add-on wieder starten.
3. Auf dem Handy im Browser `http://<IP-Adresse von Home Assistant>:<Port>` öffnen, z. B.
   `http://192.168.1.20:8199`, und mit dem Passwort anmelden. Die fertige Adresse steht unter Einstellungen ›
   Handy-App. Der Name `homeassistant.local` wird nicht auf jedem Handy und nicht über VPN gefunden.
4. **iPhone (Safari):** Teilen-Symbol › „Zum Home-Bildschirm“. **Android (Chrome):** Menü › „Zum Startbildschirm
   hinzufügen“ bzw. „App installieren“.

Vom Home-Bildschirm startet ENLEO-Energy im Vollbild. Die App fragt das Passwort beim ersten Start noch einmal ab
und merkt es sich dann.

Der Direktzugriff ist unverschlüsselt (http) und nur durch das Passwort geschützt – er ist für das Heimnetz und
für VPN-Verbindungen gedacht. Den Port nicht im Router ins Internet freigeben. Über Home Assistant Cloud ist
er nicht erreichbar; dort bleibt der Weg über die Home-Assistant-App. Ohne Passwort ist der Direktzugriff aus.

## Versionsprüfung

ENLEO-Energy fragt einmal am Tag und nach einem Update, ob es zur installierten Version etwas Wichtiges gibt – etwa einen bekannten
Fehler oder ein dringendes Update. Gibt es einen Hinweis, erscheint er oben in der Übersicht.

Gesendet wird dabei ausschließlich die **Versionsnummer** von ENLEO-Energy. Es gibt keine Kennung der Installation;
Messwerte, Einstellungen, Standort, Namen von Sensoren oder Zugangsdaten werden nicht übertragen. Die IP-Adresse,
die bei jeder Internetverbindung anfällt, wird vom Dienst nicht gespeichert. Gezählt wird nur, wie viele Anfragen
pro Tag und Version eingehen – daraus ergibt sich, wie viele Installationen mit welcher Version laufen.

Abschalten: Einstellungen › System › **Versionsprüfung**. Danach wird nichts mehr gesendet, und es erscheinen
keine Hinweise mehr. Ohne Internetverbindung läuft ENLEO-Energy unverändert weiter.

## Lizenz für die Steuerung

Die automatische Steuerung des Akkus wird im Abo freigeschaltet (sobald es sie gibt). Den Lizenzschlüssel
(`ENLEO-XXXX-XXXX-XXXX-XXXX`) unter Einstellungen › System eintragen und **Aktivieren** klicken. Prognose,
Planung und Empfehlungen bleiben ohne Lizenz unverändert.

- Bei der Aktivierung und einmal am Tag danach werden der Lizenzschlüssel, eine zufällige Kennung dieser
  Installation (entsteht bei der Aktivierung) und die Versionsnummer gesendet – keine Messwerte, keine Einstellungen,
  kein Standort.
- Zurück kommt eine digital unterschriebene Freigabe, die ENLEO-Energy selbst prüft. Ohne Internet läuft die
  Steuerung weiter, bis die Freigabe abläuft (höchstens 35 Tage). Endet das Abo, bleiben 7 Tage Kulanz.
- Eine Lizenz gilt für eine Installation. Für den Umzug auf einen neuen Rechner die Lizenz auf dem alten Gerät
  entfernen – oder den Support bitten, das Gerät zurückzusetzen.
- Der Diagnose-Export enthält den Lizenzschlüssel nicht.
- **Probezeit:** Wird sie angeboten, steht unter Einstellungen › System ein Knopf, mit dem sich die Steuerung einige
  Tage kostenlos testen lässt – einmal je Home Assistant und ohne Lizenzschlüssel: Die Freigabe gilt nur für diese
  Installation. Dafür wird eine zufällige Kennung der Installation gesendet und, unter Home Assistant OS oder Supervised,
  ein Prüfwert (Hash) der Rechnerkennung – die Kennung selbst verlässt Home Assistant nicht. So bekommt das neu
  installierte Add-on dieselbe Probezeit, keine neue. Der Lizenzdienst behält von beidem nur einen Prüfwert. Ein
  Lizenzschlüssel ersetzt die Probezeit ohne Unterbrechung.

### Steuerung einrichten (nur mit Lizenz)

Unter Einstellungen › **Steuerung** wird für jede Betriebsart festgelegt, was ENLEO-Energy in Home Assistant
schaltet – mit den Entitäten des eigenen Speichers, denn jeder Speicher wird anders gesteuert. Die drei
Betriebsarten stehen dort als Reiter; der Knopf **Anleitung für Speicher** zeigt die Beispiele unten für den
ausgewählten Speicher direkt auf der Seite. Mit **Als Vorlage übernehmen** füllt ENLEO-Energy die drei Betriebsarten mit
diesen Aktionen und sucht die Entitäten über die Namen, die ihnen die Integration gibt. Was nicht gefunden wird,
bleibt ohne Entität und zeigt, wonach gesucht wurde. Gespeichert wird erst mit „Speichern“ – danach jede Betriebsart
mit „Jetzt ausführen“ testen und zuerst im Probebetrieb laufen lassen:

| Betriebsart | Bedeutung | typische Aktionen |
|---|---|---|
| Normalbetrieb | Der Speicher regelt selbst | erzwungenes Laden/Entladen zurücksetzen, Betriebsmodus „automatisch“, Reserve auf den üblichen Wert |
| Akku halten | Der Akku gibt nichts ab, darf aber aus PV-Überschuss laden | Reserve bzw. Entladegrenze auf den **aktuellen Ladestand** |
| Aus dem Netz laden | Der Akku lädt aus dem Netz | „Laden erzwingen“ auf die **Ladeleistung** |

Eine Aktion wählt eine Option (Auswahl-Entitäten), setzt einen Wert (fest, aktueller Ladestand in %, Ladeleistung
in W aus Einstellungen › Akku), drückt einen Knopf, schaltet ein bzw. aus oder führt ein **Skript** von Home
Assistant aus. Skripte helfen bei Speichern, deren Integration nur Dienste anbietet (z. B. E3/DC): Das Skript ruft
den Dienst auf, ENLEO-Energy führt das Skript aus. Knöpfe und Skripte werden bei der Wiederholung alle 5 Minuten
nicht erneut ausgelöst. Bis zu 16 Aktionen je
Betriebsart laufen der Reihe nach ab; schlägt eine fehl, laufen die übrigen trotzdem.

Mit **Jetzt ausführen** lässt sich jede Betriebsart von Hand testen – danach in der App des Speichers prüfen, ob
er sich wie erwartet verhält, und zum Schluss **Normalbetrieb** ausführen.

**Jede Betriebsart muss den Speicher vollständig in ihren Zustand bringen**, egal aus welcher Betriebsart sie kommt:
ENLEO-Energy wechselt auch direkt von „Laden“ auf „Halten“. Was „Laden“ setzt (z. B. eine erzwungene Ladeleistung
oder einen manuellen Betriebsmodus), müssen „Halten“ und „Normalbetrieb“ zurücknehmen. Eine Entität, die Home
Assistant gerade als „unavailable“ meldet, ist rot markiert und wird nicht geschaltet.

### Automatisch steuern

Mit **Akku automatisch nach Plan schalten** übernimmt ENLEO-Energy:

- Zu Beginn jedes Planschritts (je nach Preisraster des Tarifs jede Stunde, halbe oder Viertelstunde) wird die
  Betriebsart des Plans ausgeführt. Die Befehle von „Akku halten“ und „Aus dem Netz laden“ werden alle 5 Minuten
  wiederholt – manche Speicher setzen Vorgaben nach kurzer Zeit zurück.
- **Schlägt ein Befehl fehl** (z. B. weil die Integration des Speichers gerade nicht erreichbar ist), versucht
  ENLEO-Energy ihn jede Minute erneut, in jeder Betriebsart und mit den Knöpfen, die fehlgeschlagen sind – bis er
  durchgeht. Das Protokoll der Schaltungen zeigt, wann es wieder geklappt hat. War die Betriebsart schon geschaltet
  und erreicht nur die Prüfung den Speicher nicht, ist das ein **Aussetzer** (gelb, ohne Nachricht): Der Speicher
  behält seine Einstellung in der Regel, und misst ENLEO-Energy die Akkuleistung, steht dabei, ob der Akku weiter hält
  oder lädt. Ein Fehler (rot, mit Nachricht) ist es, wenn ein Wechsel der Betriebsart auch beim zweiten Versuch nicht
  durchging, wenn der Akku sichtbar etwas anderes tut oder wenn der Speicher länger als 15 Minuten nicht erreichbar ist.
  Protokoll und Nachricht nennen den Wert, der gesendet wurde.
- **Speicher lehnt einen Wert ab:** Gehen die anderen Aktionen der Betriebsart durch und weist der Speicher nur eine
  davon auch beim zweiten Versuch zurück, nimmt er diesen Wert nicht an – manche Speicher z. B. keine sehr niedrige
  Reserve. Dann sendet ENLEO-Energy ihn nicht weiter jede Minute, sondern lässt den Akku bis zum Ende des Planschritts
  im **Normalbetrieb**; der nächste Schritt versucht es wieder. Das steht einmal im Protokoll („abgelehnt“), auf der
  Seite Steuerung und in der Systemprüfung (gelb) und wird gemeldet; für die Ersparnis zählt diese Zeit als
  Normalbetrieb. Ist die Entität dagegen nicht erreichbar, bleibt es beim Wiederholen jede Minute.
- **Abgelehnte Werte lernt ENLEO-Energy** aus den Antworten des Speichers, je Entität und Wert – eine Grenze wird nicht
  angenommen (ein Speicher kann z. B. 0 und 8 annehmen, aber nichts dazwischen). Kommt ein abgelehnter Wert wieder vor
  oder einer zwischen zwei abgelehnten, ohne dass dazwischen einer angenommen wurde, schaltet ENLEO-Energy die
  Betriebsart gar nicht erst: Der Planschritt läuft gleich im Normalbetrieb, im Protokoll als „ausgelassen“, ohne Fehler
  und ohne Nachricht. Folgt der Wert dem Ladestand (z. B. eine Reserve beim Halten), plant ENLEO-Energy an solchen
  Ladeständen weder Halten noch Laden aus dem Netz bis dorthin – der Strom ginge sonst gleich wieder aus dem Akku. Werte
  daneben werden ausprobiert. Gemeldet wird nur, wenn der Speicher zum ersten Mal einen Wert dieser Entität ablehnt. Eine
  Woche nach der Ablehnung wird ein Wert einmal neu versucht; lehnt der Speicher ihn wieder ab, gibt es keine neue
  Nachricht. Die Systemprüfung zeigt, welche Werte gerade als abgelehnt gelten.
- Die Betriebsart steht fest, sobald der Schritt beginnt. Rechnet der Plan zwischendurch neu (alle 5 Minuten), wird
  erst zum nächsten Schritt umgeschaltet – der Speicher springt nicht hin und her.
- Ist beim Laden der geplante Zielladestand erreicht, wird bis zum Ende des Schritts gehalten – außer der nächste
  Schritt lädt ohnehin weiter: Dann lädt der Akku durch, statt für die letzten Minuten kurz zu halten.
- „Akku halten“ hält den Ladestand vom Beginn des Haltens (steigt er durch PV, den höheren).
- **Folgt der Akku?** Drei Minuten nach dem Schalten prüft ENLEO-Energy, ob der Akku tut, was geschaltet wurde: Bei
  „Akku halten“ darf er nicht nennenswert entladen, bei „Aus dem Netz laden“ muss er laden (bis kurz vor dem
  Zielladestand). Gemessen wird an der Akku-Leistung; ohne diesen Sensor am Ladestand, der beim Laden innerhalb von
  15 Minuten steigen bzw. beim Halten nicht um mehr als 3 Punkte fallen darf. Bleibt es zehn Minuten so, schaltet
  ENLEO-Energy die Betriebsart **einmal neu** (mit allen Aktionen, auch Knöpfen und Skripten) – ein Befehl kann
  verloren gegangen sein. Folgt der Akku weitere zehn Minuten nicht, läuft er im **Normalbetrieb**, bis der Plan
  etwas anderes vorsieht (höchstens vier Stunden); ein späterer Abschnitt mit derselben Betriebsart wird wieder
  versucht. Das steht als „Akku folgt nicht“ im Protokoll, auf der Seite Steuerung und in der Systemprüfung und wird
  gemeldet – einmal je Schaltung. Die Übersicht zeigt dann den Normalbetrieb, und für die Ersparnis zählt diese Zeit
  als Normalbetrieb.
- Beim Ausschalten, ohne gültige Lizenz, wenn der Hersteller die Steuerung abschaltet, ohne aktuellen Plan und beim
  Beenden des Add-ons wird einmal **Normalbetrieb** ausgeführt.
- **Probebetrieb** (beim Einschalten voreingestellt): ENLEO-Energy schreibt nur auf, was es geschaltet hätte. Am
  besten ein, zwei Tage so laufen lassen und das **Protokoll der Schaltungen** ansehen, bevor der Probebetrieb
  ausgeschaltet wird.

**Benachrichtigungen** (eigene Seite im Menü unter Verwaltung, nur mit Lizenz): Schlägt ein Befehl an den Speicher
fehl oder ist eine Entität nicht erreichbar, schickt ENLEO-Energy eine Nachricht an **alle gewählten Geräte** – die
Benachrichtigungen von Home Assistant, jedes Handy mit der Home-Assistant-App und weitere Benachrichtigungsdienste,
bis zu zehn auf einmal. Handys erscheinen dort, sobald die App darauf eingerichtet ist. Ist ein Gerät nicht
erreichbar, bekommen die anderen die Nachricht trotzdem. Derselbe Fehler wird höchstens einmal pro Stunde gemeldet;
im Probebetrieb wird nichts geschaltet und deshalb nichts gemeldet. „Testnachricht an die gewählten Geräte“ zeigt, ob
alle erreicht werden. Ein gewähltes Gerät, das Home Assistant nicht mehr anbietet (App entfernt oder umbenannt), ist
markiert und lässt sich abwählen. ENLEO-Energy legt dafür keine Entitäten an.

Unter **Zuletzt gemeldet** stehen die letzten Meldungen mit Uhrzeit und wie viele Ziele erreicht wurden – auch wenn sie
auf dem Handy schon weggewischt sind. Unter **Was gemeldet wird** lässt sich jeder Anlass einzeln abschalten:

| Anlass | wann |
| --- | --- |
| Steuerung fehlgeschlagen | ein Wechsel der Betriebsart schlägt auch beim zweiten Versuch fehl, der Speicher lehnt zum ersten Mal einen Wert ab, oder er ist länger als 15 Minuten nicht erreichbar (derselbe Fehler höchstens einmal pro Stunde; kurze Aussetzer werden nur im Protokoll vermerkt) |
| Akku folgt nicht | der Befehl kam an, aber der Akku entlädt trotz Halten oder lädt nicht – auch nach erneutem Schalten; er läuft dann im Normalbetrieb (einmal je Schaltung) |
| Kein Plan | seit einer Stunde gibt es keinen gültigen Plan |
| Preise für morgen fehlen | um 15 Uhr sind die Börsenpreise für morgen noch nicht da |
| Ladestand nicht verfügbar | der Sensor für den Ladestand liefert seit 30 Minuten keinen Wert |
| Monatsbericht | am Monatsersten ab 8 Uhr: PV-Ertrag, Verbrauch, Autarkie, Einspeisung, Ersparnis durch ENLEO-Energy und bester Tag des Vormonats |
| Akku-Zustand | die gemessene nutzbare Kapazität ist in einem Schritt um 5 % oder mehr gesunken (einmal je Ereignis) |
| Lizenz | Abo abgelaufen (Kulanzzeit), Freigabe abgelaufen oder Steuerung vom Hersteller abgeschaltet |

Ein Problem, das anhält, wird einmal am Tag wiederholt, auch über einen Neustart des Add-ons hinweg; ist es vorbei,
wird das nächste wieder sofort gemeldet.

In der Übersicht steht dann „Geschaltet jetzt“ (bzw. „Probebetrieb“) statt „Empfehlung jetzt“, darunter die nächste
geplante Schaltung („ab 16:00 Uhr wird auf Akku halten geschaltet“).

### Anleitung: Welche Entitäten in welche Betriebsart?

Jeder Speicher wird anders gesteuert. Die Grundregel ist aber immer gleich:

| Betriebsart | Ziel | was die Aktionen tun müssen |
|---|---|---|
| **Normalbetrieb** | Der Speicher regelt selbst wie ohne ENLEO-Energy | **alles zurücknehmen**, was Halten und Laden setzen: erzwungenes Laden/Entladen beenden, Betriebsmodus auf den normalen Eigenverbrauch, Reserve bzw. Entladegrenze auf den üblichen Wert |
| **Akku halten** | Der Akku gibt nichts ab; PV-Überschuss darf ihn weiter laden | erzwungenes Laden beenden, Eigenverbrauch einstellen, dann die **Entladung sperren**: Reserve auf den **aktuellen Ladestand** oder Entladeleistung auf 0 oder einen Modus „Entladen sperren“ |
| **Aus dem Netz laden** | Der Akku lädt aus dem Netz | ggf. den Modus wechseln, der Vorgaben zulässt, dann **Laden erzwingen** mit der **Ladeleistung** |

Tipps:

- Die Namen der Entitäten hängen von der Integration und der Sprache von Home Assistant ab. Unten stehen die
  englischen Namen aus den Integrationen; in der Suche der Steuerung findet man sie auch über die Entitäts-ID.
- Viele Integrationen legen Steuer-Entitäten erst an, wenn in ihren Optionen der **Schreibzugriff** eingeschaltet
  ist (siehe jeweils „Voraussetzung“).
- Zuerst den Modus setzen, dann die Werte – manche Speicher nehmen Werte nur im passenden Modus an.
- Jede Betriebsart mit **Jetzt ausführen** testen und in der App des Speichers prüfen; zum Schluss Normalbetrieb.
- Gibt es doppelte Entitäten, die richtige nehmen: die andere ist rot markiert („unavailable“).
- ENLEO-Energy sendet bei Halten und Laden alle 5 Minuten nur das erneut, was der Speicher zurückgestellt hat –
  Einstellungen, die der Speicher dauerhaft speichert, werden also nicht ständig neu geschrieben.

Die folgenden Beispiele stammen aus den Quelltexten und Anleitungen der Integrationen (Stand Oktober 2026). Mit
einem echten Speicher geprüft ist bisher nur die sonnenBatterie; die anderen sind Vorschläge, die vor dem
automatischen Betrieb mit „Jetzt ausführen“ und im Probebetrieb geprüft werden sollten.

#### sonnenBatterie (Integration „sonnenbatterie“ von weltmeyer) – geprüft

Voraussetzung: In der sonnenBatterie ist der Schreibzugriff der JSON-API eingeschaltet. Erzwungenes Laden wirkt
nur im Modus **manual** – im Modus automatic übernimmt die eigene Regelung nach etwa 30 Sekunden wieder.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Reset charge/discharge“ → Drücken · „Operating mode“ → `automatic` · „Set battery reserve (%)“ → fester Wert (üblicher Wert, z. B. 0) |
| Akku halten | „Reset charge/discharge“ → Drücken · „Operating mode“ → `automatic` · „Set battery reserve (%)“ → aktueller Ladestand |
| Aus dem Netz laden | „Operating mode“ → `manual` · „Force charge (W)“ → Ladeleistung |

#### Fronius GEN24 / Symo GEN24 mit Speicher, z. B. BYD (Integration „fronius_modbus“ von redpomodoro)

Voraussetzung: Modbus TCP im Wechselrichter freigegeben; zeitgesteuertes Laden in der Fronius-Weboberfläche
ausschalten. Laut Anleitung ist Netzladen hardwareseitig auf etwa die Hälfte der Ladeleistung begrenzt.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Storage Control Mode“ → `Auto` |
| Akku halten | „Storage Control Mode“ → `Block Discharging` |
| Aus dem Netz laden | „Storage Control Mode“ → `Charge from Grid` · „Grid charge power“ → Ladeleistung (erst den Modus, dann die Leistung – der Wert wird beim Moduswechsel auf 0 gesetzt) |

„Minimum reserve“ nicht zum Halten verwenden: Fällt der Ladestand darunter, lädt der Speicher aus dem Netz nach.

#### SolarEdge mit Speicher (Integration „SolarEdge Modbus Multi“)

Voraussetzung: In den Optionen der Integration „Storage Control“ einschalten (sonst gibt es die Entitäten nicht).

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Storage Control Mode“ → `Maximize Self Consumption` |
| Akku halten | „Storage Control Mode“ → `Remote Control` · „Storage Command Timeout“ → fester Wert, z. B. 3600 · „Storage Command Mode“ → `Charge from Solar Power` |
| Aus dem Netz laden | „AC Charge Policy“ → `Always Allowed` · „Storage Control Mode“ → `Remote Control` · „Storage Command Timeout“ → fester Wert, z. B. 3600 · „Storage Command Mode“ → `Charge from Solar Power and Grid` · „Storage Charge Limit“ → Ladeleistung |

Nach Ablauf des Timeouts fällt der Speicher auf den „Storage Default Mode“ zurück – deshalb den Timeout länger als
5 Minuten wählen.

#### SolaX Gen4/Gen5 (Integration „SolaX Inverter Modbus“ von wills106)

Diese Werte sind für häufiges Schreiben gedacht (sie landen nicht im dauerhaften Speicher). **Nicht** „Charger Use
Mode“ / „Manual Mode Select“ verwenden: Die werden dauerhaft gespeichert und sollen nicht oft geändert werden.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Remotecontrol Power Control (mode 1)“ → `Disabled` · „Remotecontrol Trigger (mode 1-7)“ → Drücken |
| Akku halten | „Remotecontrol Power Control (mode 1)“ → `Enabled No Discharge` · „Remotecontrol Autorepeat Duration (mode 1-9)“ → fester Wert, z. B. 3600 · „Remotecontrol Trigger (mode 1-7)“ → Drücken |
| Aus dem Netz laden | „Remotecontrol Power Control (mode 1)“ → `Enabled Grid Control` · „Remotecontrol Active Power (mode 1)“ → Ladeleistung · „Remotecontrol Import Limit (mode 1-9)“ → fester Wert über der Ladeleistung · „Remotecontrol Autorepeat Duration (mode 1-9)“ → fester Wert, z. B. 3600 · „Remotecontrol Trigger (mode 1-7)“ → Drücken |

Hinweis: Der Trigger-Knopf wird bei der Wiederholung alle 5 Minuten nicht erneut gedrückt; die Autorepeat-Dauer hält
die Vorgabe. Die Anleitung der Integration gilt ausdrücklich für Gen4-Hybride.

#### Huawei LUNA2000 (Integration „Huawei Solar“ von wlcrs)

Voraussetzung: Beim Einrichten „Elevate permissions“ ankreuzen.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Working Mode“ → `Maximise self consumption` · „Maximum discharging power“ → fester Wert (die volle Entladeleistung) · Skript „ENLEO Normal“ → Ausführen |
| Akku halten | „Working Mode“ → `Maximise self consumption` · „Maximum discharging power“ → fester Wert 0 · Skript „ENLEO Normal“ → Ausführen |
| Aus dem Netz laden | Skript „ENLEO Laden“ → Ausführen |

Das erzwungene Laden gibt es in dieser Integration nur als Dienst. Dafür in Home Assistant zwei Skripte anlegen:
„ENLEO Laden“ ruft `huawei_solar.forcible_charge_soc` mit Ziel-Ladestand und Ladeleistung auf, „ENLEO Normal“ ruft
`huawei_solar.stop_forcible_charge` auf und beendet so ein laufendes Laden. Die übrigen Einstellungen schreibt
der Wechselrichter dauerhaft; ENLEO-Energy sendet sie nur, wenn sie abweichen.

#### Sungrow SH (Modbus-Vorlage „Sungrow SHx Inverter Modbus“ von mkaiser)

Die Steuer-Entitäten stammen aus der YAML-Vorlage `modbus_sungrow.yaml` (Auswahl- und Zahl-Entitäten).

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „EMS mode“ → `Self-consumption mode (default)` · „Battery forced charge discharge“ → `Stop (default)` · „Battery max discharge power“ → fester Wert (volle Entladeleistung) |
| Akku halten | „EMS mode“ → `Self-consumption mode (default)` · „Battery forced charge discharge“ → `Stop (default)` · „Battery max discharge power“ → fester Wert 10 (der kleinste Wert) |
| Aus dem Netz laden | „EMS mode“ → `Forced mode` · „Battery forced charge discharge“ → `Forced charge` · „Battery forced charge discharge power“ → Ladeleistung |

#### SENEC.Home V2/V3 (Integration „SENEC.Home“ von marq24, lokale Verbindung)

Nur mit der lokalen Verbindung gibt es einen Schalter zum Laden; über die Web-API und bei V4/P4 nicht.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Akku Volladung“ (Load Battery) → Ausschalten |
| Akku halten | „Akku Volladung“ → Ausschalten (beendet das Laden; Halten im eigentlichen Sinn gibt es hier nicht) |
| Aus dem Netz laden | „Akku Volladung“ → Einschalten |

Leistung und Ziel-Ladestand der Volladung bestimmt der Speicher selbst.

#### E3/DC (Integration „E3DC Remote Storage Control“ von torbennehmer)

Die Integration steuert den Speicher nur über den Dienst `e3dc_rscp.set_power_mode`. Dafür in Home Assistant drei
Skripte anlegen (Einstellungen › Automationen & Szenen › Skripte), jeweils mit dieser Aktion und dem Gerät:

| Skript | `power_mode` | `power_value` |
|---|---|---|
| ENLEO Normal | `0` (Normalbetrieb) | – |
| ENLEO Halten | `3` (lädt, entlädt nicht) | höchste Ladeleistung in W |
| ENLEO Laden | `4` (lädt aus dem Netz) | Ladeleistung in W |

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | Skript „ENLEO Normal“ → Ausführen |
| Akku halten | Skript „ENLEO Halten“ → Ausführen |
| Aus dem Netz laden | Skript „ENLEO Laden“ → Ausführen |

Die Integration wiederholt den Befehl alle 10 Sekunden. Nach einem Neustart von Home Assistant regelt der Speicher
wieder selbst, bis ENLEO-Energy die nächste Betriebsart schaltet.

#### GoodWe ET/EH/BT (Integration „GoodWe“ von Home Assistant)

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Inverter operation mode“ → `General mode` |
| Aus dem Netz laden | „Inverter operation mode“ → `Eco charge mode` |
| Akku halten | „Inverter operation mode“ → `General mode`. Das beendet das Laden; Halten im eigentlichen Sinn gibt es in der Integration von Home Assistant nicht (nur „Depth of discharge (on-grid)“; dafür müsste ENLEO-Energy „100 % minus Ladestand“ senden können). |

Leistung und Zielladestand des Eco-Lademodus lassen sich in dieser Integration nicht einstellen.

#### Tesla Powerwall (Integration „Tesla Fleet“ bzw. „Teslemetry“)

Voraussetzung: Zugriff mit der Berechtigung für Energiebefehle. Befehle laufen über die Tesla-Cloud und wirken
mit etwas Verzögerung.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Operation mode“ → `Self-consumption` · „Backup reserve“ → fester Wert (üblicher Wert, z. B. 20) |
| Akku halten | „Allow charging from grid“ → Ausschalten · „Operation mode“ → `Self-consumption` · „Backup reserve“ → aktueller Ladestand |
| Aus dem Netz laden | „Allow charging from grid“ → Einschalten · „Backup reserve“ → fester Wert 100 |

Die Ladeleistung bestimmt die Powerwall selbst. Wenn dauerhaft nicht aus dem Netz geladen werden soll, in
Normalbetrieb und Halten zusätzlich „Allow charging from grid“ → Ausschalten.

#### Victron mit ESS (Integration „Victron GX modbusTCP“ von sfstar)

Voraussetzung: In den Optionen der Integration die erweiterten Schreib-Optionen einschalten; im GX-Gerät Modbus TCP
aktivieren. Ungeprüft – Victron bietet viele Wege, hier der einfachste:

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „settings ess mode“ → `SELF_CONSUMPTION_WITH_BATTERY_LIFE` (oder `SELF_CONSUMPTION`) · „settings ess acpowersetpoint“ → fester Wert (üblicher Netz-Sollwert, z. B. 0) |
| Akku halten | „settings ess maxdischargepower“ → fester Wert 0 – in Normalbetrieb wieder auf den üblichen Wert setzen |
| Aus dem Netz laden | „settings ess mode“ → `KEEP_CHARGED` (lädt bis voll) **oder** „settings ess acpowersetpoint“ → Ladeleistung (positiver Sollwert = Bezug aus dem Netz) |

#### SMA Sunny Tripower Smart Energy / Sunny Boy Storage (Integration „Opti Akku“ von Optic00)

Die SMA-Integration von Home Assistant liest nur Werte; „SMA Devices Plus“ schreibt nur über einen Dienst und nicht
für den Akku. Entitäten zum Steuern bringt die Integration **„Opti Akku“** (HACS) mit, die den Akku über Modbus
steuert (laut Anleitung für SMA STP x.0-3SE-40, Home Assistant ab 2026.9.1).

Voraussetzungen: In Opti Akku „Schreibzugriffe freigeben“ einschalten und „Strategie berechnen“ **ausschalten** –
sonst planen zwei Programme gleichzeitig. Die prognosebasierte Akkusteuerung des SMA Home Managers bzw. im Sunny
Portal ausschalten, sonst überschreibt sie die Vorgaben etwa alle 4 Minuten. Opti Akku erneuert seine Vorgaben
selbst (etwa alle 2 Minuten). Ungeprüft – bitte im Probebetrieb kontrollieren.

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Betriebsart“ → `Akku Automatisch` |
| Akku halten | „Betriebsart“ → `Akku nur Laden` (lädt aus PV, entlädt nicht) |
| Aus dem Netz laden | „Betriebsart“ → `Akku Netzladen` |

Die Ladeleistung beim Netzladen legt Opti Akku fest. Wer SMA direkt über die Modbus-Integration von Home Assistant
steuert: Die Register für die Vorgaben (z. B. 40149/40151) lassen sich nur schreiben, nicht lesen – Entitäten
dafür zeigen nicht den wirklichen Zustand, und ENLEO-Energy kann nicht prüfen, ob der Speicher eine Vorgabe
zurückgesetzt hat.

#### Deye Hybrid (SUN-…-SG0xLP1, SG04LP3, SG01HP3; Integration „Solarman“ von davidrapan)

Deye lädt aus dem Netz und begrenzt die Entladung über seine sechs **Zeitprogramme** („Time of Use“): In jedem
Programm steht ein Ladestand („Program N SOC“), unter den der Akku nicht entladen wird, und ob er bis dahin aus dem
Netz geladen wird („Program N Charging“). ENLEO-Energy setzt deshalb alle sechs Programme gleich.

Einmalig einrichten (in der Deye-App oder über die Entitäten): „Time of Use“ → `Week`, die sechs „Program N Time“
über den Tag verteilt (z. B. 00:00, 04:00, 08:00, 12:00, 16:00, 20:00), „Program N Power“ auf die gewünschte
Ladeleistung, „Battery Grid Charging“ → Einschalten. Ungeprüft – bitte im Probebetrieb kontrollieren.

| Betriebsart | Aktionen (je für Program 1 bis 6) |
|---|---|
| Normalbetrieb | „Program N Charging“ → `Disabled` · „Program N SOC“ → fester Wert (übliche Untergrenze, z. B. 15) |
| Akku halten | „Program N Charging“ → `Disabled` · „Program N SOC“ → aktueller Ladestand |
| Aus dem Netz laden | „Program N Charging“ → `Grid` · „Program N SOC“ → fester Wert 100 |

Das sind 12 Aktionen je Betriebsart (möglich sind bis zu 16). Einfacher, aber von der Integration nicht beschrieben:
Halten mit „Battery Max Discharging Current“ → fester Wert 0 (in Normalbetrieb wieder auf den üblichen Wert).

#### Anker SOLIX Solarbank (Balkonspeicher; Integration „Anker Solix“ von thomluther)

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Benutzermodus“ → `smartmeter`, „Aktiviere Notstrom SoC“ → Ausschalten, „Notladeplan“ → Ausschalten |
| Akku halten | „Benutzermodus“ → `smartmeter`, „Notstrom SoC“ → aktueller Ladestand, „Aktiviere Notstrom SoC“ → Einschalten |
| Aus dem Netz laden | „Notstrom SoC“ → 100, „Aktiviere Notstrom SoC“ → Einschalten, „Notladeplan“ → Einschalten |

Die Integration braucht den Steuerzugriff; Laden aus dem Netz geht nur mit AC-Anschluss (Solarbank 2 AC, Solarbank 3).
Diese Vorlage ist aus den Quelltexten der Integration abgeleitet und noch nicht an einer Anlage erprobt – bitte nach
dem ersten Schalten in der Anker-App prüfen.

#### Zendure SolarFlow (Balkonspeicher; Integration „Zendure Home Assistant“)

| Betriebsart | Aktionen |
|---|---|
| Normalbetrieb | „Betriebsmodus“ → `smart` (Smarte Leistungsregelung) |
| Akku halten | „Betriebsmodus“ → `smart_charging` (Smartes nur Laden) |
| Aus dem Netz laden | „Betriebsmodus“ → `manual`, „AC-Betriebsmodus“ → `input`, „AC-Eingangsgrenze“ → Ladeleistung |

HEMS in der Zendure-App ausschalten. Laden aus dem Netz nur bei Modellen mit AC-Eingang. Auch diese Vorlage ist aus den
Quelltexten abgeleitet und noch nicht an einer Anlage erprobt.

#### BYD Battery-Box

Eine BYD Battery-Box wird nicht selbst gesteuert, sondern über den Wechselrichter, an dem sie hängt – z. B. Fronius
(siehe oben), Kostal, SMA oder GoodWe. Die Integration für die Battery-Box (redpomodoro) liest nur Werte. Die
Aktionen kommen also von der Integration des Wechselrichters.


## Datensicherung und Umzug

Unter Einstellungen › **System** lässt sich der gesamte Bestand einer Installation als eine Datei
exportieren und in einer anderen Installation wieder importieren:

- **Daten exportieren** lädt eine ZIP-Datei herunter. Sie enthält die Datenbank (Messwerte, Prognosen aller Quellen,
  Preise, festgehaltene Empfehlungen und damit alles, woraus gelernt wird) und sämtliche Einstellungen.
- **Daten importieren** ersetzt alle Daten und Einstellungen der Installation durch den Inhalt einer solchen Datei.
  Sie wird vorher geprüft; ist sie beschädigt oder keine Datensicherung, bleibt alles unverändert. Danach startet die
  Berechnung neu.

Die Datei enthält den Standort, stündliche Verbrauchs- und Erzeugungswerte und – falls eingetragen – den
Solcast-Schlüssel. Sie gehört nicht in fremde Hände. Der Diagnose-Export (Seite Systemprüfung) ist etwas anderes: Er
enthält keine Schlüssel und lässt sich nicht importieren.

Eine Datensicherung aus der Vorgängerversion lässt sich ebenfalls importieren – so zieht eine bestehende
Installation mit allen Daten um.
