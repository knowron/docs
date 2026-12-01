# Rollen und Berechtigungen

Jeder Benutzer hat genau eine Rolle. Die Rolle legt fest, welche Funktionen er öffnen kann und was er dort tun darf. Als Admin entscheiden Sie, welche Rolle jeder Benutzer erhält.

## Standardrollen

| Rolle | Für wen |
|---|---|
| **Admin** | Service- und Engineering-Manager, die KNOWRON für die Organisation betreuen. Vollzugriff, einschließlich Benutzern, Workspaces, Client Spaces und Einstellungen. |
| **Editor** | Erfahrene Servicetechniker und Support-Mitarbeiter, die Inhalte pflegen. Kein Zugriff auf Benutzer, Workspaces oder Einstellungen. |
| **Contributor** | Mitarbeiter in der Produktion und Techniker, die Inhalte vorschlagen. Ihre Entwürfe werden sichtbar, sobald ein Editor oder Admin sie veröffentlicht. |
| **Viewer** | Außendiensttechniker und Servicetechniker. Können alle Inhalte lesen und das Logbuch aktuell halten. |

## Berechtigungen nach Rolle

**Voll**: erstellen, bearbeiten, löschen und anzeigen. **Entwürfe**: Entwürfe erstellen und eigene Entwürfe bearbeiten oder löschen. **Anzeigen**: nur lesen. **—**: kein Zugriff.

### Inhalte

| Funktion | Admin | Editor | Contributor | Viewer |
|---|---|---|---|---|
| Assistant & Suche | Anzeigen | Anzeigen | Anzeigen | Anzeigen |
| Artikel & Expertenantworten | Voll | Voll | Entwürfe | Anzeigen |
| Tutorials | Voll | Voll | Entwürfe | Anzeigen |
| Dokumente | Voll | Voll | Anzeigen | Anzeigen |
| Produktlinien | Voll | Bearbeiten, anzeigen | Anzeigen | Anzeigen |
| Maschinenbestand | Voll | Voll | Anzeigen | Anzeigen |
| Ersatzteile | Voll | Voll | Anzeigen | Anzeigen |
| Logbuch | Voll | Voll | Erstellen, anzeigen | Erstellen, bearbeiten, anzeigen |
| KI-Antworten bewerten | ✅ | ✅ | — | ✅ |

### Administration

| Funktion | Admin | Editor | Contributor | Viewer |
|---|---|---|---|---|
| Zwischen zugewiesenen Workspaces wechseln | ✅ | ✅ | ✅ | ✅ |
| Workspaces erstellen, bearbeiten und löschen | ✅ | — | — | — |
| Benutzer Workspaces zuweisen | ✅ | — | — | — |
| Produktübergreifende Dokumentation sehen | ✅ | ✅ | ✅ | ✅ |
| Produktübergreifende Dokumentation einrichten | ✅ | — | — | — |
| Client Spaces erstellen und verwalten | ✅ | — | — | — |
| Insights | Voll | Voll | — | — |
| Suchverlauf | Anzeigen | — | — | — |
| Benutzer einladen und verwalten | ✅ | — | — | — |
| Einstellungen | ✅ | — | — | — |

### Hinweise

- **Entwürfe:** Contributors können Artikel, Expertenantworten und Tutorials als Entwürfe schreiben. Andere Benutzer sehen einen Entwurf erst, wenn ein Editor oder Admin ihn veröffentlicht. Contributors können ihre eigenen Entwürfe bearbeiten oder löschen, aber nicht die anderer.
- **Artikel und Expertenantworten** haben dieselben Berechtigungen. Wer Artikel bearbeiten darf, darf auch Expertenantworten bearbeiten.

## Workspaces, Client Spaces und produktübergreifende Dokumentation

### Workspaces

Ein Workspace ist eine Auswahl von Produktlinien und Maschinen. Benutzer sehen nur Inhalte aus den Workspaces, die Sie ihnen zuweisen, und können zwischen diesen Workspaces wechseln.

Nur Admins können Workspaces erstellen, bearbeiten und löschen und ihnen Benutzer zuweisen. Sie finden das unter `Admin Panel` > `Workspace Management`. Die Einrichtung ist unter [Workspace-Verwaltung](../../Features/workspace_management.md) beschrieben.

### Produktübergreifende Dokumentation

