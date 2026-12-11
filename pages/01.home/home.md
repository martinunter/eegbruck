---
title: Home
template: home
# ─────────────────────────────────────────────────────────────
#  STARTSEITE – alle Abschnitte in dieser Datei.
#  Text hinter dem ":" ändern, Listeneinträge mit "-" ergänzen oder löschen.
#  Platzhalter in [eckigen Klammern] vor Go-live prüfen.
# ─────────────────────────────────────────────────────────────

hero:
    titel: "Strom vom Nachbarn"
    text: "Wir sind die Erneuerbare-Energie-Gemeinschaft für Bruck an der Glocknerstraße und den Pinzgauer Zentralraum. Was die PV-Anlagen unserer Mitglieder zu viel erzeugen, verbrauchen andere Mitglieder in der Region. Ihre bisherigen Verträge bleiben bestehen."
    button_text: "Mitglied werden"
    button_url: "/anmelden"
    link_text: "Tarife ansehen"
    link_url: "/aktuelle-tarife"

# Fotos (Dummy-Bilder, vor Go-live durch Vereinsfotos ersetzen) – Dateien: themes/eeg-bruck/images/foto-*-1600.jpg / -800.jpg
fotos:
    landschaft_alt: "Abendhimmel mit orange leuchtenden Wolken über dem Pinzgauer Tal"
    pv_alt: "Photovoltaikmodul auf einem Schindeldach, im Hintergrund verschneite Berge"
    haus_alt: "Holzhaus am Hang im Gegenlicht der tiefstehenden Sonne, dahinter Berge"
    blume_alt: "Pusteblume im Gegenlicht der Sonne"

eckpunkte:
    - "Kein jährlicher Mitgliedsbeitrag"
    - "Jederzeit kündbar"
    - "Ihr Stromlieferant bleibt"

erzeuger:
    titel: "Sie haben eine PV-Anlage"
    text: "Ihr Überschuss geht an Mitglieder in der Region statt anonym ins Netz. Dafür erhalten Sie eine Vergütung nach dem Tarifblatt der EEG. Wer Strom aus einem Batteriespeicher einspeist, bekommt 2,5 ct/kWh Aufschlag."
verbraucher:
    titel: "Sie brauchen Strom"
    text: "Sie beziehen Ökostrom aus der Region zum EEG-Preis. Weil der Strom das Tal nicht verlässt, zahlen Sie dafür weniger Netzgebühren."
    vorteile:
        - "Rund 28 % weniger Netzgebühren auf den EEG-Anteil [bestätigen]"
        - "Keine Elektrizitätsabgabe auf den EEG-Anteil [bestätigen]"
        - "Kein Erneuerbaren-Förderbeitrag auf den EEG-Anteil [bestätigen]"
beides: "Beides zugleich geht auch: Jedes Mitglied kann Strom erzeugen und beziehen."

# Werte aus dem Tarifblatt 2026 – bei Tarifänderung hier UND unter „Aktuelle Tarife" anpassen
preise:
    titel: "Unsere Preise sind kein Geheimnis"
    bezug_label: "Sie beziehen Strom"
    bezug_wert: "12,40–12,90 ct"
    bezug_detail: "pro kWh netto, je nach Jahreszeit"
    einspeisung_label: "Sie speisen ein"
    einspeisung_wert: "9,90–11,80 ct"
    einspeisung_detail: "pro kWh brutto für PV bis 50 kWp, je nach Größe und Jahreszeit"
    stand: "Tarifblatt 2026, gültig ab 1. Jänner 2026"

# Einzugsgebiet – Karte: themes/eeg-bruck/images/einzugsgebiet.svg
gebiet:
    titel: "Wer kann mitmachen?"
    text: "Mitmachen kann, wessen Zählpunkt am Umspannwerk Pinzgau von Salzburg Netz angeschlossen ist. Das ist ungefähr der Raum von Taxenbach bis Niedernsill."
    abfrage_text: "Ob Ihre Adresse dazugehört, zeigt die Nahebereichsabfrage von Salzburg Netz. Wer seine Zählpunktnummer eingibt, bekommt das genaueste Ergebnis. Als Antwort erhalten Sie zwei Nummern, die Lokal-ID und die Regional-ID."
    regional_id: "47615830"
    pruefen_titel: "Regional-ID prüfen"
    pruefen_text: "Für uns zählt nur die Regional-ID. Die Lokal-ID können Sie ignorieren. Tragen Sie die Regional-ID aus der Antwort von Salzburg Netz hier ein:"
    pruefen_ja: "Diese Regional-ID gehört zum Umspannwerk Pinzgau. Sie können bei uns mitmachen."
    pruefen_nein: "Diese Regional-ID gehört nicht zum Umspannwerk Pinzgau. Im Zweifel schreiben Sie uns, wir klären es mit Salzburg Netz."
    pruefen_fehler: "Die Regional-ID besteht aus 8 Ziffern."
    abfrage_link_text: "Zur Nahebereichsabfrage von Salzburg Netz"
    abfrage_url: "https://www.salzburgnetz.at/stromnetz/energiegemeinschaften/nahebereichsabfrage.html"
    karte_alt: "Karte des Pinzgaus. Hervorgehoben sind Taxenbach, Bruck, Fusch, Zell am See, Kaprun, Piesendorf und Niedernsill."
    karte_hinweis: "Ungefähre Darstellung nach Gemeindegrenzen. Verbindlich ist die Zuordnung durch Salzburg Netz. Gemeindegrenzen: Statistik Austria, CC BY 4.0."

