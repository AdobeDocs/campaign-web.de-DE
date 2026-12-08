---
audience: end-user
title: Erste Schritte mit LINE-Nachrichten
description: Erfahren Sie, wie Sie LINE-Nachrichten mit der Adobe Campaign-Web-Benutzeroberfläche erstellen und senden.
feature: Line App
topic: Content Management
role: User
level: Beginner
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 7290952f735cb680130f7b8f2d09b781874c9508
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 25%
---
# Erste Schritte mit LINE-Nachrichten {#get-started-line}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn1"
>title="LINE-Kanal"
>abstract="Adobe Campaign unterstützt jetzt den LINE-Kanal. Erstellen und senden Sie LINE-Nachrichten mithilfe von Text-, Bild- oder Videoinhalten in eigenständigen Sendungen oder in Workflows neben Ihren anderen Kanälen."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=de" text="Siehe Versionshinweise"

LINE ist ein Programm für kostenloses Instant Messaging, Sprach- und Videoanrufe, das für alle Mobilgeräte und für Desktop verfügbar ist. Sie können Adobe Campaign verwenden, um LINE-Nachrichten zu senden. Verwenden Sie LINE in eigenständigen Sendungen oder in Workflows zusammen mit Ihren anderen Kanälen.

![Beispiel einer auf einem Mobilgerät empfangenen LINE-Nachricht](assets/line-message.png)

* **[!UICONTROL Sendungen]**: Erstellen Sie über das Menü **[!UICONTROL Sendungen]** in der linken Leiste einen eigenständigen LINE-Versand, ähnlich wie bei SMS oder Push. [Weitere Informationen](send-line.md).

* **[!UICONTROL Workflows]**: Fügen Sie auf der Workflow-Arbeitsfläche die Kanalaktivität **[!UICONTROL LINE]** hinzu, wählen Sie eine Versandvorlage aus und definieren Sie dann im Versand-Dashboard Inhalt und Einstellungen. Weitere Informationen zu Kanalaktivitäten finden Sie in [diesem Abschnitt](../workflows/activities/channels.md).

  >[!NOTE]
  >
  >Ändern Sie in der Aktivität **[!UICONTROL Zielgruppe aufbauen]**, die Ihre Kanalaktivität **[!UICONTROL LINE]** befüllt, die Zielgruppendimension auf **[!UICONTROL Besucherabonnements]**. Stellen Sie sicher, dass Sie **[!UICONTROL Alle Schemata anzeigen]** im seitlichen Bedienfeld aktivieren. Die Auswahl der Versandvorlage steht erst zur Verfügung, nachdem diese Zielgruppendimension festgelegt wurde.
