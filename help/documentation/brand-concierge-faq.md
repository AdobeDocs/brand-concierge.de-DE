---
title: Häufig gestellte Fragen
description: Erhalten Sie Antworten auf häufig gestellte Fragen zu Adobe Brand Concierge.
role: User,Admin
level: Beginner
TQID: https://experienceleague.adobe.com/R-s7wgJ5jtCXnBiLMVdW-6db7cTgSgaJwq4x6IlEJqY
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 3b8de3b1e81e084333b7f6d2602494d13152780b
workflow-type: tm+mt
source-wordcount: '2782'
ht-degree: 1%
---
# Häufig gestellte Fragen

In diesem Abschnitt finden Sie Antworten auf häufig gestellte Fragen zu Brand Concierge.

## Allgemein

### Wozu dient Brand Concierge? Welches Problem wird gelöst?

Adobe Brand Concierge ist eine agentische Gesprächsplattform, die Marken dabei hilft, Käufer durch personalisierte Gespräche anzusprechen und sie von der Produkt- oder Service-Erkennung bis zum nächsten Schritt beim Kauf von Journey zu führen. Anstatt von Käufern zu verlangen, auf mehreren Seiten zu navigieren und Informationen selbst zu verbinden, können sie ihre Bedürfnisse beschreiben, Optionen erkunden und im Gespräch relevante Maßnahmen ergreifen.

Brand Concierge kombiniert Ihre konfigurierten Wissensquellen mit Konversationskontext und Kundendaten, die über konfigurierte Integrationen verfügbar sind, um dem Käufer das Erlebnis relevant zu machen. Besucher können Fragen stellen, Angebote vergleichen und die Suche auf der Grundlage ihrer Interessen und Anforderungen fortsetzen. Wenn die entsprechenden Fähigkeiten und Integrationen konfiguriert sind, können sie über die native Adobe Commerce-MCP-Integration (Model Context Protocol) auch Produkte zu einem Warenkorb hinzufügen, Formulare über eine Standardintegration ausfüllen, ein Meeting buchen oder sich mit einem menschlichen Vertreter verbinden.

Ihr Team konfiguriert die Wissensquellen, den Markenausdruck, die Fähigkeiten und die Integrationen, die dieses Erlebnis formen. Brand Concierge bewertet auch Konversationen und empfiehlt Aktualisierungen, damit Ihr Team die Lösung im Laufe der Zeit verbessern kann. Das Ziel besteht darin, den Kauf-Journey zu vereinfachen, indem Discovery-, Entscheidungs- und Konversionsaktionen in einem konsistenten, markenorientierten Gesprächserlebnis miteinander verbunden werden.

### Wie unterscheidet sich Brand Concierge von Chatbots?

Brand Concierge nutzt generative KI zur Beantwortung von Besucherfragen aus den konfigurierten Wissensquellen des Concierge, anstatt sich auf feste, skriptbasierte Antworten oder allgemeine Web-Ergebnisse zu verlassen. Informationen zum Konfigurieren der Inhalte für die Beantwortung von Fragen finden Sie unter [Wissensquellen für Brand Concierge erstellen und verwalten](knowledge-sources/knowledge-sources.md).

### Kann ich Brand Concierge sowohl für B2C als auch für B2B verwenden?

Ja. Anwendungsfälle sind:

* **B2C:** Produkterkundung, Einkaufshilfe, Kunden-Support, personalisierte Empfehlungen.
* **B2B:** Geführte Auswertungen, Funktionsvergleiche, Besprechungsplanung, Routing von Vertriebsmitarbeitern, Beratungsbuchung.

### Welche Branchen können Brand Concierge verwenden?

Brand Concierge kann in einer Vielzahl von Branchen eingesetzt werden, einschließlich Einzelhandel und E-Commerce, Reisen und Gastgewerbe, Finanzdienstleistungen, Gesundheitswesen (mit Compliance-Kontrollen), Medien und Unterhaltung sowie Technologie und Software. Grundsätzlich kann jede Branche, die Kunden dabei unterstützt, Informationen zu finden und Entscheidungen zu treffen, von der Implementierung von Brand Concierge profitieren.