Mit der produktübergreifenden Dokumentation zeigt ein Produkt auch die Inhalte anderer Produkte an. Ein Beispiel: Wenn mehrere Maschinen dasselbe Getriebe verwenden, können Sie jede dieser Maschinen mit dem Getriebe verknüpfen. Wer eine dieser Maschinen im Assistant, in der Suche oder in der Produktübersicht auswählt, erhält dann auch die Inhalte zum Getriebe, ohne dass Sie diese doppelt hochladen müssen.

Verknüpfungen wirken nur in eine Richtung. Wenn Sie Produkt A mit Produkt B verknüpfen, sehen Benutzer, die A auswählen, auch die Inhalte von B. Benutzer, die B auswählen, sehen die Inhalte von A dagegen nicht. Benutzer erhalten nur Inhalte von verknüpften Produkten, die in ihren eigenen Workspaces liegen. Verknüpfungen, die Sie für Ihre eigenen Produkte einrichten, gelten auch in Ihren Client Spaces.

Nur Admins können Verknüpfungen einrichten:

1. Öffnen Sie `Admin Panel` > `Cross-product documentation`.
2. Wählen Sie das Produkt aus, das die zusätzlichen Inhalte anzeigen soll.
3. Klicken Sie auf `Edit Products`, wählen Sie die Produkte aus, deren Inhalte einbezogen werden sollen, und klicken Sie auf `Save changes`.

### Client Spaces

Ein Client Space ist ein eigener Bereich für einen Ihrer Kunden, Partner oder Standorte, mit eigenen Benutzern. Mehr dazu unter [Client Spaces in KNOWRON](../client_spaces.md).

Wenn Client Spaces für Sie aktiviert sind, verwalten Admins sie im `Admin Panel`:

- `Client Space Management`: Client Spaces erstellen, Benutzer einladen und ihre Rollen festlegen, Lizenzen zuweisen sowie Testphasen verlängern oder upgraden.
- `Client Space Workspace Management`: festlegen, welche Produktlinien und Maschinen jeder Client Space sehen kann.

Admins eines Client Space verwalten die Benutzer dieses Client Space, können aber keine Client Spaces erstellen und nicht ändern, was der Client Space sehen kann.

## Rollen im Detail

### Admin

Admins haben Vollzugriff. Sie verwalten Benutzer, Workspaces, Client Spaces, die produktübergreifende Dokumentation und Einstellungen und sind die einzigen Benutzer, die den Suchverlauf in Insights sehen können.

!!! warning
    Admins sehen alle Inhalte, auch sensible Daten, und bestimmen, was alle anderen sehen. Machen Sie nur Personen zu Admins, denen Sie das anvertrauen.

### Editor

Editors pflegen Inhalte. Sie können Artikel, Expertenantworten, Tutorials, Dokumente, Maschinen, Ersatzteile und Logbucheinträge erstellen, bearbeiten, veröffentlichen und löschen und prüfen die Entwürfe von Contributors. Sie haben Vollzugriff auf Insights, mit Ausnahme des Suchverlaufs.

Editors können Produktlinien bearbeiten, aber nicht erstellen oder löschen. Sie können keine Workspaces, Client Spaces, produktübergreifende Dokumentation, Benutzer oder Einstellungen verwalten.

### Contributor

Contributors sehen alles, was ein Viewer sieht. Zusätzlich können sie Artikel, Expertenantworten und Tutorials als Entwürfe einreichen und Logbucheinträge hinzufügen.

### Viewer

Viewer können alle Inhalte lesen, den Assistant nutzen, KI-Antworten bewerten sowie Logbucheinträge hinzufügen und aktualisieren. Die meisten Ihrer Benutzer werden voraussichtlich Viewer sein.

## Rollen anpassen

Wenn die Standardberechtigungen nicht zur Arbeitsweise Ihres Teams passen, können wir ändern, was jede Rolle darf. Schreiben Sie an [support@knowron.com](mailto:support@knowron.com) und teilen Sie uns mit, was Sie benötigen.

## Rolle eines Benutzers ändern

Nur Admins können die Rolle eines Benutzers ändern. Benutzer, die eine andere Rolle benötigen, müssen sich an einen Admin wenden.

1. Öffnen Sie `Admin Panel` > `User Management`.
2. Klicken Sie in der Zeile des Benutzers unter `Actions` auf `Edit`.
3. Wählen Sie die neue `Role` aus und klicken Sie auf `Update`.

Die Änderung wird sofort wirksam.

<!-- IMAGE: screen recording of changing a user's role in Admin Panel > User Management (the previous GIF, https://i.imgur.com/CdsfoEC.gif, showed the old UI) -->
