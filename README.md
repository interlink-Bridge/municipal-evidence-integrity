# Bevor das Rechenzentrum kommt – öffentliche Forschungsvorschau

**Interlink Bridge · Alexanja Senke · v0.1 · 4. Dezember 2026**

Das Handbuch klärt auf. Das Cockpit dokumentiert. Die Kommune entscheidet.

Diese eigenständige Forschungsvorschau beschreibt ein kommunales Prüfkonzept und die experimentell erprobte Evidence-Integrity-Architektur. Sie enthält nicht das vollständige, noch fachlich zu prüfende RC4-Cockpit.

**DOI der Forschungsnotiz:** [10.5281/zenodo.24826401](https://doi.org/10.5281/zenodo.24826401) – auf Zenodo veröffentlicht (Bestätigung der Autorin). Die DOI bezeichnet den Bericht, nicht eine separate Software-Veröffentlichung.

## Schnellzugang – für Gemeinden, Verwaltungen und Fachredaktionen

| Was möchten Sie tun? | Direkter Zugang |
| --- | --- |
| Ohne Installation ausprobieren | [Live-Demonstrator](https://interlink-bridge.github.io/municipal-evidence-integrity/) |
| Kommunale Bedeutung verstehen | [Deutschsprachiger Fachbeitrag](KOMMUNALER_FACHBEITRAG.md) |
| Forschung nachlesen | [PDF mit deutscher Zusammenfassung](Evidence_Integrity_Municipal_Decisions_v0_1.pdf) |
| Offline-Fassung herunterladen | [Release v0.1.0 – Source code (ZIP)](https://github.com/interlink-Bridge/municipal-evidence-integrity/releases/tag/v0.1.0) |
| Wissenschaftlich zitieren | [Zenodo-DOI](https://doi.org/10.5281/zenodo.24826401) · [CITATION.cff](CITATION.cff) |
| Fachliches Feedback geben | [GitHub Issues](https://github.com/interlink-Bridge/municipal-evidence-integrity/issues) – keine vertraulichen Daten |

**Wichtig:** Öffentlich verfügbar sind die Forschungsnotiz und ein Lehrbeispiel mit zwei fiktiven Fällen, nicht das vollständige Handbuch oder das 100-Fragen-Prüfcockpit. Der eingefrorene Release v0.1.0 bleibt unverändert; die nachträglich ergänzten Einstiegsinformationen befinden sich auf main. Der Live-Demonstrator wurde am 4. Dezember 2026 in sechs praktischen Tests durch die Projektoperatorin bestätigt.

## Ausprobieren

`index.html` lokal im Browser öffnen. Über GitHub Pages steht auch der [Live-Demonstrator](https://interlink-bridge.github.io/municipal-evidence-integrity/) zur Verfügung. Zwei fiktive Prüffälle zeigen HOLD, REVIEW und READY. Ein Klick auf „Fiktive Nachweise laden“ führt zu REVIEW; die getrennte simulierte Vollständigkeitsprüfung führt zu READY. Eine Änderung an einem Prüffeld setzt die simulierte menschliche Prüfung zurück. Das JSON-Protokoll kann heruntergeladen werden. Keine realen Angaben eingeben. Keine Netzwerkverbindungen oder persistente Speicherung im Demo-Code.

- [Forschungsnotiz (PDF)](Evidence_Integrity_Municipal_Decisions_v0_1.pdf) – Englisch mit deutscher Zusammenfassung.
- [Forschungsnotiz (Markdown)](RESEARCH_NOTE.md) – editierbarer Text.
- [Demonstrator](index.html) – unabhängiges Lehrbeispiel, keine Umsetzung der vollständigen kryptografischen Infrastruktur.
- [SHA256SUMS](SHA256SUMS) – Integritätswerte dieser öffentlichen Fassung; keine Signatur oder Vertrauensbescheinigung.

## Status und Grenzen

Die Forschungsnotiz berichtet über projektinterne Tests. Der private Laborbestand wird nicht mitgeliefert; die originalen Ende-zu-Ende-Ergebnisse sind damit nicht öffentlich vollständig reproduzierbar. Keine externe Signiereridentität, keine geprüfte TSA-Sperrinformation, keine qualifizierte eIDAS-Zeitstempelung, keine fachliche oder rechtliche Produktivfreigabe. **PRODUCTION_ADMISSION = HOLD.** Keine Genehmigungsautomatik, keine Rechtsberatung, keine Fristaussetzung.

Fachliche Rückmeldungen zu Nachweisanforderungen, kommunaler Praxis und Governance sind willkommen. Keine echten personenbezogenen, kommunalen oder vertraulichen Dokumente in öffentliche Issues einstellen.

## Lizenz

Eigener Demonstrator-Code: EUPL-1.2 (`LICENSE`). Eigene Dokumentation: CC BY-SA 4.0 (`LICENSE-DOCS.txt`), soweit Rechte bestehen. Der PDF enthält eingebettete DejaVu-Schrift; deren Lizenzhinweis ist separat beigefügt. Keine Lizenzgewährung für private RC4-Bestände oder fremde Rechte. Standards werden nur referenziert.