### Muss sich Brand Concierge in derselben Domain wie meine Website befinden?

Nein. Brand Concierge ist domänenunabhängig: Die Instanz muss nicht mit der Domain der Site übereinstimmen, auf der sie bereitgestellt wird.

## Daten und Datenschutz

### Sind Kundendaten sicher?

Ja. Brand Concierge stellt die Sicherheit von Kundendaten sicher, indem es die DSGVO- und CCPA-Compliance einhält, Daten in der sicheren Adobe-Infrastruktur verarbeitet, Ihnen die Kontrolle über die Datennutzung bietet und Konversationen durch Verschlüsselung und Auditprotokollierung schützt.

Alle Unterhaltungen erfolgen in Ihren Eigenschaften, nicht auf Servern von Drittanbietern.

### Bleiben Kundendaten in meiner Region?

Ja. Brand Concierge baut in Data Residency auf, sodass personenbezogene Daten, die während eines Gesprächs erfasst werden - z. B. ein Name, eine E-Mail-Adresse oder eine Postanschrift - lokal gemäß den geltenden regionalen Vorschriften bleiben.

### Welche Datenquellen kann ich verbinden?

Sie können die folgenden Arten von Datenquellen mit Brand Concierge verbinden:

| Source-Datentyp | Verfügbare Quellen/Details |
|------------------|---------------------------|
| **Produkt und Inhalt** | Produktkataloge<br>Inventarsysteme<br>Wissensdatenbanken und Dokumentation<br>Website-Inhalte über CSV-URL-Upload<br>Adobe Experience Manager-Inhalte<br>Adobe Commerce-Daten |
| **Kundendaten** | Adobe Experience Platform-Profile<br>Adobe Analytics-Verhaltensdaten<br>Kundenattribute von Erstanbietern<br>APIs von Drittanbietern (konfiguriert) |
| **CSV-Dateiformat** | Eine Spalte mit Website-URLs<br>Brand Concierge crawlen URLs und extrahiert Inhalte automatisch<br>Statusaktualisierungen werden in Echtzeit verarbeitet<br>Es können mehrere CSV-Dateien für verschiedene Inhaltsbereiche hochgeladen werden |

Alle Daten entsprechen Ihren Governance-Regeln.

### Können Kundinnen und Kunden die Personalisierung deaktivieren?

Ja. Kunden, die sich abmelden, erhalten hilfreiche Antworten ohne Verhaltens-Personalisierung. Sie konfigurieren die Handhabung von Opt-outs entsprechend Ihren Datenschutzrichtlinien.

### Gibt es Auswirkungen auf die Zustimmung oder den Datenschutz?

Ja. **Gesprächsdaten:** Wenn das Gespräch personenbezogene oder identifizierbare Informationen enthält, müssen Sammlung, Speicherung und Verwendung Ihren Einwilligungs- und Datenschutzrichtlinien entsprechen (z. B. DSGVO, CCPA). **Analytics:** Wenn der Concierge Ereignisse an Experience Platform oder Analytics sendet, können diese Ereignisse Ihrer bestehenden Einwilligung und Governance unterliegen (z. B. Einverständniszeichenfolgen, Datennutzungskennzeichnungen). Wir empfehlen, Concierge wie jedes andere digitale Erlebnis der ersten Partei zu behandeln: Stellen Sie sicher, dass das Einverständnisbanner und die Voreinstellungen Ihrer Site Gesprächs- und Chat-Daten und Analysen abdecken und Ereignisdaten an Ihre Einverständnisstrategie anpassen. Rechtliche und Compliance-Prüfungen vor der Live-Schaltung durchführen lassen.

## Profile und Personalisierung

### Können Besucher ein Gespräch fortsetzen, wenn sie zwischen Seiten wechseln?

