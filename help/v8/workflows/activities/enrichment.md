---
audience: end-user
title: Verwendung der Workflow-Aktivität „Anreicherung“
description: Erfahren Sie, wie Sie die Workflow-Aktivität „Anreicherung“ verwenden.
exl-id: 02f30090-231f-4880-8cf7-77d57751e824
TQID: 'https://experienceleague.adobe.com/yYV7iC9u6wWwpJMEUUlwGRAPsuDiZkPvLD-cmw4IPf4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 7290952f735cb680130f7b8f2d09b781874c9508
workflow-type: tm+mt
source-wordcount: '2734'
ht-degree: 87%
---
# Anreicherung {#enrichment}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn3"
>title="Anreicherung externer Datenbanken"
>abstract="Sie können jetzt in der Aktivität Anreicherung oder Zielgruppe aufbauen Daten aus einer externen Datenbank anreichern."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=de" text="Siehe Versionshinweise"

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment"
>title="Aktivität „Anreicherung“"
>abstract="Die Aktivität **Anreicherung** ermöglicht es, die Zielgruppendaten um zusätzliche Informationen aus der Datenbank zu erweitern. Sie wird in einem Workflow häufig nach den Segmentierungsaktivitäten verwendet."

Die Aktivität der **Anreicherung** ist eine **Zielgruppenbestimmungs-Aktivität**. Sie erweitert die Zielgruppendaten um zusätzliche Informationen aus der Datenbank. Sie wird in einem Workflow häufig nach den Segmentierungsaktivitäten verwendet.

