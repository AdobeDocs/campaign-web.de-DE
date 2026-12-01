---
title: Arbeiten mit KI
description: Verwenden Sie Adobe Coworker in Campaign Web, um Ihre Adobe Campaign-Instanz mit natürlicher Sprache zu untersuchen, zu erstellen und zu überwachen
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
hide: true
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: fac753687b4d21f2b691ec3b1d30a839b2818eb9
workflow-type: tm+mt
source-wordcount: '2485'
ht-degree: 0%
---
# Arbeiten mit KI {#ai-features}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Adobe Coworker von Campaign Web aus öffnen können, was Sie in Ihrer Adobe Campaign-Instanz tun können, worüber Sie informiert werden, und welche Schutzmaßnahmen Ihnen helfen können, die Kontrolle zu behalten.

>[!ENDSHADEBOX]

Adobe Coworker ist das Gesprächserlebnis von Adobe für die Arbeit mit Kundenerlebnissen. In Campaign Web beschreiben Sie, was Sie in der Alltagssprache benötigen. Mitarbeiter finden, erstellen, prüfen und erstellen Berichte zu echten Campaign-Objekten, wie Workflows, Sendungen, Berichte und Ihrem Datenmodell. Er bittet Sie um Ihre Genehmigung, bevor er etwas ändert.

Coworker stellt eine Verbindung zu Ihrer Campaign-Instanz über den Campaign MCP-Server her und arbeitet immer mit Ihren eigenen Adobe-Anmelde- und Campaign-Berechtigungen.

## Schnellnavigation {#quick-navigation}

Verwenden Sie diese gruppierten Links, um zu dem benötigten Thema zu springen:

* **Konversations-KI und -Mitarbeiter:** [Über einen Kollegen](#about-cx-coworker), [Zugriff auf einen Kollegen](#access-coworker), [Funktionsweise](#how-it-works), [Erste Schritte](#get-started)
* **Fähigkeiten:** [Was Sie tun können](#what-you-can-do), [Vorgeschlagene Eingabeaufforderungen](#suggested-prompts), [Beispiel: von der Idee zur Angebots-E-Mail](#example)
* **Kontrolle und Sicherheit:** [Integrierte Leitplanken](#guardrails), [Aktueller Umfang](#scope)
* **Hilfe:** [FAQ](#faq)

## Über einen Kollegen {#about-cx-coworker}

Coworker ist das Gesprächserlebnis von Adobe, das sich in Ihre Geschäftsanwendungen integriert, damit Sie effizienter arbeiten und Kundenerlebnis- und Marketing-Workflows in Ihren Adobe-Anwendungen automatisieren können. Anstatt einzelne manuelle Konfigurationsschritte auszuführen, beschreiben Sie ein Geschäftsziel in natürlicher Sprache und Ihre Mitarbeiter planen, führen und validieren die Arbeit.

Weitere Informationen finden Sie in der Dokumentation für Kollegen:

* [Erste Schritte mit dem Kollegen-Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"} — wie Sie auf den Kollegen-Chat zugreifen und darin navigieren können und wo jedes Erlebnis verfügbar ist.
* [Anwendungsfälle für den Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"} - alle Campaign-Fähigkeiten, die dahinter stehenden Tools und Beispielaufforderungen.

## Kollegen zugreifen {#access-coworker}

Sie können Coworker mit Adobe Campaign auf zwei Arten verwenden:

* **In Campaign Web:** Öffnen Sie einen Mitarbeiter direkt über die Campaign-Web-Benutzeroberfläche im rechten Bedienfeld.
* **In der Coworker-Anwendung:** Öffnen Sie Coworker als eigenständiges, ganzseitiges Erlebnis.

Für beide Optionen verwenden Sie die Campaign-Instanz, mit der Sie verbunden sind.

### Öffnen von Coworker aus Campaign Web {#access-campaign-web}

1. Klicken Sie in Campaign Web in der oberen Leiste auf das Symbol **[!UICONTROL Kollegen fragen]**.

   ![](assets/coworker-ask-icon.png){width="100%"}

1. Das Bedienfeld **[!UICONTROL Mitarbeiter fragen]** wird auf der rechten Seite des Bildschirms geöffnet. Wählen Sie eine der vorgeschlagenen Eingabeaufforderungen aus oder geben Sie Ihre eigene Anfrage in das Feld **[!UICONTROL Kollegen um alles bitten]** ein.

   ![](assets/coworker-side-panel.png){width="100%"}

Die empfohlenen Eingabeaufforderungen hängen von der Seite ab, auf der Sie sich befinden. Siehe [empfohlene Eingabeaufforderungen](#suggested-prompts).

### Öffnen Sie das Programm „Mitarbeiter“ {#access-coworker-app}

1. Melden Sie sich mit Ihrer Adobe ID bei Adobe CX Enterprise an.

1. Klicken Sie im Abschnitt **[!UICONTROL Schnellzugriff]** auf **[!UICONTROL Mitarbeiter]**.

   ![](assets/coworker-quick-access.png){width="100%"}

1. Wählen Sie eine der vorgeschlagenen Eingabeaufforderungen aus oder geben Sie Ihre eigene Anfrage in das Feld **[!UICONTROL Kollegen um alles bitten]** ein.

   ![](assets/coworker-app.png){width="100%"}

### Vergleichen Sie die beiden Optionen {#compare-access}

| | Direkt in Campaign Web | In der Coworker-Anwendung |
|---|---|---|
| **Öffnen von** | In einem Bedienfeld rechts in Campaign Web mit dem Symbol **[!UICONTROL Kollegen fragen]** | Vollseitiges Erlebnis über den Abschnitt **[!UICONTROL Schnellzugriff]** für CX Enterprise |
| **Ausgangspunkt** | Die Campaign-Webseite, auf der Sie sich befinden | Die Startseite des Mitarbeiters mit den **[!UICONTROL vorgeschlagenen Erkennungsaufforderungen]** |
| **Vorgeschlagene Eingabeaufforderungen** | Mit der Campaign-Web-Seite verknüpft, auf der Sie sich befinden | Allgemeine empfohlene Eingabeaufforderungen |
| **Navigation** | Bedienfeld-Steuerelemente Zum Starten eines neuen Chats erweitern Sie das Bedienfeld und schließen Sie es | Navigationsleiste mit **[!UICONTROL Neuem Chat]**, **[!UICONTROL Startseite]**, **[!UICONTROL Chats]**, **[!UICONTROL Artefakten]** und **[!UICONTROL Anpassungen]** und Ihren letzten Unterhaltungen |
| **Kampagnenkenntnisse** | Gleiche Fähigkeiten | Gleiche Fähigkeiten |

Weitere Informationen zu den Zugriffsoptionen und deren Verfügbarkeit finden Sie unter [Erste Schritte mit dem Coworker Chat](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Funktionsweise {#how-it-works}

Der Campaign MCP-Server verbindet KI-Assistenten wie z. B. Coworker direkt mit Ihrer Adobe Campaign-Instanz.

1. Man stellt eine Frage oder beschreibt eine Aufgabe in Alltagssprache.
1. Ein Mitarbeiter sendet die Anfrage an den Campaign MCP-Server, der sie in sichere Campaign-Aktionen umwandelt.
1. Der Campaign MCP-Server führt diese Aktionen auf Ihrer Campaign-Instanz aus (Workflows, Sendungen, Berichte, Datenmodell) und gibt das Ergebnis an den Kollegen zurück.

Alles wird auf Ihrer eigenen Instanz ausgeführt. Jede Aktion wird mit Ihrer Adobe-Anmeldung und Ihren eigenen Campaign-Berechtigungen ausgeführt, sodass Sie nur das sehen und tun können, was Sie bereits in Campaign sehen und tun dürfen.

## Erste Schritte {#get-started}

1. **Verbinden:** Mitarbeiter zeigt die Campaign-Instanzen an, auf die Sie zugreifen können.
1. **Erkunden:** Beginnen Sie mit Fragen: Was wird ausgeführt, was ist fehlgeschlagen, wie hat es funktioniert?
1. **Workflows und Sendungen erstellen:** Entwürfe und Änderungen genehmigen.

## Mögliche Optionen {#what-you-can-do}

In Adobe Campaign bietet Coworker Kenntnisse in diesen Funktionen:

* **Entdecken Sie:** Suchen Sie Kampagnen, Workflows, Sendungen und Vorlagen und erhalten Sie vollständige Details zu einem Objekt.
* **Workflows erstellen:** Beschreibung eines Workflows und Abruf eines validierten Entwurfs zur Überprüfung.
* **Ausführen und Überwachen:** Kontrollieren Sie Workflows und verstehen Sie, warum Ausführungen fehlschlagen.
* **Sendungen und Inhalte:** Erstellen und aktualisieren Sie E-Mail-, SMS-, iOS-Push- und Android-Push-Sendungen.
* **Assets:** Laden Sie Bilder und Dateien hoch, veröffentlichen Sie sie und hängen Sie sie an.
* **Leistungsberichte:** Ziehen Sie die 18 integrierten Versandberichte der Kampagne als Daten ab.
* **Datenmodell:** Erkunden von Schemata und Erweitern des Datenmodells mit benutzerdefinierten Tabellen.

Nachfolgend werden die einzelnen Funktionen mit Beispielen für Eingabeaufforderungen beschrieben.

### Entdecken {#discover}

Suchen Sie mit Geschäftsbegriffen, anstatt Abfragen in der Konsole zu erstellen.

* Suchen Sie Kampagnen, Workflows und Sendungen nach Name, Ordner, Status, Inhaber oder Datum.
* Versand- und Inhaltsvorlagen durchsuchen, die für neue Sendungen wiederverwendet werden können.
* Suchen Sie Workflows nach dem, was sie enthalten, z. B. nach jedem Workflow, der SMS sendet.
* Ermitteln Sie die genaue Anzahl, z. B. wie viele Workflows derzeit ausgeführt werden.
* Vollständige Details zu einem Objekt: seinen Aktivitäten, dem Fluss und den verknüpften Sendungen.

+++**Beispielaufforderungen**

* „In der letzten Woche geänderte Workflows anzeigen.“
* „Welche Workflows senden E-Mails und werden angehalten?“
* „Auflisten der Sendungen in der Kampagne zum Frühjahrsverkauf.“

+++

### Erstellen von Workflows {#build-workflows}

Beschreiben Sie den Workflow, den Sie benötigen, und lassen Sie einen Entwurf überprüfen. Es wird nichts in Campaign geschrieben, bis Sie den Entwurf genehmigen.

1. **Beschreiben:** Sagen Sie, was der Workflow tun soll, in Ihren eigenen Worten.
1. **Entwurf:** Für Sie wird ein Entwurf erstellt, in der Regel in wenigen Minuten.
1. **Überprüfen:** Sehen Sie sich jeden Schritt und seine Bedingungen in einfachem Englisch an.
1. **Verfeinern:** Nach Änderungen fragen. Der Entwurf wird aktualisiert und erneut aktiviert.
1. **Speichern:** Wählen Sie einen Namen und einen Ordner. Sie erhalten einen Link zum Öffnen des Workflows.

Sie können auch vorhandene Workflows auf die gleiche Weise bearbeiten (ein Backup wird beibehalten), jeden Workflow auf Fehler überprüfen, bevor er ausgeführt wird, und seine Versandaktivitäten auf einen anderen Versand oder eine andere Vorlage verweisen. Das Speichern eines Workflows startet ihn nie.

+++**Beispielaufforderungen**

* „Entwurf eines Zielgruppen-Workflows für Empfänger mit einer E-Mail-Adresse.“
* „Anzeigen, welche Reihenfolgefelder eine Zielgruppe anreichern könnten, durch Markierung von Eins-zu-viele-Beziehungen.“
* „Workflows suchen, die Empfänger mit fehlenden E-Mail-Adressen ansprechen.“

+++

### Ausführen und Überwachen von Workflows {#run-monitor}

Lassen Sie Workflows laufen und wissen Sie, warum sie beendet werden.

**Steuerung**

* Starten, Anhalten, Fortsetzen und Stoppen eines Workflows
* Neustarten eines Workflows oder Ausführen als Simulation (Probelauf).
* Aktivieren eines Workflows, der wartet.
* Bereinigen alter Protokolle und abgeschlossener Aufgaben.

**Überwachung und Fehlerbehebung**

* Sie erhalten eine Konsistenzzusammenfassung für bis zu 10 Workflows gleichzeitig.
* Lesen Sie das Fehlerprotokoll, um zu sehen, warum eine Ausführung fehlgeschlagen ist.
* Erfahren Sie, wann ein Workflow zuletzt ausgeführt und wie er gestartet wurde.
* Fehlgeschlagene, angehaltene oder vergessene Workflows suchen.

+++**Beispielaufforderungen**

* „Welche Workflows sind derzeit fehlerhaft?“
* „Erklären Sie die neuesten Workflow-Fehler in einfacher Sprache und schlagen Sie vor, was Sie zuerst überprüfen sollten.“
* „Welche terminierten Workflows erscheinen basierend auf ihrem konfigurierten Zeitplan überfällig?“
* „Welche Workflows warten auf Genehmigung oder auf ein externes Ereignis?“

+++

### Sendungen und Inhalte {#deliveries}

Erstellen und stimmen Sie E-Mail-, SMS-, iOS-Push- und Android-Push-Sendungen über Ihre Vorlagen ab.

* Sendungen über eine Versandvorlage erstellen oder neue Vorlagen erstellen.
* Legen Sie den Inhalt fest: Betreff, HTML, Text, Absender und Antwortadresse.
* Gespeicherte E-Mail-Designs als Text einer neuen E-Mail wiederverwenden.
* Aktualisieren Sie Entwürfe, ohne den Rest des Inhalts zu verlieren.
* E-Mail-Optionen festlegen: Bounce- und Fehleradressen, Kodierung und Abmeldung mit einem Klick.
* Hinzufügen von Web-Analyse-Tags zu E-Mail-Sendungen
* Verbinden Sie einen Versand mit der Versandaktivität eines Workflows.
* Vorbereitung eines Versands zur Überprüfung von Zielgruppenbestimmung und Personalisierung Sie senden ihn von Campaign aus.

+++**Beispielaufforderungen**

* „Zeigt die Sendungen der letzten sieben Tage mit ihrem Status und Versandvolumen an.“
* „Welche E-Mail-Versandentwürfe haben leere Betreffzeilen oder fehlende Nachrichteninhalte?“
* „Welche E-Mail-Versandentwürfe enthalten Personalisierungsfelder, die nicht aus ihren Zielgruppendaten aufgelöst werden können?“
* „Welche vorbereiteten Sendungen haben noch Warnungen, die überprüft werden müssen?“

+++

### Assets {#assets}

Importieren Sie Bilder und Dateien in Ihre Nachrichten.

1. **Hochladen:** Bringen Sie eine Datei von einem öffentlichen Link mit bis zu 10 MB ein.
1. **Speicher auswählen:** Verwenden Sie den öffentlichen Speicher für Bilder, die in einer E-Mail angezeigt werden, oder den privaten Speicher für Anhänge.
1. **Veröffentlichen:** Veröffentlichen Sie bei Bedarf eine private Datei später.
1. **Anfügen oder Verknüpfen:** Hängen Sie eine Datei an einen Versand an oder rufen Sie den öffentlichen Link ab.

+++**Beispielaufforderung**

* „Laden Sie dieses Bannerbild hoch und geben Sie mir seinen öffentlichen Link.“

+++

### Leistungsberichte {#reporting}

Erhalten Sie die 18 integrierten Versandberichte von Campaign als Daten für einen Versand, eine Versandliste oder eine ganze Kampagne. Die Kurse werden anhand der tatsächlichen Gesamtwerte neu berechnet, sodass die kombinierten Berichte korrekt bleiben.

* **Reichweite:** Versandzusammenfassung, Statistiken nach Versand, Ausschlüsse und Versanddurchsatz.
* **Zustellbarkeit:** Bounce-Ursachen, Bounces nach Domain und Ergebnisse nach E-Mail-Anbieter.
* **Interaktion:** Öffnungen und Klicks im Laufe der Zeit, der Tages- und Wochentagszeit, der am häufigsten angeklickten Links und der Geräte, Systeme und Browser.
* **Freigabe:** Freigaben über soziale Netzwerke und monatliche Öffnungen, Besucher und Freigaben.

+++**Beispielaufforderungen**

* „Zusammenfassung der E-Mail-Versandleistung der letzten sieben Tage.“
* „Bei welchen E-Mail-Sendungen war die höchste Bounce-Rate in den letzten sieben Tagen zu verzeichnen?“
* „Welche Links haben in den letzten sieben Tagen die meisten Klicks bei E-Mail-Sendungen erhalten?“
* „E-Mail-Sendungen der letzten sieben Tage mit den Sendungen der letzten sieben Tage vergleichen.“

+++

### Datenmodell {#data-model}

Verstehen und Erweitern Ihres Datenmodells.

**Erkunden**

* Zeigen Sie jedes Schema der Instanz an.
* Anzeigen von Feldern, Links, Wertelisten und Schlüsseln einer Tabelle
* Lesen Sie die Zeilen einer beliebigen Tabelle.
* Hier sehen Sie, wie Tabellen verbunden werden, z. B. Empfänger mit Bestellungen.

**Erweitern**

* Erstellen einer benutzerdefinierten Tabelle aus einer einfachen Beschreibung.
* Jede Definition wird vor dem Speichern überprüft.
* Zeigen Sie zunächst eine Vorschau der Datenbankänderung an und wenden Sie sie dann an.

+++**Beispielaufforderungen**

* „Welche benutzerdefinierten Schemata sind in dieser Instanz verfügbar?“
* „Welche benutzerdefinierten Schemata erweitern das Empfängerschema?“
* „Gibt es fehlerhafte Verweise zwischen Schemata?“
* „Auf welche Schemata und Felder wird von Workflows verwiesen?“

+++

## Empfohlene Eingabeaufforderungen {#suggested-prompts}

Wenn Sie einen Mitarbeiter auf einer Seite der Campaign-Benutzeroberfläche öffnen, werden Eingabeaufforderungen im Zusammenhang mit dieser Seite vorgeschlagen. Sie können sie so verwenden, wie sie sind, oder als Ausgangspunkt für Ihre eigenen Fragen.

+++**Startseite**

* „Geben Sie mir einen Überblick über den Zustand dieser Campaign-Instanz.“
* „Welche betrieblichen Fragen müssen jetzt behandelt werden?“
* „Zusammenfassen der Workflow-Aktivität der letzten sieben Tage.“
* „Welche Workflows und Schemata wurden kürzlich geändert?“
* „Bei welchen Sendungen war die höchste Fehlerrate in den letzten sieben Tagen zu verzeichnen?“
* „Warum wurden in den letzten sieben Tagen Empfänger von Sendungen ausgeschlossen?“
* „Welche Objekte haben in den letzten 90 Tagen keine aufgezeichnete Aktivität?“
* „Schlagen Sie eine Bereinigungsprüfung mit entsprechenden Belegen vor, ohne etwas zu löschen.“

+++

+++**Workflows**

* „Welche Workflows sind derzeit fehlerhaft?“
* „Welche Workflows haben in den letzten sieben Tagen die meisten Fehler protokolliert?“
* „Welche Workflows wurden angehalten?“
* „Welche Workflows wurden heute ausgeführt und wie oft wurden sie jeweils ausgeführt?“
* „Welche Workflows dauern länger als die letzten Ausführungen?“
* „Welche Workflows schreiben in dieselbe Liste oder dasselbe Ausgabeziel?“
* „Welche Workflows wurden seit ihrer letzten Ausführung bearbeitet?“
* „Entwurf eines Zielgruppen-Workflows für Empfänger mit einer E-Mail-Adresse.“

+++

+++**Schemata**

* „Welche benutzerdefinierten Schemata sind in dieser Instanz verfügbar?“
* „Welche Schemata wurden in den letzten sieben Tagen geändert?“
* „Welche Empfängerfelder sind benutzerdefiniert und wofür werden sie verwendet?“
* „Welche Schemata fehlen an Beschreibungen?“
* „Wie viele doppelte E-Mail-Werte gibt es in den Empfängerdaten?“
* „Welche benutzerdefinierten Schemata haben keine erkannten Workflow-Verweise?“
* „Vorschläge für Datenmodellverbesserungen und Erläuterung ihrer Auswirkungen ohne Anwendung von Änderungen.“

+++

+++**Sendungen**

* „Welche Sendungen sind für die nächsten sieben Tage geplant?“
* „Bei welchen Sendungen sind in den letzten sieben Tagen Fehler aufgetreten?“
* „Bei welchen Sendungen war der größte Teil der Zielgruppe ausgeschlossen?“
* „Welche Versandfehler treten am häufigsten auf, gruppiert nach Fehlerursache?“
* „Auf welche E-Mail-Domains entfallen die meisten in den letzten sieben Tagen fehlgeschlagenen Nachrichten?“
* „Welche Sendungen haben in den letzten 30 Tagen die meisten Abmeldungen generiert?“
* „Verbesserungsvorschläge für zukünftige Sendungen basierend auf den Ergebnissen der letzten 30 Tage.“

+++

+++**Kampagnen**

* „Für die nächsten 30 Tage geplante Kampagnen mit ihrem aktuellen Status anzeigen.“
* „Welche Kampagnen sind von fehlgeschlagenen oder pausierten Workflows betroffen?“
* „Für welche Kampagnen sind Sendungen ausstehend, die auf Validierung warten?“
* „Fassen Sie die Kampagnenergebnisse der letzten 30 Tage gruppiert nach Kanal zusammen.“
* „Welche Kampagnen überschneiden sich in den nächsten 30 Tagen in ihren konfigurierten Daten?“
* „Bei welchen Kampagnen waren die Abmelderaten in den letzten 30 Tagen am höchsten?“
* „Erstellen Sie einen Überblick für eine Folgekampagne, indem Sie die Ergebnisse der letzten Interaktion verwenden, ohne etwas zu speichern.“

+++

## Beispiel: von der Idee zur Angebots-E-Mail {#example}

In einem einzigen Gespräch können Sie von einer Idee zu einer Angebots-E-Mail wechseln. Fragen Sie beispielsweise einen Kollegen: „Targeting Sie Empfänger in Kalifornien mit einer neuen E-Mail mit einem Angebot.“

1. **Suchen:** Mitarbeiter sucht nach den Empfängerfeldern, z. B. nach dem Status-Code.
1. **Entwurf:** Er erstellt den Zielgruppen-Workflow und zeigt eine Vorschau zur Überprüfung an.
1. **Erstellen:** Es wird die E-Mail aus Ihrer Vorlage erstellt und der Entwurf gespeichert.
1. **Überprüfen:** Es validiert den Workflow und bereitet den Versand vor.
1. **Bericht:** Nach dem Versand werden die Öffnungen, Klicks und Bounces abgerufen.

Sie genehmigen jeden Schritt, der etwas ändert, und senden den Versand von Campaign aus.

## Integrierte Schutzmaßnahmen {#guardrails}

Mitarbeiter ist mächtig, und Sie behalten die Kontrolle.

* **Sie genehmigen jede Änderung:** Alles, was an Campaign schreibt, muss zuerst von Ihnen genehmigt werden.
* **Vorschau zuerst anzeigen:** Entwürfe, Simulationen und Datenbankvorschauen werden angezeigt, bevor etwas echt ist.
* **Es gelten Ihre Berechtigungen:** Ihre Adobe-Anmeldung und Ihre Kampagnenrechte entscheiden, was zulässig ist.
* **Geschützte Objekte:** Integrierte Vorlagen und Workflows sowie laufende Workflows können nicht bearbeitet werden. Es können nur Entwurfs-Sendungen und gestoppte Workflows bearbeitet werden.
* **Keine unbeabsichtigten Sendungen:** Mitarbeiter kann einen Versand vorbereiten, ihn jedoch nicht senden oder planen. Versand verbleibt in Campaign.
* **Sichere Bearbeitungen:** Sicherungen werden beibehalten, wenn ein Objekt überschrieben wird, und Bearbeitungen werden abgelehnt, wenn ein anderer das Objekt in der Zwischenzeit geändert hat.
* **Validierung vor dem Schreiben:** Links, Verweise, Kanäle und Schemadefinitionen werden vor dem Speichern überprüft.
* **Datenminimierung:** Protokollbeispiele sind standardmäßig deaktiviert, da im Protokolltext Kundendaten zitiert werden können.

## Aktueller Umfang {#scope}

**Unterstützt heute**

* E-Mail-, SMS-, iOS- und Android-Push-Sendungen.
* Marketing-Sendungen und -Vorlagen.
* Jede Campaign-Instanz, auf die Sie zugreifen können.

**Noch nicht unterstützt oder beabsichtigt**

* Versand und Planung bleiben in Campaign.
* Briefpost und soziale Kanäle werden noch nicht unterstützt.
* Transaktionsnachrichten (Message Center) werden bald verfügbar sein.
* Überprüfen Sie die von KI generierten Entwürfe: Komplexe Filter benötigen möglicherweise eine endgültige Anpassung in Campaign.

## Häufig gestellte Fragen {#faq}

+++**Welche Campaign-Versionen unterstützt Coworker?**

Kolleg-Kenntnisse arbeiten mit Adobe Campaign v8 zusammen. Campaign Classic v7 und Campaign Standard werden nicht unterstützt.

+++

+++**Kann ein Kollege einen Versand durchführen?**

Nein. Ein Kollege kann einen Versand erstellen und vorbereiten, der die Zielgruppenbestimmung und Personalisierung prüft, aber Versand und Planung bleiben in Campaign.

+++

+++**Können Kollegen meine Daten ohne meine Genehmigung ändern?**

Nein. Alles, was in Campaign schreibt, erfordert zunächst Ihre Genehmigung. Ihre Campaign-Berechtigungen gelten für jede Aktion.

+++

+++**Wo finde ich die vollständige Liste der Campaign-Fähigkeiten und -Tools?**

Siehe [Anwendungsfälle für den Coworker Chat: Kampagne](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.

+++
