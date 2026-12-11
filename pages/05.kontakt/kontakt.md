---
title: Kontakt
untertitel: "Schreiben Sie uns eine E-Mail oder nutzen Sie das Kontaktformular. Wir melden uns so bald wie möglich."

# ── Abschnitts-Überschriften ──
abschnitt_kontakte: "Per E-Mail"
abschnitt_formular: "Nachricht senden"

# ── Ansprechpartner (E-Mail-Adressen des Vereins, keine privaten Adressen) ──
kontakte:
    - zweck: "Allgemeine Fragen, Mitgliedschaft, Beitritt"
      mail: "info@eegbruckpinzgau.at"
    - zweck: "Abrechnung, Rechnungen und Gutschriften"
      mail: "kassa@eegbruckpinzgau.at"

hinweis_netzgebiet: "Alle, deren Zählpunkt am Umspannwerk Pinzgau (Netzbetreiber Salzburg Netz) angeschlossen ist. Ob das bei Ihnen zutrifft, zeigt die Nahebereichsabfrage von Salzburg Netz."

# ── Grav Form Plugin Definition ──
form:
    name: contact-form
    fields:
        name:
            id: name
            type: text
            label: "Ihr Name"
            autocomplete: name
            validate:
                required: true
        email:
            id: email
            type: email
            label: "E-Mail-Adresse"
            autocomplete: email
            validate:
                required: true
        betreff:
            id: betreff
            type: select
            label: "Betreff"
            default: "Sonstiges"
            options:
                "Mitgliedschaft / Beitritt": "Mitgliedschaft / Beitritt"
                "Einspeisung (PV-Anlage)": "Einspeisung (PV-Anlage)"
                "Fragen zu Tarifen": "Fragen zu Tarifen"
                "Abrechnung": "Abrechnung"
                "Sonstiges": "Sonstiges"
        nachricht:
            id: nachricht
            type: textarea
            label: "Ihre Nachricht"
            rows: 6
            validate:
                required: true
        honeypot:
            type: honeypot
    buttons:
        submit:
            type: submit
            value: "Nachricht absenden"
    process:
        - email:
            subject: "[EEG Bruck] Kontaktanfrage: {{ form.value.betreff }}"
            body: "<p><strong>Von:</strong> {{ form.value.name|e }}<br><strong>E-Mail:</strong> {{ form.value.email|e }}<br><strong>Betreff:</strong> {{ form.value.betreff|e }}</p><p><strong>Nachricht:</strong><br>{{ form.value.nachricht|e|nl2br }}</p>"
            from: info@eegbruckpinzgau.at
            from_name: "EEG Bruck Website"
            to: info@eegbruckpinzgau.at
            reply_to: "{{ form.value.email }}"
        - message: "Vielen Dank! Wir werden uns so bald wie möglich bei Ihnen melden."
        - reset: true
---

[Zur Nahebereichsabfrage von Salzburg Netz](https://www.salzburgnetz.at/stromnetz/energiegemeinschaften/nahebereichsabfrage.html)