# Mitgliederzahl – einmal im Monat aktualisieren (Zahl UND Stand)
mitglieder:
    anzahl: "555"
    text: "Mitglieder teilen schon Strom in der Region"
    stand: "Dezember 2026"

schritte_titel: "So werden Sie Mitglied"
schritte_einleitung: "Der Ablauf ist derselbe, ob Sie Strom einspeisen, beziehen oder beides."
schritte:
    - titel: "Anmelden"
      text: "Sie melden sich per Formular oder E-Mail an und nennen uns Ihre Zählpunkte, für den Bezug, für die Einspeisung oder für beides. Beim Beitritt fällt eine einmalige Gebühr laut Tarifblatt an."
    - titel: "Zuordnung"
      text: "Die EEG meldet Ihre Zählpunkte bei Salzburg Netz an. Ihr Stromliefervertrag und, falls Sie einspeisen, Ihr Vertrag für den Überschuss laufen unverändert weiter."
    - titel: "Teilen"
      text: "Viertelstündlich wird gemessen: Der Strom, den Einspeiser gerade liefern, wird auf die Mitglieder verteilt, die gleichzeitig Strom brauchen. Was die Gemeinschaft nicht abnimmt oder nicht liefern kann, läuft wie bisher über Ihre Verträge."
    - titel: "Abrechnen"
      text: "Die EEG rechnet direkt mit Ihnen ab: Für bezogenen Strom erhalten Sie eine Rechnung, für eingespeisten eine Gutschrift. Rechnung bzw. Gutschrift Ihres bisherigen Vertragspartners kommen wie gewohnt dazu."

faq_titel: "Fragen, die uns oft gestellt werden"
faq:
    - frage: "Muss ich meinen Stromlieferanten wechseln?"
      antwort: "Nein. Die Teilnahme ist freiwillig und Ihr bestehender Vertrag bleibt aufrecht. Die EEG deckt nur den Teil Ihres Verbrauchs, der aus der Gemeinschaft kommt."
    - frage: "Was kostet die Mitgliedschaft?"
      antwort: "Beim Beitritt zahlen Sie eine einmalige Gebühr, gestaffelt nach Ihrer Jahresmenge. Einen jährlichen Mitgliedsbeitrag gibt es derzeit nicht. Die genauen Beträge stehen im Tarifblatt."
      link_text: "Zum Tarifblatt"
      link_url: "/aktuelle-tarife"
    - frage: "Kann ich wieder austreten?"
      antwort: "Ja, jederzeit. Es gibt keine Bindung."
    - frage: "Gehört meine Adresse zum Gebiet der EEG?"
      antwort: "Entscheidend ist, ob Ihr Zählpunkt am Umspannwerk Pinzgau hängt. Das prüfen Sie mit der Nahebereichsabfrage von Salzburg Netz: Die Regional-ID in der Antwort muss 47615830 lauten. Im Zweifel klären wir es beim Beitritt mit dem Netzbetreiber."
    - frage: "Wer steckt hinter der EEG?"
      antwort: "Ein Verein aus der Region, der nicht gewinnorientiert arbeitet. Der Vorstand ist unten aufgeführt."

vorstand_titel: "Der Vorstand"
team:
    - name: "DI Johann Gratz"
      rolle: "Obmann"
    - name: "Josef Fürstaller"
      rolle: "Obmann-Stellvertreter"
    - name: "Gotthard Dick"
      rolle: "Schriftführer"
    - name: "Prof. Dr. Thomas Thurner"
      rolle: "Schriftführer-Stellvertreter"
    - name: "Stefan Hörbiger"
      rolle: "Kassier"
    - name: "Caroline Magerl"
      rolle: "Vorstandsassistentin"

kontakt_titel: "Fragen? Schreiben Sie uns."
kontakt_mails:
    - zweck: "Allgemeines und Beitritt"
      mail: "info@eegbruckpinzgau.at"
    - zweck: "Abrechnung"
      mail: "kassa@eegbruckpinzgau.at"
---
