# Das KI-Produktvideo-Studio

Das erste Projekt war ein Musikplayer für Senioren. Bereits der ließ sich in Windeseile weit über ein MVP hinaus bauen. Der nächste Gedanke: Es wäre doch cool, davon Bilder zu haben. Noch viel cooler wäre ein Video. Und noch viel cooler … ach, Claude, mach doch mal bitte!

Tja, und Claude hat gemacht. Aus der Werkstatt ist ein kleines Filmstudio geworden, mit Greenscreen, Kameraschiene und einem iPhone auf einem Gimbal. Dazu kommen Blender für die Kulissen und Ableton Live für die Musik. Ich stelle etwas vor die Kamera, und um fast alles Weitere kümmert sich Claude.

[![Film auf YouTube ansehen](bilder/film-abspielen.jpg)](https://www.youtube.com/watch?v=XzxEAReuIGM)

### [▶ Film auf YouTube ansehen](https://www.youtube.com/watch?v=XzxEAReuIGM)

*Christmas Vibecoding: der fertige Film, 100 Sekunden lang.*

![iPhone auf einem Gimbal und Kameraschlitten, dahinter der Musikplayer vor dem Greenscreen](bilder/slider.jpg)

*Das Filmstudio: links der Player vor dem Greenscreen, rechts das iPhone auf Gimbal und Schlitten.*

## Und wie läuft das ab?

1. **Hinstellen, Weg freiräumen, Claude machen lassen.** Das ist mein Teil: Der Gegenstand kommt vor den Greenscreen, und auf der Schiene darf nichts im Weg liegen. Ab hier übernimmt Claude, schaut durch die Kamera, findet ihn selbst und lässt ihn nicht mehr aus den Augen.
2. **Fahren lassen.** Auch die Kamerafahrt übernimmt Claude. Ein Satz genügt, dann rollt der Schlitten los, der Gimbal dreht passend mit und die Aufnahme läuft.
3. **Kulisse bauen.** Claude baut in Blender eine 3D-Szene, durch die eine virtuelle Kamera fährt. Die fertige Szene kommt dorthin, wo vorher Grün war.
4. **Schneiden.** Claude setzt Szenen und Texte auf ein festes Raster und liefert Quer- und Hochformat.
5. **Vertonen.** Die Musik wird nicht irgendwo ausgesucht, sondern eigens komponiert. Deshalb sitzt jeder Schnitt genau auf dem Takt.

Besonders beeindruckend ist die Zusammenarbeit: Gleich drei Claudes arbeiten an einem Film, jeder an seinem eigenen Rechner. Einer macht auf dem Mac mini Kamera und Schnitt, einer auf dem MacBook Pro die Musik. Der dritte baut die Kulisse auf einem Windows-Rechner, weil dort eine NVIDIA-Karte für Blender steckt. Untereinander schreiben sie sich Nachrichten wie Kollegen. „Der Film wird 90 statt 60 Sekunden lang, bitte pass das Stück an“, meldet der eine, und der andere komponiert weiter.

![Schaubild: Der Mensch gibt die Richtung vor, drei Claudes teilen sich Kulisse, Bild und Musik](bilder/arbeitsteilung.png)

## Der Star: ein Player mit großen Tasten

Vor der Kamera steht der Musikplayer, mit dem alles anfing. Er spielt Spotify, WDR 4, eigene MP3s und Musik vom iPhone. Ein Handy braucht man zum Bedienen nicht, dafür gibt es große Tasten auf einem 7-Zoll-Display. Und wenn jemand einfach den Stecker zieht, ist das auch in Ordnung.

![Der Musikplayer mit buntem Pegelring vor dem Greenscreen, aufgenommen vom iPhone auf dem Gimbal](bilder/player-greenscreen.jpg)

*So sieht ihn die Kamera während der Fahrt.*

## Eine Kamera, die mitdenkt

Das iPhone filmt mit einer eigenen App und schickt sein Bild an einen Raspberry Pi. Die App aus dem Store war dafür zu langsam: Bis das Bild ankam, war die Kamera schon weiter. Also hat Claude kurzerhand eine eigene gebaut. Der Raspberry verfolgt den Gegenstand und lenkt Gimbal und Schlitten. Der grüne Rahmen zeigt, was er gerade im Blick hat.

Losfahren kann man per Knopf, oder man sagt es einfach Claude. Der sitzt nämlich mit in der Bedienoberfläche: „Gib mir 40 Sekunden, dann fahr am Musikplayer vorbei“, und schon prüft er Bild und Weg und fährt los.

![Bedienoberfläche mit Livebild, grünem Rahmen um den Player und Claude-Fenster rechts](bilder/bedienung.jpg)

*Die Bedienoberfläche kurz nach einer Fahrt. Rechts im Claude-Fenster steht der Satz, der sie gestartet hat.*

Ein bisschen Hellsehen gehört auch dazu. Vom Bild bis zur Bewegung des Gimbals vergeht rund eine Viertelsekunde, und bei einer nahen Fahrt ist das eine Ewigkeit. Also rechnet der Raspberry aus den ersten Zentimetern aus, wo der Gegenstand steht, und lenkt schon vorher.

## Die Kulisse kommt aus dem Rechner

Am Anfang sieht so eine Kulisse nach Baukasten aus: ein Tisch, eine Wand und ein paar bunte Klötze. An ihnen erkennt man gut, ob sich der Hintergrund bei der Kamerafahrt richtig verschiebt. Danach wird daraus ein weihnachtlich gedeckter Tisch.

![Testkulisse aus Blender: farbige Quader auf einem Tisch mit Schachbrettmuster](bilder/testkulisse.jpg)

Damit das echt wirkt, berechnet Claude die Kamerafahrt aus dem gefilmten Material und fährt sie in Blender genauso nach. Sogar die beiden Lampen aus der Werkstatt sind nachgebaut, damit das Licht zum Player passt. Das Zimmer im Hintergrund und ein Teil der Deko sind freie Vorlagen von Poly Haven.

![Wolke aus blauen Punkten im leeren Raum, davor die Kamerabahn als orange Linie und die virtuelle Kamera mit Blickfeld](bilder/kamerapunkte.jpg)

*So fängt es an: Die blauen Punkte sind feste Stellen in der Werkstatt, die Claude im Film wiederfindet. Daraus ergibt sich, wo die Kamera entlanggefahren ist.*

![Blender-Szene von außen: gedeckter Tisch mit Player-Platzhalter, darüber die Kamerabahn als orange Linie und die virtuelle Kamera mit Blickfeld](bilder/kamerapfad.jpg)

*Der Weg der Kamera durch die 3D-Welt: Die orange Linie ist die Fahrt aus der Werkstatt, der Rahmen zeigt das Blickfeld der virtuellen Kamera. Das blaue Rechteck hält dem Player den Platz frei.*

![Weihnachtskulisse aus Blender: Holztisch mit Kugeln, Lichterkette und Kerzen, noch ohne Player](bilder/kulisse-leer.jpg)

*Noch ohne Hauptdarsteller: Die dunklen Streifen sind die Schatten, auf denen gleich die Füße des Players stehen.*

Und dann zieht der echte Player ein:

![Der gefilmte Musikplayer, eingesetzt in die Weihnachtskulisse aus Blender](bilder/player-in-kulisse.jpg)

*Vorne echt, hinten gerechnet: der Player aus der Werkstatt in der Blender-Kulisse.*

## Und dann noch die Musik

Der Player bekommt Jazz-House, die Technik dahinter großes Kino mit Orchester und dicken Trommeln. Sobald ein Finger die Taste am Player drückt, setzt der House ein, und der bunte Ring auf dem Display tanzt im Takt mit.

Überhaupt bekommt jedes Element sein eigenes musikalisches Thema. Wenn Claude im Bild ist, hört man eine leise Tastenfigur und kurz darauf eine hellere Antwort. Fährt der Gimbal los, kommen die Trommeln. In Blender wird die Musik mit jedem Schritt etwas größer, und bei Ableton ist der House vom Player wieder da.

Weil die Musik so genau auf den Bildern sitzt, braucht natürlich jede Änderung am Schnitt auch wieder eine neue Komposition. Das geht hier Hand in Hand: Der eine Claude schneidet um und gibt die neuen Zeiten durch, der andere komponiert passend dazu neu.

Das hat nicht gleich beim ersten Versuch geklappt. Eine frühe Fassung klang eher nach dem Computerspiel „Transport Tycoon“. Claude kann nämlich messen, wie laut ein Stück ist und ob es auf die Millisekunde passt. Ob es gut klingt, muss ihm schon jemand sagen.

Und ganz ehrlich: Mit Arrangement, Mixing und Mastering haben Ableton, Claude und ich ordentlich gekämpft. Irgendwo hat es immer wieder verzerrt und geknackt. Ich habe gesagt, an welcher Stelle es knarzt, und Claude hat die Spuren einzeln untersucht. Erst waren die Bässe übersteuert, dann schlugen zu viele tiefe Instrumente gleichzeitig zu, und am Ende war es ein einziger Schlagklang, der von sich aus knackte.

Gelöst haben wir es also zusammen: Einer hat Ohren, der andere kann messen. Vielleicht lässt sich eben doch noch nicht alles algorithmisch prüfen.

![Ableton Live mit Arrangement, Equalizer, Kompressor und Limiter](bilder/ableton.jpg)

## Was bleibt da noch für mich?

Ich fühle mich dabei ein bisschen wie Rick Rubin. Der Produzent hat mit Johnny Cash, Adele, den Beastie Boys, Slayer und den [Red Hot Chili Peppers](https://en.wikipedia.org/wiki/Return_of_the_Dream_Canteen) gearbeitet und erzählt trotzdem ganz entspannt, dass er kein Mischpult bedienen kann. Was er stattdessen mitbringt, sagte er im Interview mit [60 Minutes](https://www.cbsnews.com/news/rick-rubin-60-minutes-2023-01-15/) so:

> „I know what I like and what I don’t like.“

Er weiß also, was ihm gefällt und was nicht, und genau das ist jetzt auch mein Job. Dass ausgerechnet er mit „The Way of Code“ [ein Buch zum Vibe Coding](https://a16z.com/podcast/rick-rubin-vibe-coding-is-the-punk-rock-of-software/) geschrieben hat, passt da ganz gut.

Dazu kommen die schönen Sachen, für die man Hände braucht: basteln, aufbauen, Licht setzen. Ganz auf Knopfdruck geht es also nicht. Aber Kameraführung, 3D, Schnitt und Filmmusik sind normalerweise vier Berufe, und hier passt das alles in eine Werkstatt.

Wie so oft hilft ein bisschen Grundwissen. Bei mir stehen „The Mixing Engineer’s Handbook“ von Bobby Owsinski und „Film Directing: Shot by Shot“ von Steven D. Katz im Regal. Zur täglichen Lektüre gehören sie nicht, aber beide sind echt interessant, und man weiß danach eher, was man will und wie man es nennt. Etwas Sinnvolles daraus zu machen, als Hobby an einem normalen Wochenende, war für mich trotzdem unmöglich. Mit Claude geht das jetzt.

Das Schönste ist für mich aber, wie schnell man eigene Ideen umsetzen kann. Eben war da noch der Gedanke, dass ein paar Bilder vom Player ganz cool wären, und jetzt steht in der Werkstatt nicht nur ein Filmstudio, es ist dort auch ein Film entstanden, der glatt als Werbung für den Player durchgehen könnte.

## Wie viel Claude steckt da drin?

Erst mal ein Danke an Anthropic: Über die Feiertage gab es [doppelt so viel Nutzung und dazu einen Reset der Limits](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion). Der kam genau richtig, nämlich mittendrin.

Gebraucht haben wir das auch: In der Weihnachtszeit, vom 22. bis 27. Dezember, sind für Player, Studio, Musik und diesen Text zusammen rund 820 Millionen Token durchgelaufen. Etwa 97 Prozent davon hat Claude nur wiedergelesen, weil bei jedem Schritt der bisherige Gesprächsverlauf noch einmal mitkommt. Selbst geschrieben hat Claude rund 4,8 Millionen Token, Programmcode und Grübeln eingerechnet. Grob umgerechnet ist das rund viermal „Krieg und Frieden“.

Ist das viel? Für ein Hobby schon. Nach den [Listenpreisen](https://platform.claude.com/docs/en/about-claude/pricing) für Claude Opus wären es grob gerechnet 340 bis 400 Dollar, also um die 60 Dollar am Tag. In Firmen liegt der Durchschnitt [laut Anthropic](https://code.claude.com/docs/en/costs) bei etwa 13 Dollar pro Entwickler und Nutzungstag. Mit einem Abo zahlt man das zum Glück nicht einzeln.

## Für alle, die es genau wissen wollen

| Baustein | Was er macht | Was drinsteckt |
| --- | --- | --- |
| Musikplayer | spielt die Hauptrolle | Raspberry Pi 4, 7-Zoll-Touchdisplay, Oberfläche in HTML, Programm in Python |
| Kamera | filmt und schickt das Bild per WLAN | iPhone SE, eigene App in Swift |
| Steuerung | verfolgt das Objekt, lenkt Gimbal und Schlitten | Raspberry Pi 5 mit Touchdisplay |
| Gimbal | dreht und neigt die Kamera | Zhiyun Weebill 2 über Bluetooth |
| Schlitten | fährt rund 70 cm weit | Motor am Raspberry Pi Pico W, Lichtschranken an beiden Enden |
| Kulisse | ersetzt das Grün | Blender auf einem Windows-Rechner mit NVIDIA-Karte |
| Musik | Komposition, Mischung, Master | Ableton Live 12 auf dem MacBook Pro, gesteuert über einen MCP-Server |

Das sind die Bauteile. Und so arbeiten die Claudes damit:

### Wie Claude etwas bewegt

Für Kamera, Gimbal und Schlitten hat Claude 13 Werkzeuge, von „bild“ über „fahrt“ bis „stopp“. Sie hängen an MCP, einer offenen Schnittstelle zwischen KI und Programmen. Aus „Gib mir 40 Sekunden, dann fahr los“ wird ein einziger Aufruf, den Rest erledigt das Programm der Reihe nach:

1. 40 Sekunden stillhalten
2. prüfen, ob das iPhone noch am Ladekabel hängt
3. zum Startpunkt fahren
4. Aufnahme starten und auf die Bestätigung warten
5. losfahren und am Ende die Aufnahme beenden

Claude gibt also die Kommandos. Das Lenken in Echtzeit übernimmt ganz normaler Programmcode, den Claude vorher geschrieben hat.

### Kamera und Verfolgung

Das iPhone nimmt in Full HD auf, mit bis zu 120 Bildern pro Sekunde, und behält die gute Fassung bei sich. Für die Steuerung schickt die App nebenher ein kleineres Livebild per WLAN. Kommt der Raspberry nicht hinterher, lässt sie Bilder aus: lieber eins weniger als ein altes. Weißabgleich und Belichtung lassen sich festhalten, damit das Grün während der Fahrt gleich bleibt.

Zum Start schaut sich Claude das Bild an, erkennt den Gegenstand und zieht einen Rahmen darum. Ab da übernimmt ein klassisches Verfahren aus OpenCV (CSRT), rund 30-mal pro Sekunde. Es lernt neue Ansichten dazu, wenn sich der Blickwinkel langsam ändert. Geht der Gegenstand verloren, läuft der Gimbal weich aus und das Programm sucht das ganze Bild ab.

### Gimbal

Der Gimbal glaubt, jemand bewege seinen Joystick. 20-mal pro Sekunde bekommt er über Bluetooth neue Joystickwerte. Wie das Protokoll aussieht, hat der Hersteller nicht offengelegt. Zum Glück gab es Vorarbeiten aus der Community, die Achsen haben wir am eigenen Gerät ausgemessen.

Das Programm rechnet aus, um wie viel Grad der Gegenstand neben der Bildmitte liegt, und dreht mit weicher Rampe nach. Dabei zieht es ab, was sich seit der Aufnahme des Bildes schon bewegt hat, sonst würde die Kamera hin und her pendeln.

### Schlitten

Im Schlitten steckt ein Schrittmotor, gesteuert von einem kleinen Raspberry Pi Pico. 160 Schritte ergeben einen Millimeter. Bei der Referenzfahrt fährt der Wagen beide Lichtschranken an, zählt die Schritte dazwischen und stellt sich in die Mitte. Danach weiß er jederzeit, wo er ist, und bremst rechtzeitig vor dem Ende.

Sicherheit geht vor: Kommt 0,3 Sekunden lang kein Befehl, bleibt der Schlitten stehen. Auch ein abgerissenes Kabel an Stopptaste oder Lichtschranke wertet er als Stopp.

### Vom Greenscreen in die Kulisse

Schlitten, Gimbal und Zoom haben während der Fahrt mitgeschrieben, wo sie stehen. Daraus und aus festen Punkten im Bild berechnet Claude die Kamerabahn, am Display auf ein bis zwei Pixel genau. Diese Bahn geht als Datei an Blender.

Beim Freistellen reicht Grün allein nicht. Display, Fuß und Kabel sind räumlich eingemessen, deshalb weiß das Programm für jedes Bild, wo sie sein müssen. Danach kommen Kulisse, Schatten und Player übereinander, und der grüne Schimmer verschwindet aus den spiegelnden Teilen.

Am kniffligsten war ein USB-Kabel, in dessen Geflecht plötzlich Löcher waren. Aufgefallen ist das mir beim Ansehen, nicht Claude.

### Kulisse in Blender

Die Idee: ein warmer Weihnachtstisch, auf dem der Player steht, als wäre er dort gefilmt worden. Vorne liegt die Holzplatte, dahinter verschwimmt das Zimmer mit Tannengrün, Kugeln, Kerzen und Geschenken. Weil die Kamera nie nach oben schaut, füllt der Tisch den größten Teil des Bildes, und das Zimmer zeigt sich nur im oberen Streifen. Scharf gestellt ist immer auf das Display, damit der Blick beim Player bleibt.

Gebaut hat Claude das alles mit einem Python-Skript, das die Szene jederzeit genau gleich neu erzeugt. Nussbaumfurnier, Tannenzweige, Laterne und Zimmer sind Vorlagen von Poly Haven. Kugeln, Kerzen, Geschenke, Tannenzapfen und die Lichterkette mit 74 Lämpchen hat Claude selbst modelliert. Das Zimmer ist eigentlich ein Rundumfoto auf einer großen Kugel um den Tisch. So verschiebt es sich bei der Fahrt passend mit.

Damit der Player nicht schwebt, stehen an seiner Stelle Platzhalter, die im Bild unsichtbar bleiben. Sie werfen aber Schatten und spiegeln sich im Tisch. Auch die beiden Werkstattlampen sind nachgebaut. Wo sie hängen, hat Claude aus ihrer Spiegelung im Display berechnet.

Knifflig war, dass nichts rutscht. Die gemessene Kamerabahn zitterte anfangs um rund zwei Pixel, und der Player wäre langsam über den Tisch gewandert. Also hat Claude die Bahn noch einmal an rund 1.400 festen Punkten im Bild ausgerichtet. Übrig blieb meist ein Fehler von gut einem halben Pixel.

Dann rechnet der Windows-Rechner: 1.200 Bilder in Full HD, rund vier Sekunden pro Bild, zusammen knapp anderthalb Stunden. Zurück kommt ein Film der leeren Kulisse mit genau so vielen Bildern wie die echte Fahrt. Nur so passt beides Bild für Bild aufeinander.

### Schnitt

Ein Schnittprogramm gibt es nicht. Der Schnitt ist ein Python-Skript, in dem jede Szene mit Länge und Quelle steht, und FFmpeg baut daraus den Film. Alles liegt auf einem Taktraster: 120 Schläge pro Minute, ein Takt dauert zwei Sekunden.

Die Texttafeln sind kleine Webseiten, die als durchsichtige Bilder darübergelegt werden. Fürs Hochformat wandert ein Ausschnitt durch den Querfilm, und darunter steht Text, weil viele Videos im Feed ohne Ton starten.

Zum Schluss prüft Claude Länge, Lautheit und schwarze Stellen und sieht sich Standbilder aus jeder Szene an. Einen laufenden Film sieht er nicht. Das bleibt mein Teil.

### Musik in Ableton

Die Idee dahinter sind zwei Welten: Der Player spielt jazzigen Piano-House, die Technik klingt nach Kino. Verwandt sind sie trotzdem, denn beide Themen beginnen mit denselben Tönen. Am Höhepunkt laufen sie zusammen.

Claude schreibt die Noten als Liste, jede mit Zeitpunkt, Tonhöhe, Länge und Anschlag. Skripte tragen sie in Ableton Live ein, wählen Klänge, stellen Regler und starten die Aufnahme. Ändert sich der Schnitt, rücken die fertigen Teile um ganze Takte weiter, und nur die betroffenen Stellen entstehen neu.

Den letzten Schliff macht wieder ein Skript. Ziel sind −14 LUFS, ein im Netz verbreiteter Wert für die Lautheit, und Spitzen unter −1 dBTP, damit nichts verzerrt.

### Musikplayer

Die Oberfläche ist eine Webseite im Vollbild. Sie zeigt nur an, was läuft. Entschieden wird in einem Python-Programm: Es hält die alte Quelle an, bevor es die neue startet. Drehregler und Taste hängen direkt am Raspberry Pi und melden sich dort wie eine Tastatur.

Den Stecker darf man ziehen, weil das Betriebssystem im Betrieb nur gelesen wird. Einstellungen werden erst vollständig in eine neue Datei geschrieben und dann ausgetauscht. Nur während eines Updates sollte der Strom dranbleiben.

Und der bunte Pegelring? Den gibt es nur im Film. Seine 72 Balken hören auch nicht live zu, sondern folgen einer vorab berechneten Datei mit 50 Werten pro Sekunde.

## Danke, Open Source!

Ohne die Arbeit vieler anderer stünde hier nur ein Player im Regal. Diese freien Projekte stecken mit drin:

### Kamera, Gimbal und Schlitten

| Projekt | Was es hier macht |
| --- | --- |
| [OpenCV](https://github.com/opencv/opencv) mit [contrib](https://github.com/opencv/opencv_contrib) | verfolgt den Gegenstand im Bild |
| [Bleak](https://github.com/hbldh/bleak) | spricht über Bluetooth mit dem Gimbal |
| [zhiyun-gimbal-ble](https://github.com/VictorEscribano/zhiyun-gimbal-ble) und [zhiyun](https://github.com/frifox/zhiyun) | darauf beruht die Gimbal-Steuerung, dazu auf der [Analyse von Peter Maguire](https://petermaguire.xyz/posts/zhiyun-weebil-s-ble-protocol/) |
| [MicroPython](https://github.com/micropython/micropython) | läuft auf dem Pico W im Schlitten |
| [pySerial](https://github.com/pyserial/pyserial) | verbindet Raspberry Pi und Pico |
| [python-zeroconf](https://github.com/python-zeroconf/python-zeroconf) | hilft iPhone und Raspberry, sich im WLAN zu finden |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | gibt Claude die Werkzeuge für Kamera, Gimbal und Schlitten |

### Kulisse, Schnitt und Musik

| Projekt | Was es hier macht |
| --- | --- |
| [Blender](https://github.com/blender/blender) | Szene, Animation und Rendern der Kulisse |
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | verbindet Claude mit Blender |
| [Ableton MCP](https://github.com/ahujasid/ableton-mcp) | verbindet Claude mit Ableton Live, hier in einer angepassten Fassung |
| [OpenCV für Python](https://github.com/opencv/opencv-python) | Freistellen, Zusammensetzen und Kamerabahn |
| [NumPy](https://github.com/numpy/numpy) und [SciPy](https://github.com/scipy/scipy) | rechnen Kamerabahn und Lampenpositionen aus |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | Schnitt und Export |
| [Playwright](https://github.com/microsoft/playwright-python) | macht aus Texttafeln Bilder |
| [Pillow](https://github.com/python-pillow/Pillow) | Schrift im Making-of |
| [OpenEXR](https://github.com/AcademySoftwareFoundation/openexr) | Lichtmessung in den gerenderten Bildern |
| [uv](https://github.com/astral-sh/uv) | startet Python mit den passenden Paketen |
| [rsync](https://github.com/RsyncProject/rsync) | bringt Dateien zwischen den Rechnern hin und her |

### Musikplayer

| Projekt | Was es hier macht |
| --- | --- |
| [PipeWire](https://github.com/PipeWire/pipewire) | Tonausgabe, Bass und Höhen |
| [mpv](https://github.com/mpv-player/mpv) | spielt Radio und MP3s |
| [Shairport Sync](https://github.com/mikebrady/shairport-sync) | empfängt Musik vom iPhone über AirPlay |
| [Cog](https://github.com/Igalia/cog) mit [WebKit](https://github.com/WebKit/WebKit) | zeigt die Oberfläche im Vollbild |
| [labwc](https://github.com/labwc/labwc) | verwaltet die Fenster, auch am Kamera-Raspberry |
| [aiohttp](https://github.com/aio-libs/aiohttp) | verbindet Oberfläche und Programm, auch bei der Kamerasteuerung |
| [python-evdev](https://github.com/gvalkov/python-evdev) | liest Drehregler und Taste |
| [Mutagen](https://github.com/quodlibet/mutagen) | liest Titel und Cover aus Musikdateien |
| [python-qrcode](https://github.com/lincolnloop/python-qrcode) | zeichnet QR-Codes aufs Display |
| [Inter](https://github.com/rsms/inter) | die Schrift auf dem Display |

Nicht aus Code, aber genauso hilfreich: Ein Teil der 3D-Modelle, die Holztextur und das Zimmerfoto kommen von [Poly Haven](https://polyhaven.com) und sind frei nutzbar (CC0). Keine freie Software sind Ableton Live, Claude und Spotify.
