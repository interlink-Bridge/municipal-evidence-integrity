# Bevor das Rechenzentrum kommt – öffentliche Forschungsvorschau

**Interlink Bridge · Alexanja Senke · v0.1 · 4. Dezember 2026**

Das Handbuch klärt auf. Das Cockpit dokumentiert. Die Kommune entscheidet.

Diese eigenständige Forschungsvorschau beschreibt ein kommunales Prüfkonzept und die experimentell erprobte Evidence-Integrity-Architektur. Sie enthält nicht das vollständige, noch fachlich zu prüfende RC4-Cockpit.

**DOI der Forschungsnotiz:** [10.5281/zenodo.24826401](https://doi.org/10.5281/zenodo.24826401) – auf Zenodo veröffentlicht (Bestätigung der Autorin). Die DOI bezeichnet den Bericht, nicht eine separate Software-Veröffentlichung.

## Ausprobieren

`index.html` lokal im Browser öffnen. Sobald GitHub Pages aktiviert ist, steht auch der [Live-Demonstrator](https://interlink-bridge.github.io/municipal-evidence-integrity/) zur Verfügung. Zwei fiktive Prüffälle zeigen HOLD, REVIEW und READY. Ein Klick auf „Fiktive Nachweise laden“ führt zu REVIEW; die getrennte simulierte Vollständigkeitsprüfung führt zu READY. Eine Änderung an einem Prüffeld setzt die simulierte menschliche Prüfung zurück. Das JSON-Protokoll kann heruntergeladen werden. Keine realen Angaben eingeben. Keine Netzwerkverbindungen oder persistente Speicherung im Demo-Code.

- [Forschungsnotiz (PDF)](Evidence_Integrity_Municipal_Decisions_v0_1.pdf) – Englisch mit deutscher Zusammenfassung.
- [Forschungsnotiz (Markdown)](RESEARCH_NOTE.md) – editierbarer Text.
- [Demonstrator](index.html) – unabhängiges Lehrbeispiel, keine Umsetzung der vollständigen kryptografischen Infrastruktur.
- [SHA256SUMS](SHA256SUMS) – Integritätswerte dieser öffentlichen Fassung; keine Signatur oder Vertrauensbescheinigung.

## Status und Grenzen

Die Forschungsnotiz berichtet über projektinterne Tests. Der private Laborbestand wird nicht mitgeliefert; die originalen Ende-zu-Ende-Ergebnisse sind damit nicht öffentlich vollständig reproduzierbar. Keine externe Signiereridentität, keine geprüfte TSA-Sperrinformation, keine qualifizierte eIDAS-Zeitstempelung, keine fachliche oder rechtliche Produktivfreigabe. **PRODUCTION_ADMISSION = HOLD.** Keine Genehmigungsautomatik, keine Rechtsberatung, keine Fristaussetzung.

Fachliche Rückmeldungen zu Nachweisanforderungen, kommunaler Praxis und Governance sind willkommen. Keine echten personenbezogenen, kommunalen oder vertraulichen Dokumente in öffentliche Issues einstellen.

## Lizenz

Eigener Demonstrator-Code: EUPL-1.2 (`LICENSE`). Eigene Dokumentation: CC BY-SA 4.0 (`LICENSE-DOCS.txt`), soweit Rechte bestehen. Der PDF enthält eingebettete DejaVu-Schrift; deren Lizenzhinweis ist separat beigefügt. Keine Lizenzgewährung für private RC4-Bestände oder fremde Rechte. Standards werden nur referenziert.
