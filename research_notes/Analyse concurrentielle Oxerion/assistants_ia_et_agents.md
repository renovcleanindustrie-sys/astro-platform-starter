# Assistants IA horizontaux, outils mail IA, plateformes « AI employee » et IA juridique : menace pour Oxerion (état décembre 2026)

Note méthodo : recherche faite le 24/12/2026 avec WebSearch. Les pages workspace.google.com et openai.com n'ont pas pu être ouvertes directement (réseau de la session) : les faits sur Google et OpenAI viennent des résumés de recherche et des URL citées, pas d'une lecture complète. Beaucoup de chiffres de financement et d'ARR sont des estimations de tiers (Sacra, blogs) : ils sont marqués comme tels. Les faits antérieurs à 2026 sont marqués [2025].

## Q1. Un dirigeant peut-il déjà obtenir « boîte triée et routée, documents lus, échéances suivies » avec Copilot / Gemini / ChatGPT / Claude en 2026 ? Avec quelles limites ?

### Takeaway
En grande partie oui, côté mécanique : en 2026 les quatre grandes plateformes savent lire Gmail/Drive, lancer des tâches sur déclencheur (nouveau mail) ou à heure fixe, rédiger des brouillons et agir avec approbation. Ce qui leur manque reste la couche métier française multi-sociétés : plan comptable, calendrier fiscal et social FR, registres juridiques, rapprochement fiable, piste d'audit et responsabilité. Pour le dirigeant, c'est du « faites-le vous-même » assemblé à coups de prompts, pas un back-office clé en main.

