# Changelog — Soalex Add-on

Dieses Changelog betrifft nur das HA-Add-on-Artefakt (Container + Manifest).
Repo-weites Changelog: `/CHANGELOG.md`.

## 0.1.191 — 2026-12-04

Headline: **„Günstig laden“ plant jetzt jeden Akku für sich, läuft auch ohne Solaranlage und liest mehr Preisquellen, eine neue Seite „Auswertung“ zeigt dir, was es bringt, und die Startseite sagt ehrlich, wenn ein Akku nichts abgibt.** Dazu kommen „Günstig“ für Geräte, die Soalex ein- und ausschaltet, ein Funktionstest mit einer klaren Aussage und Fixes für die Fälle, die ihr seit 0.1.190 über „Feedback geben“ geschickt habt: ein Solakon, der jeden Befehl sofort beendet, ein Zendure-Stopp, der nicht ankam, eine go-e, die dein Auto nicht als angesteckt erkannte, und Marstek-Obergrenzen, die die Einrichtung als Stellwert vorschlug.

**Bitte nach dem Update prüfen:** Hast du bei allen Akkus „Keine eigenen Module an diesem Gerät“ angehakt und nirgends eine Solar-Prognose eingetragen, rechnet „Günstig laden“ ab jetzt ohne Sonne. Hast du doch eine Solaranlage, die Soalex nicht kennt, trag ihre Prognose unter Einstellungen → Anlage ein, sonst lädt Soalex mehr aus dem Netz als nötig. Und: „Konfiguration zurücksetzen“ löscht jetzt wirklich alles, auch Verbraucher, Preisquelle und Bilanz.

**Ehrlicher Hinweis:** Das Planen je Akku und „Günstig“ für Schalt-Geräte liefen vor diesem Release nur wenige Tage in der Alpha, geprüft vor allem an unserer eigenen Anlage mit drei Akkus. Schau in den ersten Nächten in die Karte „Günstig laden“ und auf die neue Seite „Auswertung“; passt etwas nicht, schick uns über „Feedback geben“ dein Diagnose-Paket.

### Neu

- **Neue Seite „Auswertung“: Du siehst, was „Günstig laden“ und dein Akku bringen — im Verlauf der letzten Stunden, im Rückblick über Tage und Monate und im Tagesprofil deines Hauses.** Oben wählst du zwischen „Verlauf“, „Rückblick“ und „Dein Haus“; dein Browser merkt sich die Wahl. „Verlauf“ zeigt für 24 oder 48 Stunden zuerst, was gerade gilt, dann drei Zahlen (aus dem Netz geladen, vom Akku ins Haus, Hausverbrauch — mit Durchschnittspreisen, ohne Euro-Summe) und ein Bild mit Strompreis, Energie und Ladestand; Ladezeiten sind hinterlegt, rechts der Trennlinie steht blasser der Plan (höchstens 24 Stunden). „Rückblick“ zeigt, was dein Akku im Winter seit dem 1. Oktober (sonst in den letzten 12 Monaten) und je Monat gebracht hat, daneben, was „Günstig laden“ dazu beigetragen hat; die letzten 30 Tage als Leiste mit einem Zeichen je Ladetag (gelohnt, nicht gelohnt, ohne Ergebnis) und dem Grund des Tages in einem Satz; wie gut dein Akku im Ladefenster mitmacht; und unter „Dein Tarif“, was dein Strom aus dem Netz im Schnitt gekostet hat. „Dein Haus“ zeigt deinen gelernten Verbrauch an Werktagen, Samstagen und Sonntagen neben den Preisen der letzten vier Wochen, mit den teuersten und den günstigsten drei Stunden. In allen drei Bildern liest du Werte auf dieselbe Art ab: antippen, mit dem Finger durchs Bild ziehen oder „früher“ / „später“. Zeiten ohne Messung bleiben leer. Du findest die Auswertung in der Fußleiste der Startseite, unter „Heute“ mit „Auswertung ansehen“, in den Einstellungen und in der Karte „Günstig laden“ unter Einstellungen → Verhalten; „Zurück“ bringt dich dorthin, woher du gekommen bist. <!-- ohne-doku: die Doku-Seite /funktionen/guenstig-laden/ beschreibt die Auswertung noch nicht (Website-Update „So liest du das Bild“, offen für den Orchestrator) -->
- **Geräte, die Soalex ein- und ausschaltet, können jetzt auch in den günstigsten Stunden des Tages laufen.** Tipp auf der Startseite auf dein Klima-Gerät oder deinen Heizstab, wähl „Günstig“ und trag unter „Stunden am Tag“ ein, wie viele Stunden es am Tag laufen soll (1 bis 12). Soalex schaltet es dann in den günstigsten vollen Stunden ein, mit Sonne läuft es wie bisher zusätzlich; Stunden mit Sonne zählen mit. Unter den Tasten steht, wann Soalex es heute einschaltet, darunter, wie lange es heute schon gelaufen ist, und im Zeitstreifen sind die geplanten Stunden umrandet. Solange das Gerät Netzstrom zieht, entlädt Soalex deinen Akku nicht. Die Auswahl erscheint, sobald ein Strompreis eingerichtet ist und Soalex ihn lesen kann; Geräte der Art „Läuft ein Programm“ (zum Beispiel eine Waschmaschine) bekommen sie nicht. <!-- ohne-doku: die Seite /funktionen/wallbox-und-geraete/ beschreibt „Günstig“ bisher nur für stellbare Geräte (Website-Update, offen für den Orchestrator) -->

### Verbessert

