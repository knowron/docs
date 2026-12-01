# Rollen und Berechtigungen

Jeder Benutzer hat eine Rolle pro Workspace. Die Rolle legt fest, welche Funktionen der Benutzer öffnen kann und was er dort tun darf.

Neue Workspaces enthalten die unten aufgeführten Standardrollen. Admins können die Berechtigungen jeder Rolle außer Admin ändern. Siehe [Rollen anpassen](#rollen-anpassen).

!!! info "Rollen gelten pro Workspace"
    Jeder [Client Space](../client_spaces.md) hat eigene Rollen. Wer in Ihrem Haupt-Workspace Editor ist, ist deshalb nicht automatisch Editor in einem Client Space. Welche Rollen Ihnen zur Verfügung stehen, hängt von Ihrem Tarif ab.

## Standardrollen

| Rolle | Für wen |
|---|---|
| **Admin** | Service- und Engineering-Manager, die den Workspace leiten. Vollzugriff, einschließlich Benutzern, Rollen, Workspaces, Client Spaces und Einstellungen. |
| **Editor** | Erfahrene Servicetechniker und Support-Mitarbeiter, die Inhalte pflegen. Kein Zugriff auf Benutzer, Workspaces oder Einstellungen. |
| **Contributor** | Mitarbeiter in der Produktion und Techniker, die Inhalte vorschlagen. Ihre Entwürfe werden sichtbar, sobald ein Editor oder Admin sie veröffentlicht. |
| **Viewer** | Außendiensttechniker und Servicetechniker. Können alle Inhalte lesen und das Logbuch aktuell halten. |
| **External User** | Kunden, Partner und Händler. Können veröffentlichte Inhalte lesen. |
| **Free User** | Benutzer in kostenlosen Client Spaces. Können Kerninhalte lesen und den Assistant nutzen. |

## Berechtigungen nach Rolle

**Voll**: erstellen, bearbeiten, löschen und anzeigen. **Entwürfe**: Entwürfe erstellen und eigene Entwürfe bearbeiten oder löschen. **Anzeigen**: nur lesen. **—**: kein Zugriff.

### Inhalte

| Funktion | Admin | Editor | Contributor | Viewer | External User | Free User |
|---|---|---|---|---|---|---|
| Ask Assistant & Suche | Anzeigen | Anzeigen | Anzeigen | Anzeigen | Anzeigen | Anzeigen |
| Artikel & Expertenantworten | Voll | Voll | Entwürfe | Anzeigen | Anzeigen | Anzeigen |
| Tutorials | Voll | Voll | Entwürfe | Anzeigen | Anzeigen | Anzeigen |
| Dokumente | Voll | Voll | Anzeigen | Anzeigen | Anzeigen | Anzeigen |
| Interne Dokumente | Anzeigen | Anzeigen | Anzeigen | Anzeigen | — | — |
| Produktlinien | Voll | Bearbeiten, anzeigen | Anzeigen | Anzeigen | Anzeigen | Anzeigen |
| Maschineninventar | Voll | Voll | Anzeigen | Anzeigen | Anzeigen | Anzeigen |
| Ersatzteile | Voll | Voll | Anzeigen | Anzeigen | — | Anzeigen |
| Logbuch & Serviceberichte | Voll | Voll | Erstellen, anzeigen | Erstellen, bearbeiten, anzeigen | — | — |
| KI-Antworten bewerten | ✅ | ✅ | — | ✅ | — | — |

### Administration

| Funktion | Admin | Editor | Contributor | Viewer | External User | Free User |
|---|---|---|---|---|---|---|
| Zwischen eigenen Workspaces wechseln | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Workspaces erstellen, bearbeiten und löschen | ✅ | — | — | — | — | — |
| Benutzer Workspaces zuweisen | ✅ | — | — | — | — | — |
| Produktübergreifende Dokumentation sehen | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Produktübergreifende Dokumentation einrichten | ✅ | — | — | — | — | — |
| Client Spaces erstellen | ✅ | — | — | — | — | — |
| Client Spaces verwalten | ✅ | — | — | — | — | — |
| Insights | Voll | Voll | — | — | — | — |
| Gesprächsverlauf | Anzeigen | — | — | — | — | — |
| Benutzer einladen und verwalten | ✅ | — | — | — | — | — |
| Rollen und Berechtigungen bearbeiten | ✅ | — | — | — | — | — |
| Workspace-Einstellungen | ✅ | — | — | — | — | — |

### Hinweise

- **Entwürfe:** Contributors können Artikel, Expertenantworten und Tutorials als Entwürfe schreiben. Andere Benutzer sehen einen Entwurf erst, wenn ein Editor oder Admin ihn veröffentlicht. Contributors können ihre eigenen Entwürfe bearbeiten oder löschen, aber nicht die anderer.
- **Artikel und Expertenantworten** haben dieselben Berechtigungen. Wer Artikel bearbeiten darf, darf auch Expertenantworten bearbeiten.
- **Interne Dokumente** sind für alle in Ihrer Organisation sichtbar, außer für External Users und Free Users.
- **Serviceberichte** folgen den Logbuch-Berechtigungen. Wer das Logbuch sehen kann, kann auch Serviceberichte sehen. Wer Logbucheinträge hinzufügen kann, kann auch Serviceberichtsvorlagen erstellen.

## Workspaces, Client Spaces und produktübergreifende Dokumentation

### Workspaces

Ein Workspace ist eine Auswahl von Produktlinien und Maschinen. Benutzer sehen nur Inhalte aus den Workspaces, denen sie zugewiesen sind.

Alle Benutzer können zwischen ihren Workspaces wechseln. Nur Admins können Workspaces erstellen, bearbeiten oder löschen, festlegen, welche Produktlinien und Maschinen dazugehören, und Benutzer zuweisen. Die Einrichtung ist unter [Workspace-Verwaltung](../../Features/workspace_management.md) beschrieben.

### Produktübergreifende Dokumentation

Die produktübergreifende Dokumentation verknüpft Produktlinien, sodass Inhalte einer Produktlinie auch unter den verknüpften Produktlinien erscheinen. Das ist sinnvoll, wenn mehrere Produkte Teile oder Handbücher gemeinsam nutzen.

Wer eine Produktlinie sehen kann, sieht auch die damit verknüpften Inhalte. Nur Admins können Verknüpfungen erstellen, ändern oder entfernen.

!!! info "Muss aktiviert werden"
    Die produktübergreifende Dokumentation ist standardmäßig deaktiviert. Sobald wir sie für Ihren Haupt-Workspace aktivieren, steht sie auch Ihren Client Spaces zur Verfügung. [Kontaktieren Sie uns](mailto:support@knowron.com), um sie zu aktivieren.

### Client Spaces

Ein Client Space ist ein eigener Bereich in Ihrem KNOWRON-Konto für einen Kunden, Partner oder Standort. Er hat eigene Benutzer, Rollen und Inhalte. Mehr dazu unter [Client Spaces in KNOWRON](../client_spaces.md).

Admins in Ihrem Haupt-Workspace können:

- Client Spaces erstellen
- festlegen, welche Produktlinien und Maschinen jeder Client Space erhält
- Benutzer und Rollen in Ihren Client Spaces verwalten
- Test-Client-Spaces verlängern oder upgraden

Admins innerhalb eines Client Space verwalten dessen Benutzer und Inhalte. Sie können keine eigenen Client Spaces erstellen und sehen Ihren Haupt-Workspace nicht.

Alle anderen Benutzer in einem Client Space haben die Rolle, die ihnen dort zugewiesen wurde. Diese Rolle gilt nur innerhalb dieses Client Space.

## Rollen im Detail

### Admin

Admins haben Vollzugriff auf den Workspace. Sie verwalten Benutzer, Rollen, Berechtigungen, Workspaces, Client Spaces und Einstellungen und sind die einzigen Benutzer, die den vollständigen Gesprächsverlauf in Insights sehen können.

!!! warning
    Admins sehen alle Inhalte, auch sensible Daten, und bestimmen, was alle anderen sehen. Machen Sie nur Personen zu Admins, denen Sie das anvertrauen.

### Editor

Editors pflegen Inhalte. Sie können Artikel, Expertenantworten, Tutorials, Dokumente, Maschinen, Ersatzteile und Logbucheinträge erstellen, bearbeiten, veröffentlichen und löschen und prüfen die Entwürfe von Contributors. Sie haben Vollzugriff auf Insights, mit Ausnahme des Gesprächsverlaufs.

Editors können Produktlinien bearbeiten, aber nicht erstellen oder löschen. Sie können keine Workspaces, Client Spaces, produktübergreifende Dokumentation, Benutzer, Rollen oder Einstellungen verwalten.

### Contributor

Contributors sehen alles, was ein Viewer sieht. Zusätzlich können sie Artikel, Expertenantworten und Tutorials als Entwürfe einreichen und Logbucheinträge hinzufügen.

### Viewer

Viewer können alle Inhalte lesen, den Assistant nutzen, KI-Antworten bewerten sowie Logbucheinträge hinzufügen und aktualisieren. Die meisten Benutzer in einem typischen Workspace sind Viewer.

### External User

External Users sind Personen außerhalb Ihrer Organisation, etwa Kunden oder Händler. Sie können veröffentlichte Inhalte lesen und den Assistant nutzen. Interne Dokumente, das Logbuch und Ersatzteile sehen sie nicht.

### Free User

Free Users können Produktlinien, Dokumente, Artikel, Tutorials, Maschinen und Ersatzteile lesen und den Assistant nutzen. Diese Rolle wird vor allem in kostenlosen Client Spaces verwendet.

## Rollen anpassen

Admins können jeder Rolle Berechtigungen hinzufügen oder entziehen, mit zwei Einschränkungen:

- Nur Admins können die Rolle Admin ändern.
- Sie können einer Rolle keine Berechtigung geben, die Sie selbst nicht haben.

Wenn Sie eine Rolle benötigen, die es noch nicht gibt, [kontaktieren Sie uns](mailto:support@knowron.com).

## Rolle eines Benutzers ändern

!!! note "Nur für Admins"
    Standardmäßig können nur Admins die Rolle eines Benutzers ändern. Wenn Sie eine andere Rolle benötigen, wenden Sie sich an einen Admin in Ihrem Workspace.

1. Öffnen Sie in der Control Suite das `Admin Panel` und gehen Sie zu `Users`.
2. Öffnen Sie die Details des Benutzers.
3. Wählen Sie die neue Rolle aus und speichern Sie. Die Änderung wird wirksam, sobald der Benutzer KNOWRON das nächste Mal lädt.

<!-- IMAGE: screen recording of changing a user's role in Admin Panel > Users (the previous GIF, https://i.imgur.com/CdsfoEC.gif, showed the old UI) -->

## Verwandte Seiten

- [Workspace-Verwaltung](../../Features/workspace_management.md)
- [Client Spaces in KNOWRON](../client_spaces.md)
- [Inhaltssichtbarkeit steuern](../../Features/content_visibility.md)
- [Admin Panel](../../Features/adminpanel.md)