Sticky-Unterhaltungen ermöglichen es Besuchenden, eine Brand Concierge-Unterhaltung über Seiten innerhalb derselben Domain und Sitzung hinweg fortzusetzen. Eine Sitzung endet nach 30 Minuten Inaktivität, und eine Kalendertagsänderung beginnt eine neue Sitzung. Diese Kontinuität erstreckt sich nicht über Domänen hinweg und unterscheidet sich vom längerfristigen Gesprächsgedächtnis. Bestätigen Sie die Aktivierung der Sticky-Conversation für Ihre Bereitstellung, bevor Sie sich auf die seitenübergreifende Kontinuität verlassen.

### Verwendet der Concierge Kundenprofile (z. B. Real-Time CDP), um die Antworten anzupassen? Was passiert, wenn der Besucher gerade eine Journey durchläuft?

Brand Concierge kann Antworten personalisieren, indem der Konversationskontext und die Kundendaten verwendet werden, die über konfigurierte Integrationen verfügbar sind. Dazu gehören Profilsuche und Personalisierung über eine native Integration mit Adobe Real-Time Customer Data Platform (Real-Time CDP). Die verfügbaren Kundendaten hängen von den für die Bereitstellung konfigurierten Integrationen ab. Journey-statusabhängige Antworten werden derzeit nicht unterstützt.

## Rollout und Zeitleiste

### Wie lange dauert es in der Regel, bis das System live geschaltet wird?

Durch parallele Arbeit und aktive Zusammenarbeit können viele Implementierungen in etwa 6-9 Wochen live gehen. Die Staging-Umgebung kann schnell gestartet werden, sobald Ihre Eingaben (URLs, Katalog, Markenrichtlinien) fertig sind. Nach der Vereinbarungs- und Produktionseinrichtung erfolgen Qualitätsoptimierung und gesteuerter Rollout (z. B. 5 % und anschließende Skalierung auf 100 % innerhalb einer Woche).

## Konfiguration und Steuerung

### Enthält das Hinzufügen einer Website-URL alle verknüpften Seiten und PDF?