- Das Diagnose-Paket zeigt jetzt, wie sich der Plan von „Günstig laden“ über den Tag geändert hat und was dein Akku dabei wirklich geladen hat. Es verlässt dein Home Assistant nur, wenn du es sendest. → [Diagnose an Alex senden](https://soalex.de/funktionen/diagnose-senden/)
- **Soalex merkt sich jetzt je Viertelstunde, wie viel Sonne an jedem deiner Geräte gemessen wurde** (am Solar-Eingang deines Akkus bzw. an der Abgabe deines Wechselrichters) — die Grundlage für die Auswertung und den Vergleich mit deiner Solar-Prognose. Die Werte bleiben in deinem Home Assistant und reisen nur im Diagnose-Paket mit, wenn du es sendest. Sichtbar ändert sich dadurch noch nichts, und die Steuerung liest sie nicht. <!-- ohne-doku: rein intern, keine sichtbare Änderung -->

- **„Günstig laden“ läuft jetzt auch ohne Solaranlage.** Ist bei allen deinen Akkus (und Wechselrichtern) „Keine eigenen Module an diesem Gerät“ angehakt und nirgends eine Solar-Prognose, ein Solar-Eingang oder eine „Dach-PV ohne Soalex“ eingetragen, rechnet Soalex mit 0 kWh Sonne und plant das Laden nur nach Preis und Verbrauch, über alle bekannten Preise (höchstens 48 Stunden). Bisher blieb „Günstig laden“ dann mit „Prognose fehlt“ stehen. Der Haken heißt jetzt „Keine Solaranlage eingetragen — Soalex rechnet ohne Sonne.“ **Das gilt sofort auch für bestehende Einrichtungen:** Hast du doch eine Solaranlage, die Soalex nicht kennt, trag ihre Prognose unter Einstellungen → Anlage ein — sonst rechnet Soalex ohne Sonne und lädt mehr aus dem Netz als nötig. → [Ohne Solaranlage](https://soalex.de/funktionen/guenstig-laden/#ohne-solaranlage)
- **Ist dein Akku leer und keine Solaranlage eingetragen, steht auf der Startseite „Akku ist leer — Soalex entlädt ihn nicht weiter“ statt „… wartet auf Sonne“** (mit mehreren Akkus „Deine Akkus sind leer — Soalex entlädt sie nicht weiter“). Ist eine Preisquelle gewählt und „Günstig laden“ aus, sagt die Zeile darunter „„Günstig laden“ ist aus.“; fehlt „Günstig laden“ noch etwas, nennt sie den ersten offenen Haken. Mit Solaranlage bleibt der Satz wie bisher. → [Akku leer](https://soalex.de/hilfe/status/#akku-leer)
- **Gibt ein Akku nichts ab, obwohl Soalex es verlangt, sagt die Startseite das jetzt mit einem Satz, der stehen bleibt:** „Dein Akku gibt gerade nichts ab — Soalex versucht es weiter.“ Läuft gerade eine Wartezeit, nennt der Satz, ab wann Soalex es wieder versucht („… ab 14:35 wieder, sobald dein Haus Strom braucht.“); nach 15 Minuten sagt er, was du tun kannst („… schau in der Hersteller-App nach dem Modus.“). Darunter steht „Angefordert 800 W · gemessen 0 W · seit 14:05“. Bisher wechselte die Karte zwischen drei Sätzen, und „Soalex schickt den Befehl erneut“ oder „antwortet gerade nicht“ nannten die falsche Ursache. Liefert ein anderer Akku, bleibt die Karte bei ihrem Satz, und die Zeile darunter sagt, welcher Akku nichts abgibt. Hat dein Akku im Funktionstest beim Entladen nichts abgegeben, steht in seiner Zeile „Beim Test hat das Entladen nicht geklappt — Soalex versucht es, sobald dein Haus Strom braucht.“, bis er einmal liefert. <!-- ohne-doku: die Doku-Seite zu den Sätzen der Startseite und zum Status oben ist noch nicht geschrieben (Website-Update, offen für den Orchestrator) -->
- **Der Status oben hat jetzt drei Stufen:** „Läuft seit …“ (alles in Ordnung, auch bei leerem Akku), „Läuft · eingeschränkt“ in Gelb (ein Akku liefert nicht, du musst nichts tun) und „Läuft · braucht dich“ (du kannst etwas tun). Bisher blieb der Status grün, während kein Akku lieferte. <!-- ohne-doku: siehe Zeile davor, Website-Update offen -->
- **Hört dein Akku von selbst auf zu entladen, bevor deine Untergrenze erreicht ist, sagt die Startseite das jetzt und bietet einen Knopf, der die Untergrenze passend stellt.** In der Zeile des Akkus steht dann zum Beispiel „Dein Akku hört bei etwa 12 % von selbst auf — tiefer lässt ihn das Gerät nicht.“ (liegt der Wert mehr als 5 Prozentpunkte über deiner Untergrenze: „Dein Akku hat bei etwa 35 % aufgehört zu entladen. Stellt das Gerät dort selbst ab?“), darunter der Knopf „Untergrenze auf 13 % stellen“ und „Willst du tiefer entladen, prüf die Einstellung in der Hersteller-App.“ Soalex erkennt das, wenn dein Akku mindestens 5 Minuten geliefert und danach mindestens 3 Minuten nichts mehr abgegeben hat, höchstens 30 Prozentpunkte über deiner Untergrenze. Soalex lernt dabei nichts und sperrt nichts — der Knopf ist ein Angebot, der Status oben zeigt „eingeschränkt“. Unter Einstellungen → Verhalten steht derselbe Satz. <!-- ohne-doku: die Doku-Seite zu den Sätzen der Startseite ist noch nicht geschrieben (Website-Update, offen für den Orchestrator, wie bei 5.43) -->
- **Die Startseite sagt jetzt zuerst in einem Satz, was los ist; die Kurve steht darunter.** Bei mehreren Akkus gibt es nur noch eine Ladestand-Zahl: „zusammen … %“ über dem großen Akku, nach Größe gewichtet. Die große Karte nennt keinen eigenen Durchschnitt mehr, und wartet ein Gerät auf den Akku, nennt seine Zeile den Akku beim Namen („Akku „Anker“ steht bei 5 %. Geräte sind ab 70 % freigegeben.“). Gibt es heute erst ein, zwei Werte (kurz nach Mitternacht, erste Stunde), steht statt eines einzelnen Punkts „Der Verlauf von heute beginnt gerade.“ → [Der Tag auf der Startseite](https://soalex.de/hilfe/status/#tagesbuehne)
- **Direkt nach der Einrichtung steht nur noch eine Meldung mit dem Start-Knopf:** „Alles eingerichtet. Soalex regelt erst, wenn du startest.“ „Heute“ und „Zuletzt“ erscheinen erst nach dem ersten Start. Bisher standen dort zwei Fertig-Meldungen, „Zuletzt: Pausiert“ und die Bilanz einer gelöschten Einrichtung. <!-- ohne-doku: die Doku-Seite zur Startseite beschreibt den leeren Zustand noch nicht (Website-Update, offen für den Orchestrator) -->
- **Die Karte „… wartet auf die Prüfung“ erscheint nur noch, wenn die Prüfung jetzt geht.** Ist dein Akku zum Beispiel zu leer zum Testen, steht der Punkt nur unter Einstellungen → Anlage, mit „Soalex prüft es später im Betrieb selbst — du musst nichts tun.“ → [Später noch einmal testen](https://soalex.de/funktionen/funktionstest/#spaeter)
- **Der Funktionstest sagt sein Ergebnis jetzt in einem Satz,** z. B. „Soalex kann deinen Akku steuern.“ oder „Soalex kann deinen Akku laden. Entladen prüft Soalex, sobald dein Akku voller ist.“ Darunter steht, wie viele Punkte Soalex im Betrieb selbst prüft („2 Punkte prüft Soalex im Betrieb selbst — du musst nichts tun.“). Die Einzelpunkte, die Messwerte und die Namen deiner Geräte in Home Assistant stehen unter „Einzelheiten“ zum Aufklappen; nur ein Punkt, bei dem du etwas tun kannst, steht darüber. Bisher stand oben „1 bestätigt · 5 offen“, auch wenn dein Akku gerade geladen hatte. Hat dein Akku beim Test den Befehl angenommen, aber nichts abgegeben, heißt der Punkt „Entladen hat beim Test nicht geklappt“ statt „noch offen“, und über dem Knopf steht, was danach passiert. Der Akku-Sensor-Punkt und die Messwerte darunter widersprechen sich nicht mehr. <!-- ohne-doku: die Seite /funktionen/funktionstest/ zeigt noch die alte Zählerzeile „5 bestätigt · 1 offen“ samt Szene (Website-Update, offen für den Orchestrator) -->
- **Das Testergebnis bleibt stehen, wenn du die Seite verlässt.** Öffnest du den Funktionstest eines Geräts wieder, siehst du das letzte Ergebnis mit „In Betrieb nehmen“ bzw. „Weiter“ — auch nach einem Neustart von Soalex, solange du an der Zuordnung nichts geändert hast. Ob „In Betrieb nehmen“ angeboten wird, prüft Soalex dabei jedes Mal neu. <!-- ohne-doku: siehe Zeile davor, Website-Update offen -->
- **Ist eine Voraussetzung deines Geräts nachweislich nicht erfüllt, steht sie jetzt direkt über dem Start-Knopf des Funktionstests** („Bevor du testest: …“). Der Test bleibt trotzdem frei. Der Haken „Nur Laden testen“ lässt sich auf dem Telefon an der ganzen Zeile antippen. <!-- ohne-doku: siehe Zeile davor, Website-Update offen -->
- **Einrichtung: Soalex zeigt die wahrscheinlichsten Zähler zuerst, und die Geräte-Liste hat eine Suche.** Unter „Zähler wählen“ stehen oben bis zu drei Einträge „Wahrscheinlich dein Zähler“, die volle Liste mit Suche kommt mit „Alle anzeigen“. Bevor du etwas gewählt hast, steht dort kein rotes ✗ mehr, sondern „Wähl deinen Zähler — er zeigt, was dein Haus bezieht oder einspeist.“ In der Geräte-Liste suchst du nach Gerätename, Hersteller oder dem Namen eines Werts; „Im Haus, nicht steuerbar“ ist zugeklappt. Findet die Suche nichts, bleibt „Manuell einrichten“ darunter erreichbar. → [Dein Zähler](https://soalex.de/anleitung/einrichtung/#zaehler)
- **Fehlt beim Abschluss noch eine Ladestand-Grenze, springt Soalex zu dem Feld.** Das gilt für „Setup abschließen“ und für „In Betrieb nehmen“: Der Satz nennt das Feld (und bei mehreren Geräten das Gerät), und wartet die Nachfrage „unter 10 %“ noch auf dich, steht sie dort mit „Abbrechen / Trotzdem speichern“. Bisher stand nur „prüf die Felder oben“, und die Warnung lag weit oben auf der Seite. → [Ladestand-Grenzen](https://soalex.de/anleitung/einrichtung/#dein-setup)
- **Die letzte Seite der Einrichtung heißt jetzt „Fast fertig“ statt ein zweites Mal „Bevor es losgeht“.** Auf der ersten Seite steht „Weiter“ von Anfang an da, gesperrt, mit „Setz den Haken, dann geht es weiter.“ Auf „Fast fertig“ stehen „braucht eine Solar-Prognose …“ und „braucht die Strompreise …“ nur noch, wenn das laut Soalex wirklich noch fehlt. <!-- ohne-doku: die Seite /anleitung/einrichtung/ nennt die letzte Seite noch „Bevor es losgeht“ (Website-Update, offen für den Orchestrator) -->
- **Unter Einstellungen → Verhalten steht jetzt bei jedem Zähler, wie oft er meldet:** „Dein Zähler meldet meist alle 2 s. Soalex passt frühestens alle 12 s an.“ Bisher kam der Satz nur bei Zählern, die seltener als alle 30 s melden. Er erscheint, sobald beide Zahlen gemessen sind. → [Der Netzzähler](https://soalex.de/anleitung/akkus/#zaehler)
- **„Soalex hat … kWh gesteuert“ zählt jetzt, was dein Akku wirklich geliefert und geladen hat.** Gezählt wird die Messung deines Akku-Sensors, höchstens so viel, wie Soalex angefordert hat, und nur, solange Soalex regelt (nicht in einer Pause, während eines Tests oder wenn eine andere Steuerung gegenhält). Gibt dein Akku nichts ab, wächst die Zahl nicht mehr. Der Euro-Betrag zählt nur Strom, bei dem der Ladestand deines Akkus auch wirklich sinkt; er wächst deshalb in kleinen Schritten. Fehlt ein Messwert vom Akku, rechnet Soalex mit der Anforderung, und es steht „etwa … — geschätzt, ohne Messwert vom Akku“ dabei. Ist dein Akku gerade nicht erreichbar, zählt Soalex für diese Zeit nichts. <!-- ohne-doku: die Doku beschreibt die Tageszahl der Startseite noch nicht (Website-Update, offen für den Orchestrator) -->
- **„Günstig laden“ liest jetzt auch die Preise aus Tibber Prices (HACS), aus dem Octopus-Zeitplan und aus Preis-Sensoren mit einer Liste aus Uhrzeit und Preis.** Bisher sah Soalex bei diesen Quellen nur den Preis von jetzt. Ist „Günstig laden“ schon eingeschaltet und deine Preisquelle wird jetzt lesbar, plant Soalex ab sofort damit. Weicht der Preis deiner Quelle heute auffällig von deinem Bezugspreis ab, sagt die Karte das mit beiden Zahlen, z. B. „Soalex liest aus deiner Preisquelle heute im Mittel 14,2 ct/kWh, dein Bezugspreis ist 32,0 ct/kWh. Fehlen da Steuern und Netzentgelte?“ Liegt am selben Gerät ein Gesamtpreis mit Steuern und Netzentgelten (z. B. neben dem Börsenpreis), steht darunter der Knopf „Auf „…“ umstellen“; er stellt deinen Aufschlag dabei auf 0. Soalex stellt nie von selbst um. → [Was du brauchst](https://soalex.de/funktionen/guenstig-laden/#was-du-brauchst)
- **„Günstig laden“ geht jetzt auch mit eingetragenem Haus-Akku:** Soalex lädt nur, solange dein Haus-Akku keinen Strom abgibt — sonst würde er deinen Akku laden. Hast du den Schalter schon an, lädt Soalex ab jetzt nachts aus dem Netz, wenn es sich lohnt. „Akku für teure Stunden aufheben“ bleibt mit Haus-Akku aus. → [Was du brauchst](https://soalex.de/funktionen/guenstig-laden/#was-du-brauchst)
- **„Konfiguration zurücksetzen“ löscht jetzt wirklich alles:** Geräte, Verbraucher, Preisquelle, Verlauf und Bilanz. „Günstig laden“ und „Sonne übrig“ gehen aus, danach beginnt die Einrichtung von vorn. Bisher blieben Verbraucher, Preisquelle, „Günstig laden“ und die 30-Tage-Bilanz stehen. Hat Soalex einen Verbraucher eingeschaltet, schaltet es ihn vorher aus; ist er dann noch an, steht „Soalex wartet noch, bis „Klima“ aus ist. Versuch es gleich noch einmal.“, und nichts wird gelöscht — mit „Trotzdem löschen“ geht es trotzdem. <!-- ohne-doku: die Doku beschreibt „Konfiguration zurücksetzen“ auf keiner Seite (Website-Update, offen für den Orchestrator) -->

- **„Sofort“ lädt nach dem Umschalten auf drei Phasen gleich mit voller Leistung.** Bisher begann dein Auto nach der kurzen Pause mit 6 A und kam erst nach ein paar Minuten auf 16 A. Die Pause beim Umschalten (etwa 2 Minuten) bleibt; in der Geräte-Zeile steht dabei „Gleich lädt dein Auto mit 16 A auf drei Phasen.“ Wählst du während des Umschaltens etwas anderes, beginnt dein Auto wie bisher auf der kleinsten Stufe. → [Phasen wechseln](https://soalex.de/funktionen/wallbox-und-geraete/#phasen)
- **Schaltet ein anderes Programm (zum Beispiel evcc oder eine Automation) ein Gerät innerhalb einer Stunde zum zweiten Mal aus, lässt Soalex es bis Mitternacht in Ruhe.** In der Geräte-Zeile steht dann „heute in Ruhe“ und darunter „Ein anderes Programm schaltet Warmwasser — Soalex lässt es heute in Ruhe.“ Bisher holte Soalex das Gerät immer wieder zurück, und am Ende stand „von dir ausgeschaltet“. Beim ersten Ausschalten holt Soalex es wie bisher einmal zurück. Tippst du eine Lade-Wahl an (auch die schon gewählte), schaltest „Macht mit“ aus und wieder an oder startet Soalex neu, versucht es Soalex gleich wieder. <!-- ohne-doku: die Doku beschreibt das Zurückholen nach fremdem Ausschalten noch nicht (Website-Update, offen für den Orchestrator) -->
- **Die Entlade-Sperre unter Anlage sagt jetzt dazu: „Geht auch für eine Wärmepumpe oder einen eigenen Schalter.“** Ist die Sperre an, nennt die Startseite den gewählten Auslöser beim Namen, zum Beispiel „„Wärmepumpe“ läuft — dein Akku gibt gerade keinen Strom ab.“ statt „Wallbox lädt — …“. Die Zeile „Zuletzt“ bleibt wie bisher. → [Regeln für die ganze Anlage](https://soalex.de/anleitung/akkus/#anlage)

- **„Günstig laden“ plant besser:** Soalex lädt jetzt auch vor der Abendspitze ein zweites Mal nach und lädt nachts für die Morgenspitze, wenn es sich rechnet. Der Plan wechselt deutlich seltener, und „Aufheben“ schaltet seltener um. Lohnt sich Laden bis zum Sonnenaufgang nicht, steht dort „Bis Sonnenaufgang lohnt Laden nicht. Nach Mitternacht rechnet Soalex mit den Preisen für morgen neu.“ → [Was Soalex dann tut](https://soalex.de/funktionen/guenstig-laden/#was-soalex-dann-tut)
- **„Günstig laden“ plant jetzt mit der Ladeleistung, die dein Akku wirklich annimmt.** Lässt dein Gerät weniger zu, als du unter Einstellungen → Verhalten als „Maximale Ladeleistung“ eingestellt hast, rechnet der Plan mit dem kleineren Wert. Bisher plante Soalex dann zu viel Ladung in zu kurzer Zeit. → [Was Soalex dann tut](https://soalex.de/funktionen/guenstig-laden/#was-soalex-dann-tut)
- **Passt die eingetragene Größe deines Akkus nicht zu dem, was Soalex misst, steht das jetzt in der Karte „Günstig laden“** — mit beiden Zahlen und dem Knopf „Größe prüfen“. Soalex ändert die Angabe nicht selbst. <!-- ohne-doku: die Doku-Seite /funktionen/guenstig-laden/ beschreibt den Größen-Hinweis noch nicht (Website-Update, offen für den Orchestrator) -->
- **Mit mehreren Akkus plant „Günstig laden“ jetzt jeden Akku für sich.** Ein großer Akku, der bis zur teuren Stunde ohnehin nicht leer wird, versorgt dein Haus weiter, während Soalex einen kleinen für die teure Stunde aufhebt. Geladen wird nur der Akku, bei dem es sich lohnt. Bisher rechnete Soalex alle Akkus wie einen einzigen und hob dann alle zugleich auf. Tun deine Akkus gerade Verschiedenes, steht in der Karte „Günstig laden“ je Akku eine Zeile, z. B. „Klein lädt jetzt.“ oder „Groß wird bis 16:45 Uhr aufgehoben.“, und der Satz zum Aufheben nennt die aufgehobenen Akkus beim Namen. Die Startseite sagt „Soalex hebt deine Akkus … auf“ nur, wenn alle aufgehoben werden. Mit einem Akku ändert sich nichts. <!-- ohne-doku: die Doku-Seite /funktionen/guenstig-laden/ beschreibt das Planen und Aufheben je Akku noch nicht (Website-Update, offen für den Orchestrator) -->

### Behoben

- **Als Preisquelle schlägt Soalex jetzt den Gesamtpreis vor, nicht mehr den Börsenpreis ohne Steuern und Netzentgelte.** Rang-, Quantil-, Mittel-, Höchst-, Tiefst- und Kosten-Sensoren kommen nach hinten, und eine Liste zählt nur noch als Preiskurve, wenn Soalex sie wirklich lesen kann. Eine Preisquelle, die du schon gewählt hast, ändert Soalex nicht. Ist deine Preisquelle ein selbst angelegter Sensor mit festem Preis (z. B. eine Vorlage in Home Assistant), steht nach einem Tag ohne Änderung jetzt „Deine Preisquelle hat einen festen Preis.“ statt „Die Preise deiner Preisquelle sind gerade nicht aktuell.“; bleibt sein Wert erst ein paar Stunden gleich, heißt es „nur der Preis von jetzt“. Steht der Wert eines Sensors aus einer Preis-Integration (z. B. Tibber) länger still, sagt Soalex weiter „nicht aktuell“ — dann liefert meist die Integration nichts Neues. Das gilt auch für einen selbst angelegten Sensor, dessen Name wie der einer Preis-Integration klingt (z. B. mit „tibber“ oder „electricity_price“ darin).
- **Tippst du auf „Sofort“, nennt die Geräte-Zeile den richtigen Grund fürs Umschalten auf drei Phasen.** Bisher stand dort „Seit 5 min sind mehr als … übrig“, obwohl nicht die Sonne, sondern deine Wahl den Wechsel ausgelöst hat. Jetzt steht „Du hast „Sofort“ gewählt, dafür lädt dein Auto auf drei Phasen.“, bei „Günstig“ entsprechend „Jetzt ist eine günstige Zeit“. Der nächste Satz sagt, wie es weitergeht (bei „Günstig“ „Gleich lädt dein Auto mit 6 A auf drei Phasen weiter, danach mit 16 A.“), und in den letzten Schritten steht der Grund statt einer Watt-Zahl. Lädt dein Auto unter „Sofort“ noch nicht mit voller Leistung, kündigt die Zeile an, was Soalex gleich tut. Am Schalten ändert sich nichts.
- **Bei „Sonne + Netz“ sagt der Satz unter den Tasten, wenn dein Auto gerade auf drei Phasen lädt.** Bisher nannte er nur die kleinste Stufe auf einer Phase, auch wenn die Wallbox auf drei Phasen lief oder dort starten würde. Jetzt steht dort zum Beispiel „Dein Auto lädt immer mit mindestens 6 A, im Moment auf drei Phasen.“
- **Wartet „Günstig“ auf die günstige Zeit, steht in der Geräte-Zeile „wartet“ statt „Akku zuerst“.** Die drei Sätze darunter nannten schon die günstige Zeit, das Wort in der Zeile widersprach ihnen.
- **Marstek Venus: Die Geräte-Obergrenzen mit englischem Namen (`…_max_charge_power`, `…_max_discharge_power`) schlägt die Einrichtung nicht mehr als Stellwert vor.** Bisher kannte Soalex nur die deutschen Namen („Maximale Ladeleistung“, „Maximale Entladeleistung“). War die englische Lade-Obergrenze als Entlade-Stellwert eingetragen, stellte Soalex sie bei jedem Ladebefehl auf 0 W, und dein Akku lud nicht mehr. Die Einrichtung schlägt beide Obergrenzen jetzt in beiden Sprachen nicht mehr vor, weder für Laden noch für Entladen. Ist eine davon bei dir schon eingetragen, steht auf der Gerätekarte unter Einstellungen → Anlage → Anschluss ein Hinweis mit dem Knopf „Anschluss ändern“. Steht deine Lade-Obergrenze dadurch auf 0 W, stell sie in Home Assistant wieder auf ihren alten Wert — das macht Soalex nicht selbst.
- **„Sofort“, „Sonne + Netz“ und „Günstig“ gelten jetzt auch, wenn Soalex einen Messwert nicht lesen kann.** Fehlte der Wert deines Smart Meters oder die Leistung deines Akkus, startete ein Gerät mit dieser Lade-Wahl bisher nicht, und ein laufendes schaltete nach kurzer Zeit aus. Jetzt lädt „Sofort“ voll, „Sonne + Netz“ hält die kleinste Stufe und „Günstig“ lädt in der geplanten Viertelstunde voll, auch beim Start. Lief das Gerät mit Sonne höher, stellt Soalex es nach gut einer Minute ohne Wert auf die Stufe der Lade-Wahl zurück. „Nur Sonne“ wartet wie bisher. Solange ein Gerät so läuft und der Wert fehlt, gibt dein Akku nichts dazu, weil Soalex den Netz-Anteil nicht messen kann. Die Geräte-Zeile sagt jetzt, welcher Wert fehlt: „Dein Smart Meter liefert gerade keinen Wert.“ oder „Soalex kann die Leistung deines Akkus gerade nicht lesen.“
- **Tippst du auf eine andere Lade-Wahl, stehen nicht mehr bis zu einer halben Minute die Sätze der alten Wahl da.** Bis Soalex mit der neuen Wahl entschieden hat (höchstens etwa 30 Sekunden), steht in der Geräte-Zeile „stellt um“ und darunter „Soalex stellt um.“ / „Du hast gerade „Günstig“ gewählt.“ / „Gleich steht hier, was Soalex als Nächstes tut.“ Ist die Steuerung pausiert, die Verbindung zu Home Assistant weg, das Gerät bei „Macht mit“ aus oder fehlt gerade ein Messwert, steht dort kein „stellt um“, sondern wie bisher, was die Zeile zu diesem Zustand sagt. Bei „Günstig“ sind „Fertig bis“ und „Ungefähr laden“ (wie bisher nur ohne gültigen Ladestand deines Autos) sofort mit deinen gespeicherten Werten da; die geplanten Zeiten kommen mit der nächsten Entscheidung. Am Schalten ändert sich nichts.
- **„Deine letzten 24 Stunden“ zählt jetzt alle Akkus.** Bisher standen dort nur die Zahlen des ersten Akkus: Mit zwei Akkus konnte „Fail-Safes: 0“ dastehen, obwohl der zweite in derselben Zeit viele hatte. Anpassungen und Fail-Safes sind jetzt die Summe über alle Akkus.
- **Ein Seitenwechsel beginnt wieder oben.** Ein Tipp auf „Diagnose“ unten auf der Startseite öffnete die Diagnose-Seite mitten im Inhalt, Reiter und Filter waren weggerollt.
- **Die Knöpfe in der Hinweis-Karte der Startseite („Einrichtung prüfen“, „Zur Diagnose“) sind auf dem Telefon groß genug zum Treffen.** Sie waren nur eine Textzeile hoch.
- **Texte berichtigt.** Der Rat zu einer automatischen Pause nannte einen „Resume-Button im Live-Screen“, den es nicht gibt; jetzt steht dort, was du auf der Startseite wirklich tippst. Der Satz zur Verteilung auf mehrere Akkus sagt bei zwei Akkus „hilft der andere“. Ein Akku-Name in den Sätzen der Startseite schließt mit dem richtigen Anführungszeichen.
- **Läuft ein Gerät mit „Sofort“, „Sonne + Netz“ oder „Günstig“, steht auf der Startseite nicht mehr „Dein Akku müsste decken, tut es aber nicht“.** In dieser Zeit gibt dein Akku mit Absicht nichts ab — Soalex hält ihn zurück. Der Satz beschuldigte den Akku für etwas, das Soalex selbst angeordnet hat.
- **„Sofort“: „Die Sonne reicht gerade dafür.“ steht nur noch da, wenn wirklich Sonnenstrom ins Gerät fließt.** Der Satz stand auch nachts da, solange das Auto noch nichts nahm.
- **„Ja, alles löschen“ beim Zurücksetzen ist auf dem Telefon nicht mehr abgeschnitten.**
- **„Verlauf“, „Wie Soalex Laden und Entladen verteilt“ und „alle Aktionen in der Diagnose“ auf der Startseite sind auf dem Telefon groß genug zum Treffen.** Sie waren 20 bis 32 Pixel hoch.
- **Bleibt bei einem Akku mit getrennten Werten für Laden und Entladen der Entladewert nach einem Stopp stehen, gilt der Stopp nicht mehr als bestätigt.** Bisher reichte es, dass der Ladewert auf 0 stand, und der Akku konnte unbemerkt weiter entladen. Jetzt steht der Stopp in der Diagnose als „Fehlgeschlagen“ mit dem Wert, der stehen blieb, und das Diagnose-Paket zeigt es.
- **„Nur Befehl prüfen“ ließ sich unter Anlage wählen, obwohl Soalex bei diesem Gerät „Mit Rückmeldung“ braucht; die Wahl ist dort jetzt gesperrt und begründet.** Bisher sprang der Punkt nach dem Antippen ohne Meldung zurück. Das betrifft Geräte, deren Stellwert ein Helfer in Home Assistant ist; daneben steht jetzt der Satz aus „Manuell einrichten“. Eine bestehende Einrichtung bleibt dabei, wie sie ist.
- **Nimmt ein Akku zweimal hintereinander keinen Strom aus dem Netz an, plant „Günstig laden“ bis zum nächsten Tag ohne ihn und sagt das in der Karte.** Bisher zeigte die Karte weiter Ladepläne, die nicht eintreten konnten. → [Was du siehst](https://soalex.de/funktionen/guenstig-laden/#zustand)
- **Der Rückblick von „Günstig laden“ rechnet jetzt mit dem, was dein Akku wirklich geladen und abgegeben hat.** Gekaufter Strom zählt nur noch als Gewinn, wenn er dir später Netzstrom erspart hat — nicht, wenn die Sonne den Akku ohnehin gefüllt hätte. Strom, der noch im Akku liegt, zählt nicht mehr als Verlust, und Tage mit Kleinstmengen zählen ab jetzt nicht mehr als Ladetage. Fehlt dabei eine Messung, nennt Soalex für den Tag keinen Betrag. Die Beträge können dadurch kleiner ausfallen als bisher. → [Rückblick](https://soalex.de/funktionen/guenstig-laden/#rueckblick)
- **Bei der Bedingung eines Geräts („Wann kann das Gerät Strom nehmen?“) bietet Soalex „ist an“ nicht mehr für Sensoren an, die statt An und Aus eigene Zustände melden.** Bei einem Sensor wie „Car State“ der go-e-Wallbox galt das Auto sonst als nicht angesteckt, sobald dort etwa „Complete“ stand, und „Sofort“ sprang auf „Nur Sonne“ zurück. Ist bei dir „ist an“ auf so einem Sensor schon eingetragen, bleibt es stehen, und darunter steht, was du stattdessen wählen kannst — bei go-e zum Beispiel „hat nicht den Zustand Idle“.
- **Solakon: Steht „Fernsteuerung Zeitüberschreitung“ zu kurz, nennt die Startseite das jetzt als Grund und bietet den Knopf „Auf 3600 s stellen“.** Nach einem Neustart oder Update des Geräts kann der Wert auf 0 s fallen; dann beendet dein Solakon jeden Befehl sofort, und dein Akku liefert nichts. In der Zeile des Geräts steht dann „Dein Solakon beendet jeden Befehl sofort — „Fernsteuerung Zeitüberschreitung“ steht auf 0 s.“ (bei einem anderen zu kurzen Wert „… nach 5 s …“), darunter der Knopf aus der Einrichtung. Solange das so ist, nennt Soalex für dieses Gerät keine andere vermutete Ursache mehr (Hersteller-App, engere Grenze am Gerät, Fremdsteuerung) — weder in seiner Zeile noch auf der großen Karte; Hinweise zu deinen anderen Geräten bleiben stehen. Der Status oben zeigt „Läuft · braucht dich“. Kann Soalex den Wert nicht sicher diesem Gerät zuordnen, steht statt des Knopfs „Stell sie in Home Assistant auf 3600 s.“ Unter „Zuletzt“ und in der Diagnose kann für einzelne Befehle weiter „Ein anderes System stellt deinen Akku ein“ stehen; gemeint ist dann dieselbe Ursache. Ist die Steuerung pausiert oder die Verbindung zu Home Assistant weg, steht der Hinweis nicht da.
- **Ist dein Akku voll und Soalex regelt keinen Wechselrichter, steht auf der Startseite jetzt „Dein Akku ist voll — Soalex lädt ihn nicht weiter“ statt „… Soalex hält die Einspeisung auf null“.** Regelt Soalex nur einen Akku, der lädt und entlädt, kann es deine Solaranlage nicht regeln; ist der Akku voll, geht übrige Sonne ins Netz — der alte Satz hat das Gegenteil versprochen. Regelt Soalex gerade einen Wechselrichter (auch einen, dessen Akku es nur als Messwert kennt), bleibt der Satz wie bisher; ist der Wechselrichter pausiert oder antwortet er nicht, steht der neue Satz da.
- **Akku mit eigenen Solarmodulen: Gibt das Gerät Sonnenstrom ans Haus ab, während sein Akku lädt, steht auf der Startseite nicht mehr „Dein Akku liefert noch nicht“.** Bisher zählte Soalex dort nur, was aus dem Akku selbst kam — die Sonne, die das Gerät direkt ans Haus weitergibt, fehlte. Jetzt zählt, was das Gerät ans Haus abgibt (Sonne plus Akku, höchstens so viel, wie Soalex angefordert hat), zum Beispiel „Dein Akku liefert gerade 294 W“. Das gilt, wenn unter Anlage bei dem Akku „Gerade — gemessen“ gewählt und lesbar ist und der Akku-Sensor das Laden anzeigt; steht er auf 0 W, bleibt es bei „noch nicht“. Es ändert nur den Satz, nicht die Regelung.
- **„Gerät entfernen“ und „Anschluss ändern“ halten den Akku jetzt an.** Bisher lief ein entfernter Akku mit seinem letzten Wert weiter (im Test 800 W Entladen), bis er neu eingerichtet war. Jetzt stellt Soalex ihn auf 0 W, sobald es ihn nicht mehr regelt, und prüft das nach; das Entfernen dauert dadurch ein paar Sekunden. Gelingt es nicht, steht dort „Soalex konnte „…“ nicht sicher anhalten. Prüf in Home Assistant, ob der Akku noch lädt oder entlädt.“ Einen Wechselrichter stellt Soalex beim Entfernen nicht auf 0 W: Er behält seinen letzten Wert, und Soalex sagt das dazu.
- **Funktionstest: Die Einzelheiten nennen jetzt die Änderung am Akku-Sensor, nicht mehr eine Zahl, die der Sensor so nie gezeigt hat** („Dein Akku-Sensor änderte sich um 895 W in Richtung Entladen“ statt „… zeigt +895 W (entlädt)“). Der Schritt „Soll-Wert auf … W“ nennt den Wert, den Soalex wirklich geschrieben hat.
- **Funktionstest: Hat Soalex das Laden oder Entladen bestätigt, steht darunter kein rotes „Akku reagiert … Wiederhole den Test“ mehr,** sondern der Hinweis „Die Rückmeldung kam spät. Die Messung hat die Änderung bestätigt.“
- **Am Telefon landet ein Tipp auf „Einstellungen“ oder „← Einstellungen“ nicht mehr eine Seite zu weit.** Bisher traf derselbe Tipp nach dem Seitenwechsel noch das, was auf der neuen Seite an derselben Stelle lag: Statt der Einstellungen öffnete sich „Über Soalex“. Das gilt jetzt auch für „Weiter“ und „Zurück“ in der Einrichtung.
- **Am Telefon ragen diese Stellen nicht mehr über den Rand:** Im Reiter „Latenz“ der Diagnose steht der Gerätename in einer eigenen Zeile über den Werten, die Einzelheiten des Funktionstests brechen lange Namen um, und bei „Wann darf es laufen?“ steht der Auswahl-Punkt neben seinem Text.
- **Der Funktionstest nennt jetzt das Gerät, das er prüft** (zum Beispiel „Anker SOLIX Solarbank Max · Akku“). „Mein Setup“ sagt „Ladestand-Grenzen“ statt „SoC-Grenzen“.
- **Eine go-e auf „Neutral“ übernimmt Soalex jetzt wie eine ausgeschaltete Wallbox:** „Sofort“ und „Sonne + Netz“ starten das Laden und stellen die Wallbox selbst auf „On“ und „Off“. Bisher galt „Neutral“ (die Werkseinstellung) als „läuft schon“, und Soalex ließ die Wallbox stehen. Zeigt der Leistungssensor der Wallbox unter „Neutral“, dass dein Auto gerade lädt, bleibt es bei „läuft schon“; ist er nicht lesbar, wartet Soalex.
- **Wartet ein Gerät mit der Freigabe „Erst wenn mein Akku voll ist“, sagt seine Zeile jetzt „voll“ statt einer Prozentzahl:** „Geräte sind freigegeben, wenn dein Akku voll ist.“ und „Soalex schaltet ein, sobald dein Akku voll ist und genug übrig ist.“ Bisher stand dort „ab 99 %“ (oder knapp unter deiner Obergrenze). Wann Soalex einschaltet, ändert sich nicht.
- **Lehnt Soalex eine Eingabe ab, steht der Grund jetzt auf Deutsch da,** zum Beispiel „Der Wert darf höchstens 10.000 sein.“ oder „Bitte eine ganze Zahl eintragen.“ Bisher stand dort englischer Text mit einem internen Feldnamen („Feld „max_limit_w“: Input should be less than or equal to 10000.“).
- **„Gerät hinzufügen“: Die Stell-Zahlen deiner Akkus stehen nicht mehr in der Auswahl für „Ladestrom“ und „Womit stellt Soalex das Gerät?“.** Wählst du doch etwas, das schon zu deinem Akku gehört, sagen „Jetzt kurz testen“ und das Speichern „Das gehört schon zu deinem Akku.“ Die Profi-Felder der Stufen nennen direkt am Feld, was geht („Bitte 1 bis 15 Minuten eintragen.“, bei der Wallbox „Bitte 6 bis 16 A eintragen — so weit geht deine Wallbox.“); ein Wert außerhalb wird nicht gespeichert, und der Satz „Soalex startet ab …“ beschreibt ihn nicht mehr.
- **Die Schwelle der Wallbox-Sperre nimmt nur noch 0 bis 50.000 W.** Bisher ließen sich −5 W und 99.999.999 W speichern; mit −5 W wäre die Sperre fast immer aktiv gewesen. Steht bei dir schon ein Wert außerhalb, zeigt Soalex ihn weiter an und sagt „Bitte eine Schwelle zwischen 0 und 50.000 W eintragen.“
- **Einstellungen → Verhalten: Lehnt Soalex einen Wert beim Akku ab, zeigt die Kopfzeile weiter den gespeicherten Wert, und „Speichern fehlgeschlagen.“ verschwindet, sobald du das Feld änderst.** Leerst du „Maximale Ladeleistung“ oder „Maximale Entladeleistung“, entfernt Soalex deinen eigenen Wert, dann gilt wieder die Maximale Leistung. „Ziel am Zähler“ und „Bezugspreis“ sagen auch nach dem Verlassen des Felds, wenn ein Wert nicht geht; bei „Pause zwischen Anpassungen“ gibt es „Zurücksetzen“ jetzt auch bei 30 s.
- **Ist Soalex nicht erreichbar, steht „Soalex ist gerade nicht erreichbar. Lade die Seite neu, wenn das so bleibt.“ statt eines englischen Browser-Texts, und die Startseite erscheint von selbst, sobald Soalex wieder antwortet.** Die Fußzeile zeigt die Version erst, wenn Soalex sie gemeldet hat, und „Gerät hinzufügen“ sagt, wenn die Liste aus Home Assistant nicht geladen werden konnte.
- **Ist Soalex pausiert, steht bei einem wartenden Gerät „pausiert“ statt zum Beispiel „Akku zuerst“, aufgeklappt „Soalex ist pausiert und schaltet dieses Gerät gerade nicht.“**
- **Endet bei deiner Wallbox ein Phasen-Wechsel, ohne dass sie wieder lädt (Auto abgesteckt, „Aus“ gewählt, Freigabe weg, zu wenig übrig), steht in ihrer Zeile nicht mehr eine halbe Minute lang „Lädt.“** Auch die große Karte sagt dann nicht mehr „Soalex hat das Laden freigegeben — dein Auto nimmt noch nichts.“ Am Schalten ändert sich nichts.
- **Die Zeile unter der großen Karte schreibt Watt mit Tausenderpunkt** („Dein Akku lädt gerade mit 1.035 W“). Die Willkommens-Karte rechnet „alle … Minuten eine Nachjustierung“ über die Stunden, in denen Soalex wirklich mitgearbeitet hat, nicht mehr immer über 24 Stunden. Richtest du kurz nach „Konfiguration zurücksetzen“ die Wallbox-Sperre ein, steht bei „Günstig laden“ nicht mehr „Neu begonnen …, weil du die Wallbox-Sperre eingerichtet hast: Die Tage davor …“ — es gab noch keine Tage davor.
- **Diagnose → Verbindungen: Eine Zeile sagt nicht mehr zugleich „512 Anpassungen“ und „Noch keine Anpassung“,** und bei Sensoren steht kein „0 % über letzte 24 h (0 Anpassungen)“ mehr. Findet ein Filter unter „Zyklen“ nichts, steht dort „Kein Eintrag für diesen Filter.“ Unter „Über Soalex“ heißt es „Soalex App“ statt „Soalex Add-on“.
- **Akku-Zeile auf der Startseite: „… W ins Hausnetz“ zählt die Sonne nicht mehr doppelt.** Misst der Akku-Sensor schon, was dein Gerät ans Haus abgibt (zum Beispiel ein selbst gebauter Akku mit Wechselrichter), stand dort bisher Akku-Sensor plus Sonne, also mehr, als der Wechselrichter abgeben kann. Jetzt gilt der Messwert; die Sonne zählt höchstens bis zu dem, was Soalex gerade anfordert, und ohne Entlade-Anforderung gar nicht — wie in der großen Karte. Am Regeln ändert sich nichts.
- **Löschst du in Home Assistant den Schalter, die Stell-Zahl, die Phasen-Umschaltung oder den Leistungssensor eines Geräts, sagt Soalex das jetzt:** In der Geräte-Zeile steht „fehlt“, aufgeklappt „Soalex findet „…“ in Home Assistant nicht mehr. Wähl unter „Gerät ändern“ einen neuen Eintrag.“, unter „Anlage“ „Eintrag fehlt“ und im Formular am betroffenen Feld „Diesen Eintrag gibt es in Home Assistant nicht mehr. Bitte wähl einen neuen.“ „Jetzt kurz testen“ antwortet dann sofort mit diesem Satz, statt über eine Minute zu hängen. Bisher stand nirgends, dass der Eintrag fehlt, und die Zeile sagte „Läuft seit …“. Am Schalten ändert sich nichts: Soalex versucht das Gerät weiter einzuschalten, die letzten Schritte zeigen das.
- **Öffnest du Soalex, während es nicht erreichbar ist, zeigt es nicht mehr die Einrichtung von vorn.** Statt „Setup starten“ oder „Bevor es losgeht“ steht „Soalex ist gerade nicht erreichbar …“, bis Soalex antwortet; du bleibst auf der Seite, die du geöffnet hast.
- **Tippst du während eines Phasen-Wechsels der Wallbox auf eine andere Lade-Wahl, steht sofort „stellt um“, auch wenn gerade die Leistung deines Akkus fehlt.** Bisher standen bis zu einer halben Minute weiter die Sätze von „Sofort“ da. Am Schalten ändert sich nichts.
- **„Pause zwischen Anpassungen“: Der Hinweis nennt jetzt das × neben dem Feld** statt einer Taste „Zurücksetzen“, die dort nicht steht.
- **Diagnose → Fehler: Kein Eintrag nennt mehr Fachwörter wie „Readback“, „Setpoint“, „Entity“ oder „Rate-Limit“; die umgeschriebenen sagen, ob du etwas tun musst,** zum Beispiel „Gerät antwortet wiederholt nicht“ statt „Entity wiederholt nicht erreichbar — Mehrere Readback-Timeouts …“ oder „Schutzpause zwischen zwei Befehlen … du musst nichts tun“ statt „Schreib-Rate-Limit aktiv“.
- **Die große Zahl und die Geräte-Zeilen auf der Startseite schreiben Watt mit Tausenderpunkt** („+1.089 W“, „1.200 W“), ebenso „Sonne … · … W ins Hausnetz“ in der Akku-Zeile.
- **Diagnose → Verbindungen: Eine Zeile nennt nur noch eine Zahl.** Neben „130 Anpassungen“ stand bisher „Schreibvorgänge: 719 / 24 h“; die zweite Zahl zählte alle Werte des Akkus zusammen.
- **„Maximale Leistung“ und die anderen Watt-Felder beim Akku nehmen jetzt bis 15.000 W und sagen sofort am Feld, was geht,** zum Beispiel „Maximale Leistung: bitte höchstens 15.000 W eintragen.“ Bisher endete das Feld bei 3.600 W, die Meldung nannte aber 10.000 — ohne Feldnamen und Einheit.
- **„Gerät hinzufügen“: Weitere Werte deiner Akkus (z. B. „Ladeobergrenze“, „Notstromreserve“) stehen nicht mehr ganz oben in der Auswahl für „Ladestrom“ und „Womit stellt Soalex das Gerät?“,** sondern unter „… ausgeblendet — warum?“ mit dem Grund „Gehört zu einem Gerät, das Soalex schon steuert.“ — wählbar bleiben sie.
- **Fehlt dem Geräte-Takt ein Akku-Messwert, steht „Soalex wartet auf einen neuen Messwert vom Akku.“ statt „Soalex kann die Leistung deines Akkus gerade nicht lesen.“** Der Wert war oft lesbar, nur lange gleich.
- **Selbst gebaute, manuell eingerichtete Akkus: Gibt so ein Akku länger nichts ab, rät die Startseite „prüf, ob das Gerät eingeschaltet ist und Soalex es steuern darf.“ statt „schau in der Hersteller-App nach dem Modus.“**
- **„Mein Setup teilen“: Die Vorschau passt am Telefon ganz auf den Bildschirm, und „Bild speichern“ sieht aus wie eine Taste.** Das gespeicherte Bild bleibt gleich.
- **Wallbox: Die Sätze passen besser zu dem, was die Wallbox gerade tut.** Unter „Sofort“ steht „mit bis zu 16 A“, während eines Phasen-Wechsels sagt die Zeile „stellt um“ statt nur „0 W“, unter „Sonne + Netz“ und „Sofort“ steht kein „ab … W Überschuss“ mehr, und „Gerade ist nichts übrig.“ ersetzt ein „Übrig sind 0 W“, das nicht zur fehlenden Zahl passte. Unter „Günstig“ heißt es „eine der günstigsten Zeiten bis 24:00“, solange die Preise erst bis Mitternacht bekannt sind. Der Hinweis zu den Leitungen steht nur noch unter den Wahlen mit Netzstrom.
- **„Günstig“: Änderst du „Fertig bis“ oder „Ungefähr laden“, steht bis zum neuen Plan „Soalex plant neu.“** Bisher stand bis zu einer halben Minute lang noch der Plan mit den alten Werten da.
- **Geräte einrichten: „Jetzt kurz testen“ und „Umschalten testen“ sagen, was passiert und wie lange es dauert, und „Auf 3 Phasen stellen“ sieht anders aus als die Test-Tasten.** Unter „Anlage“ nennt eine Wallbox ihren Bereich („1.380 bis 11.040 W“) statt ihrer kleinsten Stufe. Der Hinweis zu evcc nennt die Sperre „Akku nicht entladen, während die Wallbox lädt“ als Weg, wenn evcc weiter laden und dein Akku nur nicht ins Auto entladen soll.

## 0.1.190 — 2026-11-18

Headline: **Dein Auto kann in Stufen mit deinem Überschuss laden, jedes Gerät erklärt sich selbst, und ein farbiger Punkt zeigt dir, ob dein Akku läuft oder mit Absicht wartet.** Dazu kommen Fixes für die Fälle, die ihr seit 0.1.189 über „Feedback geben“ geschickt habt: ein Akku mit Cloud-Anbindung, der abends aus der Regelung fiel, ein vertauschtes Vorzeichen, das nie erkannt wurde, „Günstig laden“, das Energie zu früh hergab, und Home-Assistant-Helfer als Stellwert.

**Ehrlicher Hinweis zur Wallbox:** „Auto laden“ in Stufen läuft erst seit kurzem in der Alpha, erste Tests gab es nur bei uns, und dort **ohne echten Sonnen-Überschuss**, weil zu wenig Strom kam. Stufen, Lade-Wahl, Phasen wechseln und „Günstig“ sind deshalb unter echter Sonne noch nicht erprobt. Probier es zuerst mit „Jetzt kurz testen“ und beobachte die ersten Stunden; wenn etwas nicht passt, schick uns über „Feedback geben“ dein Diagnose-Paket.

### Neu

- **Wallbox und stellbare Geräte unter „Überschuss nutzen“.** Zwei neue Kacheln: „Lädt ein Auto“ und „Lässt sich stellen“. Soalex stellt den Ladestrom oder die Leistung in Stufen nach dem, was übrig ist: Start auf der kleinsten Stufe, höher bei mehr Sonne, niedriger, wenn etwas fehlt; vor dem Ausschalten hält es die kleinste Stufe 3 Minuten. Jeder Wert wird vorher gegen den erlaubten Bereich geprüft und danach kontrolliert. Beim Einrichten zeigt ein Satz, ab wann Soalex startet und wann es ausschaltet; „Jetzt kurz testen“ probiert die kleinste Stufe aus. → [Wallbox oder stellbares Gerät einrichten](https://soalex.de/funktionen/wallbox-und-geraete/#stufen)
- **Lade-Wahl mit fünf Tasten.** In der aufgeklappten Geräte-Zeile wählst du „Nur Sonne“ (wie bisher), „Sonne + Netz“ (immer mindestens die kleinste Stufe, die Sonne stellt höher), „Günstig“, „Sofort“ (volle Leistung) oder „Aus“. Solange ein Gerät mit Netzstrom läuft, gibt dein Akku nichts dazu. „Sofort“ stellt sich nach dem Abstecken wieder auf „Nur Sonne“. Geräte darunter bekommen nur echten Überschuss. → [Lade-Wahl](https://soalex.de/funktionen/wallbox-und-geraete/#lade-wahl)
- **„Günstig“ lädt dein Auto bis zu einer Uhrzeit in den günstigsten Viertelstunden** (mit dynamischem Stromtarif). Du gibst an, bis wann dein Auto fertig sein soll und wie viel es ungefähr laden soll, oder Soalex liest den Ladestand deines Autos aus Home Assistant. Tagsüber lädt dein Auto mit Sonne, den Rest holt Soalex in den günstigsten Viertelstunden aus dem Netz. Der Plan steht als Satz unter den Tasten und als umrandete Balken im Zeitstreifen. Kennt Soalex den Strompreis gerade nicht, lädt dein Auto nur mit Sonne. Die Taste gibt es nur mit gewählter Preisquelle. Ohne die Bedingung „Auto angeschlossen“ beginnt die Menge jeden Tag zu deiner Uhrzeit von vorn. → [Günstig](https://soalex.de/funktionen/wallbox-und-geraete/#guenstig)
- **Phasen wechseln an der Wallbox.** Kann deine Wallbox in Home Assistant zwischen einer und drei Phasen umschalten (zum Beispiel go-e „Phase Switch Mode“), wählst du die Entity beim Einrichten aus. Soalex lädt dann schon ab 1.380 W auf einer Phase und wechselt auf drei Phasen, wenn 5 Minuten lang genug Sonne dafür da ist; fehlt sie 5 Minuten lang, geht es zurück auf eine Phase. Zum Umschalten stoppt Soalex kurz das Laden, zwischen zwei Wechseln liegen mindestens 10 Minuten; tippst du auf „Sofort“, wechselt Soalex gleich auf drei Phasen. Klappt das Umschalten nicht, lädt dein Auto ohne Wechsel weiter, und Soalex versucht es am nächsten Tag wieder. Lädt dein Auto nur einphasig, stelle „Phasen wechseln“ ab. → [Phasen wechseln](https://soalex.de/funktionen/wallbox-und-geraete/#phasen)
- **Geräte erklären sich.** Über der Geräte-Liste steht, wie viel gerade übrig ist. Tippst du ein Gerät an, sagt Soalex in drei Sätzen, was gerade ist, warum und was als Nächstes passiert, dazu wann es heute lief und die letzten fünf Schritte mit Uhrzeit und Grund. In Einstellungen → Anlage steht die Reihenfolge, in der Soalex verteilt. → [Was du siehst](https://soalex.de/funktionen/wallbox-und-geraete/#erklaeren)
- **Jedes Gerät weiß, wann es Strom nehmen kann.** Bei jedem Gerät (außer „Läuft ein Programm“) lässt sich eine Bedingung einstellen, zum Beispiel bei der Wallbox der Sensor „Auto angeschlossen“. Ist das Auto nicht angeschlossen, gibt Soalex den Überschuss an das nächste Gerät, ohne die Wallbox zu sperren. Nimmt das Auto keinen Strom mehr, schaltet Soalex aus und versucht es nach 30 Minuten wieder (dann 60, höchstens 120), sofort, wenn du es neu ansteckst. Kann ein Gerät weiter oben laden, macht ein laufendes Gerät darunter nach seiner Mindestlaufzeit Platz. Jedes Gerät kann eine eigene Freigabe haben („ab 50 % Ladestand“ oder „erst wenn dein Akku voll ist“). → [Wann kann das Gerät Strom nehmen?](https://soalex.de/funktionen/wallbox-und-geraete/#bereitschaft)
- **Vor jedem Akku und Wechselrichter auf der Startseite steht ein farbiger Punkt: grün läuft, gelb wartet mit Absicht, rot braucht dich, grau pausiert.** Gelb heißt etwa: Grenze erreicht, Entlade-Zeitfenster zu, Wallbox lädt, dein Haus-Akku hat Vorrang, Soalex hebt den Akku für teure Stunden auf, oder ein Wechselrichter hat keine Sonne. Rot heißt: nicht erreichbar, liefert nicht, nach Fehlern gesperrt, ein Wert fehlt in Home Assistant oder das Vorzeichen des Leistungssensors scheint vertauscht. Der Punkt fasst nur zusammen; was genau los ist, steht wie bisher daneben. Ist die Anzeige nicht aktuell, fehlt er. → [Der farbige Punkt](https://soalex.de/hilfe/status/#status-punkt)

### Verbessert

- **Im Diagnose-Log heißen die Einträge des Geräte-Takts `soalex.geraete_takt.…` statt `soalex.main`.** Das Verhalten ist unverändert. <!-- ohne-doku: rein intern, keine sichtbare Änderung -->
- **Fehlt in Home Assistant etwas, das Soalex für dein Gerät braucht, sagt es dir die Startseite.** Nach dem Umbenennen oder Neu-Einrichten eines Geräts in Home Assistant gibt es die eingetragenen Werte (Stellwert, Modus, Zusatz-Schalter, Ladestand, Akku-Leistungssensor) oft nicht mehr, oder Home Assistant führt sie nur noch als Platzhalter. Soalex konnte dein Gerät dann nicht steuern und sagte nichts. Hält das 5 Minuten an, nennt die Startseite bei deinem Akku oder Wechselrichter den fehlenden Wert, auch während einer Pause, mit dem Knopf „Anschluss ändern“. Der Hinweis verschwindet, sobald der Wert wieder da ist. Für den Netzzähler gibt es diesen Hinweis noch nicht. → [Schutz und Probleme](https://soalex.de/hilfe/status/#schutz-und-probleme)
- **Ein Home-Assistant-Helfer als Stellwert wird jetzt beim Namen genannt.** Wählst du in der Einrichtung einen selbst angelegten Helfer statt der Leistungs-Einstellung, die Soalex für dein Gerät kennt, sagt die Einrichtung: „Das ist ein Home-Assistant-Helfer, nicht dein Akku“ und nennt die passende Einstellung. Bleibt dein Akku beim Funktionstest auf einem Helfer still, nennt der Test genau das als Ursache und rät nicht mehr zu „Nur Befehl prüfen“. „Zurücksetzen“ nennt jeden Stellwert, der noch nicht auf 0 steht, mit seinem eigenen Namen; kennt Soalex den Wert nicht aus eigenen Befehlen, sagt der Text, dass vermutlich ein Helfer oder eine Automation ihn hält, und verweist auf „Trotzdem löschen“. Zurücksetzen bleibt gesperrt, solange ein Stellwert nicht auf 0 steht. → [Wenn der Test scheitert](https://soalex.de/funktionen/funktionstest/#wenn-der-test-scheitert)
- **Nach „Später prüfen“ sagt der Funktionstest, dass Soalex dein Gerät jetzt steuert.** Bisher stand dort weiter „Soalex steuert dieses Gerät noch nicht“, obwohl Soalex es ab diesem Moment regelte. Bei einem Wechselrichter ohne Ladestand, dessen Stellwert nach einem Neustart verfällt (bei OpenDTU die Leistung mit „nonpersistent“ im Namen), weist das Ergebnis des Funktionstests jetzt auf die Mindest-Abgabe hin: Ohne sie kann Soalex ihn auf 0 W herunterregeln, und manche Wechselrichter schalten dann ab und brauchen eine Weile zum Anlaufen. Ein Knopf führt zum Gerät unter Einstellungen → Verhalten; vor dem ersten Aktivieren steht dort nur der Hinweis. Soalex setzt die Mindest-Abgabe nicht selbst. → [Ohne Beweis in Betrieb](https://soalex.de/funktionen/funktionstest/#ohne-beweis-in-betrieb)
- **Ist Laden für deinen Akku aus und speist dein Haus trotzdem ins Netz ein, sagt dir die Startseite warum.** Steht „Maximale Ladeleistung“ auf 0 W („nur Entladen“) und liegt der Ladestand an deiner Untergrenze, fordert Soalex weder Laden noch Entladen an. Dein Haus konnte dann Strom ins Netz geben, und die Startseite erklärte das nicht. Speist dein Haus 2 Minuten lang mehr als 50 W ein, steht jetzt bei deinem Akku, dass Laden aus ist, und wo du es erlaubst: Einstellungen → Verhalten → dein Akku → Profi-Einstellungen → Lade- und Entladeleistung getrennt → Maximale Ladeleistung. Der Hinweis verschwindet eine Minute, nachdem eine der Bedingungen wegfällt; an der Regelung ändert sich nichts. → [Soalex wartet oder hält still](https://soalex.de/hilfe/status/#soalex-wartet-oder-hält-still)

### Behoben

- **Leistungssensoren, die in kW melden, rechnet Soalex bei „Überschuss nutzen“ richtig um.** Eine Wallbox mit „11 kW“ zählte bisher als 11 W.
- **Ein verspätet gemeldeter Befehl nimmt einem neueren nicht mehr den Platz.** Bei einem langsamen Gerät konnte der späte Abschluss eines längst überholten Befehls den Platz des neueren belegen und dessen Kappung verrechnen. Jetzt verbucht nur der Befehl den Abschluss, dem der Platz gehört.
- **Ein Gerät, das neue Werte erst verspätet meldet, wird nicht mehr nach drei Befehlen gesperrt.** Soalex nimmt eine Störung erst an, wenn dein Gerät nach einem Befehl 10 Minuten lang gar nichts zurückmeldet. Ein Gerät, das gar nichts mehr meldet, sperrt Soalex weiterhin, auch wenn dessen Wert zufällig passt. Bisher fiel ein Akku mit Cloud-Anbindung an einem Abend achtmal für je 5 Minuten aus der Regelung, obwohl er seine Werte nur langsam übernahm.
- **Soalex erkennt einen Akku-Leistungssensor mit vertauschtem Vorzeichen auch, wenn dein Akku fast nur entlädt.** Bisher kam der Hinweis „Vorzeichen umkehren“ erst nach je 10 Minuten Laden und Entladen auf Befehl. Ein Akku, der sich aus der eigenen Sonne lädt, bekam ihn nie; die Startseite meldete dann „Dein Akku liefert noch nicht“, obwohl er lieferte. Jetzt reichen 10 Minuten in einer Richtung, wenn dabei keine Sonne den Akku laden kann (dein Solar-Eingang zeigt unter 20 W, ohne Solar-Eingang: Sonne unter dem Horizont), dein Akku den laufenden Befehl von Soalex bestätigt hat und dein Sensor schon beide Vorzeichen gezeigt hat.
- **Soalex meldet nicht mehr „Ein anderes System steuert deinen Akku“, wenn ein langsames Gerät nur verspätet einen früheren Soalex-Wert zurückmeldet.** Als früher gilt ein Wert, den Soalex in der letzten Stunde selbst an dein Gerät geschickt hat. Ein Wert, der mehr als 50 W neben allem liegt, was Soalex in dieser Zeit geschickt hat, gilt weiter als fremd.
- **Günstig laden hebt gekaufte Energie jetzt für die teuren Stunden auf, statt sie vorher wieder abzugeben.** Mit „Akku für teure Stunden aufheben“ rechnet Soalex den Ladeverlust nicht mehr ein zweites Mal ein: Energie, die schon im Akku ist, hat ihn hinter sich. Soalex hebt deinen Akku jetzt auf, wenn eine spätere Viertelstunde mehr als 2 ct teurer ist und das Aufheben insgesamt mehr als 1 ct spart. Bisher brauchte es bei 40 ct und einem Akku-Wirkungsgrad von 77 % rund 14 ct Abstand, und der Akku entlud sich am Nachmittag statt am teuren Abend. Hat Soalex mit dem Aufheben begonnen, hält es deinen Akku bis zu der Uhrzeit, die die Startseite nennt („Ab 16:45 Uhr deckt dein Akku wieder.“), auch wenn die Neuplanung unterwegs weniger als 1 ct Vorteil sieht. Vor dieser Uhrzeit gibt dein Akku die Energie nur ab, wenn Soalex jetzt aus dem Netz lädt, dein Akku leer ist, die teure Viertelstunde nach neuen Preisen nicht mehr über 2 ct teurer ist als beim Beginn oder ihr Preis fehlt, das Aufheben wegen Verbrauch oder Sonne Geld kosten würde, ein Akku wegfällt oder dazukommt, du pausierst oder einen Schalter oder die Preisquelle änderst. Nach einem Neustart von Soalex entscheidet wieder die Planung allein.
- **Ein Home-Assistant-Helfer als Stellwert übernimmt die Werte von Soalex jetzt.** Hast du einen selbst angelegten Helfer als Stellwert gewählt (etwa weil eine Automation ihn an dein Gerät weitergibt), schickte Soalex die Werte bisher mit einem Befehl, den Home Assistant bei Helfern nicht ausführt: Der Helfer blieb auf seinem alten Wert, auch die 0 W beim Stoppen und nach dem Funktionstest kamen nie an. Jetzt landet jeder Wert im Helfer. Ob dein Akku folgt, prüft Soalex weiter über deinen Akku-Leistungssensor.
- **Die Pause-Karte nennt einen Wert, den nicht Soalex gesetzt hat, nicht mehr „Ruhewert noch nicht bestätigt“.** Seit 0.1.189 lässt Soalex beim Pausieren einen Wert stehen, den zum Beispiel deine Automation im selben Moment gesetzt hat. Die Karte meldete dann trotzdem „Ruhewert noch nicht bestätigt“. Jetzt steht dort etwa „Zendure (Akku-Ladeleistung) steht auf 4000 W — diesen Wert hat nicht Soalex gesetzt, Soalex lässt ihn deshalb stehen.“ Ändert sich der Wert danach oder schreibt Soalex wieder selbst an dein Gerät, zeigt die Karte wieder den aktuellen Stand. Andere Geräte beurteilt die Karte wie bisher einzeln. → [Pausieren](https://soalex.de/funktionen/#pausieren)

## 0.1.189 — 2026-11-14

Headline: **Die Startseite zeigt deinen Tag in einem Bild, Soalex wird mit Home Assistant dunkel, und ein Wechselrichter mit Mindest-Abgabe geht nicht mehr auf 0 W.** Die neue Startseite ist aus euren Rückmeldungen entstanden: Ihr wolltet auf einen Blick sehen, was der Akku heute getan hat und ob Soalex dich gerade braucht. Dazu kommen Fixes für die Fälle, die ihr seit 0.1.188 über „Feedback geben“ geschickt habt, vor allem nachts, mit zwei Akkus und mit Wechselrichtern, die ihr Limit selbst zurücksetzen.

**Alles Neue mit Erklärung und Bildern: [soalex.de/neu/0-1-189](https://soalex.de/neu/0-1-189/)** — hier steht nur die Kurzfassung.

### Neu

- **Die Startseite zeigt deinen Tag in einem Bild.** Unter der Netz-Zahl liegt die Null als Linie mit dem Verlauf des Tages, darunter eine Spur, was deine Akkus getan haben (laden mit Sonne, dein Haus tragen, aus dem Netz laden, mit Absicht warten). Darunter steht ein großer Akku mit einem Fach je Gerät; ein angetipptes Fach zeigt Angefordert und Gemessen. Unter der Netz-Zahl steht höchstens eine Sache, die du tun sollst. → [Der Tag auf der Startseite](https://soalex.de/hilfe/status/#tagesbuehne)
- **Soalex wird dunkel, wenn Home Assistant dunkel ist.** Soalex folgt dem aktiven Theme von Home Assistant, außerhalb davon der Einstellung deines Geräts, ohne Schalter und ohne Neuladen. Dein geteiltes Setup-Bild bleibt hell. → [Darstellung](https://soalex.de/funktionen/#darstellung)
- **Mindest-Abgabe für Wechselrichter.** Unter Verhalten → Leistungs-Grenze trägst du einen Wert ein, unter den dein Wechselrichter nie geht, solange Soalex entladen darf. Bei einem reinen Wechselrichter ohne Akku-Ladestand gilt der Wert auch beim Pausieren und bei einem Stopp. Für Geräte, die bei 0 W abschalten und nicht wieder anlaufen. Leer heißt aus. → [Akkus einrichten](https://soalex.de/anleitung/akkus/)
- **„Manuell einrichten“ und „Manuell anpassen“.** Für Geräte, die Soalex nicht kennt oder die aus mehreren Teilen bestehen, wählst du jede Entity selbst; auch eine bestehende Einrichtung lässt sich so anpassen. Danach gilt derselbe Funktionstest. Neu erkannt: Akkus mit einem Wert für Laden und Entladen, Trucki-Ladegerät und -Wechselrichter am selben Akku, Hoymiles MS-A2 nach dem Umbenennen. → [Soalex einrichten](https://soalex.de/anleitung/einrichtung/)

### Verbessert

- **Logo und Farben sind überarbeitet.** Die Startseite trägt eine marineblaue Fläche, Gelb steht nur dort, wo die Sonne wirkt, Blau für alles, was du antippen kannst. → [Farben und Logo](https://soalex.de/funktionen/#farben-und-logo)
- **Notstrom-Reserve je Akku bis 89 %.** Dein Akku lädt mit Sonne weiter und gibt erst oberhalb deiner Untergrenze Strom ab. → [Akkus einrichten](https://soalex.de/anleitung/akkus/)
- **Das Diagnose-Paket zeigt je Akku, wie schnell und wie vollständig er auf Befehle reagiert.** → [Diagnose senden](https://soalex.de/funktionen/diagnose-senden/)

### Geändert — bitte einmal prüfen

- **Der Regelungs-Modus-Schalter unter Verhalten → Profi ist weg.** Soalex wählt den Modus immer selbst; ein gespeicherter Modus wird beim Start entfernt. Mit zwei Akkus legte ein von Hand gesetzter Modus den zweiten still.
- **Wallbox-Sperre mit „bestimmter Status“:** Steht an der Karte ein Hinweis, wähl den Wert neu aus der Liste und tipp auf **Übernehmen**. Ein getipptes „Ein“ löste die Sperre nie aus.

### Behoben

- **Pausieren lässt einen von außen gesetzten Wert stehen.** Setzt deine Automation beim Ausschalten von Soalex einen Ladewert, fährt Soalex nur zurück, was es selbst eingestellt hat. Schutz-Pausen fahren weiter alles herunter.
- **Ändert ein anderes System den Wert an deinem Gerät, regelt Soalex von dort weiter.** Setzte ein Wechselrichter beim Aufwachen sein Limit auf 800 W, rechnete Soalex mit dem alten Wert weiter, ein Tester speiste fast 3 Minuten 700 W ein.
- **Nach einem Funktionstest im laufenden Betrieb regelt Soalex sofort weiter.** Bisher konnte Soalex danach stundenlang nichts schreiben.
- **Liefert ein Akku in eine Richtung nicht, sperrt Soalex nur diese Richtung und probiert es nach 2 Minuten wieder.** Bisher fiel der Akku 10 Minuten ganz aus, bis zu 3,8 kW gingen ins Netz.
- **Die Haus-Akku-Sperre endet nach spätestens 10 Minuten**, und Quer-Laden zwischen zwei Akkus bleibt nicht mehr hängen, wenn das Haus Strom aus dem Netz bezieht.
- **Ein verstummter Akku gilt nicht mehr als „anderes System“**, und sein eingefrorener Ladestand nicht mehr als gültig.
- **Ein Ladestand-Sprung auf die Obergrenze stoppt das Laden erst nach 10 Minuten Bestätigung.**
- **Ein Akku mit eigenem Leistungssensor wird beim Laden nicht mehr fälschlich angehalten**, auch wenn der Sensor Entladen positiv zählt.
- **Der Live-Screen nennt die gemessene Leistung**, bei mehreren stillen Geräten alle, und sagt bei Zeitüberschreitungen, kalten Akkus und einer zu kurzen Solakon-Zeitüberschreitung, was los ist.
- **Der Funktionstest bricht über Fernzugriff nicht mehr nach 60 Sekunden ab** und sagt „jetzt nicht prüfbar“, wenn dein Gerät nicht erreichbar ist.
- Dazu viele kleinere Korrekturen an Einrichtung, Funktionstest und Anzeige — die vollständige Liste steht auf der [Release-Seite](https://soalex.de/neu/0-1-189/#behoben).

## 0.1.188 — 2026-10-23

Headline: **Soalex richtet dein Gerät jetzt mit Beweis ein — und deine Diagnose kommt mit einem Klick bei Alex an.** Der häufigste Grund für Ärger in der Beta war ein Eintrag, der nicht zum Gerät passt — am häufigsten der Ladestand eines einzelnen Zendure-Packs (in 102 von 275 eurer Diagnose-Pakete) und ein Netz- oder Gesamtsensor als Akku-Sensor (89). Die neue Einrichtung beginnt deshalb mit deinem Gerät, und der Funktionstest prüft am Stromzähler, ob Laden, Anhalten und Entladen wirklich ankommen. Dazu „Sonne übrig" mit selbst gewählter Solar-Prognose, „Günstig laden" als Alpha und ein Pausen-Schalter in Home Assistant.

**Alles Neue mit Erklärung und Bildern: [soalex.de/neu/0-1-188](https://soalex.de/neu/0-1-188/)** — hier steht nur die Kurzfassung.

### Neu

- **Einrichtung: dein Gerät zuerst.** Du tippst **Das ist mein Akku** bzw. **Das ist mein Wechselrichter** und beantwortest drei Fragen. Kennt Soalex die Marke, kommen alle Einträge aus dem Gerätewissen — auch das Vorzeichen des Akku-Sensors. „So steuert Soalex …" zeigt jede Zuordnung in Worten mit Live-Wert; eine Liste öffnet nur noch **Ändern**. → [Soalex einrichten](https://soalex.de/anleitung/einrichtung/)
- **Der Funktionstest beweist, statt nur zu bestätigen.** Soalex fährt jede Richtung an, aus und wieder an, und dein Stromzähler entscheidet, z. B. „200 W angefordert — dein Zähler zeigte 191 W mehr Bezug." Was gerade nicht geht (Akku an seiner Grenze, Wechselrichter schläft), steht als „Jetzt nicht prüfbar" da und prüft Soalex später im Betrieb selbst. Unter Einstellungen → Anlage zeigt jedes Gerät danach seine Prüfpunkte — auch Geräte, die du vor dem Update eingerichtet hast. → [Funktionstest](https://soalex.de/funktionen/funktionstest/)
- **Diagnose an Alex senden.** Über **Feedback geben** ganz unten auf der Startseite geht deine Diagnose mit einem Klick an Alex, du bekommst einen Fallcode. Soalex sendet nie von selbst; die Regelung läuft weiter 100 % lokal. Was im Paket ist und wie lange Alex es aufbewahrt, steht direkt über dem Knopf. → [Diagnose an Alex senden](https://soalex.de/funktionen/diagnose-senden/)
- **Sonne übrig mit Solar-Prognose.** Du wählst die Prognose je Gerät unter Einstellungen → Anlage selbst (Raten am Namen entfällt). Damit starten Geräte unter „Sonne übrig" auch, wenn Soalex die Einspeisung auf null hält, und ein Akku mit eigenen Modulen gibt früher an die anderen ab. Am Tag danach zeigt die Karte, ob die Prognose getroffen hat. → [Solar-Prognose](https://soalex.de/funktionen/solar-prognose/) · [Sonne übrig](https://soalex.de/funktionen/sonne-uebrig/)
- **Günstig laden (Alpha, ab Werk aus).** Mit dynamischem Tarif lädt Soalex den Akku nur in den Viertelstunden aus dem Netz, in denen es sich nach Verlusten lohnt, und kann ihn für teure Stunden aufheben. Die Karte sagt in einem Satz, was Soalex vorhat, und zeigt im Rückblick, was es gebracht hat. → [Günstig laden](https://soalex.de/funktionen/guenstig-laden/)
- **Pausieren aus Home Assistant.** Der Schalter `input_boolean.soalex_steuerung` wirkt wie „Pausieren" und „Fortsetzen" in Soalex. Ein Neustart setzt eine pausierte Anlage nie fort. → [Pausieren aus Home Assistant](https://soalex.de/funktionen/#pausieren)

### Verbessert

- **Soalex verwendet sein offizielles Logo und klare Farben für Bedienung, Hinweise und Fehler.** → [Farben und Logo](https://soalex.de/funktionen/#farben-und-logo)

- **Einstellungen → Anlage zeigt jedes Gerät als Karte**, zugeklappt mit drei Zeilen, ob alles stimmt; „Anschluss ändern" sitzt auf der Karte. → [Solar-Prognose](https://soalex.de/funktionen/solar-prognose/)
- **Einstellungen → Verhalten ist eine Treppe in drei Stufen:** 1 · Nulleinspeisung, 2 · Sonne übrig nutzen, 3 · Günstig laden. Jeder Akku hat eine eigene Zeile, der Live-Screen schlägt mit genau einer Karte den nächsten Schritt vor. → [So bedienst du Soalex](https://soalex.de/funktionen/)

### Geändert — bitte einmal prüfen

- **Der alte Einrichtungs-Assistent ist weg.** „Anschluss ändern" öffnet die neue Ansicht und prüft deine gespeicherte Auswahl gegen das Gerätewissen. Von selbst stellt Soalex nichts um.
- **Soalex prüft auch deine bestehende Auswahl** (z. B. Pack-Ladestand statt Geräte-Ladestand, Gesamtsensor als Akku-Sensor) und meldet es auf der Karte des Geräts. Gesperrt oder umgestellt wird nichts.
- **Soalex schreibt nur noch auf Watt-Zahlen.** Ein Stellwert in Sekunden, Prozent, kWh oder kW wird nicht mehr beschrieben; die Karte des Geräts sagt dann, was zu tun ist.
- **Wallbox-Sperre, zweiter Haus-Akku und „So prüft Soalex die Befehle" stehen jetzt unter Einstellungen → Anlage.** Deine Einträge bleiben unverändert.
- **Hast du Geräte unter „Sonne übrig"**, lernt Soalex deinen Verbrauch einmal neu (etwa drei Tage). So lange plant „Günstig laden" noch nicht.
- **Entfernt:** die Karte „Lade-Empfehlung" und die Zeile, ob die Sonne von heute noch in den Akku passt — ersetzt durch „Günstig laden".

### Behoben

- **Akkus mit Befehls-Watchdog** (z. B. Hoymiles MS-A2) fielen bei ruhigem Zähler kurz auf 0 W — Soalex frischt den Befehl jetzt mit eigener Uhr auf.
- **Ein Akku an seiner eigenen Untergrenze** wurde nachts immer wieder angefragt; Soalex wartet jetzt immer länger und sagt dir, auf welchen Wert du die Grenze stellen solltest.
- **„Konfiguration zurücksetzen"** ließ die Geräte mit dem letzten Befehl weiterlaufen. Jetzt stellt Soalex vorher alle Geräte auf 0 W.
- **Dein PV-Wechselrichter stand still, während die Akkus entluden** — er deckt den Bedarf jetzt zuerst, auch ohne Prognose. Beim günstigen Laden regelt Soalex ihn nicht mehr auf 0 W ab.
- **„Dein Akku setzt den Soll-Wert zurück"** kam bei Marstek und Zendure zu Unrecht.
- **Geräte unter „Sonne übrig" mit „erst bei vollem Akku"** starteten nie, weil der Akku bei 99 % hängen blieb.
- **Wechselrichter bekamen Akku-Texte** in Einrichtung, Funktionstest und Live-Screen.
- **Ein SolakonONE blieb nach dem Funktionstest im Lade-Modus.**
- Dazu viele kleinere Korrekturen an Funktionstest, Anzeige und „Günstig laden" — die vollständige Liste steht auf der [Release-Seite](https://soalex.de/neu/0-1-188/#behoben).

## 0.1.187 — 2026-10-05

Headline: **Soalex sagt, was wirklich passiert — und schaltet jetzt Geräte bei Überschuss.** Die meisten Einsendungen dieser Runde hatten dieselbe Form: Ein Gerät tat etwas anderes als befohlen (Zähler still, Sollwert zurückgesetzt, Akku an seiner eigenen Grenze, falscher Sensor), und die Anzeige blieb ruhig. Soalex erkennt diese Fälle jetzt, sagt es dir und verteilt die Leistung auf die Geräte, die tatsächlich liefern. Dazu kommen zwei neue Funktionen: Geräte, die bei Sonnenüberschuss laufen, und „Sonne vor Akku" für Wechselrichter mit eigenen Modulen.

### Neu

- **Geräte bei Sonnenüberschuss einschalten.** Unter Einstellungen → Anlage legst du Geräte an, die Soalex bei Überschuss ein- und ausschaltet — als „Heizt oder lädt" (Heizstab, Warmwasser), „Hat einen Kompressor" (Klima, Wärmepumpe, mit Ruhezeit zwischen zwei Starts) oder „Läuft ein Programm" (Waschmaschine: Soalex gibt nur frei, gestoppt wird nichts). Die Reihenfolge legst du fest („Wer bekommt den Überschuss zuerst?"), und unter Verhalten → Deine Anlage bestimmst du, ob die Geräte erst bei vollem Akku oder schon ab einem Ladestand dran sind. Jedes Gerät hat eine eigene Zeile auf der Startseite. Hängt deine Anlage an einem begrenzten Wechselrichter ohne Solar-Prognose, schaltet Soalex keine Geräte ein — es kann dort nicht sehen, wie viel Sonne wirklich übrig wäre. → [Status-Meldungen: Geräte für Überschuss](https://soalex.de/hilfe/status/#geräte-für-überschuss)
- **Sonne vor Akku.** Hast du einen Wechselrichter mit eigenen Modulen und dazu einen Akku, kannst du beim Wechselrichter eine Solar-Prognose (Watt) eintragen. Dann deckt er den Bedarf zuerst, so weit die Sonne reicht, und der Akku übernimmt nur den Rest — statt dass der Akku entlädt, während der Wechselrichter begrenzt wird. Nachts (Prognose 0 W) ändert sich nichts. → [Anleitung: PV-Wechselrichter](https://soalex.de/anleitung/akkus/#pv-wr)
- **Feedback mit Diagnose in zwei Schritten.** Unter Einstellungen → „Feedback an Alex" lädst du zuerst die Diagnose-Datei herunter und öffnest danach das Formular, in das du sie hochlädst. Soalex selbst sendet weiterhin nichts. → [Anleitung: Nach dem Einrichten prüfen](https://soalex.de/anleitung/akkus/#pruefen)

### Behoben — wenn ein Gerät nicht tat, was es sollte

- **Stiller Stromzähler: der Akku lief stundenlang blind weiter.** Meldet der Zähler keinen neuen Wert, ohne „nicht verfügbar" zu werden, bekam Soalex nichts mit — in einem Fall stand eine Tibber-Pulse-Bridge 8,9 Stunden still, und der Akku entlud 6,5 Stunden lang weiter 418 W (Ladestand 42 → 19 %). Soalex prüft jetzt im Hintergrund, ob der Zähler wirklich still ist, sagt nach 15 Minuten „Soalex bekommt seit … keine neue Messung von deinem Smart Meter" und nimmt den Akku auf 0 W zurück. Kommt wieder ein Wert, regelt Soalex von selbst weiter.
- **SolakonONE setzte den Sollwert nach kurzer Zeit auf 0.** Ursache ist die Einstellung „Fernsteuerung Zeitüberschreitung" am Gerät. Die Einrichtung liest sie jetzt aus, warnt bei weniger als 60 Sekunden und stellt sie auf Klick auf 3600 s. „Modus überschreiben" lässt sich nicht mehr als Freigabe-Schalter eintragen — es ist kein Schalter, sondern eine zweite Ansicht auf dieselbe Steuerung.
- **Pausieren ließ den letzten Befehl stehen.** Die automatischen Schutz-Pausen hielten nur die Regelung an — der Akku entlud mit dem letzten Wert weiter. Auch die normale Pause fuhr einen entladenden Marstek oder Zendure nicht herunter. Jetzt fährt jede Pause alle Geräte auf 0 W, und „alle Geräte am Ruhewert" steht erst da, wenn die 0 W bestätigt sind.
- **Beim Pausieren fuhr Soalex manche Akkus kurz in die Gegenrichtung.** Bei Akkus mit einem einzigen Sollwert, dessen Vorzeichen umgekehrt gezählt wird (z. B. Hoymiles MS-A2), und bei Akkus mit Modus-Umschalter (z. B. SolakonONE) las das Herunterfahren den aktuellen Wert falsch: Ein ladender Akku bekam für eine Sekunde einen Entlade-Befehl, bevor er auf 0 W ging — bei jeder Pause, auch bei der automatischen. Das Herunterfahren liest den Sollwert jetzt für alle Akku-Typen richtig herum und geht nur noch in Richtung 0.
- **Ein Gerät mit wechselnder Obergrenze blieb auf seinem Wert stehen.** Lag ein Befehl über der Grenze, die das Gerät gerade meldet (bei manchen hängt sie vom Modus ab), lehnte Soalex ihn ab und schrieb gar nichts mehr. Jetzt kappt Soalex auf die Grenze und regelt weiter.
- **Hängende Befehle an Home Assistant blieben unsichtbar.** Lief ein Befehl immer wieder in eine Zeitüberschreitung, versuchte Soalex es endlos, und nichts zeigte das an. Jetzt wartet Soalex zwischen den Versuchen; nach drei Zeitüberschreitungen in Folge gilt das Gerät als nicht erreichbar, das wird angezeigt, und die anderen Akkus übernehmen, bis es wieder antwortet.
- **Ein Akku an seiner eigenen Entladegrenze bekam stundenlang Leistung zugeteilt.** Stellt der Akku selbst unterhalb eines Ladestands ab (z. B. Marstek bei 13 %, während in Soalex 10 % eingestellt sind), schickte Soalex ihm bis zu zwölf Stunden lang den Entlade-Befehl, und die übrigen Akkus sprangen nicht ein. Liefert ein Akku nahe seiner Grenze drei Minuten lang nichts, gibt Soalex die Leistung jetzt an die anderen Akkus und probiert ihn später wieder.
- **Nach einem Neustart wusste Soalex nicht mehr, was dein Akku gerade tut.** Wird das Add-on neu gestartet (Update, Home-Assistant-Neustart, Host unter Speicherdruck), hält der Akku seinen letzten Befehl, Soalex ging aber von 0 W aus. Solange der Zähler dadurch ruhig blieb, schrieb Soalex nichts mehr — in einer gemessenen Nacht 2,5 Stunden lang, während der Akku unbemerkt weiter 556 W lieferte; der erste neue Befehl sprang dann vom falschen Nullpunkt aus. Soalex liest den tatsächlichen Sollwert jetzt beim Start von der Hardware zurück (für alle Akku-Typen, bisher nur für Ausgangs-gesteuerte Wechselrichter) und frischt ihn wie gewohnt auf.
- **Akkus, die einen Befehl nach einer Minute vergessen, luden mit Unterbrechungen.** Steht der Akku-Befehl still (z. B. volle Leistung), frischt Soalex ihn regelmäßig auf. Das geschah bisher je nach Anlage erst nach 90 bis 100 Sekunden — ein Hoymiles MS-A2 verwirft den Befehl aber schon nach rund einer Minute, lud dann bis zur nächsten Auffrischung gar nicht, und Soalex hielt das für „Akku nimmt nichts auf“ und pausierte. Soalex frischt den Befehl jetzt alle 45 Sekunden auf (nie schneller als deine „Pause zwischen Anpassungen“); unter „Befehl auffrischen“ kannst du weiterhin einen eigenen Wert setzen.
- **Während das Auto lud, hielt Soalex deinen PV-Wechselrichter auf 0 W.** Die Wallbox-Sperre („Akku nicht entladen, solange das Auto lädt“) galt auch für einen reinen PV-Wechselrichter ohne Akku — dessen „Entladen“ ist aber seine Solar-Einspeisung. Genau in der Zeit, in der die Sonne das Auto hätte laden können, blieb sie ungenutzt, und das Auto zog den Strom aus dem Netz. Die Sperre gilt jetzt nur noch für Akkus (auch für einen Akku hinter einem Wechselrichter); dein PV-Wechselrichter speist weiter ein. Die Zeile „Wallbox lädt — dein Akku gibt gerade keinen Strom ab“ erscheint nur noch, wenn wirklich ein Akku zurückgehalten wird.
- **Ein schlafender PV-Wechselrichter bekam nachts die ganze Last.** Waren die Akkus leer, teilte Soalex den Bedarf einem Wechselrichter zu, der nachts gar nicht erreichbar ist — mit Hunderten fehlgeschlagenen Befehlen pro Tag und der Anzeige „deckt deinen Verbrauch". Solange sein Leistungssensor nicht verfügbar ist, bekommt er jetzt nichts zugeteilt. Umgekehrt nimmt Soalex einen Wechselrichter bei voller Sonne nicht mehr zehn Minuten lang heraus, nur weil er sein neues Limit verspätet meldet.

### Behoben — Akku-Sensor und Anzeige

- **Ein falsch gewählter Akku-Sensor löste Pausen am laufenden Band aus.** War als Akku-Leistungssensor in Wahrheit der Stromzähler unter anderem Namen gewählt, sah Soalex beim Laden „der Akku nimmt nichts auf“ und pausierte dreimal in einer halben Stunde. Soalex erkennt jetzt auch einen Sensor, der Wert für Wert die Zählerwerte liefert, und sagt das statt zu pausieren. Außerdem hebt ein einzelner Messausreißer die Erkennung „dieser Sensor sieht nur eine Richtung“ nicht mehr auf.
- **Die Prüfung „Sensor unplausibel" konnte einen Akku verdecken, der wirklich nichts lieferte.** Sie greift jetzt nur noch, wenn sich der Ladestand in Befehlsrichtung bewegt hat; steht der Ladestand, bleibt die Prüfung „Akku liefert nicht" scharf. Akkus mit eigenen Modulen werden nicht mehr pausiert, solange ihr Ladestand steigt. Ein bereits erkannter Sensor-Befund übersteht jetzt einen Neustart.
- **Schon eingetragener Stromzähler als Akku-Sensor** wird jetzt auch bei bestehenden Einrichtungen erkannt, nicht nur beim neuen Auswählen.
- **„Aktuell mit 1500 W", obwohl der Akku-Sensor nichts meldete.** Die Startseite zeigte in dem Fall den Befehl als Lieferung. Jetzt steht dort „kein Messwert", und meldet der Sensor eines befohlenen Akkus drei Minuten lang nichts, sagt Soalex „Dein Akku antwortet nicht — sein Leistungssensor meldet nichts".
- **Die Startseite nennt deine tatsächliche Hardware** (nicht „Wechselrichter" bei reinen Akku-Anlagen) und den Namen, den du deinem Akku gegeben hast, statt des Home-Assistant-Gerätenamens.
- **„Stunden auf null gehalten"** zählt nur noch die Zeit, in der Soalex tatsächlich lief — eine Unterbrechung durch Neustart zählte bisher mit.
- **Akku-Sensor-Warnung „sieht aus wie ein PV-Strang“ traf Anker- und Zendure-Sensoren zu Unrecht.** Ein Sensor wie `solarbank_akkuleistung` wurde wegen des Wortteils „solar“ verdächtigt und aus dem automatischen Vorschlag gestrichen. Produktnamen werden jetzt vor der Prüfung ausgeblendet.

### Behoben — Einrichtung, Tests und Betrieb

- **Der Funktionstest ließ bei Akkus mit getrennter Lade- und Entlade-Leistung den Entlade-Wert stehen.** Er setzt jetzt beide auf 0 und prüft das. Ein unbestätigter Befehl erscheint als Warnung statt als „bestanden".
- **Nach einem Reaktionstest vergaß Soalex den Sollwert, den der Test wiederhergestellt hatte.** Behoben.
- **Zendure: als Modus-Schalter wurde der Notstrom-Modus vorgeschlagen** statt „acMode". Bei einem Modus-Schalter ohne Lade-/Entlade-Optionen warnt die Einrichtung jetzt.
- **Stromzähler und Haus-Akku:** Die Einrichtung prüft am Verlauf der letzten 24 Stunden, ob der gewählte Sensor Bezug positiv und Einspeisung negativ zählt. Die Solar-Prognose nimmt nur noch Sensoren in W oder kW an.
- **Diagnose:** Der Export bricht bei großen Datenbanken jetzt wirklich nach der Wartezeit ab, statt bis zu zehn Minuten ohne ein Byte zu hängen. Der Fehler-Tab hängt nicht mehr mit endlosem Ladebalken. Die nächtliche Aufräum-Runde sperrt die Datenbank nicht mehr für 25 Sekunden.
- **Home-Assistant-Backup:** Logs und temporäre Diagnose-Dateien sind ausgenommen, das Backup wird kleiner.

### Verbessert — Akku-Sensor richtig wählen

- **Der Funktionstest prüft jetzt auch deinen Akku-Leistungssensor.** Bisher hieß „bestanden“ nur, dass der Akku den Befehl angenommen hat. Jetzt steht für den gewählten Sensor eine eigene Zeile da: folgt er dem Befehl, bewegt er sich gar nicht, misst er nur eine Richtung — oder zeigt er dieselben Werte wie dein Stromzähler. Bei einem Befund führt „Leistungssensor ändern“ direkt zum Feld, und der Akku-Sensor ist als eigene Linie im Test-Diagramm zu sehen. → [Funktionstest](https://soalex.de/funktionen/funktionstest/)
- **Zuerst der Stromzähler.** Beim ersten Einrichten wählst du den Stromzähler jetzt vor den Akku-Feldern — an ihm prüft Soalex alles andere. → [Anleitung: Der Netzzähler](https://soalex.de/anleitung/akkus/#zaehler)
- **Soalex rät keinen Akku-Sensor mehr.** Vorgeschlagen wird nur noch ein Sensor desselben Geräts. Bei Zendure schlägt Soalex keinen Sensor vor, der nur Laden oder nur Entladen zeigt; gibt es keinen gemeinsamen, verweist der Wizard auf die Anleitung, wie du in drei Minuten einen anlegst. → [Anleitung: Zendure-Akku-Sensor anlegen](https://soalex.de/anleitung/zendure-akku-sensor/)
- **Hinweis, wenn der Akku-Sensor wie der Stromzähler aussieht** — schon beim Auswählen, und auf der Startseite führt „Leistungssensor ändern“ jetzt direkt zum Sensor deines Akkus statt zur Diagnose. → [Anleitung: Der Netzzähler](https://soalex.de/anleitung/akkus/#zaehler)
- **Als Stellwert tauchen keine Hilfswerte mit fremder Einheit mehr auf** (z. B. ein Strompreis in ct/kWh). → [Anleitung: Was Soalex pro Akku braucht](https://soalex.de/anleitung/akkus/#felder)

## 0.1.186 — 2026-09-23

Headline: **Soalex sagt jetzt, wenn dein Akku nicht mehr antwortet.** Das war das Muster fast aller Einsendungen dieser Runde — der Akku stand still oder tat das Falsche, die Anzeige blieb ruhig, und gemerkt habt ihr es am Stromzähler. Dazu drei Einrichtungs-Fallen, die still falsche Werte erzeugt haben, und ein Diagnose-Export, der endlich zuverlässig startet. Jeder Punkt unten geht auf eines eurer Diagnose-Pakete zurück.

### Behoben — wenn der Akku nicht tat, was er sollte

- **Stiller Ausfall: Soalex zeigte den Befehl statt der Messung.** Nach einem IP-Wechsel war ein Akku fast sechzehn Stunden nicht erreichbar — Ladestand seit zwölf Stunden eingefroren, Leistungssensor tot. Soalex befahl nachts entladen und morgens laden, beides verpuffte, und die Anzeige sah normal aus (in dieser einen Nacht: 3,75 kWh aus dem Netz und 31 kWh eingespeist statt geladen). Steht der Ladestand jetzt still, obwohl Soalex den Akku nachweislich fährt, sagt es das nach drei Minuten im Klartext — „Dein Akku antwortet nicht" — und verteilt die Leistung so lange auf die übrigen Akkus, statt sie weiter an einen zu schicken, bei dem nichts ankommt.
- **Große Akkus standen nachts in einer Sperre.** Der Plausibilitäts-Check rechnete mit angenommenen 5,1 kWh Kapazität. Bei einem 14,7-kWh-Speicher passte damit alle knapp vier Minuten etwas „nicht zusammen"; in einer gemessenen Nacht stand der Akku über neunzig Prozent der Zeit blockiert. Soalex rechnet jetzt nur noch mit einer Kapazität, die es wirklich kennt — und lässt den Check ganz weg, wenn es keine kennt.
- **Falscher Alarm „Akku liefert nicht" bei einseitigen Leistungssensoren.** Misst euer Sensor nur eine Richtung (bei manchen Ladegeräten und Zendure-Vorlagen der Fall), zählte Soalex die Messwerte am Befehl statt am Vorzeichen — und schützte dadurch die falsche Richtung. Ergebnis waren Fehlalarme und Schutz-Pausen auf gesunden Anlagen. Die Erkennung braucht jetzt echten Beleg in beiden Richtungen und nimmt ihn zurück, wenn er sich nicht bestätigt.
- **Lade- und Entladegrenze sind jetzt getrennt.** Wer für das Laden mehr als 800 W eingestellt hatte, konnte seine Einspeisegrenze beim Entladen nicht mehr halten (in einem Fall 49 Entladungen über der Grenze). Du kannst beide Richtungen jetzt getrennt begrenzen; trägst du nichts ein, gilt weiter deine „Maximum-Leistung" für beides. Zusätzlich behoben: eine Entladung wurde intern gegen die *Lade*grenze geprüft und konnte daran unsichtbar scheitern.
- **Geräte, die nach einem Befehl kurz nicht mehr annehmen.** Manche Akkus — vor allem über Modbus und bei Anker — weisen eine Anpassung ab, wenn die vorige noch keine halbe Minute her ist. Das galt bisher als Fehler und löste Schutz-Pausen aus. Soalex lernt jetzt die tatsächliche Wartezeit deines Geräts und behandelt sie als das, was sie ist: kurz warten. Ein Stopp geht davon unberührt sofort raus.
- **Mehrere Akkus: fairere Reihenfolge.** Ein Akku ohne eigene Messwerte übernimmt jetzt die gemessene Reaktionszeit seines schnellsten baugleichen Geschwisters. Vorher konnte er hinten einsortiert werden, kaum Anpassungen bekommen — und damit nie die Messwerte sammeln, aus denen er nach vorne gekommen wäre.
- **Nach einem Tausch des Ladestand-Sensors lief der Akku still ohne Ladestand weiter.** Die neue Sensor-Zeile wurde nicht in Betrieb genommen und vom Akku-Pool ignoriert. Behoben, auch rückwirkend beim Start für bestehende Installationen.
- **Akku-Kachel zeigte die falsche Richtung.** In längeren Ruhephasen stand dort „lädt" mit positivem Wert, obwohl der Akku entladen sollte.

### Behoben — Einrichtung

- **Der Smart Meter ließ sich als Akku-Leistungssensor eintragen.** Der Klassiker dieser Runde: einmal verwechselt, und Soalex misst den ganzen Haushalt statt des Akkus — in einem Setup 4 360 falsche „liefert nicht"-Meldungen und 331 falsche „Eigenmodus"-Meldungen. Das wird jetzt abgelehnt, und der automatische Vorschlag schließt deinen Zähler aus.
- **Freigabe-Schalter, der zu einem fremden Gerät gehörte.** Stand im Freigabe-Feld versehentlich eine Auswahl deiner Wallbox oder deines Wechselrichters (EVCC, SolakonONE „Modus überschreiben"), hat Soalex sie bei **jeder** Anpassung mitgeschaltet — in einem Fall wurde so bei jedem Schreibvorgang der Wallbox-Mindeststrom auf 1 A und einphasig gestellt. Soalex erkennt das jetzt, sagt es dir und leert das Feld auf einen Klick — in der Einrichtung wie in Einstellungen → Anlage.
- **Funktionstest bricht nicht mehr mit einem rohen Fehlertext ab,** wenn dein Gerät zwischen zwei Schritten eine Wartezeit verlangt: Soalex wartet sie ab und versucht es einmal erneut. Scheitert es trotzdem, steht da ein Satz statt einer Fehlermeldung aus dem Innenleben.
- **Funktionstest sagt dir, wenn dein Gerät den Soll-Wert selbst zurücksetzt** — das ist der häufigste Grund dafür, dass ein technisch korrekt eingerichtetes Gerät trotzdem nicht folgt (Hersteller-App, HEMS oder ein interner Modus regeln dagegen).
- **Anker Solarbank:** Die Einrichtung weist jetzt darauf hin, dass der Benutzermodus am Gerät auf „Benutzerdefiniert" stehen muss — ohne ihn existieren die Steuer-Entities gar nicht.
- **Nach einem reinen Sensor-Tausch** bietet Soalex den Funktionstest an, statt ungetestet weiterzulaufen („Ohne Test weiter" bleibt möglich).

### Verbessert — Diagnose und Anzeige

- **Der Diagnose-Export startet sofort.** Bisher lief die ganze Vorbereitung, bevor der Browser das erste Byte sah — auf manchen Systemen minutenlang, weshalb der Download mit „Netzwerkfehler" gar nicht erst anlief. Dazu: Die Datei ist rund achtmal kleiner (aus 53 MB werden 6), sie wird am Ende auf Vollständigkeit geprüft, und wenn der Download in der Companion-App hängen bleibt, gibt es einen „Direkt im Browser laden"-Fallback.
- **Hinweis „Seite neu laden" bei einer neuen Version.** Nach einem Update zeigte der Browser teils stundenlang die alte Oberfläche — inklusive fehlender neuer Funktionen, die dann als „Update hat nicht geklappt" ankamen. ⚠️ Dieser Hinweis kann bei *diesem* Update noch nicht greifen, weil die zwischengespeicherte Seite von 0.1.185 ihn noch nicht kennt: Bitte nach dem Update einmal hart neu laden (Strg+F5, am Handy die Seite neu aufbauen). Ab dem nächsten Update meldet es sich von selbst.
- **Die Status-Helfer heißen jetzt „(nur Anzeige)".** Sie sehen aus wie Schalter, sind aber reine Anzeige — eine Automation, die darüber auf „pausiert" stellte, hat Soalex nicht angehalten, während es weiter regelte. Wie du Soalex wirklich pausierst, steht jetzt in der Dokumentation.

## 0.1.185 — 2026-09-18

- fix(akku): Vorzeichen-Verdacht braucht Evidenz, PV-Deckung ist keine Nicht-Lieferung
- fix(diagnose): Diag-Export startet sofort und haengt nie mehr (BUG-0100)
- fix(8.25): Wallbox-Entladesperre haelt keine Ladung gegen Netzbezug fest (BUG-0099)
- fix(review): Nacht-Gate-Gleichheitsfall, Merit-θ-Fallback, Vorzeichen-Hinweise entkoppelt
- docs(review): Gesamt-Review auf den Stand 12.09. fortgeschrieben
- fix(beta-welle): BUG-0081/0093/0094/0096/0005 — Nacht-Gate-Boden, Vorzeichen-Vorschlag, Merit-θ, Schreib-Sparen
- docs(review): Gesamt-Review aller Epics 2026-09-10 — Synthese + 16 Einzelberichte
- fix(wizard): OverflowError im Live-Echo-Parser
- perf(loops): Verbraucher-Tick ohne DB-Verbindung, Lade-Berater still ohne Preisquelle
- fix(ui): Euro-Erklärung nach BUG-0089 — nur an überwiegenden Lade-Tagen
- fix(ui): Klartext für fünf Backend-Reasons ohne Mapping
- fix(settings): BUG-0093 — Vorzeichen umkehren per Klick, Verdacht folgt dem eingestellten Wert
- fix(diagnose): BUG-0095 — Echo-Nachlauf ist kein Fehler, Helper-Warnungen gedrosselt
- ci(release): Beta-Token vor dem Taggen mit echtem Probe-Push prüfen

## 0.1.184 — 2026-09-11

Dieses Update enthält auch alles aus **0.1.183** — die Version ist wegen einer Panne bei der Auslieferung nie bei euch angekommen. Headline: **ein neuer, deutlich aufgeräumterer Live-Screen** und **Fixes für drei Fälle, in denen der Akku unbemerkt das Falsche tat**: morgens nicht lud, nach einem Stopp weiter aus dem Netz lud oder fälschlich als „im Eigenmodus" galt. Fast jeder Fix unten geht auf einen Diagnose-Export aus der Beta zurück.

### Neu

- **Neuer Live-Screen „Drei Register".** Oben der Zustand in einem Satz, dazu eine Null-Linie, die zeigt, wie nah Soalex deinen Netzbezug an deinem Ziel hält (eine Abweichung ist kein Alarm). In der Mitte „Heute": wie viele Stunden Soalex auf null gehalten hat. Unten deine Anlage als Geräte-Zeilen — „Soll / liefert" erscheint nur, wenn ein Gerät mehr als 30 W vom Sollwert abweicht. Erklärtexte, Diagramm und Verlauf liegen hinter Aufklappern, ob Soalex läuft, zeigt ein kleiner Chip oben. Der Screen ist dadurch nur noch rund zwei Bildschirmhöhen lang.
- **Dynamischer Stromtarif.** Unter Einstellungen → Verhalten → Stromkosten kannst du statt eines festen Bezugspreises jetzt eine Preis-Entity wählen (z. B. Tibber oder aWATTar, auch mit Tageskurve). Soalex zeigt dir direkt eine Vorschau des erkannten Preises.
- **Lade-Berater (nur Anzeige).** Mit dynamischem Tarif sagt dir eine Karte im Live-Screen, ob sich Laden aus dem Netz vor der Nacht lohnt und in welchem Zeitfenster der Strom am günstigsten ist. Der Berater steuert bewusst nichts — er zeigt nur, was er tun würde.
- **Feedback-Karte.** Nach 14 Tagen Betrieb fragt dich der Live-Screen einmal kurz, wie es mit Soalex läuft. Die Antwort bleibt lokal auf deinem System und kommt nur mit, wenn du einen Diagnose-Export schickst. „Später" blendet die Karte für 30 Tage aus.

### Behoben

- **Akku startete morgens nicht („SoC-Fehler"), bis zum Neustart.** Blieb der Ladestand über Nacht unverändert und endete morgens eine kurze Ladung, bevor der Akku einen neuen Ladestand meldete, hielt Soalex den korrekten Wert für veraltet und wartete bis zum nächsten Neustart. Soalex zählt jetzt nur noch die Zeit, in der der Akku tatsächlich geladen oder entladen wurde — ein ruhender Akku, dessen Ladestand sich nicht bewegt, gilt nie mehr als „Ladestand fehlt". Der Fix aus 0.1.181 hatte genau hier noch eine Lücke.
- **Akku lud nach einem Stopp weiter aus dem Netz.** Kamen zwei Befehle in derselben Sekunde (z. B. eine Nachregelung und der Stopp des Entlade-Zeitfensters), merkte sich Soalex den falschen Stand: der Akku lud weiter, Soalex glaubte 0 W und schickte nichts mehr nach — im Feld bis zu anderthalb Stunden. Soalex gibt jetzt keinen neuen Befehl, solange der vorige noch unterwegs ist, und wiederholt den Stopp danach zuverlässig.
- **Falsches „Akku im Eigenmodus" am Leistungslimit.** Ein Akku, der an seiner Leistungsgrenze läuft (etwa 850 W, wenn 2500 W befohlen sind), wurde als fremdgesteuert gelesen und entsprechend gemeldet. Jetzt erkennt Soalex die Sättigung als das, was sie ist.
- **Die Meldung „Akku liefert nicht" verschwand von selbst.** Stand ein Akku stundenlang still, obwohl er liefern sollte, erkannte Soalex das zwar, hob die Meldung aber selbst wieder auf, sobald es dem Akku keinen Befehl mehr gab — sie war auf keiner Fläche sichtbar. Jetzt bleibt sie bestehen.
- **Akku-Leistungssensor wurde bei manchen Setups nie aktualisiert.** War der gewählte Leistungssensor ein anderer als der Bestätigungs-Sensor (häufig bei Zendure mit selbstgebautem Template-Sensor), abonnierte Soalex ihn nicht: sein Wert fror beim Start ein, der Wirkungs-Check und die Reaktionszeit-Messung liefen blind. Behoben.
- **Geräte mit Watchdog (z. B. Victron MultiPlus-II ESS):** „Befehl auffrischen" (Einstellungen → Verhalten → Akku → Profi-Einstellungen) lässt sich jetzt bis auf 5 s herunter einstellen, vorher war das Minimum 30 s. Geräte, die einen Sollwert verwerfen, wenn er nicht nach ~10 s erneuert wird, laden damit wieder zuverlässig. Der Auffrisch-Befehl geht dabei nie schneller raus als die eingestellte Pause zwischen Anpassungen.
- **„Heute gesteuert" zählte zu wenig.** Bei mehreren Akkus bis zu 40 % zu wenig, bei einem Akku rund 30 %. Der Zähler rechnet jetzt pro Akku und mit dem Sollwert, der im jeweiligen Zeitraum wirklich aktiv war. Die Euro-Zahl bewertet nur noch **entladene** Energie — nur sie ersetzt Netzbezug. Ein reiner Lade-Tag zeigt deshalb viele kWh, aber kaum Euro; das Geld entsteht beim Entladen.
- **SolakonONE: Freigabe-Schalter.** „Modus überschreiben" wird nicht mehr als Freigabe-Schalter vorgeschlagen (er ist ein konkurrierender Steuerkanal, keine Freigabe), und ein bewusst leer gelassener Freigabe-Schalter bleibt beim erneuten Öffnen der Einrichtung leer, statt still wieder befüllt zu werden.
- **Energie-Protokoll bei mehreren Akkus.** Ein nachts abgeschalteter PV-Wechselrichter setzte im internen Energie-Protokoll die Akku-Energie der ganzen Anlage auf null. Behoben — betrifft nur die Aufzeichnung, nicht die Regelung.

### Verbessert

- **Welcome-Karte** zeigt ohne ausreichende Daten keine „Genauigkeit: 0 %" mehr.
- **Pause-Bestätigung** schließt sich nicht mehr nach 5 Sekunden von selbst.
- **Fehler-Ratgeber** im Diagnose-Tab ohne interne Bug-Nummern, mit Verweisen auf Schalter, die es wirklich gibt.
- **Einrichtung:** Wechselst du beim Hinzufügen eines Akkus das Gerät, schlägt der Assistent auch Ladestand- und Leistungssensor neu vor — vorher blieb der Sensor des zuerst gewählten Geräts stehen.
- **Einstellungen:** Fehlermeldungen erscheinen als lesbarer Satz statt als roher Server-Text; bei „Befehl auffrischen" werden ungültige Werte schon beim Tippen abgefangen.
- **Größere Tippflächen auf dem Handy:** Zahlenfelder und „Zurücksetzen" in Verhalten, Filter im Diagnose-Tab.
- Aufräumarbeiten im Regler (Reste des früheren PI-Reglers entfernt) — ohne Verhaltensänderung.

## 0.1.183 — 2026-09-05

- fix(controller): BUG-0089 — „Heute gesteuert" zählte je nach Setup 30–40 % zu wenig
- docs(5.25): Verifikation am lebenden Objekt + UI-Test-Skript
- fix(controller): BUG-0088 — gesättigte Hardware ist kein Gegensteuern
- perf(replay): Ship-Gate-Lauf von ~4 h auf 32 min — Connection-Pool + Prozess-Parallelität
- docs(planning): Strategie Überschusssteuerung Verbraucher (2026-08-28)
- docs(lizenz): Amendment 2026-08-29 — Ablefy + Offline-JWT + Update-Jahr (Architektur/Epics/CLAUDE.md + 6 Epic-7-Stories)
- feat(5.25): Live-Screen „Drei Register" — Null-Linie, Halte-Stunden, Entkernung (+ Review-Fixes)
- refactor(controller): PI-Totholz Code-Phase — _pi_compute/_resolve_pi_tuning/_pi_integration_dt_s raus
- docs(claude): Stolpersteine aufräumen — tote Subsysteme kollabiert, Forensik in Story-Docs
- docs(10.11): AC-10-Korrektur — Negativ-Slots waren Zendure-Vorzeichen-Defekt, nicht die Decision-2-Lücke
- fix(ui+advisor): UI-Feldtest 0.1.182.107 — Berater-Zeiten in UTC (P1) + 4 Folgebefunde
- fix(controller+ui): BUG-0082 — Heartbeat-Boden 30→5 s für Watchdog-Hardware
- fix(review+ui): 5 Review-Findings am Freigabe-Schalter + P1/P2/P3 aus dem UI-Testlauf
- chore(worktree): offene Arbeit der Parallel-Session mitcommitten
- fix(controller): BUG-0086 — Soalex löscht seinen eigenen Alarm nicht mehr
- fix(diagnostics): ERROR_ADVICE-Einträge für die 11.1/11.3-Log-Keys
- docs(10.11): Story-Abschluss — E2 durchgeführt + AC-10-Feld-Verifikation dokumentiert
- feat(11.3): Lade-Berater read-only — pure Wertfunktion + Live-Karte, null Aktorik
- feat(tariff): Story 11.1 — Preis-Provider als Live-Naht + Entity-Picker (dynamischer Tarif)
- fix(wizard): BUG-0085 — Solakon "Modus überschreiben" nie als Freigabe vorschlagen
- fix(wizard): BUG-0085 — geleerter Freigabe-Schalter überlebt das Edit-Öffnen

## 0.1.182 — 2026-08-27

- docs(qa): Nacht-Review + Baseline-Notizen zum UI-Testlauf vom 24.08.
- fix(beta): BUG-0081 Nacht-Gate kappt die Ladung, BUG-0083 SoC-Nähe-Guard, BUG-0084 Helper-Clamp
- fix(wizard): Vorzeichen-Semantik am Akku-Leistungssensor — Labels folgen der Feedback-Achse
- fix(controller): Story 9.7b — Richtungs-Scope + Sustained-Relief-Release + Resume-Clear für die Haus-Eskalation (#9)
- docs(qa): Antwort-Sektion im UI-Testbericht — alle 7 Befunde umgesetzt (Commit-Tabelle)
- chore(tests): mypy-Fix am UI-02-Pin (cast auf app statt app.state)
- fix(wizard): UI-06 — Anzeigename auch im Erst-Setup, vorbefüllt aus dem Registry-Gerätenamen
- fix(anlage): UI-05 — Trucki-Klasse-output_only heißt wieder Akku, nicht „Wechselrichter (PV)"
- fix(ui): UI-04+UI-07 — Diagnose-Zyklen scrollen im eigenen Container, Touch-Ziele auf 44 px
- fix(wizard): UI-01 — Auto-Suggests laufen device-gescopet, kein Mischsatz und keine Fremd-Topologie mehr
- fix(funktionstest): UI-03 — Zielhardware-Karte zeigt im gescopten Add-Test nur die getestete Einheit
- fix(funktionstest): UI-02 — Entlade-Leg läuft auch nach Status-Stale-Recovery (fiel vorher still aus)
- docs(vorlage): Review-Härtung 2026-08-24 — 17 Funde (F1–F17, R1#4/#9) mit Commit-Tabelle
- perf(setup): F15 — ein Entity-Registry-Fetch pro /setup/entities statt zwei serieller Phasen
- fix(live): F5 — Eigenmodus-Handlungszeile unterscheidet die Latch-Quelle (Verhalten → Sensor-Check zuerst)
- fix(live): F4+R1#4 — Eigenmodus-Handlungszeile gewinnt auf open_loop und ist für Screenreader erreichbar
- fix(funktionstest): F14 — 5-Minuten-Button echt einmalig und nur wo er helfen kann
- fix(diagnose): F9 — Glossar-Eintrag „dispatched" rendert „Übernommen" statt des rohen Tokens
- fix(settings): F8+F13 — „automatisch gemessen" nur bei aktivem Auto-Takt, tp_s füllt den „antwortet"-Satz nicht mehr
- fix(live): F6+F7 — Mehrsystem-Erklär-Zeile zählt nur echte Akkus und behauptet keine starre Reihenfolge mehr
- fix(live): F2+F11+F16 — Schonfrist-Zusage nur wenn einlösbar, Reset räumt Trip-Stempel, Dauer statt Uhrzeit
- fix(wizard): F12+F17+R1#9 — Geräte-Gruppierung über die stabile device_id, auch bei Ein-Geräte-Setups
- fix(wizard): F3+F10 — Disabled-Hinweis auch im Empty-State, als ruhige Disclosure statt Domain-Rauschen
- fix(funktionstest): F1 — A.6 verlängert die Wartezeit jetzt wirklich (Timing-Replace + Wert-Match-Polling)
- docs(vorlage): ②-Welle — Umsetzungs-Tabelle (B, A.1–A.6) + Gate-Stand 2026-08-22
- chore(backend): ruff format auf den Dateien der Bug-Wellen 2026-08-20/22 (nur Formatierung)
- feat(wizard): A.2 — DevicePicker: Entities nach HA-Gerät gruppiert, Geschwister-Slots bevorzugen das Gerät des Lade-Eingangs
- feat(live): A.5 — Mehrsystem-Erklär-Zeile im Akku-Drill-down (Pool-Regel ehrlich erklärt)
- feat(wizard): A.1 — weiche Selbstregler-Warnung am Steuer-Aktor-Pick (BUG-0047-Familie)
- feat(wizard): A.6 — „Gerät braucht länger?": Funktionstest einmalig mit 5-Minuten-Fenster
- feat(wizard): A.4 — in HA deaktivierte Entities im Picker sichtbar (BUG-0032)
- feat(ux): Erklär-Pass — Pause-Ursache, Eigenmodus-Handlungszeile, θ/Takt getrennt, Status-Glossar
- feat(10.6): Prognose-Ebene pro Akku — Zuordnung über die HA-Geraetenamen
- fix(10.6): auto-erkannte PV-Quelle markiert den Clipping-Kandidaten
- feat(10.6): PV-Quelle pro Akku — direkter Sensor als Quelle Nr. 1, Auto-Detect ohne Onboarding-Frage, Tagesform pro Pool
- chore(ship-gate): Story 9.7 Slice B — Haus-Koordinations-Gate auf eingemessene Baseline (matrixcasper_0820 = 686 Starved-Ticks)
- fix(controller): Story 9.7 — Export-Realitäts-Gate für Haus-Akku-Clamp + Eskalations-Sperre (matrixcasper 8d6be943@08-20)
- docs(planning+qa): Epic-10-Stories 10.6–10.9 + Flotten-Review-Notes, Konzept-R8 Feld-Befunde Günstig-Laden-Test, Clipping-Konzept, Wizard-Führungs-Vorlage, QA-UI-Smoketest
- feat(epic-14): Stories 14.1/14.2 Clipping-Outlook + Schatten; fix(house-model): BUG-0077 Forecast-Plausibilitäts-Bänder + BUG-0078 foreign-source_sig-why
- fix(persistence): CI-Exit-Hang — Verbindung auch bei Nicht-OperationalError schließen
- fix(house_model): BUG-0054 — partieller Fold + Profil-Reset gegen die Lastprofil-Vergiftung
- chore(claude): /story-issue-Command — Test-Auftrag-Issues aus Story/Bug-Fix generieren, inkl. Anreicherung von Beta-Ingest-Issues
- fix(controller): BUG-0025 — richtungs-partielle Effektivitäts-Evaluation für einseitige Sensoren
- fix(persistence): BUG-0030/0068 Slice 1 — DB-Härtung unter Schreiblast
- chore(github): Test-Auftrag-Issue-Template für den UI-/Feld-Verifikations-Workflow
- test: mypy-strict-Fixups für die Bug-Welle (dispatch-Monkeypatch auf dispatcher-Modul, Controller-Return-Typ)
- fix(controller): BUG-0072 — Stunden-Deckel für den 9.6-Foreign-Write-Re-Assert
- fix(controller): 9.3-Anti-Flattern — Eskalations-Fenster eskaliert statt fix 300 s (BUG-0071-Dwell-Muster)
- fix(controller): BUG-0074 — MULTI-Nächte erzählen ehrlich (min/max_soc + Rail statt "Schritt zu klein")
- fix(controller): BUG-0075 — Readback-Demote feuert jetzt auch auf Mismatch-Stürme
- fix(executor): BUG-0073 — Entity-Range-Guard + Attempt-Epoche gegen ServiceCallError-Stürme
- fix(controller): SoC-Cap-Stop-Retry-Deadlock — Laden am leeren Akku wurde ausgehungert

## 0.1.181 — 2026-08-19

- feat(wizard): Sensor-Plausibilitäts-Schicht + Funktionstest beide Richtungen (Welle-2 Bausteine A+B)
- fix(effectiveness): Welle-2-Härtung — Resume-Deadlock (BUG-0069), feedback_implausible-Konsum + Sensor-Hero (BUG-0070), eskalierender Auto-Resume-Dwell (BUG-0071)
- fix(ci): frontend-builder-Stage auf --platform=$BUILDPLATFORM pinnen — npm ci deadlockte unter QEMU-arm64 (6-h-Job-Hang nach Cache-Verfall der 17-Tage-Pause)
- fix(beta): BUG-0064 SoC-Idle-Freshness-Kredit + BUG-0065 Richtungs-Effektivität & Verhaltens-Fremdregler-Latch (rabekatze F-1–F-3, observability-first)

## 0.1.180 — 2026-07-31

- fix(review): 9.6-Review-Fix-Welle 2026-07-31 — Latch-Slot-Bindung, Re-Assert-Commit-Fenster, Autorschafts-Härtung, fail-soft own_ha_user_id (+Doku-Nachträge 9.4/9.5/9.6)
- feat(9.6): Fremd-Write-Detektor auf Setpoint-Numbers — Autorschaft, Event-Re-Assert, ehrliche Multi-Akku-Anzeige, Diag-Setpoint-History

## 0.1.179 — 2026-07-29

- feat(wizard): Marken-Picker „Welchen Akku hast du?" — Recognition statt Topologie-Taxonomie
- docs(planning): Epic 11 ausformuliert (Preis-Naht, ehrlicher Euro, Schatten-Berater) + 3 Story-Specs + Epic-11-Context; QA-Tagesanalyse Eigeninstanz Multi-Pool 2026-07-27
- feat(10.11): Haus-Modell-Ehrlichkeit — Stale-Toleranz kausal gebunden, grid_only-Gate + Profil-Reset, DC-PV-Korrektur (output_only), battery_model_for-/pv_bias-Naht, Feedback-Implausibilitäts-Detektor
- fix(review): Review-Fix-Welle 2026-07-24 — HA-WS-Reject-Handling, Reconnect-Hydrate global, RFC-7807-Catch-all, SoC-Plausibilitäts-Guard, Funktionstest-Idle-Härtung
- feat(10.10): Energie-Slot-Ledger — 15-min-Wh-Wahrheit als energy_slots-Tabelle
- feat(ui): Live-Echo-/Klartext-Pass — formatMeasured-Single-Source, Dach-PV als Info-Baustein, Haus-Akku-Live-Vorschau, ehrliche Hero-Koordinationszeile

## 0.1.178 — 2026-07-25

Fokus: der Setup-Wizard wurde rundum erneuert — er scannt deine Anlage, kennt die gängigen Marken und zeigt unter jedem Auswahlfeld live, was Soalex gerade liest. Dazu eine Bug-Welle direkt aus euren Nacht-Diagnosen (Befehls-Schleifen, Neustart-Sprünge, Datenbank-Wachstum) und eine härtere Haus-Akku-Koordination.

### Neu

- **Der Setup-Wizard scannt deine Anlage und kennt deine Marke.** Beim Erst-Setup startet Soalex mit „Soalex hat in deinem Home Assistant gefunden … Passt das?" — Akku, Wechselrichter und Smart Meter werden vorerkannt, inklusive Marken-Erkennung (Marstek, Zendure, Anker, SolakonONE, Hoymiles, Growatt u. a.) mit passenden Vorbelegungen und einer marken-personalisierten Bestätigung. Die Auswahl läuft über übersichtliche Karten mit Piktogrammen statt langer Dropdowns, und eine Anlagen-Inventur („Was gehört zu deiner Anlage?") führt der Reihe nach durch alle Geräte. Wichtig dabei: Soalex filtert nichts mehr still weg — jeder aussortierte Sensor bleibt sichtbar mit einem Ein-Satz-Grund und ist trotzdem wählbar. Und wer lieber selbst auswählt: der manuelle Pfad ist an jeder Stelle einen Klick entfernt.
- **Live-Werte unter jedem Auswahlfeld im Setup.** Beim Einrichten zeigt Soalex jetzt direkt unter der Auswahl, was der gewählte Sensor gerade meldet: der Ladestand als „Dein Akku meldet gerade 67 %" (mit Warnung, wenn der Wert nicht nach einem Ladestand aussieht), die Lade-/Entladeleistung mit ihrem stellbaren Bereich („Gerade eingestellt: 0 W · stellbar 100–2400 W"), der Modus-Schalter mit seiner aktiven Option. Ein vertauschter Sensor, eine tote Entity oder ein falscher Schalter fällt damit im Setup-Moment auf — nicht erst im Betrieb als „Akku reagiert nicht". Der häufigste Beta-Stolperstein („die richtigen Sensoren auswählen") wird damit deutlich entschärft.
- **Ladestand-Grenzen gelten jetzt pro Akku.** Entlade- und Ladegrenze stellst du bei mehreren Akkus jetzt für jeden Akku einzeln ein (Einstellungen → Verhalten → Akku) — statt einer Grenze für die ganze Anlage.
- **Anker Solix & Co.: neue Stopp-Strategie „Kein Idle-Modus — Stopp schreibt 0 W".** Geräte, deren Modus-Auswahl keinen Ruhe-Modus kennt oder deren Steuer-Felder nur im Freigabe-Modus existieren (Anker Solarbank 3, Solix Max AC via Modbus), stoppen jetzt sauber über einen 0-W-Befehl, ohne den Betriebsmodus zu verlassen. Der Funktionstest entzieht sich dabei nicht mehr selbst die Freigabe (vorher: Timeout-Hänger im Setup), und beim Nachbearbeiten eines Akkus bleiben gespeicherte Modus-Optionen sichtbar, auch wenn die Integration sie gerade nicht liefert.
- **Diagnose-Paket deutlich ausgebaut.** Der Export enthält jetzt eine Kurz-Historie der wichtigsten Sensoren, Koordinations-Ereignisse als eigene Zeitreihe und pro Regel-Eintrag mehr Kontext (Sensor-Alter, Ladestand zum Zeitpunkt der Entscheidung). Support-Analysen brauchen damit deutlich weniger Rückfragen.

### Behoben

- **Abgelehnte Befehle brachten den Regler aus dem Takt — Schluss mit nächtlichen Befehls-Schleifen.** Schlug die Hardware-Bestätigung eines gelandeten Befehls fehl, plante Soalex intern vom veralteten Stand weiter — daraus konnten sich nachts stundenlange Wiederhol-Schleifen aufbauen (real gemessen: 681 vergebliche 0-W-Befehle in einer Nacht). Jetzt bleibt der interne Arbeitspunkt auch bei fehlgeschlagener Bestätigung synchron; die Schleife stirbt nach dem ersten Versuch.
- **Neustart startet entlade-nur-Wechselrichter am echten Limit statt bei „0 W angenommen".** Nach einem Add-on-Neustart kannte Soalex das aktuelle Limit eines entlade-nur-Wechselrichters (Trucki, Hoymiles-Limit) nicht und regelte vom falschen Startpunkt los. Jetzt liest Soalex beim Start das anliegende Limit und setzt dort sanft fort.
- **Setup-Wizard blockt Ausgangs-Felder als Ladeleistung.** Wer versehentlich eine Ausgangs-Leistungs-Number (z. B. `…_set_output`) als Ladeleistung wählte, bekam einen Akku, der nie lud — jetzt erklärt der Wizard den Fehler direkt am Feld und verweist auf die Topologie „Nur Ausgangs-Leistung steuerbar".
- **Akku-Leistungs-Sensor-Vorschlag greift nicht mehr zu PV-String- oder Gesamt-Sensoren.** Die Auto-Erkennung schlug in manchen Setups einen PV-String- oder Summen-Sensor als Akku-Leistung vor — mit der Folge, dass der „Akku reagiert nicht"-Check gegen den falschen Sensor prüfte.
- **Mehr-Akku-Setups: falsche „Rollen-Kollision"-Warnung entfernt.** Bei mehreren Akkus warnte das Log fälschlich vor doppelten Rollen — mehrere Akkus sind normal und melden jetzt nichts mehr.
- **Die Datenbank wächst nicht mehr unbegrenzt.** Routine-Einträge („nichts zu tun") sammelten sich mit ~20.000 Zeilen pro Tag; sie werden jetzt nach 7 Tagen aufgeräumt (beim ersten Lauf: ~69.000 Zeilen). Alle relevanten Einträge — Befehle, Schutz-Ereignisse, Messungen — bleiben wie bisher 30 Tage erhalten.
- **Ein hängender Befehl konnte die Steuerung eines Geräts dauerhaft blockieren.** Brach ein Schreibbefehl an ungünstiger Stelle ab (z. B. Verbindungs-Abriss mitten im Versand), blieb eine interne Sperre für dieses Gerät hängen — jeder weitere Befehl inklusive der Sicherheits-Stopps wartete dann für immer; nur ein Neustart half. Die Sperre wird jetzt in jedem Fall wieder freigegeben.
- **Nacht-Fenster stoppt keine laufende Ladung mehr.** Eine fast fertig eingeregelte Ladung nahe der Null-Linie wurde vom Entlade-Zeitfenster fälschlich als Entladung eingestuft und zyklisch auf 0 gestellt. Das Fenster unterscheidet jetzt sauber anhand des Arbeitspunkts.
- **Fehlermeldungen bei Befehls-Abbrüchen sind jetzt lesbar.** Reagierte die Hardware-Integration nicht rechtzeitig (Timeout), stand im Verlauf bisher eine leere Meldung („Vorbereitung fehlgeschlagen: …: "). Jetzt steht die Ursache dabei.
- **Zweit-Akku-Koordination: drei Feinschliffe aus dem Code-Review.** Die „Akku hilft Akku"-Umladung (experimentell) respektiert jetzt auch den Haus-Akku-Vorrang (sie startet nicht, während dein Fremd-Akku lädt) und fährt nach einer Verbindungs-Störung sanft statt mit einem Sprung wieder an. Die Rückkehr an den alten Arbeitspunkt nach einer Haus-Akku-Pause wird intern nicht mehr doppelt gezählt.
- **Interne Zeitmessung der Befehls-Bestätigung korrigiert.** Die Frische-Prüfung der Hardware-Rückmeldung startete bisher schon vor dem eigentlichen Versand — bei viel gleichzeitigem Verkehr konnten dadurch korrekte Bestätigungen als „zu alt" verworfen werden.

### Verbessert

- **Haus-Akku-Koordination: Eskalations-Sperre gegen „Aufschaukeln".** Ein pulsender Fremd-Akku (z. B. SENEC-Entlade-Stöße im Minuten-Takt) konnte mit Soalex eine Pumpe bilden — das Netz pendelte mit mehreren Kilowatt hin und her. Erkennt Soalex jetzt zwei Konflikt-Episoden binnen fünf Minuten, hält es den Arbeitspunkt, statt weiter zu erhöhen, bis fünf Minuten Ruhe herrschen. Einzelne kurze Blips verhalten sich exakt wie bisher (reduzieren statt stoppen, danach sofort weiter am alten Arbeitspunkt).
- **Mehr-Akku-Zuteilung flattert nicht mehr bei Ladestand-Gleichstand.** Standen zwei Akkus auf demselben Ladestand, wechselte die Zuteilung bei jedem Zehntel-Prozent-Flicker das führende Gerät — beide fuhren Dauer-Rampen. Ein Akku übernimmt die Führung jetzt erst ab 3 Prozentpunkten Vorsprung.

## 0.1.177 — 2026-07-17

Fokus: die größte Fix-Welle der Beta bisher — direkt aus euren Diagnose-Paketen vom 12.–16. Juli. Mehr-Akku-Setups verteilen jetzt fair, kW-Zähler funktionieren, und wenn ein anderes System dazwischenfunkt, sagt Soalex es dir offen.

### Behoben

- **Mehr-Akku-Setups entladen jetzt den vollsten Akku zuerst.** Bisher gewann bei mehreren Akkus strukturell immer derselbe — er wurde jede Nacht bis zur Untergrenze leergefahren, während die anderen voll blieben („er nimmt immer nur den schnellsten Akku"). Die Balance-Regel hat die Ladestände schlicht nie zu sehen bekommen. Jetzt gilt: Entladen bevorzugt den vollsten, Laden den leersten Akku — die Stände gleichen sich über den Tag an.
- **Zähler, die in kW melden, werden korrekt umgerechnet.** Meldet dein Smart Meter (z. B. Shelly Pro 3EM je nach Firmware) in Kilowatt statt Watt, sah Soalex bisher dauerhaft ~0 W und blieb komplett untätig. Jetzt rechnet Soalex die Einheit auf allen Regel-Pfaden um.
- **Zähler- oder Sensor-Wechsel greift sofort.** Nach dem Tausch der Smart-Meter-Entity (z. B. weil Home Assistant sie umbenannt hat) lief die Regelung bis zum nächsten Add-on-Neustart ins Leere. Jetzt wird die neue Entity sofort live geschaltet.
- **Ladestand-„Bouncing" an der Untergrenze gestoppt.** Bei wenig Sonne wurde der Akku 1 % über die Untergrenze geladen und sofort wieder entladen — im schlimmsten Fall über 100 Richtungswechsel am Tag. Nach Erreichen der Untergrenze wartet Soalex jetzt, bis der Ladestand wieder 2 Prozentpunkte darüber liegt.
- **„Dein Stromnetz schwankt gerade stark" klebt nicht mehr den ganzen Tag.** Die Meldung bewertete bisher den ganzen Tag kumulativ und blieb ab Mittag oft dauerhaft stehen; jetzt zählt ein gleitendes 10-Minuten-Fenster.
- **Pausieren blockiert nicht mehr mit „außerhalb der Hardware-Grenzen".** Beim Pausieren eines entlade-nur-Wechselrichters (z. B. Growatt NOAH / Hoymiles-Limit) lief das Herunterfahren gegen die Bereichs-Prüfung und blieb auf dem letzten Wert stehen. Jetzt fährt die Pause sauber auf 0.
- **Schlafende Wechselrichter erzeugen nachts keine Befehls-Schleifen mehr.** Geht ein PV-Wechselrichter nachts in den Schlafmodus, wiederholte Soalex die 0-W-Rücknahme im Sekunden-Takt (hunderte vergebliche Befehle pro Nacht). Jetzt erkennt Soalex die Situation und wartet ruhig.

### Neu

- **Fremd-Steuerung wird erkannt und gemeldet.** Überschreibt ein anderes System deine Soll-Werte (Zendure-HEMS/App-Modus, OpenDTU-OnBattery-DPL, Geräte-interner Energiesparplan), verlor Soalex bisher still jeden Befehl — und du hast nur gesehen, dass „nichts passiert". Jetzt erkennt Soalex das Muster und meldet es offen als Hinweis. Grundsatz bleibt: pro Anlage darf nur **eine** Nulleinspeisungs-Regelung aktiv sein.
- **Ziel-Netzbezug ist jetzt eine Anlagen-Einstellung.** „Wie viel Netzbezug ist okay?" gilt für deinen ganzen Haushalt und lebt jetzt oben in Einstellungen → Verhalten → „Deine Anlage" — statt versteckt pro Akku.

### Verbessert

- **Haus-Akku-Koordination: reduzieren statt stoppen.** Springt dein zweiter Haus-Akku kurz an (z. B. SENEC an der Wolkenkante), kappt Soalex die Ladung deines Akkus jetzt nur um genau diesen Betrag, statt sie komplett auf 0 zu schneiden — und setzt danach sofort am alten Arbeitspunkt fort statt minutenlang neu heranzutasten. Weniger Relais-Zyklen, keine verlorene halbe Stunde Ladung pro Wolke.
- **Standard-Profil reagiert flotter auf Lastwechsel.** Das Regelungs-Profil steuert jetzt auch die Reaktions-Geschwindigkeit; „Standard" regelt Lastsprünge (Wasserkocher aus → Überschuss) spürbar schneller aus als bisher. Wem das zu lebhaft ist: Profil „Schonend" entspricht dem bisherigen Tempo — ein Klick in Einstellungen → Verhalten → Akku.
- **Ein Akku, der zeitweise nicht liefert, kommt schneller zurück.** Die Sperre für nicht-liefernde Akkus prüft jetzt in ruhiger Kadenz neu, statt auf veralteter Beweislage dauerhaft zu blockieren.
- **Diagnose-Export zeigt die Koordinations-Sensoren.** Haus-Akku-, Wallbox- und Überschuss-Verbraucher-Zustand liegen jetzt im Diagnose-Paket — Support-Analysen brauchen keine Rückfragen mehr dazu.
- **Stille Vorarbeit fürs Haus-Modell.** Soalex zeichnet Strompreis-Historie auf und macht die intern gelernten Anlagen-Werte in der Diagnose sichtbar. Kein Einfluss auf die Regelung.

## 0.1.176 — 2026-07-11

Fokus: die „Überschuss nutzen statt einspeisen"-Funktion kann jetzt beliebige Geräte schalten — nicht nur eine Klimaanlage.

### Neu

- **Überschuss-Verbraucher: jetzt Schalter, Input-Boolean oder Automation statt nur Klima (experimentell).** Ist dein Akku voll und es ginge trotzdem Strom ins Netz, konnte Soalex bisher nur eine Klimaanlage einschalten. Jetzt kannst du dafür genauso einen normalen Schalter (`switch`), ein Input-Boolean oder eine Automation wählen — Soalex schaltet das Gerät bei Überschuss ein und wieder aus, sobald der Überschuss wegfällt oder der Akku nicht mehr voll ist. **So richtest du es ein:** Einstellungen → Verhalten → Haushalts-Regeln → „Überschuss nutzen statt einspeisen" → dein Gerät wählen. Standardmäßig aus; Laden und Nulleinspeisung laufen normal weiter. Hinweis: Eine gewählte Automation wird bei Überschuss aktiviert und bei Wegfall wieder deaktiviert — trag also keine Automation ein, die ohnehin dauerhaft aktiv bleiben soll.

## 0.1.175 — 2026-07-10

Fokus: ein Datenverlust-Bug beim Erweitern eines Mehr-Akku-Setups ist geschlossen, neue oder getauschte Akkus werden ab jetzt vor der Live-Steuerung erst geprüft, und ein Datenbank-Fix macht deine Diagnose-Historie zuverlässiger.

### Neu

- **Neuer Akku oder Hardware-Tausch: erst ein Funktionstest, dann Live-Steuerung.** Fügst du deiner Anlage einen weiteren Akku hinzu oder tauschst du unter „Akku ändern" die Hardware aus, steuert Soalex die neue Einheit jetzt nicht mehr sofort live mit. Sie bleibt inaktiv, bis ein gezielter Funktionstest bestätigt, dass Verbindung und Rückmeldung stimmen — die App leitet dich dafür automatisch zum passenden Test. So gehen keine Befehle unbemerkt an eine falsch konfigurierte oder gerade nicht erreichbare Einheit; nach bestandenem Test übernimmt Soalex den Akku zuverlässig in die Mehr-Akku-Regelung.

### Verbessert

- **Weniger Fehlalarme „Akku reagiert nicht" bei Cloud-Akkus.** Die Erkennung, ob ein Akku auf einen Befehl tatsächlich mit Leistung reagiert, wartet jetzt automatisch länger bei Akkus, deren Sensor sich seltener meldet (z. B. Zendure mit Melde-Lücken von rund 35 Sekunden) — schnelle, lokal angebundene Akkus werden weiterhin genauso zügig erkannt.
- **Automatische Schutz-Pause hebt sich nicht mehr zu früh selbst auf.** Pausierte Soalex einen nicht reagierenden Akku automatisch, konnte sich die Pause bisher innerhalb von Sekundenbruchteilen wieder selbst aufheben, sobald der Ladestand kurz unauffällig aussah — ohne dass das eigentliche Problem behoben war. Jetzt vergehen mindestens 5 Minuten, bevor sich eine automatische Pause selbst wieder lösen kann.
- **Verlauf bleibt beim Geräte-Entfernen erhalten.** Entfernst du einen Akku oder Wechselrichter, sichert Soalex jetzt dessen komplette Diagnose-Historie (Regel-Zyklen, Latenz-Messungen, Reaktionstests) statt sie zu löschen. Ein Hardware-Tausch mit gleichbleibender Entity-ID behält außerdem deine bisherigen Verhalten-Einstellungen (z. B. Maximal-Leistung, Toleranzbereich).
- **Interne Vorarbeit an einem Haus-Modell.** Soalex beobachtet jetzt still im Hintergrund deine Anlage genauer — Akku-Kapazität und Wirkungsgrad, dein typisches Lastprofil über den Tag, die Treffsicherheit deiner PV-Prognose. Für dich noch nicht sichtbar und ohne Einfluss auf die aktuelle Regelung; legt die Basis für genauere Prognosen und mehr Automatik in kommenden Versionen.

### Behoben

- **Akku-Setup erweitern konnte bestehende Akku-Pools samt Verlauf löschen.** Bei internen Tests des neuen Funktionstest-Schritts (siehe oben) zeigte sich: das Hinzufügen eines weiteren Akkus zu einem laufenden Mehr-Akku-Setup konnte alle bisherigen Akku-Pools inklusive mehrtägiger Diagnose-Historie löschen. Betraf ausschließlich diese interne Testversion, nie ein veröffentlichtes Release. Die ineinandergreifenden Ursachen im Erweiterungs-Ablauf sind jetzt geschlossen.
- **Lücken in der Diagnose-Historie durch Datenbank-Sperren.** Bei viel gleichzeitigem Schreibzugriff auf die Datenbank (z. B. im Mehr-Akku-Betrieb) konnten Regel-Zyklen und Diagnose-Einträge verloren gehen (Fehler „database is locked") — in einem beobachteten Fall über die Hälfte der Einträge an einem Tag. Betraf die Diagnose-/Verlaufs-Anzeige, nicht die eigentliche Steuerung deiner Hardware. Ursache (Reihenfolge zweier Datenbank-Einstellungen beim Verbindungsaufbau) behoben.

## 0.1.174 — 2026-07-07

Fokus: neue Haushalts-Regeln fürs Zusammenspiel mehrerer Geräte — Soalex kennt jetzt einen zweiten, unabhängigen Haus-Akku und lässt volle Akkus die leeren mitversorgen. Dazu ein handfester Zuverlässigkeits-Fix im Mehr-Akku-Betrieb und ein direkterer Einstellungs-Bildschirm.

### Neu

- **Koordination mit einem zweiten Haus-Akku.** Hast du zusätzlich zu deinem Soalex-Akku einen großen Haus-Akku mit eigener Nulleinspeisungs-Regelung (z. B. Huawei, Fronius, Sonnen, E3/DC), arbeitet Soalex jetzt nie dagegen: Dein Soalex-Akku lädt nicht, während der Haus-Akku entlädt, und entlädt nicht, während der Haus-Akku lädt — sonst schiebt ein Akku Strom in den anderen (teure Doppel-Wandlung). **So richtest du es ein:** Einstellungen → Verhalten → Haushalts-Regeln → „Zweiter Haus-Akku mit eigener Regelung" → dort den Leistungssensor deines Haus-Akkus wählen (positiv = entlädt). Zeigt der Sensor Laden/Entladen vertauscht an, gibt's eine „Vorzeichen umkehren"-Checkbox darunter. Ohne gewählten Sensor ist die Regel aus — für Setups ohne zweiten Haus-Akku ändert sich nichts.
- **Akkus laden sich gegenseitig (Überschuss-Weitergabe).** Hast du mehrere Akkus und einer ist voll, während noch Strom ins Netz ginge, gibt Soalex den Überschuss jetzt an deine noch leeren Akkus weiter, statt ihn einzuspeisen. **So richtest du es ein:** Einstellungen → Verhalten → Haushalts-Regeln → „Überschuss an andere Akkus weitergeben" → Kästchen „Akkus laden sich gegenseitig" anhaken. Standardmäßig aus. Nur relevant, wenn du mehr als einen Akku hast; Geräte, die das selbst können (Zendure, Anker), sind davon unabhängig.
- **Neuer Onboarding-Schritt für reine PV-Wechselrichter.** Beim Ersteinrichten ist der PV-Wechselrichter jetzt ein eigener Geräte-Typ im Setup-Wizard mit einer klaren Bestätigung der Topologie. Betrifft nur neue Setups — bestehende bleiben unverändert.
- **Einstellungen speichern sofort — kein „Speichern"-Button mehr.** Jedes Feld unter Einstellungen → Verhalten speichert sich jetzt automatisch, sobald du es änderst. Die Bestätigung siehst du direkt am Feld: ein kurzes grünes Aufleuchten plus ein „Gespeichert"-Hinweis für 5 Sekunden. Kein Vergessen des Speichern-Klicks mehr, keine verworfenen Änderungen beim Verlassen der Seite.

### Verbessert

- **Wallbox-Entladesperre: der Auslöser-Sensor ist jetzt vollständig wählbar.** Die Sensor-Auswahl für „Akku nicht entladen, während die Wallbox lädt" zeigte bisher keine `binary_sensor`- oder `input_boolean`-Entitäten — genau dort liegt aber typischerweise der „lädt gerade"-Schalter von EVCC & Co. (z. B. `binary_sensor.evcc_lp1_charging`). Jetzt gibt es dort — wie im Setup-Wizard — einen „Sensor nicht dabei? Alle anzeigen"-Button, der auch diese Entitäten zeigt.
- Deutlicher sichtbares Speichern-Feedback in den Einstellungen (größere, kontrastreichere Bestätigungs-Chips).

### Behoben

- **Mehr-Akku-Betrieb: ein nicht mehr reagierender Akku bekam trotzdem seinen vollen Anteil zugeteilt.** Wurde ein Akku über Nacht durch eine Zeitüberschreitung, abgelehnte Befehle oder einen toten Sensor unbrauchbar, teilte Soalex ihm trotzdem weiter seinen vollen Anteil an Lade-/Entlade-Leistung zu, statt ihn an einen gesunden Akku weiterzugeben. In einem beobachteten Fall kostete das rund 2,5 kWh unnötigen Netzbezug in einer einzigen Nacht, obwohl ein gesunder, voller Akku bereitstand. Soalex erkennt einen nicht liefernden Akku jetzt zuverlässig und gibt seinen Anteil an einen funktionierenden Akku weiter.

## 0.1.173 — 2026-07-03

Großes Update mit dem Fokus auf reine PV-Wechselrichter, mehr Ruhe im Mehr-Akku-Betrieb und einem ersten Blick auf die Verbraucher-Steuerung.

### Neu

- **Reine PV-Wechselrichter & entlade-nur-Speicher.** Wechselrichter, bei denen sich nur die Ausgangsleistung steuern lässt (z. B. Trucki2Shelly, Balkon-PV mit Speicher davor), laufen jetzt über denselben ruhigen Steuerpfad wie ein Akku — kein eigener, zickiger Wechselrichter-Regler mehr. Beim Einrichten gibt es dafür die neue Auswahl „Nur Ausgangs-Leistung steuerbar".
- **Überschuss-Verbraucher (experimentell).** Ist dein Akku voll und es bleibt Überschuss übrig, kann Soalex jetzt einen Verbraucher (z. B. ein Klimagerät) an- und ausschalten, statt den Strom ins Netz zu schicken. Bewusst zurückhaltend gehalten — erster Schritt, Feedback willkommen.

### Verbessert

- **Ruhigerer Mehr-Akku-Betrieb.** Mehrere Fixes gegen Rand-Effekte im Pool: keine verbotene Einspeisung mehr am Morgen, kein gleichzeitiges Laden und Entladen zweier Akkus, saubere Ladestand-Grenzen über die ganze Anlage.
- **Genaueres Steuertempo.** Soalex misst die Reaktionszeit deiner Hardware jetzt zuverlässiger und passt sein Tempo automatisch an — ohne dass du etwas einstellen musst.
- **Weniger Fehlalarme bei PV-Wechselrichtern.** Ein zeitweise nicht verfügbarer Rückmelde-Sensor (nachts, bei Wolken) friert die Steuerung nicht mehr ein.

### Behoben

- Absturz beim Schalten eines Klimageräts im neuen Verbraucher-Modul.
- Einrichtungs- und Anzeige-Feinschliff bei PV-Wechselrichter-Setups.

## 0.1.172 — 2026-06-27

Kleines, fokussiertes Update auf das große Multi-Akku-Release. Headline: **Soalex entlädt deinen Akku nicht mehr, während deine Wallbox lädt.**

### Neu

- **Entladesperre bei Wallbox-/EVCC-Ladung.** Lädt gerade dein Auto, hält Soalex den Akku zurück, statt ihn ins Auto leerzuräumen — der Akku-Strom soll nicht den Umweg über die Wallbox nehmen. Du hinterlegst dafür deine Wallbox bzw. EVCC in Settings → Verhalten unter den Haushalts-Regeln (gilt für deine ganze Anlage). Laden bleibt immer erlaubt: Überschuss über den Wallbox-Bedarf hinaus lädt deinen Akku ganz normal weiter.

### Verbessert

- **Interne Vorarbeit** für genauere Fehler-Ursachen pro Akku im Mehr-Akku-Betrieb (für dich noch nicht sichtbar, legt die Basis für klarere Diagnose-Hinweise).

## 0.1.171 — 2026-06-26

Das bisher größte Beta-Update. Headline: **Soalex steuert jetzt mehrere Akkus gleichzeitig.** Dazu Steuerung **ohne Ladestand-Sensor**, ein deutlich einfacherer Reaktionstest und viele Stabilitäts-Fixes aus eurem Beta-Feedback.

### Neu

- **Mehrere Akkus parallel (Multi-Akku).** Soalex verwaltet jetzt mehrere Akku-Pools zugleich, verteilt Laden und Entladen sinnvoll über alle und lässt jeden Akku einzeln einstellen, ändern und hinzufügen.
- **Akku ohne Ladestand-Sensor steuern.** Setups ohne auslesbaren SoC (CAN-/BMS-Bridge, ESPHome) können den Akku jetzt trotzdem regeln lassen — Soalex arbeitet über die Leistung, „voll" und „leer" erkennt die Hardware selbst.
- **Entlade-nur-Wechselrichter** (z. B. Trucki2Shelly) lassen sich jetzt im Wizard einrichten — auch wenn der Akku dahinter nicht auslesbar ist.
- **Entlade-Zeitfenster für den ganzen Haushalt:** das Nacht-Fenster gilt jetzt global für alle Akkus statt pro Gerät.
- **Wechselrichter nachträglich hinzufügen:** ein WR lässt sich zu einem bestehenden Akku-Setup ergänzen.

### Verbessert

- **Einfacherer Reaktionstest:** misst nur noch, wie schnell deine Hardware antwortet, und schlägt daraus die passende Pause vor — kein verwirrendes Tuning mehr.
- **Langsame Cloud-Hardware** wird nicht mehr als Fehler gewertet: ein verzögertes Kommando heißt jetzt „Hardware antwortet langsam" statt Fail-Safe.
- **Live-Screen:** die WR-Limit-Kachel zeigt den tatsächlich gesetzten Wert statt des rohen HA-Zustands.
- **Akku-Schrittweite** ist jetzt in Prozent (%) einstellbar, mit Hilfetexten in Settings → Verhalten.
- **Diagnose-Export** trägt eine stabile Installations-ID — einfacherer Beta-Support.

### Behoben

- **Nächtliche Akku-Entladung ins Netz** korrigiert (Schrittweite von der Hardware-Quantisierung entkoppelt).
- **Marstek im Standby** wird zuverlässig wieder aufgeweckt.
- **Mehr-Akku-Robustheit:** ein toter Pool verdeckt nicht mehr den Status gesunder Pools, ein eingefrorener Marstek-Status wird automatisch erkannt, und globales Speichern löscht keine fremden Akku-Pools mehr.
- **Cloud-Akku-Fehlalarm nachts** behoben — der Wirkungs-Check greift erst ab 100 W Sollwert.

## 0.1.170 — 2026-06-15

- chore(bmad): finalize 3.49/3.50 review and 3.51 planning
- fix(controller): Status-Check-Reaktivierung, Commit-Takt-Epoch-Divergenz & setpoint_echo-Trailing-Power (Diag 2026-06-14)
- feat(ui): Story 3.50 — opt-in "Reaktionsstärke" (β) im Akku-Profi-Tier mit Live-Vorschau
- fix(ui): Story 3.49 — min_step raus aus Regelungs-Profil-Bundle, Frisch=Standard, ehrliches Wording

## 0.1.169 — 2026-06-13

- docs(qa): Tagesanalyse 2026-06-12 — Marstek Venus, Story-3.47-Inkrement-Regler erster Tag
- feat(controller): Story 3.48 — Auto-Commit-Takt via sign-gefiltertem T3-Grid-Response-Schätzer

## 0.1.168 — 2026-06-12

- feat(controller): Story 3.47 — Inkrement-Regler ersetzt das Positions-PI im Speicher-Pfad
- fix(addon): config.yaml in den Frontend-Builder-Stage kopieren — Über-Soalex-Version zeigte "dev" statt der Release-Version
- fix(tests): mypy-strict Tuple-Vergleiche im Story-3.46-Test entpacken (CI fährt mypy ., nicht nur src)

## 0.1.167 — 2026-06-11

- fix(controller): PI integriert Commit-Intervall statt 1 s am un-gefrorenen Tick (Story 3.46) — Arbeitspunkt-Gedächtnis-Fix + Ship-Gate-Materialitäts-Guard

## 0.1.166 — 2026-06-10

- feat: UI-Jargon-Wording-Pass (Story 5.18) + rate_limit_freeze Send-Epoch-Hotfix (Story 3.45)

## 0.1.165 — 2026-06-10

- fix(settings): stale Profil-Picker-Texte — drei statt vier Schwellen, Verb-Pakt im Standard-Hint

## 0.1.164 — 2026-06-10

- feat(replay): ZT-8 Ship-Gate — Delta-Gate über die Pflicht-Bundles + Doku-Abschluss (Story 3.42)
- feat(controller): Write-Heartbeat gegen eingefrorenen Setpoint + Tote-Nacht-Hero (Story 3.44, Phase-0 Pre-Beta-Blocker)
- feat(migration): ZT-7 pi_tuning-Reset (non-manual, Akku-only) + Dead-Night-Gamification-Gate (Story 3.41)
- feat(settings): ZT-6 Settings-Verhalten-Umbau — read-only Live-θ-Fakt + Profi-Schublade + Dead-Night-Guardrail (Story 3.40)
- feat(wizard): ZT-5 Wizard-Cut — alle Tuning-Karten raus (Story 3.39, C-cut-all)
- feat(controller): ZT-4 Online-Oscillation-Detector (Story 3.38)
- feat(controller): ZT-3 Live-Ti-Floor + θ_cadence-Smoothing (Story 3.37)
- fix(controller): Story-3.36-Review-Patches — multi_entity-Discharge-θ-Fold + fail-loud kp_floor + Doku-Sync
- feat(controller): ZT-2 K-freier θ_kp-Kp-Dämpfer (Story 3.36) + ZT-Reihe-WIP
- fix(setup): input_number-Helfer ohne Watt-Einheit im WR-Limit/Setpoint-Picker selektierbar
- fix(wizard): Hardware-Edit-Zurück führt ins hydrierte Edit-Formular statt leeren Wizard
- docs(story): 3.33 Anti-Oszillation Akku-PI (Kadenz-Ti-Floor live + delay-aware Floor)

## 0.1.163 — 2026-06-07

- fix(reaktionstest): Magnitude-Readback für mode_switch_single via geteiltem Helfer

## 0.1.162 — 2026-06-07

- fix(live): Cycle-Stream sagt nur bei echtem Write „Soalex setzt"
- feat(5.17): Wizard-Wording-Pass — Glossar-Mode-Labels, Freigabe-Schalter, Bestätigt, Reaktionstest-Wording

## 0.1.161 — 2026-06-06

- fix(rebrand): Beta-Repo-URL korrigieren + Versions-Label/Doku/CSS-Nachzügler

## 0.1.160 — 2026-06-06

- chore(rebrand): Solalex → Soalex (Package, Add-on-Slug, Release, UI, Docs)

## 0.1.159 — 2026-06-05

- fix(3.31): Code-Review-Follow-up-Patches (10 Findings)

## 0.1.158 — 2026-06-05

- fix(build): .dockerignore — hermetischer Frontend-Build

## 0.1.157 — 2026-06-05

- feat(3.32 F+T8): Funktionstest spiegelt Live-Pfad + Frontend-Klartext + Ti-Floor-Gate
- feat(3.32 E): Ti-Floor an die gemessene Smart-Meter-Cadence (AC 5)
- feat(3.32 A+B): setpoint_echo-Default der Akku-Klasse + Graceful-Demote-before-Latch
- fix(3.32 C+D): Ramp-Down-Hart-Timeout + optimistischer Cache + Reconnect-Subscribe-Retry
- feat(4.13): Offline-Replay-Harness gegen Beta-Diag-Bundles

## 0.1.156 — 2026-06-01

- feat: Huawei LUNA 2000 SoC-Sensor-Detection (deutsche Benennung)
- fix(2.11): Wizard canSave + Idle-Picker akzeptieren Betriebsmodus-Stop

## 0.1.155 — 2026-06-01

- feat(2.11,3.31): Anker-AC-Max-Betriebsmodus-Idle + Hardware-Instabilitäts-Outer-Limits

## 0.1.154 — 2026-05-30

- feat(5.15): T2-Latenz-Insights in Welcome-Card und Tuning-Pfad
- fix(2.1a): Akku-Power-Sensor-Auto-Detect — AC-Fallback eng halten, Warn-Log dazu
- fix(2.1a): Pre-Flight idempotent — kein switch.turn_on auf bereits aktiven Switch

## 0.1.153 — 2026-05-29

- feat(5.16): Onboarding Beta-Feedback Quick-Wins
- fix(running): Confidence-Pille ohne „Vermessen", ohne Emoji

## 0.1.152 — 2026-05-28

- feat(7.6): Beta-Verfall 30 Tage seit Build

## 0.1.151 — 2026-05-28

- chore(5.15): Story-Artefakt, Sprint-Status und API-Types nachgezogen
- fix(wizard): Zendure Auto-Detect — outputlimit, kein Permission, _soclevel
- fix(running): Confidence-Pill auf kanonische #/settings/verhalten-Route
- fix(disclaimer): zeige echte Hardware-Class-Defaults statt hardcoded Werte
- feat(diagnose): Latenz-Tabelle T1/T2/T3 in Klartext

## 0.1.150 — 2026-05-27

- feat(5.10): Steckbrief-Vorschau sichtbar (Strava-Pattern) + Welcome-Card-Width-Fix

## 0.1.149 — 2026-05-27

- feat(5.13): accuracy_30w_pct als Backend-Aggregat, Frontend-Heuristik raus
- chore(5.13): Story ready-for-dev — Genauigkeits-Aggregat als Backend-Metrik
- fix(5.12): Hebel-Klartext ohne Quellen-Zitate, Sharing nur als Bild
- fix(5.12): TuningPfadCard 'Karte ausblenden' war UX-Sackgasse

## 0.1.148 — 2026-05-27

- fix(5.12): Welcome-Card-Refinement nach User-Feedback

## 0.1.147 — 2026-05-26

- feat(5.12): 24h-Welcome-Card + Mein Tuning-Pfad + Beta-Hardware-Insights

## 0.1.146 — 2026-05-26

- feat(5.11): Reaktionstest-Journal, Diagnose-APIs und Profil-Vergleich

## 0.1.145 — 2026-05-26

- chore: Marstek-local-Defaults + bundled WIP
- feat(5.10): Identity-Sprache + Setup-Steckbrief P0 (Gamification)
- feat(deps): add html-to-image for setup steckbrief PNG export

## 0.1.144 — 2026-05-21

- feat(3.30): Pause zwischen Richtungswechseln + Settings-UI
- chore: Ingress-Port 8099→8777, Alex-Kly-Hersteller in Add-on-Beschreibung
- fix(3.15): Readback-Availability-Guard sieht `unavailable` nach WS-Outage

## 0.1.143 — 2026-05-20

- chore(5.1l): Sprint-Status und FunctionalTest-Tests nachgezogen
- feat(5.1l): Onboarding-Wiedererkennung, FunctionalTest/Running-Tests
- docs(5.1l): Story-Artefakt ergänzt, Marstek-Nachmittag-QA
- feat: Story 5.1l Onboarding-Wiedererkennung + Reaktionstest als Gefallen
- feat(live): Live-Screen vereinheitlichen — h1/Enum-Chip raus, eine Wirkungs-Euro-Wahrheit, Watt-only-Bilanz
- feat(live): Netz-Leistung-Tile zeigt wieder Watt-Wert mit Vorzeichen

## 0.1.142 — 2026-05-19

- feat: finalize 5.1j config drawer model

## 0.1.141 — 2026-05-19

- feat: Heute-Bilanz, Live-Diagramm-Symmetrie und Reaktionstest-Hinweise
- docs(5.1j): Schubladen-Modell-Konsolidierung — Kp-Max ratifiziert, Quell-Refs gefixt, Sextett-Korrektur

## 0.1.140 — 2026-05-19

- feat(5.5a): Hero letzte Aktion, open-loop-Fixes, Dev-Port 8777
- chore: Ingress-Port 8099→8777, Alex-Kly-Hersteller in Add-on-Beschreibung
- feat(5.5a): Hero-Footer zeigt letzte Aktion mit Werten (Neu-Impl gegen main)

## 0.1.139 — 2026-05-19

- fix: ERROR_ADVICE für Reaktionstest Pre-Check-Log-Keys

## 0.1.138 — 2026-05-19

- feat: SPEICHER PI-Defaults nach Akku-Hardware-Klasse
- docs(qa): Tagesanalyse 2026-05-18 Trucki+Victron + Runbook-Grid-Meter-Filter-Härtung
- feat: Live-Diagramm-Symmetrie Akku/WR (Story 5.8) + chartSeries
- fix(speicher): Integrator-Windup am SoC-Cap — voller Akku entlädt jetzt bei Netzbezug

## 0.1.137 — 2026-05-16

- docs: QA-Validierung SolakonONE Story 3.28 open_loop
- feat(brand): Setup-CTAs auf Marken-Rot + Sektions-Signatur-System

## 0.1.136 — 2026-05-16

- fix: Klartext „Anpassung zu klein" für min_step und Hysterese
- feat(brand): Marken-Rot Chrome-only + Rebrand Add-on-Name auf "Soalex"

## 0.1.135 — 2026-05-16

- fix: WR-Reaktionstest PV-Headroom und abbrechbares Readback
- docs: Story 3.23 — drei offene WR-Reaktionstest-Review-Punkte ergänzt

## 0.1.134 — 2026-05-16

- feat: Story 3.28 open_loop, Migration 009 und Readback-UI

## 0.1.133 — 2026-05-16

- feat: readback_mode für WR und Akku (Story 3.28)
- fix: Marstek Venus E RS485-Steuermodus-Select als Permission-Entity priorisieren

## 0.1.132 — 2026-05-15

- feat: Story 5.1i Verhalten-Settings nach Besitz (4-Block)

## 0.1.131 — 2026-05-15

- docs: Story 5.1i Settings-Restrukturierung und UX-Spec ergänzen
- fix: Sticky-Setpoint-Schutz — Hysterese-Cap + Trend-Override (Story 3.19)

## 0.1.130 — 2026-05-15

- docs: Videoskript „Der klebende Setpoint" (Zendure Live-Befund)

## 0.1.129 — 2026-05-15

- fix: SoC-Cap nur Latch-Richtung sperren; Live-Zyklen lesbar

## 0.1.128 — 2026-05-15

- fix: Akku-Readback Single-Source und Magnituden-Vergleich (Zendure)
- fix: Funk-Bridge- und Cloud-API-Beispiele in Hardware-Klasse-Picker (Akku)

## 0.1.127 — 2026-05-15

- fix: Funktionstest Status-Stale-Recovery, Wizard-Skip und Akku-Leistungs-Anzeige

## 0.1.126 — 2026-05-15

- feat: Akku-Hardware-Klasse für Rate-Limit und Reaktionstest-Step-Timing
- fix: mode_switch_single Setpoint-Echo Sign-Vergleich gegen abs(target)

## 0.1.125 — 2026-05-14

- fix: Akku-Power-Feedback-LivePreview-Vorzeichen an Backend-Konvention

## 0.1.124 — 2026-05-14

- feat: Story 3.27 WR-Reaktionstest Bridge-Write bei niedrigem Start-Limit

## 0.1.123 — 2026-05-14

- fix: Setpoint-Echo Readback schneller + grid_target_w-Default 10 W

## 0.1.122 — 2026-05-14

- feat: Story 3.26 WR-Hardware-Klasse Funk (OpenDTU/AhoyDTU) + 2.9-Feedback-Feinschliff
- feat: Story 2.9 Wizard Power-Feedback-Picker (Akku Pflicht, WR optional)

## 0.1.121 — 2026-05-13

- fix: Akku-Rate-Limit 30s (Readback-Kopplung), passive_only PI + Min-SoC-Schutz

## 0.1.120 — 2026-05-13

- fix: Akku-Rate-Limit-Default 5s, max_soc 100, SoC-Staleness für Pool/passive

## 0.1.119 — 2026-05-13

- feat: Story 3.23 WR-UI-Symmetrie + Story 3.24 WR-Reaktionstest (API, Wizard)

## 0.1.118 — 2026-05-13

- feat: Story 2.10 Akku-Hardware-Swap, Story 3.22 Regelungs-Profile, Folge-Specs 3.23/3.24

## 0.1.117 — 2026-05-12

- fix: Story-3.20-Code-Review-Härtung, Sprint 3.20 done + Story 2.10 angelegt

## 0.1.116 — 2026-05-12

- feat: Story 3.20 Drossel-PI, Wizard-Defaults und Sprint-/Doku-Stand

## 0.1.115 — 2026-05-12

- chore: story 2.2a abgeschlossen (Setpoint-Echo readback_invert, Tests, Sprint)

## 0.1.114 — 2026-05-12

- chore: story 3.19 auf backlog (Heartbeat zugunsten UI-Tuning-Hypothese)

## 0.1.113 — 2026-05-12

- fix: story 3.21 soc-cap-gates wiederholen 0-w-stop bis echo

## 0.1.112 — 2026-05-12

- feat: funktionstest setpoint-echo fallback und hysterese-feintuning

## 0.1.111 — 2026-05-11

- fix: speicher soc-kappen erkennen bei latched setpoint und flachem meter

## 0.1.110 — 2026-05-11

- fix: story-3-18 review smoothing am grid-meter und noise-band-range

## 0.1.109 — 2026-05-11

- feat: schreib-reduktion mit hysterese und median-noise-band

## 0.1.108 — 2026-05-10

- feat(3.10b): grid_target_w für Akku-only (wr_charge) + Pool-Lead-Fallback

## 0.1.107 — 2026-05-10

- fix(3.10a): grid_target_w in MULTI-Gates und Drossel-Feed-in-Check

## 0.1.106 — 2026-05-10

- feat(3.10a): symmetrischer Mindestbezug, PI-Soll in Verhalten

## 0.1.105 — 2026-05-10

- feat(3.17): Rate-Limit-Anti-Windup PI-Speicher + Reaktionstest-Wartezeit

## 0.1.104 — 2026-05-09

- fix(4.11): Sparkline-Bar-Breite, History-Skeleton 400ms, Retry bei Fehler

## 0.1.103 — 2026-05-09

- docs: Sprint-Status 4.11 review, Story 3.17 ready, Artefakt 4.11 erweitert
- feat: Stories 4.9–4.11 Schreibhistorie, Retention und Sparkline
- fix: reaktionstest done+unzuverlässig zeigt warning + diagnose-logs

## 0.1.102 — 2026-05-09

- qa: Diagnose-Export Marstek Testsystem 2026-05-09 (meta + DB)
- fix: setpoint-echo-readback toleriert stale state bei matching value

## 0.1.101 — 2026-05-09

- fix: subscribe mode-select + permission-switch aus battery_control blob

## 0.1.100 — 2026-05-09

- Reaktionstest: idempotenter Mode-Echo; PI-Edit ohne volles Mess-Blob

## 0.1.99 — 2026-05-09

- Story 3.16c: Review-Fixes PI-Tuning, Reaktionstest und Speicher-PI

## 0.1.98 — 2026-05-09

- fix: akku-cadence-ui und reaktionstest nutzt live-battery-pool

## 0.1.97 — 2026-05-09

- fix: reaktionstest-ui bei unzuverlässigem ergebnis und tests

## 0.1.96 — 2026-05-09

- feat: implementiere PI-regelung mit reaktionstest end-to-end

## 0.1.95 — 2026-05-08

- chore: snapshot vor großer pid-regelungsänderung

## 0.1.94 — 2026-05-08

- fix: halte hero-evidence auch bei failed/timeout dispatch aktuell

## 0.1.93 — 2026-05-08

- feat: ergänze heute-gesteuert-kpi und strompreis-settings

## 0.1.92 — 2026-05-08

- docs(test): markiere review-fixes als erledigt und schärfe custom-rate-limit-test

## 0.1.91 — 2026-05-08

- fix: stabilisiere rate-limit opt-out und config-preset-verhalten

## 0.1.90 — 2026-05-08

- fix: härte speicher-range-clamp und funktionstest-diagnostik

## 0.1.89 — 2026-05-07

- fix: räume running-statusanzeige auf und ergänze footer-meta

## 0.1.88 — 2026-05-07

- fix: stabilisiere akku-funktionstest und clamp speicher-setpoints

## 0.1.87 — 2026-05-07

- fix: vereinfache narrative passiv-logik und verbessere config-edit flow

## 0.1.86 — 2026-05-07

- feat: Adapter-Defaults & Akku-Topologie-Feinschliff + neue QA-Diags

## 0.1.85 — 2026-05-06

- fix: Night-Hero-Logik und Settings-Rate-Limit-Feld nachziehen

## 0.1.84 — 2026-05-06

- fix: Solakon Numeric-Mode-Pflicht im Wizard absichern

## 0.1.83 — 2026-05-06

- fix: Mode-Option-Autodetect gegen Slot-Kollisionen härten

## 0.1.82 — 2026-05-06

- fix: Wizard-Optionen und Akku-Cooldown-Defaults nachschärfen

## 0.1.81 — 2026-05-06

- feat: Battery-Topology-Wizard und Mode-Option-Handling erweitern

## 0.1.80 — 2026-05-06

- feat: Sticky Header/Footer für Settings- und Diagnose-Seiten

## 0.1.79 — 2026-05-06

- fix: Passive-Akku-Flow und Running-UI nachschärfen

## 0.1.78 — 2026-05-05

- fix: iOS-Nav-Fallbacks in Running/Setup-Routen absichern

## 0.1.77 — 2026-05-05

- fix: SettingsVerhalten-Review-Patches und Story-Status abschließen

## 0.1.76 — 2026-05-05

- feat: Settings-Verhalten auf eine Sammel-Page konsolidieren

## 0.1.75 — 2026-05-05

- feat: Narrative-, Settings- und Diagnose-Refinements bündeln

## 0.1.74 — 2026-05-05

- feat: Settings-IA-Refactor, Verbindungsdiagnose und Health-Status erweitern

## 0.1.73 — 2026-05-05

- feat: Topologie-Default für Akku-Cooldown absichern

## 0.1.72 — 2026-05-05

- feat: Sign-Flip-Cooldown, Helper-Slugs und Klartext-Mapping

## 0.1.71 — 2026-05-04

- fix: QA-Status-Helper über HA-WebSocket anlegen
- ci: Add-on-Changelog bei Auto-Release aus Git-Log ergänzen

## 0.1.1-beta.7 — 2026-04-25

- Manifest/Release-Stand auf `0.1.1-beta.7` aktualisiert.
- Runtime- und Debug-Logging-Verbesserungen aus Story-4.0-Zyklus integriert.
- Speicher-/Controller-Stabilisierung inklusive begleitender Test-Erweiterungen.

## 0.1.0-beta.1 — 2026-04-23

- Initiales Add-on-Skeleton (Multi-Arch, amd64 + aarch64).
- FastAPI-Backend unter Ingress-Port 8099.
- Health-Endpoint `/api/health`.
- SQLite-Init unter `/data/soalex.db` (WAL-Mode).
- Minimum HA Core: 2026.4.0 deklariert (via `addon/config.yaml`
  `homeassistant:`-Feld; niedrigere Versionen erhalten Install-Warning).
- Support-Matrix auf **Home Assistant OS** beschränkt. Home Assistant
  Supervised, Container und Core werden nicht unterstützt.
- Landing-Page-Voraussetzungen (`docs/landing/voraussetzungen.md`) und
  In-Store-Doku (`addon/DOCS.md` Abschnitt „Unterstützte HA-Versionen")
  ergänzt.
