# Projektregeln

## Review und Merge nach Risiko

Für Dominik und Konstantin gelten mit ihren eigenen Projektzugängen dieselben
Merge-Kriterien. Diese Projektregel ersetzt pauschale persönliche Freigaben
für PRs, auch für Integrationen und Releases. Der vollständige Diff zum
aktuellen Ziel entscheidet, bei Releases einschließlich aller Änderungen
seit dem letzten Release. PostHog-Empfehlungs-PRs bleiben ausschließlich
beim Nutzer. KI-Agenten dürfen sie weder prüfen noch bearbeiten oder mergen,
auch nicht über Sammel-PRs. Bei unklarer Herkunft anhalten.

- **Einfach** – Design, Texte, Layout und Struktur ohne fachliche oder
  funktionale Änderung gezielt prüfen und direkt per PR mergen. Kein weiteres
  persönliches Review, kein Warten auf optionale Bots oder lange UI-Suiten.
- **Normal** – Verhalten, Features, Abhängigkeiten oder Konfiguration ohne
  kritische Wirkung nach passenden Tests und grünen Pflichtchecks automatisch
  mergen. Gültige Nachweise für unveränderte Bereiche wiederverwenden.
- **Kritisch** – Neue 1Password-Variablen (auch nicht geheime), Secrets,
  Zahlungen, Preise, Abrechnung, Authentifizierung, Rechte, neue personenbezogene
  Datenflüsse, Consent, Migrationen mit manuellen Schritten oder Datenverlust,
  Breaking Changes, Major-Versionen sowie gemischte oder unklare Änderungen
  brauchen ein positives manuelles PR-Review oder ein KI-Review ab **8/10**.

Das KI-Review bewertet die Sicherheit der Merge-Empfehlung von 0 bis 10.
Für den aktuellen Head und die Zielbasis im PR Prüfumfang, Tests samt
Fehlerfällen, offene Risiken, Begründung und Score festhalten. 0–7 oder
fehlende Belege erfordern manuelle Prüfung. 8–10 genügen bei belegter
Wirkung und bestandenen Prüfungen auch ohne zusätzliche persönliche Freigabe.
Bei relevanten Änderungen neu bewerten. Der Risikoscore von `test-impact`
ist davon getrennt. Änderungen an Prüfregeln, Merge-Rechten oder Schutzregeln
dürfen sich nicht selbst freigeben. Dafür ist eine unabhängige manuelle
Freigabe des konkreten PRs erforderlich.

Vor jedem Merge Ziel, Head, Konflikte, Pflichtchecks und Findings prüfen.
Relevante Fehler zuerst beheben. GitHub-Schutz, CODEOWNERS und Rollen beachten.
Nur bereits gewährte PR-Bypässe im erlaubten Umfang nutzen. Keine direkten
Pushes auf Dauerbranches. Neue Variablen je Profil zuerst in 1Password
pflegen, nur Namen, Zweck und Pflichtstatus dokumentieren. Betriebszugriffe,
manuelle Produktionsschritte und gesonderte Kundenfreigaben bleiben separat.

## Risikogerecht prüfen und abschließen

- Bei PR-Arbeit die verfügbaren Skills `test-impact` für Wirkung und Prüfumfang
  sowie `pr-pruefen` für den Abschluss nutzen; beauftragte T3-Arbeit über
  `t3-dirigent` beim zuständigen Eigentümer halten.
- Für Laufzeitnachweise vorhandene projektlokale Verification-Skills verwenden;
  `verify-project` hilft beim Einrichten. `agent-codebase-gardener` nur bei
  belegten wiederkehrenden Fehlern, nicht als zusätzliche Pflichtprüfung.
- Datenschutz/DSGVO, Accessibility und Crawlbarkeit einschließlich SSR/HTML am
  bestehenden Kundenprofil prüfen oder Nichtbetroffenheit begründen.
  Ungeprüft ist nicht bestanden; technische Tests sind keine Konformitätsgarantie.
- Reine Design-/Textkorrekturen klein und risikogerecht prüfen. Preise, Verhalten,
  Rechte und Datenflüsse sind nicht allein wegen Dateityp oder Wortlaut risikoarm.
- Gültige Nachweise nach dem Projektvertrag wiederverwenden. Neue Prüfungen brauchen
  geänderten Inhalt, relevante Integration oder ein belastbares Finding. Keine
  unveränderten Volltests, künstlichen Commits oder blinden Bot-Wiederholungen.
- Der Risikoscore und die Skills allein erteilen keine Mergeberechtigung. Bestehende passende Freigaben
  nutzen; Pflichtchecks, Projektregeln und dortige Ausnahmen bleiben verbindlich.
  Fehlende Skills offen benennen und diese Grundsätze unmittelbar anwenden.

Vorhandene technische Lifecycle-/CI-/Veröffentlichungsgates, Pflichtrollen und
Snapshotbindungen bleiben unverändert verbindlich. Fehlende Kundenanforderungen
bleiben offen; kein Profil und keine Konformitätsabnahme erfinden.
