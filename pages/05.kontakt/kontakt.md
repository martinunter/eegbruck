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

# ── Kontaktformular-Felder ──
formular:
    label_name: "Ihr Name"
    label_email: "E-Mail-Adresse"
    label_betreff: "Betreff"
    label_nachricht: "Ihre Nachricht"
    placeholder_name: "Max Mustermann"
    placeholder_email: "max@beispiel.at"
    placeholder_nachricht: "Schreiben Sie uns …"
    betreff_optionen:
        - "Mitgliedschaft / Beitritt"
        - "Einspeisung (PV-Anlage)"
        - "Fragen zu Tarifen"
        - "Abrechnung"
        - "Sonstiges"

hinweis_netzgebiet: "Alle, deren Zählpunkt am Umspannwerk Pinzgau (Netzbetreiber Salzburg Netz) angeschlossen ist. Ob das bei Ihnen zutrifft, zeigt die Nahebereichsabfrage von Salzburg Netz."

# ── Grav Form Plugin Definition ──
form:
    name: contact-form
    action: /kontakt
    process:
        email:
            subject: "[EEG Bruck] Kontaktanfrage: {{ form.value.betreff }}"
            body: "<p><strong>Von:</strong> {{ form.value.name }}<br><strong>E-Mail:</strong> {{ form.value.email }}<br><strong>Betreff:</strong> {{ form.value.betreff }}</p><p><strong>Nachricht:</strong><br>{{ form.value.nachricht|nl2br }}</p>"
            from: info@eegbruckpinzgau.at
            from_name: "EEG Bruck Website"
            to: info@eegbruckpinzgau.at
            reply_to: "{{ form.value.email }}"
        message: "Vielen Dank! Wir werden uns so bald wie möglich bei Ihnen melden."
        reset: true
---

[Zur Nahebereichsabfrage von Salzburg Netz](https://www.salzburgnetz.at/stromnetz/energiegemeinschaften/nahebereichsabfrage.html)