Nein. Eine Wissensquelle für Website-Links crawlen die URLs, die Sie einzeln, in einer CSV-Datei oder über eine Sitemap angeben. Es nimmt nicht automatisch jeden Link auf einer hinzugefügten Seite auf. Um einen PDF einzuschließen, der von dieser Seite verlinkt ist, geben Sie auch die PDF-URL an. Dieser Bereich gilt für Website-Links, nicht für den verbundenen AEM Content AI-Index. Siehe [Wissensquelle für Website-Links erstellen](knowledge-sources/knowledge-sources.md#create-a-website-links-knowledge-source).

### Wird Brand Concierge eine genehmigte FAQ-Antwort wörtlich wiederholen?

Nicht unbedingt. Brand Concierge erstellt Antworten aus den konfigurierten Wissensquellen. Eine häufig gestellte Frage liefert Informationen, kein Antwortskript. Behandeln Sie FAQ-Aufnahme- oder Antwortanweisungen nicht als Garantie für wörtliche Formulierungen. Siehe [Wissensquellen für Brand Concierge erstellen und verwalten](knowledge-sources/knowledge-sources.md).

### Kann ich die Antworten verbessern, ohne meinen Website-Code erneut bereitzustellen?

Ja. Überprüfen Sie Unterhaltungen und Feedback, identifizieren Sie fehlende Quellinformationen oder Anweisungslücken und speichern Sie die entsprechenden Wissensquellen- oder Anweisungsänderungen im Composer. Lassen Sie den Abschluss der erforderlichen Quellverarbeitung zu und testen Sie dann die gespeicherten Änderungen in Vorschau- und Auswertungssets. Für einen Concierge, der bereits live ist, validieren Sie in einer Testumgebung, bevor Sie Änderungen auf die Produktion anwenden. Diese gespeicherten Konfigurationsänderungen erfordern keine erneute Bereitstellung von Website-Code. Änderungen am Web-Client oder Integrations-Code sind separat. Siehe [Verbessern der Antworten mithilfe von Konversationen und Auswertungen](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Wie kann ich meinen Concierge durch Site-Search-Abfragen verbessern?

Führen Sie eine manuelle Überprüfung von nicht identifizierten Site-Suchanfragen durch, um Informationen, die Besucher benötigen, und Lücken in Ihren Inhalten zu identifizieren. Select-Support-Mitarbeiter stellen Fragen zur Bewertung und geben basierend auf Ihren Wissensquellen die erwarteten Antworten. Verwenden Sie die Ergebnisse, um Quellinhalte oder Anweisungen zu verfeinern und erneut zu testen. Siehe [Verbessern der Antworten mithilfe von Konversationen und Auswertungen](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Wie kontrolliere ich die Markensprache?

Sie können Ihre Markensprache direkt in der Benutzeroberfläche steuern, indem Sie Elemente wie Ton (von formal bis beiläufig), Sprache (von einfach bis technisch) und Persönlichkeit (z. B. hilfreich, enthusiastisch oder professionell) konfigurieren. Darüber hinaus können Sie mithilfe von Vorlagen und Beispielen Antwortmuster definieren und Schutzmaßnahmen zur Durchsetzung von Compliance-Regeln und -Grenzen festlegen. Beginnen Sie mit den Referenzaufforderungen von Adobe und passen Sie diese Einstellungen an die eindeutige Identität Ihrer Marke an.

### Gibt es integrierte Sicherheitsmechanismen, die über die von mir konfigurierten Aspekte hinausgehen?

Ja. Sicherheitsleitplanken sowie Inhalts- und Obszönitätsfilter werden unabhängig von Ihrer eigenen Konfiguration auf Systemebene durchgesetzt. Alles, was für Ihre Marke oder Branche spezifisch ist, kann durch die von Ihnen konfigurierten Anweisungen überlagert werden.

### Was passiert, wenn Brand Concierge eine Frage nicht beantworten kann?

Sie können Fallback-Verhalten konfigurieren, um zu bestimmen, wie Brand Concierge reagiert, wenn es eine Frage nicht beantworten kann. Zu den Optionen gehören die Anzeige einer anmutigen „Ich kann bei dieser Nachricht nicht helfen“-Nachricht, das Vorschlagen alternativer Fragen, das Verknüpfen mit Selbsthilfe-Ressourcen oder das automatische Eskalieren der Anfrage an einen menschlichen Agenten. Wählen Sie aus, was für Ihre Marke am besten funktioniert.

### Kann ich das visuelle Design anpassen?

Ja. Anpassen aller visuellen Elemente, einschließlich:

* Farben und Branding
* Schriftarten und Typografie
* Schaltflächenstile
* Widget-Positionierung
* Karten-Layouts
* Antwortformatierung

SDKs bieten Standardkomponenten und vollständige Anpassungsoptionen.

### Wie lange dauert die Einrichtung?

Die Dauer der Einrichtung kann von der Art der Implementierung abhängen. Die Einrichtung einer einfachen Implementierung, die einen vorhandenen Produktkatalog, standardmäßige FAQ-Inhalte und Standardeinstellungen enthält, kann etwa 3-5 Tage dauern. Andererseits kann es etwa 2-4 Wochen dauern, bis erweiterte Implementierungen mit benutzerdefinierten Integrationen, umfassender Personalisierung, komplexen Workflows und benutzerdefinierten Compliance-Regeln abgeschlossen sind.

### Wie funktioniert die Vorschau und das Testen?

Brand Concierge umfasst integrierte Test-Tools:

| Test-Tool | Funktionen |
|--------------|----------|
| **Vorschaumodus** | Kundengespräche simulieren<br>Einstellungen in Echtzeit anpassen<br>Änderungen sofort anzeigen<br>Vorschau-Links für Ihr Team freigeben |
| **Testeransicht** | Antworten mit Daumen nach oben/unten bewerten<br>Strukturiertes Feedback für vier Kategorien bereitstellen<br>Detaillierte Kommentare hinzufügen<br>Feedback im Dashboard verfolgen |

Alle Tests finden vor der Bereitstellung für Kunden statt.

### Können Kunden Besprechungen mit unserem Team planen?

Ja. Kunden können Meetings mit Ihrem Team planen oder einen Live-Chat mit einem Vertreter starten, indem sie die Kenntnisse **Übergabe an den Verkauf** in Verbindung mit den Integrationen **Meeting-Buchung** und **Live-Chat** nutzen. Die Mitarbeiter verknüpfen ihren Kalender und legen ihre Verfügbarkeit in Adobe Marketo Qualifier fest. Sie wählen aus, wie Besucher zu ihnen weitergeleitet werden, und aktivieren dann die Kenntnisse in „Composer“ und definieren die Absichten, die sie zum Trigger bringen. Nach der Konfiguration können Kunden während eines Gesprächs ein Meeting oder einen Live-Chat anfordern, ohne den Chat verlassen zu müssen. Siehe [Live-Chat und Meeting-Buchung](sales-handoff/overview.md).

### Wie werden die anfänglichen Fragen und Antworten in meiner Wissensdatenbank generiert?

Im Modus zur automatischen Generierung verwendet Brand Concierge Inhalte, die von Ihrer eigenen Site kopiert wurden, um einen ersten Satz von Fragen und Antworten zu generieren. Dort können Sie die generierten Fragen und Antworten vor der Live-Schaltung auf der Grundlage Ihres eigenen Know-hows überprüfen und bearbeiten.

### Bleibt meine Wissensdatenbank auf dem neuesten Stand, wenn sich meine Site ändert?

Ja. Inhalte können regelmäßig oder jederzeit manuell aktualisiert werden, sodass entfernte oder veraltete Inhalte - wie z. B. fehlerhafte Links, eingestellte Seiten, Preisänderungen oder eingestellte Produkte - aus der Wissensdatenbank gelöscht werden können.

### Wer kümmert sich um das Prompt Engineering?

Adobe-Berater kümmern sich im Hintergrund um das Prompt Engineering:

1. Konfigurationsfragen beantworten Sie auf der Seite Kenntnisse .
1. Bereitstellen von Produktwissen, Geschäftsregeln und Vermeiden von Keywords.
1. Senden Sie Ihre Eingaben.
1. Adobe-Berater verwenden Ihre Antworten, um optimierte Eingabeaufforderungen zu erstellen.
1. Änderungen werden automatisch in Ihrem Concierge reflektiert.

Dadurch wird sichergestellt, dass Ihr Concierge Best-Practice-KI-Eingabeaufforderungsmuster verwendet und gleichzeitig Ihre spezifischen Markenanforderungen erfüllt.

## Markenausdruck und -ton

### Wenn ich in Brand Expression „verspielt und begeistert“ festlege, übertreibt dann die KI dies?

Das kann es. Einige Kunden haben berichtet, dass die KI dazu neigt, die Begeisterung zu übertreiben, wenn sie auf „spielerisch und enthusiastisch“ eingestellt ist - zum Beispiel doppelte Ausrufezeichen oder starke Superlative. Für regulierte oder medizinische Zielgruppen (z. B. Pharma, frühe Ernährung) empfehlen wir, Begeisterung und Verspieltheit auszuwählen und dabei den Ton gesprächig und lässig zu halten. Verwenden Sie moderate Einstellungen und richten Sie sich nach dem Feedback. Lehnen Sie sich bei regulierten Branchen eher nach „Gespräch“ als nach „Begeisterung“ ab.

## Leistung und Analysen

### Wie kann ich den Erfolg messen?

Sie können den Erfolg mithilfe des Brand Concierge-Dashboards messen. Verwenden Sie das Dashboard, um Metriken wie die folgenden zu verfolgen:

| Metrik | Nachverfolgte Inhalte |
|--------|----------------|
| **Interaktion** | Gesprächsvolumen, Sitzungslänge |
| **Zufriedenheit** | Sentiment-Bewertungen, Feedback-Bewertungen |
| **Konversion** | Kaufraten für unterstützte und nicht unterstützte Projekte |
| **Themen** | Häufigste Fragen und Anfragen |
| **Übergabe** | Eskalationsraten und -gründe |
| **Leistung** | Reaktionsgenauigkeit, Auflösungszeit |

Sie können auch eine Integration mit Adobe Analytics vornehmen, um eine tiefere Analyse zu ermöglichen.

### Wie schnell reagiert Brand Concierge auf einen Besucher?

Die typische Reaktionszeit beträgt etwa 2-3 Sekunden.

### Was sollte ich tun, wenn Sentiment herunterfällt?

Wenn Sie einen Rückgang beim Sentiment bemerken, untersuchen Sie die zugrunde liegenden Ursachen, indem Sie kürzlich fehlgeschlagene Abfragen durchgehen, nach Inhaltslücken suchen, negatives Feedback analysieren, den richtigen Ton testen und technische Probleme überprüfen. Sobald die Grundursachen erkannt wurden, sollten Sie diese umgehend beheben und die Verbesserung weiterhin überwachen.

## Integration und technische

### Warum arbeitet der Concierge in der Composer Vorschau, aber nicht auf meiner Website?

Eine funktionierende Composer-Vorschau ersetzt nicht die Konfiguration der Bereitstellungsoberfläche. Fügen Sie die gewünschten Domain- und Pfadregeln hinzu und speichern Sie sie, sodass sie die zu testende Website enthalten. Überprüfen Sie außerdem das installierte Skript und die beabsichtigte Datenstromkonfiguration. Eine erfolgreiche HTTP-Antwort allein stellt nicht fest, dass der Concierge für die Seite ausgewählt wurde. Siehe [Oberfläche konfigurieren](deployment/deployment.md#configure-the-surface) und [Bereitstellung überprüfen](deployment/deployment.md#verify-the-deployment).

### Wie sollte ich das Laden von Skripten und ihre Auswirkungen auf meine Website bewerten?

Messen Sie repräsentative Seiten mit und ohne Brand Concierge Web SDK und Web Client, einschließlich erster und wiederholter Besuche. Vergleichen Sie übertragene Skript-Bytes, die Reaktionszeit der Seite und die Zeit vom Öffnen des Concierge bis zum Bereitschaftszustand. Wenn Sie die Belastung während einer inaktiven Zeit oder bei der ersten Interaktion bewerten, wägen Sie die Reaktionsfähigkeit der Seite gegen die zusätzliche Wartezeit ab, wenn der Besucher den Concierge öffnet. Beibehalten der dokumentierten Skript-, Konfigurations- und Initialisierungsreihenfolge; gehen Sie nicht von einer festen Bundle-Größe, Latenz oder Verzögerungseinstellung aus. Siehe [Installation von Web SDK und Web-Client](developer-customization-guide.md#installation).

### Ist für die native Commerce-Integration ein Katalogexport erforderlich?

Nein. Der native Adobe Commerce-Erkennungspfad verwendet den Katalog-Service und die Live Search über Commerce MCP. Wenn eine Qualifikation die Integration aufruft, werden Informationen über die verbundenen Commerce-Services gesucht, anstatt einen Katalogexport-/-importarbeitsablauf zu verwenden. Konfigurieren Sie die entsprechende Commerce-Verbindung und fügen Sie sie den Kenntnissen hinzu, die Katalogzugriff benötigen. Die zurückgegebenen Informationen spiegeln die über diese Services verfügbaren Daten wider, einschließlich ihrer Indizierung und Aktualisierungsverarbeitung; eine Live-Suche garantiert nicht, dass bereits eine Upstream-Änderung verfügbar ist. Siehe [Integrationen konfigurieren](concierge-management/concierge-management.md#configure-integrations).

### Kann Brand Concierge geschäftsspezifische Transaktionen durchführen?

Geschäftsspezifische Aktionen hängen von den Integrationen und Backend-Funktionen ab, die dem Concierge zur Verfügung stehen. Wenn der erforderliche Service nicht über eine vorhandene -Integration verfügbar ist, ist technische Unterstützung erforderlich, um ihn über eine API, einen MCP oder eine Agentenintegration wie A2A zu verbinden. Konfigurieren Sie die entsprechenden Kenntnisse, um diese Integration zu verwenden. Durch das Hinzufügen einer Stornierungs- oder Rückerstattungsanweisung allein wird keine Backend-Funktion erstellt und es wird keine native Unterstützung für diese Transaktion hergestellt. Siehe [Funktionen und Einschränkungen](skills-and-integrations.md#capabilities-and-limits-the-self-serve-boundary).

### Kann Brand Concierge auf meinen Inhalten und Daten als RAG-System (Retrieval-Augmented Generation) funktionieren?

Ja. Brand Concierge erstellt aus dem aufgenommenen Wissen eine RAG-Ebene. Wenn eine Wissensquelle aus URLs oder einer Sitemap erstellt wird, kratzt Brand Concierge den Inhalt ab und erstellt im Hintergrund eine Vektordatenbank daraus.

### Benötige ich weitere Adobe-Produkte?

Nein, aber sie verbessern die Leistung:

| Integrationsoption | Funktionen |
|-------------------|--------------|
| **Eigenständig** | Funktioniert mit Ihrem Produktkatalog und Ihren Inhalten |
| **mit Adobe Experience Platform** | Einheitliche Kundenprofile<br>Erweiterte Personalisierung<br>Kanalübergreifende Konsistenz |
| **mit Adobe Commerce** | Echtzeit-Inventar<br>Bestellverlauf<br>Warenkorbintegration |
| **mit Adobe Experience Manager** | Content-Management<br>Dynamische Aktualisierungen<br>Unterstützung für mehrere Websites |

### Wie funktioniert die Adobe Commerce-Integration und unterstützt sie Commerce as aPaaS?

Brand Concierge stellt über das Adobe Commerce MCP (Model Context Protocol) eine Verbindung zu Adobe Commerce her. Dazu gehört die native Unterstützung für Kunden, die Commerce als PaaS ausführen, wobei eine Reihe grundlegender Anwendungsfälle selbstständig abgedeckt wird. Komplexere oder benutzerdefinierte Varianten können zusätzliche Backend-Arbeit erfordern.

### Unterstützt Brand Concierge Shopping über die Katalogsuche und Empfehlungen hinaus?

Brand Concierge unterstützt die Produkterkennung und das Hinzufügen von Produkten zu einem Warenkorb über die native Adobe Commerce MCP-Integration (Model Context Protocol). Für die Bereitstellung müssen die entsprechenden Kenntnisse und die Commerce-MCP-Integration konfiguriert werden. Checkout ist eine geplante zukünftige Verbesserung.

### Was passiert, wenn meine Site nicht auf Adobe verfügbar ist?

Brand Concierge arbeitet mit jeder Plattform zusammen. JavaScript SDK lässt sich mit jeder Website integrieren, und mobile SDKs funktionieren mit jedem App-Backend.

### Wie funktioniert die Übergabe von Agenten?

Wenn die Agenten-Übergabe ausgelöst wird, überträgt Brand Concierge den gesamten Konversationsverlauf, das Kundenprofil und die ID, die identifizierte Absicht, Details zu den besprochenen Produkten und alle Lösungsversuche an den Agenten. Dadurch wird sichergestellt, dass Kundendienstmitarbeiter über den vollständigen Kontext verfügen und das Gespräch nahtlos fortsetzen können, ohne dass Kunden Informationen wiederholen müssen.

### Kann ich mehrere Sprachen unterstützen?

Brand Concierge unterstützt 10 Antwortsprachen: Englisch, Spanisch, Französisch, Deutsch, Italienisch, Portugiesisch (Brasilien), Chinesisch (vereinfacht), Chinesisch (traditionell), Japanisch und Koreanisch. Select Die Reaktionssprache bei der Erstellung des Concierge. In dieser Liste werden Textantworten und nicht die Sprachunterstützung beschrieben. Siehe [Mehrsprachige Funktionen](../getting-started/multilingual-capabilities.md).

### Kann ich benutzerdefinierte Ereignisse aus Brand Concierge in meiner eigenen Analyse verfolgen?

Ja. Der Concierge stellt Client-seitige Callback-Funktionen zur Verfügung, die Trigger verwenden, wenn ein Besucher damit interagiert. Daher liegt es an Ihnen, welche Ereignisse Sie Trigger oder verfolgt haben.