### Cited Findings
**Microsoft 365 Copilot**
- Copilot Business (PME) à 21 $/utilisateur/mois. Le prix ne change pas au 1er juillet 2026 alors que M365 augmente. Bundles : Business Standard + Copilot passe de 33,50 à 35 $, Business Premium + Copilot reste à 43 $ — [Microsoft blog, déc. 2025](https://microsoft.com/en-us/microsoft-365/blog/2025/12/04/advancing-microsoft-365-new-capabilities-and-pricing-update) ; [Microsoft 365 Copilot Business pour PME](https://www.microsoft.com/en-us/microsoft-365/blog/2025/12/02/microsoft-365-copilot-business-the-future-of-work-for-small-businesses/) ; [page prix Business](https://microsoft.com/en/copilot/pricing/business)
- Les agents publiés dans M365 Copilot sont inclus dans la licence. L'« Advanced AI », c'est-à-dire le travail délégué, est facturé à l'usage (crédits mesurés) — [page prix Business](https://microsoft.com/en/copilot/pricing/business) ; [pricing-new](https://www.microsoft.com/en-us/microsoft-365-copilot/pricing-new)
- Agent 365 (gouvernance des agents) : 15 $/utilisateur/mois, ou inclus dans la suite M365 E7 à 99 $/utilisateur/mois. Source secondaire, tableau pas lu en entier — [Computerworld](https://www.computerworld.com/article/3700709/m365-copilot-microsofts-generative-ai-tool-explained.html)
- « Finance Agent » (vague 1 2026) : expérience Copilot par rôle qui combine intelligence financière, accès conversationnel à l'ERP et flux finance dans M365. Le rapprochement de données financières est GA (rapports de réconciliation, correction des écarts) — [Microsoft Learn, release plan 2026 wave 1](https://learn.microsoft.com/he-il/copilot/release-plan/2026wave1/finance-agents) ; [Microsoft Dynamics blog, oct. 2025](https://microsoft.com/en-us/dynamics-365/blog/it-professional/2025/10/20/empowering-finance-with-an-ai-assistant-in-microsoft-365-copilot)
- Business Central : rapprochement bancaire assisté par Copilot. Le « Payables Agent » lit les factures fournisseurs, fait le matching fournisseur/compte et prépare la facture pour approbation humaine. Copilot et les agents ne fonctionnent qu'en version online — [Microsoft Learn, bank reconciliation](https://learn.microsoft.com/en-us/dynamics365/business-central/bank-reconciliation-with-copilot) ; [Microsoft Learn, AI in BC](https://learn.microsoft.com/en-us/dynamics365/business-central/ai-in-bc) ; [BC copilot agents 2025 wave 2](https://learn.microsoft.com/en-us/dynamics365/release-plan/2025wave2/smb/dynamics365-business-central/copilot-agents)
- Selon un post LinkedIn de seconde main sur la fin 2026 : Sales Order Agent et Payables Agent en GA, Expense Agent en preview, consommation de Copilot Credits — [LinkedIn](https://be.linkedin.com/in/wanneshermans) (secondaire, non vérifié)

**Google Gemini pour Workspace**
- Gemini est désormais inclus dans les forfaits Business, plus d'add-on payant. Business Standard coûte 13,60 €/utilisateur/mois en engagement annuel et 16,20 € en mensuel (Europe/Irlande) — [Google Workspace pricing IE](https://workspace.google.com/intl/en_ie/pricing.html?region=IE) ; [Google support, table de prix](https://support.google.com/a/answer/15400543) ; [ITPro [2025]](https://www.itpro.com/software/workspace/google-workspace-is-getting-a-gemini-makeover-but-prices-are-going-to-increase)
- « AI Inbox » dans Gmail : classe ce qui demande de l'attention et délègue en un clic des tâches multi-étapes à Gemini. En mai 2026, disponible pour Google AI Ultra, en preview pour Workspace Enterprise Plus, et en cours d'extension aux abonnés AI Plus/Pro (aux États-Unis d'abord) — [Google blog, Workspace updates](https://blog.google/products-and-platforms/products/workspace/workspace-updates/) ; [Workspace blog, proactive assistance in Gmail](https://workspace.google.com/blog/product-announcements/more-personalized-and-proactive-assistance-in-gmail-coming-to-business-customers)
- Déc. 2026 : « Gemini agent » et « minis » dans les apps Workspace, avec accès étendu à l'agent Gemini autonome pour les forfaits Business. Exemple donné : en un clic, Gemini récupère la dernière chronologie dans Drive et prépare une réponse contextuelle à relire puis envoyer. Déploiement progressif — [Workspace blog, déc. 2026](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) (page non lue en entier, détails à vérifier)
- Workspace Studio Flows : petits scripts sans code qui trient et étiquettent automatiquement les mails à l'arrivée, pour les abonnés AI Pro/Ultra, avec des plafonds d'exécution mensuels (chiffres non confirmés) — [NewsBytes](https://www.newsbytesapp.com/news/science/google-launches-workspace-studio-flows-for-gmail-to-automate-inboxes/tldr) ; [Workspace blog, 5 agentic capabilities](https://workspace.google.com/blog/product-announcements/less-switching-more-flow-5-new-agentic-capabilities-across-google-workspace-apps)
- « Workspace Intelligence » est présentée par Google comme son ère d'IA agentique — [Android Central](https://www.androidcentral.com/apps-software/ai/workspace-intelligence-is-googles-agentic-ai-era-for-true-assistance-with-gemini) ; [Workspace blog](https://workspace.google.com/blog/product-announcements/introducing-workspace-intelligence?hl=es)
- AI Overviews dans la recherche Gmail (réponses tirées des mails, chats et Drive) étendus aux entreprises en février 2026 — [Google blog](https://blog.google/products-and-platforms/products/workspace/workspace-updates/)

**OpenAI ChatGPT**
- Juillet 2026 : « ChatGPT Work » remplace Agent Mode, avec un agent qui agit dans les apps et fichiers — [OpenAI](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) (page non ouverte, tiré du résumé de recherche)
- Scheduled Tasks : une fois, récurrentes, sur événement, ou en surveillance continue. Déclencheurs webhook disponibles pour un nouveau message Gmail, un message Slack et l'activité GitHub. Les membres agissent avec leurs propres permissions sur les apps connectées, et les tâches se partagent dans l'espace Business — [OpenAI Help, ChatGPT Business release notes](https://help.openai.com/sr-rs/articles/11391654-chatgpt-business-release-notes)
- Depuis le 6 juillet, les runs des Workspace Agents sont facturés au token et puisent dans le pool d'usage partagé du forfait Business — [OpenAI Help release notes](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes.json)
- Business serait moins cher de 5 $/siège depuis le 2 avril 2026, avec environ 40 usages agent par utilisateur et par mois (Pro : 400). Source tierce, non confirmée — [usecarly](https://www.usecarly.com/blog/chatgpt-business/)
- Envoi de mail : confirmation à chaque action, un mail par prompt, pas de pièce jointe. Source tierce non vérifiée — [usecarly](https://www.usecarly.com/blog/chatgpt-business/)
- Connecteurs Gmail/Outlook ajoutés à ChatGPT Business [2025] — [TechRepublic](https://www.techrepublic.com/article/news-openai-chatgpt-connectors-record-mode/)

**Anthropic Claude**
- Connecteurs Google Workspace (Gmail, Calendar, Drive) ouverts à tous les utilisateurs de Claude. Anthropic n'entraîne pas ses modèles sur ces données. Un seul compte Google connecté à la fois — [Claude Help Center](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors.md)
- 18 août 2026 : Claude peut envoyer des mails Gmail et gérer des fichiers Drive (déplacer, partager, supprimer). L'approbation est demandée par défaut avant envoi — [Android Authority](https://androidauthority.com/claude-gmail-google-drive-integrations-3700330) ; [Cloud Wars](https://cloudwars.com/ai/anthropic-connectors-integrate-google-productivity-apps-natively-into-claude/) ; [Powerdrill (guide tiers)](https://powerdrill.ai/blog/claude-gmail-google-drive-connectors)
- Limites : seul le texte des fichiers Drive est extrait (pas les images dans les documents), et les Sheets sont lues en CSV — [Claude Help Center](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors.md) ; [Powerdrill](https://powerdrill.ai/blog/claude-gmail-google-drive-connectors)
- Claude Cowork disponible sur mobile et web pour tous les forfaits payants — [The New Stack](https://thenewstack.io/?p=22815646)

**Notion**
- Custom Agents : « coéquipiers IA autonomes 24/7 » sur Notion, Slack, Mail, Calendar et serveurs MCP. Le tri et la rédaction de mails passent par l'Email assistant (Notion 3.3) — [Notion blog](https://www.notion.com/blog/introducing-custom-agents) ; [Notion release 3.3, fév. 2026](https://www.notion.com/releases/2026-02-24)
- Facturés en crédits depuis le 4 mai 2026 (add-on Business/Enterprise), avec pause automatique quand les crédits sont épuisés. Avril 2026 : coûts d'exécution baissés de 35 à 50 %, surtout pour le tri d'emails — [Notion help, Custom Agent pricing](https://www.notion.com/fr/help/custom-agent-pricing) ; [Notion release avril 2026](https://www.notion.com/releases/2026-04-14)

### Inferences
- La mécanique de tri, de déclenchement à la réception, de brouillon et d'approbation est devenue une commodité en 2026. Un dirigeant technophile peut monter « nouveau mail → classer → résumer → brouillon » avec ChatGPT Scheduled Tasks, Gemini Flows, Claude ou Notion Agents pour 0 à 35 $/mois en plus de sa suite.
- Limites pour le cas Oxerion :
  - multi-sociétés : un seul compte connecté par connecteur chez Claude, et aucune notion native d'« entité juridique » chez les généralistes ;
  - expertise FR : liasse, TVA, échéancier fiscal et social, AG, dépôt des comptes, Kbis… rien de cela n'est natif ;
  - plafonds d'usage : environ 40 runs agent par mois chez ChatGPT Business selon une source tierce, crédits chez Notion et Microsoft, ce qui ne suffit pas pour traiter chaque mail entrant ;
  - pièces jointes et images mal lues côté Claude/Drive ;
  - aucune responsabilité professionnelle et aucune piste d'audit métier.
- La menace Microsoft vise surtout les clients en Dynamics/Business Central. Elle est plus faible pour un dirigeant « Gmail + Drive », qui est la cible d'Oxerion. Google est le concurrent le plus direct parce qu'il possède la surface même où Oxerion opère : AI Inbox et Gemini agent dans Gmail/Drive.
- Niveau de menace (réplication de la valeur d'Oxerion) : Google Gemini élevé (≈50 % de la couche mail/Drive, 0 % de la couche métier FR) ; ChatGPT et Claude moyen-élevé (DIY puissant mais sans structure ni mémoire métier) ; Microsoft moyen (fort en finance mais lié à l'écosystème MS/ERP) ; Notion moyen-faible.

### Gaps
- Disponibilité en France/UE de AI Inbox et de l'agent Gemini de décembre 2026 : non trouvée (la page Google n'a pas pu être ouverte).
- Prix officiel actuel de ChatGPT Business et quotas d'agent officiels : non confirmés sur une page OpenAI.
- Prix des Notion Credits (10 $ pour 1 000 crédits selon un tiers) : non confirmé.
- Pas de source sur une localisation fiscale ou comptable française de Copilot Finance ou de Gemini.

## Q2. Que font bien les outils mail IA (Fyxer, Superhuman, Shortwave, Lindy) côté UX ?

### Takeaway
Le standard UX de 2026 tient en trois briques : (1) étiquettes automatiques à l'arrivée, préréglées puis personnalisables par simple prompt ; (2) brouillons pré-écrits « dans votre voix », déposés directement dans la boîte, toujours relus avant envoi ; (3) zéro changement d'outil, car tout se passe dans Gmail/Outlook. Fyxer a montré que ce simple trio vaut 30 M$ d'ARR et plus.

### Cited Findings
- Fyxer : classe les mails dans des dossiers et rédige des réponses dans le style de l'utilisateur, à relire avant envoi — [thisandthat review](https://www.thisandthat.chat/blog/fyxer-review/) ; [TechYorker](https://techyorker.com/products/fyxer/) ; [G2 reviews](https://www.g2.com/products/fyxer-ai/reviews)
- Prix Fyxer : Starter 30 $ et Professional 50 $/utilisateur/mois en mensuel (22,50 et 37,50 $ en annuel) selon Fireflies. G2 indique Pro 37 $ et Team 64 $. Une refonte des prix aurait eu lieu en sept. 2026, avec un plan gratuit à 400 crédits/mois — [Fireflies (concurrent)](https://fireflies.ai/blog/fyxer-ai-review-alternatives) ; [G2](https://www.g2.com/products/fyxer/reviews) ; [Techpresso](https://academy.techpresso.co/reviews/is-fyxer-worth-it) ; [Lilach Bullock](https://www.lilachbullock.com/fyxer-ai-review/)
- Critiques Fyxer (sources concurrentes, non vérifiées) : frais de dépassement au-delà d'un volume de mails, facturation après annulation d'essai — [Gmelius](https://gmelius.com/blog/fyxer-ai-review) ; [eesel](https://www.eesel.ai/blog/fyxer-ai-pricing)
- Madrona, investisseur de Fyxer : « le contexte est le moat » — [Madrona](https://www.madrona.com/context-is-the-moat-why-fyxer-wins-where-others-dont/)
- Superhuman (racheté et intégré par Grammarly, devenu « Superhuman Suite » [2025]) : Starter 30 $/mois (25 $ en annuel), Business 40 $ (33 $ en annuel). Auto Labels préréglés en Starter. Custom Auto Labels (créés par prompt court, ex. « candidatures »), Auto Drafts, Ask AI et intégration CRM en Business — [Superhuman plans](https://superhuman.com/plans/mail) ; [morgen.so](https://morgen.so/blog-posts/superhuman-pricing) ; [9to5Mac [2025]](https://9to5mac.com/2025/10/29/grammarly-is-becoming-superhuman-as-it-gains-new-powers-at-no-extra-cost-for-now/) ; [usecarly](https://www.usecarly.com/blog/superhuman-pricing/)
- Shortwave : passé en 2026 à une tarification par siège orientée équipe (Business 30 $/siège/mois). Tasklet, sa couche d'automatisation, connecte l'email à Slack, Notion, Asana, HubSpot, etc. — [Asian Efficiency, juil. 2026](https://www.asianefficiency.com/email-management/superhuman-vs-shortwave/) ; [Drag](https://www.dragapp.com/blog/superhuman-alternatives/)
- Lindy : Plus 49,99 $, Pro 99,99 $, Max 199,99 $/mois, Enterprise sur devis. Plus de plan gratuit (essai de 7 jours). Gestion de 2 à 5 boîtes selon le plan, brouillons dans votre voix, tri, préparation de réunions. Les testeurs notent que les agents font encore des erreurs — [CloudTalk, avr. 2026](https://www.cloudtalk.io/blog/lindy-ai-pricing/) ; [Zapier blog](https://zapier.com/blog/lindy-pricing/) ; [prospeo](https://prospeo.io/s/lindy-pricing-reviews-pros-and-cons)
- Lindy se recentrerait sur le centre de contact IA — [Sacra](https://sacra.com/chat/h/3c98c76c-8991-4706-b6c4-802935b7da9c/)

### Inferences
- Leçons UX pour Oxerion :
  - s'installer dans Gmail, sous forme de labels et de brouillons natifs, plutôt que d'obliger à ouvrir une nouvelle appli ;
  - montrer la valeur dès le premier jour (boîte triée dans l'heure qui suit la connexion) ;
  - créer des catégories en langage naturel ;
  - systématiser le brouillon prêt à envoyer en un clic.
- Aucun de ces outils ne transmet un mail à un spécialiste qui comprend par exemple un avis d'imposition, et aucun ne crée l'échéance, n'extrait les montants ou ne les rapproche. Ils s'arrêtent à « trier et répondre ». C'est l'espace d'Oxerion, mais la barre UX du tri est déjà haute.

### Gaps
- Spark (Readdle) et autres clients mail IA : pas étudiés, faute de budget de recherche.
- Motion et Reclaim (agendas IA) : pas étudiés.
- Pas de donnée vérifiée sur le taux de brouillons envoyés sans modification.

## Q3. Benchmarks de prix des assistants et agents IA (par siège et par mois)

### Takeaway
Fourchette 2026 : assistant inclus dans la suite pour 0 à 21 $ (Gemini inclus dans Workspace, Copilot Business à 21 $) ; outils mail IA à 25-50 $ par siège ; agents « tout faire » à 50-200 $ par mois ; agents métier verticaux (juridique) sur devis entreprise. La tendance de fond est le passage à des crédits ou à l'usage pour le travail agentique.

### Cited Findings
- Copilot Business 21 $ ; Agent 365 à 15 $ ; M365 E7 à 99 $ — [Microsoft](https://microsoft.com/en/copilot/pricing/business) ; [Computerworld](https://www.computerworld.com/article/3700709/m365-copilot-microsofts-generative-ai-tool-explained.html)
- Google Workspace Business Standard avec Gemini inclus : 13,60 € en annuel, 16,20 € en mensuel — [Google support](https://support.google.com/a/answer/15400543)
- Superhuman 25-40 $ ; Shortwave 30 $ ; Fyxer 22,50-50 $ — voir sources Q2.
- Lindy 49,99-199,99 $ par mois — [CloudTalk](https://www.cloudtalk.io/blog/lindy-ai-pricing/)
- Notion Custom Agents : crédits en add-on — [Notion](https://www.notion.com/fr/help/custom-agent-pricing)
- ChatGPT Business : runs d'agent au token depuis juillet 2026 — [OpenAI Help](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes.json)
- DIY, selon des blogs (non officiel) : Zapier Pro 19,99 $ pour 750 tâches, Team 69 $ pour 2 000 tâches ; chaque appel IA « Premium » compte pour 5 tâches ; Make Core environ 12 $ pour 10 000 crédits ; n8n facture à l'exécution complète. Une estimation donne, à 50 000 opérations par mois, environ 2 500 $ chez Zapier contre environ 50 $ chez n8n Cloud — [DEV Community](https://dev.to/tariq_osmani/n8n-vs-zapier-vs-make-which-automation-tool-should-you-actually-use-in-2026-531i) ; [DEV Community](https://dev.to/skilaai/n8n-vs-zapier-the-pricing-model-that-creates-a-535month-gap-2026-analysis-27p6) ; [baeseokjae](https://baeseokjae.github.io/posts/ai-workflow-automation-cost-comparison-2026/)
- Harvey : modèle par siège et contrats entreprise (analyse tierce) — [ValueAddVC](https://valueaddvc.com/blog/how-does-harvey-ai-make-money-per-seat-pricing-enterprise-contracts-and-the-11b-legal-ai-business-model-breakdown)

### Inferences
- Un prix Oxerion de 50 à 150 €/mois par dirigeant, voire par entité, est défendable s'il remplace une partie d'assistante, de secrétariat juridique et de suivi comptable. En dessous de 30 €, on est comparé à Fyxer et Gemini inclus. Le prix par entité gérée correspond au différenciateur multi-sociétés.
- Le coût des LLM à chaque mail entrant est un vrai sujet de marge : tous les acteurs plafonnent ou facturent à l'usage.

### Gaps
- Pas de prix public vérifié pour Harvey, Legora ou Doctrine.
- Relevance AI : prix 2026 non recherché.

## Q4. Financements et dynamique

### Takeaway
L'argent afflue massivement vers l'IA juridique (Harvey, Legora) et l'automatisation (n8n), ainsi que vers les assistants mail (Fyxer). Les « AI employees » commerciaux (11x, Artisan) traînent en revanche des problèmes de crédibilité et de churn, ce qui sert d'avertissement pour la promesse « remplacez des humains ».

### Cited Findings
- Fyxer (Royaume-Uni) : Series B de 30 M$ menée par Madrona [sept. 2025]. ARR estimé à environ 35 M$ en février 2026, contre 30 M$ fin 2025 (Sacra, estimation tierce). Les sources se contredisent sur le total levé (40,5 M$ vs 43 M$) — [Fyxer blog](https://www.fyxer.com/blog/series-b-statement) ; [Sacra](https://sacra.com/research/fyxer-ai/) ; [Startups Magazine](https://startupsmagazine.co.uk/article-fyxer-ai-secures-30m-expand-ai-executive-assistant-platform) ; [Entrepreneur UK](https://uk.entrepreneur.com/entrepreneurs/uk100-start-ups-fyxer-ai)
- Harvey :
  - 190 M$ d'ARR en janvier 2026 selon Artificial Lawyer, environ 300 M$ en mai 2026 selon une estimation Sacra — [Artificial Lawyer](https://www.artificiallawyer.com/2026/01/08/harvey-hits-190m-arr-building-memory-personalisation/) ; [Sacra](https://www.sacra.com/c/harvey) ;
  - 200 M$ levés à 11 Md$ de valorisation le 25 mars 2026 (GIC, Sequoia), avec plus de 1 300 clients dans plus de 60 pays — [Harvey blog](https://harvey.ai/blog/harvey-raises-at-dollar11-billion-valuation-to-scale-agents-across-law-firms-and-enterprises) ;
  - un tour de 550 M$ à 15,5 Md$ est rapporté pour sept. 2026, sans confirmation primaire trouvée — [Dealroom](https://dealroom.co/news/164722-legora-raises-550m-at-8-8b-as-legal-ai-becomes-a-two-horse-race-with-har)
- Legora (Suède) : Series D à 5,55 Md$ (mars 2026), extension à 600 M$ à 5,6 Md$ avec NVIDIA et Atlassian, puis Series E de 550 M$ à 8,8 Md$ (oct. 2026, menée par Atreides) — [TechCrunch, mars 2026](https://techcrunch.com/2026/03/10/legora-reaches-5-55-billion-valuation-as-ai-legaltech-boom-endures/) ; [TechCrunch, avr. 2026](https://techcrunch.com/2026/04/30/legal-ai-startup-legora-hits-5-6-valuation-and-its-battle-with-harvey-just-got-hotter/) ; [Bloomberg Gov](https://news.bgov.com/artificial-intelligence/legal-ai-startup-legora-raises-funds-at-8-8-billion-valuation) ; [The Next Web](https://thenextweb.com/news/egora-nvidia-atlassian-600m-series-d)
- Doctrine (France) :
  - a absorbé Predictice en 2025 ; rachat par RELX/LexisNexis annoncé fin avril et finalisé le 3 septembre 2026 — [hackceleration](https://hackceleration.com/labs/european/french-ai-legal-assistant) ; [legalvision](https://www.legalvision.fr/cabinet-formalites-juridiques/tribune-juridique/meilleurs-outils-juridiques-francais-ia-2026) ;
  - l'agent « Assistant » lit les documents de l'utilisateur et les croise avec plus de 100 M de contenus juridiques — [Doctrine](https://www.doctrine.fr/produit/assistant) ;
  - un résumé IA erroné sur un arrêt CEDH a été rapporté en 2026 — [hackceleration](https://hackceleration.com/fr/labs/meilleur/ia-juridique) ;
  - partenariat avec l'État — [FrenchWeb](https://www.frenchweb.fr/doctrine-signe-un-partenariat-strategique-avec-letat-pour-deployer-lia-juridique-dans-ladministration/458848)
- n8n : SAP investit plus de 60 M€ à 5,2 Md$ (mai 2026) avec intégration dans SAP Joule Studio. Tour précédent : Series C de 180 M$ à 2,5 Md$ [oct. 2025]. Zapier serait à environ 420 M$ d'ARR au T1 2026 (estimation de blog) — [Sacra](https://sacra.com/c/n8n/) ; [ValueAddVC](https://valueaddvc.com/blog/n8n-valuation-2026-5-2b-40m-arr-and-how-it-compares-to-zapier-and-make)
- 11x : TechCrunch rapporte des clients revendiqués à tort et un churn élevé [mars 2025] — [TechCrunch](https://techcrunch.com/2025/03/24/a16z-and-benchmark-backed-11x-has-been-claiming-customers-it-doesnt-have)
- Artisan : Series A de 25 M$ [avr. 2025], pas de Series B annoncée en août 2026. Un cofondateur reconnaît que les SDR IA de première génération ont un faible taux de réponse et un churn élevé. Banni de LinkedIn environ deux semaines vers déc. 2025 (source concurrente) — [TechCrunch](https://techcrunch.com/2025/04/09/artisan-the-stop-hiring-humans-ai-agent-startup-raises-25m-and-is-still-hiring-humans) ; [MarketBetter](https://www.marketbetter.ai/blog/artisan-ai-review-2026/) ; [11x guide (concurrent)](https://www.11x.ai/guides/artisan-review)
- Lindy : financement total contradictoire selon les sources (33 M$ vs 50-53 M$), avec une Series A de 29 M$ en 2024 menée par Spark Capital — [Automation Atlas](https://automationatlas.io/tools/lindy/) ; [Sacra](https://sacra.com/c/lindy/)

### Inferences
- L'IA juridique se concentre en duopole (Harvey/Legora) sur les cabinets et directions juridiques des grands comptes. En France, Doctrine passe chez LexisNexis. Aucun ne cible le secrétariat juridique d'un dirigeant de PME multi-sociétés (AG, approbation des comptes, registres, formalités) : la menace est faible à court terme, et ce sont plutôt de futurs partenaires ou fournisseurs de sources.
- Le marketing « AI employee / stop hiring humans » a déçu (11x, Artisan). Oxerion gagne à se positionner « équipe qui prépare, vous validez », plus crédible que « remplace vos salariés ».

### Gaps
- Relevance AI, Spellbook (aucun tour 2026 confirmé), outils de corporate secretariat (ex. legalstart, Captain Contrat, Diligent) : non couverts ici.
- L'ARR de Fyxer n'est pas confirmé par l'entreprise.

## Q5. Que peut défendre un produit vertical face aux grandes plateformes ?

### Takeaway
Les plateformes gagnent sur la surface (Gmail, Drive, Office) et sur la commodité des agents. Un vertical comme Oxerion ne se défend que par ce qu'elles ne feront pas pour un dirigeant français multi-sociétés : modèle de données métier par entité, référentiels FR (fiscal, social, juridique, comptable), automatisation de bout en bout sans prompt (y compris la récupération proactive des relevés et documents), piste d'audit et validation, et résultat garanti plutôt qu'outil.

### Cited Findings
- Même Microsoft garde l'humain dans la boucle pour la finance (le Payables Agent prépare la facture pour approbation) et lie ses agents à son ERP en ligne — [Microsoft Learn](https://learn.microsoft.com/en-us/dynamics365/business-central/ai-in-bc)
- Les quotas et crédits limitent l'automatisation « à chaque mail » chez les généralistes (ChatGPT environ 40 runs par mois selon un tiers ; crédits Notion avec pause automatique) — [usecarly](https://www.usecarly.com/blog/chatgpt-business/) ; [Notion](https://www.notion.com/fr/help/custom-agent-pricing)
- Fiabilité des IA juridiques généralistes contestée, par exemple l'erreur de Doctrine sur la CEDH, d'où le besoin de vérification sourcée — [hackceleration](https://hackceleration.com/fr/labs/meilleur/ia-juridique) ; [legalvision](https://www.legalvision.fr/cabinet-formalites-juridiques/tribune-juridique/ia-juridique-2026-former-juniors/)
- Selon l'investisseur de Fyxer, le « contexte » accumulé sur l'utilisateur est le moat — [Madrona](https://www.madrona.com/context-is-the-moat-why-fyxer-wins-where-others-dont/)
- DIY (Zapier, Make, n8n) : puissant et peu coûteux, mais il faut construire et maintenir ses workflows ; une agence témoigne de 40 déploiements — [DEV Community](https://dev.to/jahanzaibai/zapier-agents-vs-n8n-for-ai-automation-what-40-deployments-taught-me-about-the-real-choice-n32)

### Inferences
- **Ce qui se fera copier (ne pas en faire le cœur du pitch)** : tri des mails, labels, brouillons dans votre voix, résumé quotidien, recherche dans Drive. Gemini AI Inbox et l'agent Gemini vont banaliser ces fonctions dans Gmail en 2026-2027.
- **Ce qui est défendable** :
  1. **Graphe multi-entités** : chaque mail, document, chiffre et échéance est rattaché à la bonne société (SIREN, exercice, régime TVA). Aucun généraliste ne le modélise.
  2. **Référentiels et calendrier FR pré-câblés** : TVA, IS, CFE, DSN, AG d'approbation dans les 6 mois, dépôt des comptes, etc. Les échéances sont générées sans que l'utilisateur les saisisse.
  3. **Automatisation proactive sans prompt** : récupération des relevés bancaires (API bancaires DSP2), des documents fiscaux et des factures, pour ne pas attendre que l'utilisateur dépose quoi que ce soit. Les généralistes restent réactifs (prompt ou déclencheur configuré par l'utilisateur).
  4. **Rapprochement et piste d'audit** : chaque chiffre extrait garde un lien vers sa source, et l'approbation est tracée. C'est indispensable pour la confiance et face à l'expert-comptable.
  5. **Spécialistes orchestrés** (routage vers fiscal, juridique, finance) avec une mémoire métier qui s'accumule : c'est le « contexte » au sens de Madrona.
  6. **Une seule vue claire** (cockpit dirigeant) plutôt que des agents éparpillés dans plusieurs outils.
  7. **Souveraineté et RGPD** : hébergement UE, argument face aux acteurs américains (non sourcé ici, à vérifier).
- **Risques** :
  - Google sort un « Gemini for small business finance » ou des minis métier : à surveiller ;
  - les généralistes deviennent assez bons via les MCP et les compétences d'agents ;
  - responsabilité : Oxerion ne doit pas se présenter comme expert-comptable ou avocat (exercice réglementé en France). Point juridique à valider, non sourcé ici.
- **Positionnement recommandé** : construire sur Gemini, Claude et les autres plutôt que contre eux. Le vrai concurrent du dirigeant est le « bricolage » ChatGPT/Gemini plus son expert-comptable ; la promesse est « rien ne se perd, tout est à jour, vous validez en un clic ».

### Gaps
- Pas de donnée sur l'adoption réelle de Copilot ou Gemini dans les TPE/PME françaises.
- Pas de vérification juridique sur l'exercice illégal de l'expertise comptable ou du droit par une IA en France.
- Pas de concurrent vertical « back-office IA multi-sociétés FR » identifié dans ce lot (hors périmètre ; à croiser avec les autres notes).