>[!NOTE]
>
>Die Aktivität **Zielgruppe erstellen** (Abfragetyp) unterstützt auch **Anreicherungsdaten**. Siehe [Weitere Informationen](build-audience.md#build-audience-configuration).

Anreicherungsdaten können verschiedene Ursprünge haben:

* **Dieselbe Arbeitstabelle** wie die Zielgruppe in Ihrem Workflow:
  * Bestimmung einer Kundenzielgruppe und Hinzufügen des Felds „Geburtsdatum“ zur aktuellen Arbeitstabelle

* **Andere Arbeitstabelle**:
  * Targeting einer Kundengruppe und Hinzufügen der Felder „Betrag“ und „Produkttyp“ aus der „Kauf“-Tabelle.

* **Eine externe Datenbank**: Fügen Sie Felder aus einer Tabelle hinzu, die in einer externen Datenbank gespeichert ist. [Weitere Informationen](#external-data).

Nachdem die Anreicherungsdaten dem Workflow hinzugefügt wurden, können sie in nachfolgenden Aktivitäten verwendet werden, um Kundinnen und Kunden basierend auf ihren Verhaltensweisen, Vorlieben und Bedürfnissen in unterschiedliche Gruppen zu segmentieren. Sie können auch zur Erstellung personalisierter Marketing-Nachrichten und -Kampagnen verwendet werden, die bei Ihrer Zielgruppe Anklang finden.

Sie können beispielsweise der Workflow-Tabelle Informationen zu Käufen von Kundinnen und Kunden hinzufügen und diese Daten verwenden, um E-Mails mit ihrem neuesten Kauf oder dem für diese Käufe ausgegebenen Betrag zu personalisieren.

## Hinzufügen einer Anreicherungsaktivität {#enrichment-configuration}

Führen Sie die folgenden Schritte aus, um die Aktivität **Anreicherung** zu konfigurieren:

1. Fügen Sie Aktivitäten wie **Zielgruppe erstellen** und **Kombinieren** hinzu.
1. Fügen Sie eine Aktivität vom Typ **Anreicherung** hinzu.
1. Wenn in Ihrem Workflow mehrere Transitionen konfiguriert wurden, verwenden Sie das Feld **[!UICONTROL Hauptmenge]**, um festzulegen, welche Transition als Hauptmenge für die Anreicherung verwendet werden soll.

## Hinzufügen von Anreicherungsdaten {#enrichment-add}

>[!CONTEXTUALHELP]
>id="acw_targetdata_personalization_enrichmentdata"
>title="Anreicherungsdaten"
>abstract="Wählen Sie die zur Anreicherung Ihres Workflows zu verwendenden Daten aus. Sie können zwei Arten von Anreicherungsdaten auswählen: ein einzelnes Anreicherungsattribut aus der Zieldimension oder eine Sammlungsrelation, bei der es sich um eine Verknüpfung mit einer 1:n-Kardinalität zwischen Tabellen handelt."

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_data"
>title="Aktivität „Anreicherung“"
>abstract="Nachdem Anreicherungsdaten zum Workflow hinzugefügt wurden, können sie in den nachfolgenden Aktivitäten verwendet werden, um Kundinnen und Kunden basierend auf ihren Verhaltensweisen, Voreinstellungen und Anforderungen in verschiedene Gruppen zu segmentieren oder um personalisierte Marketing-Nachrichten und -Kampagnen zu erstellen, die bei der Zielgruppe Anklang finden."

Der Abschnitt **Anreicherungsdaten** ist in den Aktivitäten **Anreicherung** und **Zielgruppe erstellen** (Abfragetyp) verfügbar. Damit können Sie die Zieldaten mit zusätzlichen Informationen aus der Datenbank anreichern, z. B. mit Vertragsreferenzen oder Newsletter-Abonnements. Diese Daten werden mit der Zielgruppe in der Workflow-**Arbeitstabelle** gespeichert und stehen für nachfolgende Aktivitäten zur Verfügung. Sie können einzelne Anreicherungsattribute, Sammlungs-Links oder Ausdrücke hinzufügen und auf erweiterte Optionen zugreifen.

Klicken Sie auf **Anreicherungsdaten hinzufügen** und wählen Sie das Attribut aus, das für die Anreicherung verwendet werden soll. [Erfahren Sie, wie Sie Attribute auswählen und zu den Favoriten hinzufügen](../../get-started/attributes.md).

Sie können zwei Arten von Anreicherungsdaten auswählen: ein einzelnes Anreicherungsattribut aus der Zielgruppendimension oder eine Sammlungsrelation. Jeder Typ wird in den Beispielen unten detailliert beschrieben:

* [Einzelnes Anreicherungsattribut](#single-attribute)
* [Sammlungsrelation](#collection-link)

>[!NOTE]
>
>Über die **Schaltfläche „Ausdruck bearbeiten“** im Attributauswahl-Bildschirm können Sie erweiterte Ausdrücke zur Attributauswahl erstellen. [Erfahren Sie mehr über die Arbeit mit dem Ausdruckseditor](../../query/expression-editor.md).

![Screenshot mit dem Bildschirm zur Auswahl der Anreicherungsdaten](../assets/workflow-enrichment1.png)

Nachdem Sie mindestens ein Anreicherungsattribut hinzugefügt haben, klicken Sie auf **[!UICONTROL Erweiterte Parameter]**, um zu konfigurieren, wie Anreicherungsdaten strukturiert werden, einschließlich Gruppierung, Deduplizierung, Verarbeitung von Primärschlüsseln und Daten eingehender Ereignisse. Diese Optionen sind gleich wie in der Client-Konsole und sind für Szenarien mit erweiterten Workflows konzipiert.

![Screenshot mit den erweiterten Parametern für die Anreicherung](../assets/workflow-query-advanced-parameters.png)

>[!NOTE]
>
>Die verfügbaren Optionen der Aktivität **Zielgruppe erstellen** und **Anreicherung** unterscheiden sich.

Für jede Aktivität stehen folgende Optionen zur Verfügung:

+++ Aktivität „Zielgruppe erstellen“ (Abfragetyp)

* **[!UICONTROL Alle Zusatzdaten der Hauptmenge beibehalten]**: Behält zusätzliche Spalten aus der eingehenden Hauptmenge in der ausgehenden Transition bei.
* **[!UICONTROL Daten nach Elementen der Zielgruppendimension gruppieren]**: Gruppiert das Ergebnis so, dass jeder Zieleintrag nur einmal angezeigt wird.
* **[!UICONTROL Duplikate löschen (DISTINCT)]**: Entfernt doppelte Zeilen aus der Ergebnismenge.
* **[!UICONTROL Automatisches Hinzufügen der Primärschlüssel der Zielgruppendimension deaktivieren]**: Verhindert, dass die Aktivität die Primärschlüssel der Zielgruppendimension automatisch zum Ergebnis hinzufügt.
* **[!UICONTROL Automatischen Filter der Einträge mit ID=0 deaktivieren]**: Behält Einträge bei, deren Kennungswert 0 ist, anstatt sie automatisch herauszufiltern.
* **[!UICONTROL Daten der Eingangsereignisse verwenden]**: Verwendet Daten aus der eingehenden Transition als Arbeitseingabe der Aktivität.

+++

+++ Aktivität „Anreicherung“

* **[!UICONTROL Daten nach Elementen der Zielgruppendimension gruppieren]**: Gruppiert das Ergebnis so, dass jeder Zieleintrag nur einmal angezeigt wird.
* **[!UICONTROL Duplikate löschen (DISTINCT)]**: Entfernt doppelte Zeilen aus der Ergebnismenge.
* **[!UICONTROL Automatischen Filter der Einträge mit ID=0 deaktivieren]**: Behält Einträge bei, deren Kennungswert 0 ist, anstatt sie automatisch herauszufiltern.
* **[!UICONTROL Kennung für jede Ergebniszeile hinzufügen]**: Fügt jeder Ausgabezeile eine eindeutige Kennung hinzu.

+++

## Erstellen von Relationen zwischen Tabellen {#create-links}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_simplejoin"
>title="Definition der Relation"
>abstract="Eine Verknüpfung zwischen den Daten der Arbeitstabelle und der Adobe Campaign-Datenbank erstellen. Wenn beispielsweise Daten aus einer Datei geladen werden, die die Kundennummer, das Land und die E-Mail-Adresse der Empfängerinnen und Empfänger enthält, muss eine Verknüpfung zur Ländertabelle erstellt werden, um diese Information in den Empfangsprofilen zu aktualisieren."

Der Abschnitt **[!UICONTROL Relationsdefinition]** dient der Erzeugung einer Relation zwischen den Daten der Arbeitstabelle und der Adobe Campaign-Datenbank. Wenn beispielsweise Daten aus einer Datei geladen werden, die die Kundennummer, das Land und die E-Mail-Adresse der Empfängerinnen und Empfänger enthält, muss eine Verknüpfung zur Ländertabelle erstellt werden, um diese Information in den Empfangsprofilen zu aktualisieren.

Es stehen verschiedene Relationstypen zur Verfügung:

* **[!UICONTROL Einfache Relation mit Kardinalität 1]**: Jeder Eintrag aus der Hauptmenge wird genau einem Eintrag aus den verknüpften Daten zugeordnet.
* **[!UICONTROL Einfache Relation mit Kardinalität 0 oder 1]**: Jeder Eintrag der Hauptmenge wird 0 oder maximal 1 Eintrag der verknüpften Menge zugeordnet.
* **[!UICONTROL Sammlungsrelation mit Kardinalität N]**: Jeder Eintrag aus der Hauptmenge wird 0, 1 oder mehr (N) Einträgen der verknüpften Daten zugeordnet.

Gehen Sie wie folgt vor, um eine Relation zu erzeugen:

1. Klicken Sie im Abschnitt **[!UICONTROL Relationsdefinition]** auf die Schaltfläche **[!UICONTROL Relation hinzufügen]** .

   ![Screenshot mit dem Abschnitt zur Relationsdefinition](../assets/workflow-enrichment-link.png)

1. Wählen Sie in der Dropdown-Liste **Relationstyp** den Relationstyp aus, den Sie erzeugen möchten.

1. Bestimmen Sie die Zielgruppe, die Sie mit der Hauptmenge verknüpfen möchten:

   * Um eine vorhandene Tabelle in der Datenbank zu verknüpfen, wählen Sie **[!UICONTROL Datenbankschema]** aus und wählen Sie dann aus dem Feld **[!UICONTROL Zielschema]** die gewünschte Tabelle aus.
   * Um eine Relation mit Daten aus der eingehenden Transition herzustellen, wählen Sie **Temporäres Schema** und dann die Transition aus, deren Daten Sie verwenden möchten.

1. Definieren Sie die Abstimmkriterien, um die Daten der Hauptmenge mit dem verknüpften Schema abzustimmen. Es gibt zwei Arten von Joins:

   * **Einfacher Join**: Wählen Sie ein bestimmtes Attribut aus, um die Daten aus den beiden Schemata abzugleichen. Klicken Sie auf **Join hinzufügen** und wählen Sie die Attribute **Quelle** und **Ziel** aus, die als Abstimmkriterien verwendet werden.
   * **Erweiterter Join**: Erstellen Sie einen Join mit erweiterten Bedingungen. Klicken Sie auf **Join hinzufügen** und klicken Sie auf die Schaltfläche **Bedingung erstellen**, um den Abfrage-Modeler zu öffnen.

Ein Workflow-Beispiel mit Relationen ist im Abschnitt [Beispiele](#link-example) verfügbar.

## Mit externen Datenbankdaten anreichern {#external-data}

Mit den Aktivitäten **Anreicherung** und **Zielgruppe aufbauen** (Abfragetyp) können Sie Felder aus einer Tabelle hinzufügen, die in einer externen Datenbank gespeichert ist, indem Sie ein externes **[!UICONTROL Federated Data Access (FDA)]**-Konto verwenden. [Erfahren Sie, wie Sie ein externes Konto konfigurieren](../../administration/create-external-account.md).

>[!NOTE]
>
>Zur Abstimmung externer Datenbankfelder steht nur ein einfacher Join zur Verfügung. Erweiterte Join-Bedingungen werden für diesen Anreicherungstyp nicht unterstützt.

Gehen Sie wie folgt vor, um Felder für externe Datenbanken hinzuzufügen:

1. Klicken Sie im Abschnitt **[!UICONTROL Anreicherungsdaten]** des Aktivitätsbereichs auf **[!UICONTROL Feld für externe Datenbank hinzufügen]**.
1. Select : Das zu verwendende externe FDA-Konto und anschließend den Namen der Tabelle, die Sie verwenden möchten, durchsuchen oder eingeben.
1. Wählen Sie die benötigten Spalten in Select aus und klicken Sie auf **Hinzufügen**.

   ![Screenshot mit der Schaltfläche für die externe Datenbank](../assets/workflow-enrichment8.png)

1. Definieren Sie im Abschnitt **[!UICONTROL Abstimmkriterien]** das Attribut **[!UICONTROL Source]** und die externe Spalte **[!UICONTROL Ziel]**, um Daten abzustimmen. Sie können mehrere Joins hinzufügen, indem Sie auf **[!UICONTROL Join hinzufügen]** klicken.

1. Wählen Sie in der Dropdown-Liste **[!UICONTROL Erfasste Daten]** aus, wie übereinstimmende Zeilen erfasst werden:

   * **[!UICONTROL Alle Zeilen erfassen]**: ruft jede übereinstimmende Zeile ab.
   * **[!UICONTROL Zeilenanzahl begrenzen]**: ruft bis zu einer von Ihnen definierten Anzahl von Zeilen ab. Aktivieren Sie **[!UICONTROL Sortierung aktivieren]**, um die Reihenfolge zu definieren, in der die Zeilen beibehalten werden.
   * **[!UICONTROL Einzelne Zeile (Experte)]**: Optimiert die Abfrage, indem angenommen wird, dass eine einzelne Zeile übereinstimmt. Wenn diese Annahme nicht korrekt ist, kann das Ergebnis fehlerhaft sein (fehlende oder duplizierte Daten).
   * **[!UICONTROL Zeilen aggregieren]**: Verwenden Sie diese Option, wenn die erfassten Spalten bereits aggregierte Werte enthalten, z. B. eine Anzahl oder einen Durchschnitt.
   * **[!UICONTROL Zusammenführen]**: Führt die übereinstimmenden Zeilen in einem Ergebnis zusammen.

   >[!NOTE]
   >
   >Für die Optionen **[!UICONTROL Begrenzung der Zeilenanzahl]** und **[!UICONTROL Zusammenführen]** können Sie **[!UICONTROL Sortierung aktivieren]**, um die Reihenfolge zu definieren, mit der entschieden wird, welche Zeilen beibehalten werden, oder die Zusammenführungsreihenfolge definieren.

1. Klicken Sie optional auf **[!UICONTROL Filter erstellen]**, um die externen Daten mithilfe des Abfrage-Modellierers zu filtern. [Erfahren Sie mehr über die Arbeit mit dem Abfrage-Modeler](../../query/query-modeler-overview.md).

   ![Screenshot der Konfiguration der externen Datenbank](../assets/workflow-enrichment8.png)

Die hinzugefügten Felder werden mit dem Aktivitätsnamen und dem Tabellennamen beschriftet.

## Datenabstimmung {#reconciliation}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_reconciliation"
>title="Abstimmung"
>abstract="Die **Abstimmungsaktivität** kann verwendet werden, um Daten aus dem Campaign-Datenbankschema mit Daten aus einem anderen Schema oder mit Daten aus einem temporären Schema abzustimmen, z. B. mit Daten, die mithilfe der Aktivität „Datei laden“ hochgeladen wurden. Diese Art von Verknüpfung definiert eine Abstimmung mit einem eindeutigen Datensatz. Adobe Campaign erstellt eine Verknüpfung zu einer Zieltabelle, indem ein Fremdschlüssel eingefügt wird, der eine Referenz zum eindeutigen Eintrag enthält."

Die **Abstimmungsaktivität** kann verwendet werden, um Daten aus dem Campaign-Datenbankschema mit Daten aus einem anderen Schema oder mit Daten aus einem temporären Schema abzustimmen, z. B. mit Daten, die mithilfe der Aktivität „Datei laden“ hochgeladen wurden. Diese Art von Verknüpfung definiert eine Abstimmung mit einem eindeutigen Datensatz. Adobe Campaign erstellt eine Verknüpfung zu einer Zieltabelle, indem ein Fremdschlüssel eingefügt wird, der eine Referenz zum eindeutigen Eintrag enthält.

Mit dieser Option können Sie zum Beispiel das Land eines Profils, das in einer hochgeladenen Datei angegeben ist, mit einem der Länder abstimmen, die in der dedizierten Tabelle der Campaign-Datenbank verfügbar sind.

Führen Sie die Schritte zum Konfigurieren einer **Anreicherungsaktivität** mit einem Abstimm-Link durch:

1. Klicken Sie im Abschnitt **Abstimmung** auf die Schaltfläche **Link hinzufügen**.
1. Identifizieren Sie die Daten, mit denen Sie einen Abstimm-Link erstellen möchten.

   * Um einen Abstimm-Link mit Daten aus der Campaign-Datenbank zu erstellen, wählen Sie **Datenbankschema** und dann das Schema aus, in dem die Zielgruppe gespeichert ist.
   * Um einen Abstimm-Link mit den Daten der eingehenden Transition zu erstellen, wählen Sie **Temporäres Schema** und dann die Workflow-Transition aus, in der die Zieldaten gespeichert sind.

1. Die Felder **Titel** und **Name** werden basierend auf dem ausgewählten Zielschema automatisch ausgefüllt. Ihre Werte können an dieser Stelle geändert werden.

1. Legen Sie im Abschnitt **Abstimmbedingungen** fest, wie Daten aus den Quell- und Zieltabellen abgestimmt werden sollen:

   * **Einfacher Join**: Stimmen Sie ein bestimmtes Feld aus der Quelltabelle mit einem anderen Feld in der Zieltabelle ab. Klicken Sie dazu auf die Schaltfläche **Join hinzufügen** und geben Sie die Felder **Quelle** und **Ziel** an, die für die Abstimmung verwendet werden sollen.

     >[!NOTE]
     >
     >Sie können eine oder mehrere Bedingungen für **Einfacher Join** verwenden. In diesem Fall müssen alle Bedingungen überprüft werden, damit die Daten miteinander verknüpft werden können.

   * **Erweiterter Join**: Konfigurieren Sie die Abstimmbedingungen mithilfe des Abfrage-Modelers. Klicken Sie dazu auf die Schaltfläche **Bedingung erstellen** und definieren Sie dann Ihre Abstimmbedingungen, indem Sie Ihre eigene Regel mithilfe von UND- und ODER-Operationen erstellen.

Das folgende Beispiel zeigt einen Workflow zum Erstellen eines Links zwischen der Empfängertabelle der Adobe Campaign-Datenbank und einer temporären Tabelle, die durch die Aktivität **Datei laden** generiert wurde. In diesem Beispiel stimmt die Anreicherungsaktivität beide Tabellen unter Verwendung der E-Mail-Adresse als Abstimmbedingung miteinander ab.

![](../assets/enrichment-reconciliation.png)

## Hinzufügen von Angeboten {#add-offers}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_offer_proposition"
>title="Angebotsvorschläge"
>abstract="Die Aktivität „Anreicherung“ ermöglicht das Hinzufügen von Angeboten für jedes Profil."

Mit der Aktivität **[!UICONTROL Anreicherung]** können Sie jedem Profil Angebote hinzufügen.

Gehen Sie wie folgt vor, um die Aktivität **[!UICONTROL Anreicherung]** mit einem Angebot zu konfigurieren:

1. Klicken Sie in der Aktivität **[!UICONTROL Anreicherung]** im Bereich **[!UICONTROL Angebotsvorschlag]** auf die Schaltfläche **[!UICONTROL Angebot hinzufügen]**.

   ![](../assets/enrichment-addoffer.png)

1. Sie haben zwei Möglichkeiten zur Angebotsauswahl:

   * **[!UICONTROL Nach dem besten Angebot in einer Kategorie suchen]**: Beim Aktivieren dieser Option geben Sie die verschiedenen Parameter der Abfrage des Angebotsmoduls an (Platzierung, Kategorie oder Themen, Kontaktdatum, Anzahl der beizubehaltenden Angebote). Das Modul berechnet die besten hinzuzufügenden Angebote, die diesen Parametern entsprechen. Wir empfehlen, entweder das Feld „Kategorie“ oder das Feld „Thema“ vollständig auszufüllen, und nicht beide gleichzeitig.

     ![](../assets/enrichment-bestoffer.png)

   * **[!UICONTROL Vordefiniertes Angebot]**: Beim Aktivieren dieser Option können Sie ohne Abfrage des Angebotsmoduls direkt das einzufügende Angebot konfigurieren (Platzierung, Kontaktdatum).

     ![](../assets/enrichment-predefinedoffer.png)

1. Klicken Sie nach Auswahl des Angebots auf die Schaltfläche **[!UICONTROL Bestätigen]**.

Sie können das Angebot jetzt in der Versandaktivität verwenden.

### Verwenden der Angebote aus der Anreicherungsaktivität

Gehen Sie innerhalb eines Workflows wie folgt vor, wenn Sie die Angebote aus einer Anreicherungsaktivität in Ihrem Versand verwenden möchten:

1. Öffnen Sie die Versandaktivität und navigieren Sie zur Inhaltsbearbeitung. Klicken Sie auf die Schaltfläche **[!UICONTROL Angebotseinstellungen]** und wählen Sie in der Dropdown-Liste die Ihrem Angebot entsprechende **[!UICONTROL Platzierung]** aus.
Wenn Sie nur Angebote aus der Anreicherungsaktivität anzeigen möchten, setzen Sie die Anzahl der **[!UICONTROL Vorschläge]** auf 0 und speichern Sie die Änderungen.

   ![](../assets/offers-settings.png)

1. Wenn Sie im E-Mail-Designer eine Personalisierung mit Angeboten hinzufügen, klicken Sie auf das Symbol **[!UICONTROL Vorschläge]**. Dadurch werden die Angebote angezeigt, die Sie aus der Aktivität **[!UICONTROL Anreicherung]** erhalten. Öffnen Sie das Angebot, das Sie auswählen möchten, indem Sie darauf klicken.

   ![](../assets/offers-propositions.png)

   Navigieren Sie zu **[!UICONTROL Rendering-Funktionen]** und wählen Sie je nach Bedarf **[!UICONTROL HTML-Rendering]** oder **[!UICONTROL Text-Rendering]** aus.

   ![](../assets/offers-rendering.png)

>[!NOTE]
>
>Wenn Sie sich in der Aktivität **[!UICONTROL Anreicherung]** unter der Option **[!UICONTROL Anzahl der beizubehaltenden Angebote]** für mehr als ein Angebot entscheiden, werden alle Angebote angezeigt, wenn Sie auf das Symbol **[!UICONTROL Vorschläge]** klicken.

## Beispiele {#example}

### Einzelnes Anreicherungsattribut {#single-attribute}

Hier fügen wir nur ein einziges Anreicherungsattribut hinzu, z. B. das Geburtsdatum. Führen Sie folgende Schritte aus:

1. Klicken Sie in das Feld **Attribut**.
1. Wählen Sie ein einfaches Feld aus der Zielgruppendimension aus, in unserem Beispiel das Geburtsdatum.
1. Klicken Sie auf **Bestätigen**.

![](../assets/workflow-enrichment2.png)

### Sammlungsrelation {#collection-link}

In diesem komplexeren Anwendungsfall wählen wir eine Sammlungsrelation aus, die eine Verknüpfung mit einer Kardinalität von 1:n zwischen Tabellen darstellt. Rufen wir die drei neuesten Käufe ab, die weniger als 100 € betragen. Dazu müssen Sie Folgendes definieren:

* ein Anreicherungsattribut: das Feld **Preis**
* die Anzahl der abzurufenden Zeilen: 3
* einen Filter: Elemente herausfiltern, die über 100 € liegen
* eine Sortierung: absteigende Sortierung nach dem Feld **Bestelldatum**.

#### Fügen Sie das Attribut hinzu. {#add-attribute}

Hier wählen Sie die Sammlungsrelation aus, um sie als Anreicherungsdaten zu verwenden.

1. Klicken Sie in das Feld **Attribut**.
1. Klicken Sie auf **Erweiterte Attribute anzeigen**.
1. Wählen Sie das Feld **Preis** aus der Tabelle **Käufe**.

<!-- ![](../assets/workflow-enrichment3.png) -->

#### Definieren Sie die Sammlungseinstellungen.{#collection-settings}

Definieren Sie dann, wie die Daten erfasst werden und wie viele Einträge abgerufen werden sollen.

1. Wählen Sie **Daten erfassen** in der Dropdown-Liste **Auswählen, wie die Daten erfasst werden**.
1. Geben Sie „3“ in das Feld **Abzurufende Zeilen (zu erstellende Spalten)** ein.

![](../assets/workflow-enrichment4bis.png)

Wenn Sie beispielsweise die durchschnittliche Anzahl der Käufe für eine Person abrufen möchten, wählen Sie stattdessen **Aggregierte Daten** und wählen Sie **Durchschnitt** in der Dropdown-Liste **Aggregatfunktion**.

Verwenden Sie die Felder **Label** und **Alias** Ihres Attributs, um es verständlicher zu machen, wie unten dargestellt.

![](../assets/workflow-enrichment5bis.png)

#### Definieren von Filtern{#collection-filters}

Hier definieren wir den Maximalwert für das Anreicherungsattribut. Wir filtern Elemente mit einem Preis von mehr als 100 USD heraus. [Erfahren Sie mehr über die Arbeit mit dem Abfrage-Modeler](../../query/query-modeler-overview.md)

1. Klicken Sie auf **Filter erstellen**.
1. Fügen Sie die beiden folgenden Filter hinzu: **Preis** vorhanden UND **Preis** ist kleiner als 100. Der erste filtert NULL-Werte, da sie als größter Wert erscheinen würden.
1. Klicken Sie auf **Bestätigen**.

![](../assets/workflow-enrichment6bis.png)

#### Definieren der Sortierung{#collection-sorting}

Jetzt müssen wir eine Sortierung anwenden, um die drei **letzten** Käufe abzurufen.

1. Aktivieren Sie die Option **Sortierung aktivieren**.
1. Klicken Sie in das Feld **Attribut**.
1. Wählen Sie das Feld **Bestelldatum**.
1. Klicken Sie auf **Bestätigen**.
1. Wählen Sie **Absteigend** aus der Dropdown-Liste **Sortieren**.

![](../assets/workflow-enrichment7bis.png)

### Anreicherung mit in Relation stehenden Daten {#link-example}

Das folgende Beispiel zeigt einen Workflow, der konfiguriert wurde, um eine Relation zwischen zwei Transitionen zu erstellen. Die ersten Transitionen enthalten eine Aktivität zur **Abfrage** von Profildaten einer Zielgruppe, während die zweite Transition Kaufdaten enthält, die in einer Datei gespeichert sind, welche über die Aktivität „Datei laden“ geladen wurde.

![](../assets/enrichment-uc-link.png)

* Die erste **Anreicherungsaktivität** verknüpft den primären Satz (Daten aus der **Abfrageaktivität**) mit dem Schema aus der Aktivität **Datei laden**. Dadurch können wir jedes Profil, das zur Zielgruppe der Abfrage gehört, mit den entsprechenden Kaufdaten abgleichen.

  ![](../assets/enrichment-uc-link-purchases.png)

* Eine zweite **Anreicherungsaktivität** wird hinzugefügt, um die Daten aus der Workflow-Tabelle mit den Kaufdaten aus der Aktivität **Datei laden** anzureichern. Auf diese Weise können wir diese Daten in weiteren Aktivitäten verwenden, um beispielsweise die an die Kundinnen und Kunden gesendeten Nachrichten mit Informationen zum Kauf zu personalisieren.

  ![](../assets/enrichment-uc-link-data.png)

