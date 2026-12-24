# Design produit et UX pour le SaaS B2B et l'IA agentique (2025-2026) : catalogue de patterns, exemples et clichés à éviter

> Méthode : environ 25 recherches web, menées le 24/12/2026. Les sites linear.app, nngroup.com et digital-strategy.ec.europa.eu étaient bloqués par le réseau de la session, donc impossibles à ouvrir. Les informations qui en viennent passent par les extraits de recherche, sans lecture de la page complète. Une bonne partie des sources sont des blogs d'agences ou de vendeurs : leur fiabilité est signalée au cas par cas. Le contexte produit : Oxerion, des agents IA qui tiennent le back-office d'un dirigeant français.

## 1. Patterns UX agentiques : montrer ce que l'IA a fait, pourquoi, sur quelles sources, avec quel niveau de confiance, et comment l'humain approuve ou annule

### Takeaway
Les produits de référence convergent vers un modèle à trois étages. (a) Une file d'exceptions : l'IA traite tout seule les cas sûrs et ne fait remonter que les cas incertains ou à fort enjeu. (b) Des cartes d'approbation qui portent la recommandation, la raison et le contexte, avec une action en un clic. (c) Un journal d'activité séparé, avec annulation possible par action. L'autonomie se règle par type d'action (le « curseur d'autonomie ») et pas d'un bloc. Le « To decide » d'Oxerion est donc la bonne idée de départ. Ce qui fera la différence, c'est la qualité de chaque carte (raison, source, confiance, conséquence, annulation) et la possibilité de régler l'autonomie au niveau de chaque règle.

### Cited Findings
**Ramp (finance, référence majeure)**
- Ramp affirme que chaque action d'un agent s'accompagne d'une justification traçable — [Ramp agents announcement](https://ramp.com/blog/ramp-agents-announcement)
- Agents AP (octobre 2025) : 90 000 recommandations d'approbation, acceptées à 90 %. Avant de recommander « approuver » ou « revue complémentaire », les agents résument l'historique du fournisseur et les termes du contrat — [Ramp AP announcement](https://ramp.com/blog/ramp-ap-agents-announcement)
- Ramp laisse au client un « autonomy slider » pour décider quelles transactions s'approuvent automatiquement et lesquelles passent en revue humaine (source secondaire : résumé ZenML d'un talk Ramp) — [ZenML](https://www.zenml.io/llmops-database/building-production-scale-ai-agents-for-financial-automation)
- D'après un résumé ZenML d'un cas Ramp, l'agent de politique de dépenses traiterait plus de 65 % des approbations, et l'explicabilité y est posée comme principe de conception. Je n'ai pas retrouvé ce chiffre chez Ramp — [ZenML](https://www.zenml.io/llmops-database/building-trustworthy-llm-agents-for-automated-expense-management)
- Selon un commentaire d'un talk Ramp, plus la capacité et l'autonomie augmentent, plus la traçabilité et l'explicabilité reculent. Ramp reconnaît cette tension — [Agent Cookbook](https://agent-cookbook.com/tutorial/agent-ramp-agent)
- Sur mobile, l'approbation se fait en un clic et l'écran montre le montant, le motif et une recommandation d'approbation — [Ramp mobile app](https://ramp.com/mobile-app)

**Linear : Agent Interaction Guidelines (AIG), 30 juillet 2025**
- Identification : un agent doit se signaler clairement comme agent, de sorte qu'on ne le prenne jamais pour un humain, même en survolant un fil chargé — [Linear AIG](https://linear.app/developers/aig)
- Les agents passent par les patterns d'interface déjà en place (vues, actions standard) plutôt que par une interface parallèle — [Linear AIG](https://linear.app/developers/aig)
- Retour immédiat mais discret quand on invoque un agent. L'état interne est visible (réfléchit, attend, exécute, terminé), et on peut inspecter le raisonnement, les appels d'outils et la logique de décision — [Linear AIG](https://linear.app/developers/aig)
- Délégation plutôt qu'assignation : une tâche s'assigne à un humain et se délègue à un agent, parce qu'« un agent ne peut pas être tenu responsable » — [Linear AIG](https://linear.app/developers/aig) ; annonce : [Linear sur X](https://x.com/linear/status/1950593089338323140) ; [Linear, Agent Interaction SDK](https://linear.app/now/our-approach-to-building-the-agent-interaction-sdk)

**Curseur d'autonomie (Karpathy, « Software 3.0 », YC AI Startup School 2025)**
- Les applications à « autonomie partielle » doivent offrir un curseur d'autonomie, réglé selon la complexité et le risque de la tâche. Exemple Cursor : Tab, puis Cmd+K, Cmd+L et Cmd+I (mode agent). Exemple Perplexity : Search, puis Research, puis Deep Research (résumés secondaires du talk) — [Latent Space](https://www.latent.space/p/s3) ; [Hugging Face blog](https://huggingface.co/blog/fdaudens/karpathy-software-3)
- L'autonomie doit rester partielle à cause de l'écart entre une démo qui marche et un produit fiable (métaphore de « l'armure d'Iron Man » : augmenter l'humain plutôt que le remplacer) — [Saanya Ojha](https://saanyaojha.substack.com/p/llms-mainframes-and-the-iron-man)

**Comptabilité IA : Digits et Rillet**
- Digits rapproche et approuve en continu, et ne montre que les transactions sous son seuil de confiance élevé, soit environ 5 % envoyés en revue. Ces chiffres sont rapportés par la presse et n'ont pas été vérifiés par une source primaire — [Financial Accountant](https://financialaccountant.co.uk/features/autonomous-ai-accounting-automation-ledger/)
- Une critique de Digits recommande une boîte dédiée aux éléments incertains, avec score de confiance et raison de la catégorisation, des corrections par lot et une correction en un clic qui réentraîne le modèle — [Beancount.io](https://beancount.io/blog/2025/08/05/digits-ai-accountant-balancing-brilliant-dashboards-with-the-need-for-human-trust)
- Rillet (blog vendeur) : quand une exception n'est pas résolue, on la met en file pour le comptable au lieu de bloquer toute la clôture, en gardant le contexte complet (ce que l'IA a tenté, pourquoi elle a échoué, sur quelles données) — [Rillet](https://www.rillet.com/blog/ai-exception-handling-revenue-recognition)
- D'après un comparatif tiers, la page sécurité de Rillet indique que rien n'est passé en écriture sans approbation et que chaque requête, proposition et approbation de l'IA est journalisée — [rfp.wiki](https://www.rfp.wiki/accounting-finance/rillet/digits-accounting)

**Superhuman (mail, comparable direct de l'agent mail d'Oxerion)**
- Février 2025 : Auto Labels (Marketing, Pitch, Social, News) alimentent les onglets du Split Inbox. Des labels personnalisés par prompt existent sur les offres Business et Enterprise — [TechCrunch](https://techcrunch.com/2025/02/19/superhuman-introduces-ai-powered-categorization-to-reduce-spammy-emails-in-your-inbox)
- Avril 2025 : Auto Reminders, Auto Drafts, Auto Archive. Les brouillons sont préparés mais pas envoyés, l'humain garde l'envoi — [AlternativeTo](https://alternativeto.net/news/2025/4/superhuman-s-new-update-brings-auto-reminders-auto-drafts-auto-labels-and-auto-archive) ; [Superhuman blog](https://blog.superhuman.com/the-next-superhuman-ai/)
- Un wiki tiers mentionne des « Auto Drafts 2.0 » (juillet 2026) qui s'appuient sur le contexte inbox, calendrier et web. Non vérifié — [Latent Space wiki](https://latent.space/wiki/superhuman-ddf4b158/)

**Granola : distinguer l'humain et l'IA par la typographie**
- « Tout ce qui vient de vous est en noir, tout le reste est en gris. » Un texte IA que l'utilisateur modifie passe en noir, signe qu'il en devient l'auteur — [Granola blog](https://granola.ai/blog/announcement) ; [Granola docs](https://www.granola.ai/docs/docs/101/afteryourmeeting/editing-your-enhanced-notes) ; [TechCrunch](https://techcrunch.com/2024/05/22/granola-debuts-an-ai-notepad-for-meetings)

**Patterns génériques (synthèses de praticiens, fiabilité moyenne)**
- Classer chaque action selon sa réversibilité et son impact. Une action irréversible ou à fort impact passe par une confirmation humaine. Une action réversible et à faible enjeu s'exécute seule, avec trace visible. Demander une approbation pour chaque micro-décision tue l'intérêt de l'agent — [Setproduct](https://www.setproduct.com/blog/ai-agent-ui-design-patterns) ; [aufaitux](https://www.aufaitux.com/blog/agentic-ai-design-patterns-enterprise-guide/)
- Une carte d'approbation présente l'action proposée, le contexte brut, le niveau de confiance et un bouton « Approuver » ou « Modifier » en un clic — [quickdev](https://quickdev.co.il/blog/agentic-ux-designing-for-ai-agents/)
- Garder l'activité de l'agent dans un panneau séparé du chat. Mélanger les deux rend impossible l'audit d'un workflow en plusieurs étapes — [zylos.ai](https://zylos.ai/research/2026-05-28-agentic-ux-frontend-design-patterns-ai-agents/)
- Gouvernance : journaliser ce que l'agent a proposé, ce que l'humain a approuvé, et quand. Autonomie progressive, avec des préférences d'approbation qui persistent — [Dataiku](https://www.dataiku.com/blog/human-in-the-loop-ai-agents) ; [agentic-patterns.com](https://www.agentic-patterns.com/patterns/human-in-loop-approval-framework/)

### Inferences
- Pour Oxerion, chaque carte « To decide » devrait répondre en une ligne à quatre questions : quoi, pourquoi (avec la source cliquable), combien c'est sûr, et que se passe-t-il si j'approuve (conséquence et réversibilité). Le standard Ramp, une recommandation résumée avec le contexte fournisseur, est la barre à atteindre.
- Le vrai facteur de différenciation n'est pas la file d'approbation, que tout le monde a, mais la boucle d'apprentissage. Exemple : « Vous avez approuvé 12 fois ce fournisseur : l'approuver automatiquement sous 500 € ? » C'est le curseur d'autonomie proposé au bon moment plutôt que caché dans les Settings. Cela rejoint directement l'objectif du dirigeant : un minimum d'intervention humaine.
- Les agents d'Oxerion (comptable, fiscaliste, mail) peuvent appliquer la règle de Linear : ils sont toujours identifiés comme agents, mais la responsabilité reste nommément humaine (le dirigeant ou l'expert-comptable).
- La règle noir/gris de Granola peut se transposer aux contenus que les agents produisent (brouillons de mail, notes) : un repère simple, sans icône ✨.

### Gaps
- Pas de documentation primaire sur l'interface de la file de revue de Digits ou de Rillet. Les détails viennent de tiers.
- Pas trouvé de source primaire sur l'interface d'Attio, Notion Agents, Harvey Vault ou Dia/Arc pour l'approbation et l'annulation. La seule revue tierce d'Attio décrit une IA qui travaille au niveau de la fiche, sans agents autonomes ([dench.com](https://www.dench.com/blog/attio-ai-features)), et elle est peut-être datée.
- Aucune donnée chiffrée sur l'usage réel de l'« undo » dans les produits agentiques.

## 2. Barre de commande, langage naturel, voix, notifications proactives, digests et « calm software »

### Takeaway
La tendance la plus nette en 2025-2026 va du chat vers le brief proactif fini. ChatGPT Pulse (septembre 2025) propose un petit nombre de cartes chaque matin plutôt qu'un fil sans fin. La « calm technology » revient comme cadre explicite. La barre de commande reste un attribut des outils pro, mais en complément de l'interface, pas en remplacement.

### Cited Findings
- ChatGPT Pulse (septembre 2025, mobile, d'abord réservé aux abonnés Pro) : chaque matin, environ 5 à 10 cartes (actualités, préparation de réunions, rappels, invitations à agir). Chaque carte se déplie ou se transforme en tâche ou en brouillon. Pouce haut ou bas par carte, réglage « curate » pour les éditions suivantes, cartes éphémères sauf si on les sauvegarde — [MarkTechPost](https://www.marktechpost.com/2025/09/25/openai-releases-chatgpt-pulse-proactive-personalized-daily-briefings-for-pro-users/) ; [Tom's Guide](https://www.tomsguide.com/ai/chatgpt-pulse-is-here-now-ai-starts-the-chat-and-curates-your-feed)
- Un nombre fini de cartes, à la place du défilement infini, réduit la fatigue décisionnelle (analyse tierce) — [TTMS](https://ttms.com/chatgpt-pulse-how-proactive-ai-briefings-accelerate-enterprise-digital-transformation/)
- Calm technology (Weiser et Brown en 1996, puis principes d'Amber Case) : la technologie doit exiger le moins d'attention possible. Le Calm Tech Institute a délivré ses premières certifications autour du CES 2025 (reMarkable Paper Pro, Mui Board) — [O'Reilly](https://oreilly.com/content/principles-calm-technology-we-are-not-bad-at-technology-technology-is-bad-at-us) ; [IEEE Spectrum](https://spectrum.ieee.org/calm-tech)
- iOS et Android regroupent les notifications non urgentes en résumés programmés. Apple Intelligence condense les notifications empilées en une phrase, avec des résultats encore mitigés — [Yahoo Tech / Android Police](https://tech.yahoo.com/ai/apple-intelligence/articles/calm-technology-replacing-notification-overload-131310963.html)
- La palette de commandes est citée comme un attribut récurrent des interfaces SaaS denses de 2026, avec les barres latérales et les tableaux — [AYDesign](https://www.aydesign.ai/blog/saas-ui-design-trends-2026)
- Harvey, pour le juridique, cherche à « dissoudre » le prompt et à fondre l'interface dans les workflows existants plutôt que d'imposer un chat (analyse tierce) — [note.com AIノデザイン](https://note.com/ai_no_design/n/naa045cf769f5?hl=en) ; [Harvey design blog](https://www.harvey.ai/blog/how-we-approach-design-at-harvey)

### Inferences
- Le « Today » d'Oxerion devrait être un brief fini, sur le modèle de Pulse. Exemple : « 3 décisions, 2 choses qui ont changé, 1 échéance », avec un état final explicite du type « Vous êtes à jour ». Un dirigeant doit pouvoir le « terminer » en 2 minutes.
- Notifications : une seule notification push immédiate pour l'urgent et l'irréversible (échéance fiscale à J-2, paiement suspect), et tout le reste regroupé dans le brief du matin ou du soir. Un réglage d'interruption par agent rendrait la promesse « calm » concrète.
- Langage naturel : une barre unique (⌘K sur desktop, micro sur mobile) qui répond à la fois aux questions (« trésorerie de la SCI fin du mois ? ») et aux ordres (« relance le client X »), plutôt qu'un onglet « Chat ». La voix est particulièrement pertinente sur mobile pour un dirigeant.

### Gaps
- Pas de source primaire trouvée sur les digests de Notion Agent, Granola ou Dia, ni sur l'adoption réelle de la voix dans le SaaS B2B.
- Pas de données d'usage publiques sur Pulse (rétention, taux d'ouverture).

## 3. Tableaux de bord : moins de KPI, résumés narratifs, « ce qui a changé », anomalies

### Takeaway
Le tableau de bord passif de KPI recule au profit de résumés narratifs (« ce qui a changé, pourquoi, où regarder ») et d'anomalies expliquées avec un niveau de confiance. Les sources sont surtout des vendeurs et des blogs. L'exemple le mieux documenté est Zendesk.

### Cited Findings
- Zendesk (monitoring temps réel, accès anticipé) : quand une anomalie est détectée, l'IA enquête automatiquement et produit une explication en langage clair. Elle compare la fenêtre anormale à une fenêtre normale, propose une cause probable avec une confiance « High / moderate / low », des actions recommandées et des détails à l'appui — [Zendesk](https://support.zendesk.com/hc/en-us/articles/11207377302170-Announcing-updates-to-the-AI-powered-insights-for-real-time-monitoring-EAP)
- Les résumés en langage naturel transforment un tableau de bord en un court récit : ce qui a changé, pourquoi, et quelles zones regarder — [Savyasachi](https://savyasachiinfotech.com/blogs/building-ai-powered-analytics-dashboards-data-to-decision)
- La thèse « Kill the dashboard » : l'IA proactive pousse l'information au lieu d'attendre qu'on la consulte (opinion de cabinet) — [Baytech](https://www.baytechconsulting.com/blog/kill-the-dashboard-proactive-ai)
- Digits est souvent cité pour ses tableaux de bord financiers « brillants », mais une critique souligne que la confiance humaine reste à construire (revue, explication) — [Beancount.io](https://beancount.io/blog/2025/08/05/digits-ai-accountant-balancing-brilliant-dashboards-with-the-need-for-human-trust)
- La « densité calme » (beaucoup d'information, traitement visuel retenu) est citée comme tendance pour les utilisateurs pro qui passent des heures dans l'outil — [AYDesign](https://www.aydesign.ai/blog/saas-ui-design-trends-2026)

### Inferences
- La fiche société d'Oxerion pourrait remplacer les « feux de santé » (vert, orange, rouge) par une phrase d'état vérifiable, par exemple « Trésorerie : 42 k€, -18 % vs mois dernier, à cause du paiement URSSAF du 15 [source] ». Un feu seul n'explique rien. Une phrase avec sa cause et sa source crée la confiance.
- Trois ou quatre chiffres par société au maximum (trésorerie, à encaisser, à payer, prochaine échéance), chacun avec son delta et un lien vers la pièce justificative.
- Le pattern Zendesk (anomalie, comparaison à la normale, cause probable, confiance, action) est directement transposable aux mouvements bancaires et aux factures.

### Gaps
- Pas de documentation trouvée sur une fonction « insights » de Mercury Bank, ni sur un récit de type « what changed » chez Attio. La recherche a renvoyé des homonymes.
- Pas d'étude NN/g récente lue sur les tableaux de bord narratifs (site bloqué).

## 4. Design de la confiance en finance et juridique : citations, explicabilité, erreurs, transparence au sens de l'AI Act

### Takeaway
La norme vient de Harvey et Perplexity : chaque affirmation est reliée au passage source précis, avec des marqueurs en ligne et un panneau de sources. Les cadres HAX (Microsoft) et PAIR (Google) restent la base pour gérer les erreurs et calibrer la confiance. Sur le plan réglementaire, l'article 50 de l'AI Act s'applique depuis le 2 août 2026 : il faut signaler qu'on interagit avec une IA, et un Code de pratique propose une étiquette et des icônes UE. Le Digital Omnibus a repoussé les obligations « haut risque », pas l'article 50.

### Cited Findings
**Citations et vérification**
- Harvey garde visibles les étapes de raisonnement et les citations pour que le relecteur vérifie. Chaque affirmation est reliée au passage qui la soutient, et la vérification couvre citations et références précises — [Harvey, Proof not just trust](https://www.harvey.ai/blog/how-harvey-is-building-reviews-and-verification) ; [Harvey design](https://www.harvey.ai/blog/how-we-approach-design-at-harvey)
- Mise en page de l'Assistant Harvey : marqueurs numérotés en ligne, nombre de sources, panneau latéral listant toutes les sources regroupées par origine, et trace de recherche — [Stanford Law AI Learning Hub](https://ailearninghub.law.stanford.edu/harvey-ai-at-sls/start-with-assistant/)
- Un clic sur une source surligne la section exacte du document (analyse tierce) — [note.com](https://note.com/ai_no_design/n/naa045cf769f5?hl=en)
- Perplexity procède par couches : pastilles en ligne, rangée de résumé des sources, aperçu au survol, puis panneau pour approfondir. Sur mobile, ces pastilles deviennent du bruit tactile — [aiuxplayground](https://aiuxplayground.com/teardowns/perplexity/citations/) ; [925studios](https://www.925studios.co/blog/perplexity-design-breakdown) ; [shapeof.ai](https://www.shapeof.ai/patterns/citations)
- Une citation ne garantit pas que l'affirmation est réellement soutenue par la source — [LLM Pulse](https://llmpulse.ai/blog/how-perplexity-works/)
- Étude d'utilisabilité (MDPI, octobre 2025) : l'absence de citations alimente la méfiance, et des références vérifiables améliorent la confiance — [MDPI Computers](https://www.mdpi.com/2073-431X/14/10/418)
- NN/g (septembre 2025) : on fait davantage confiance à une IA qui paraît compétente qu'à une IA qui paraît « sensible ». Les émotions simulées réduisent la confiance dans les tâches factuelles — [NN/g](https://www.nngroup.com/articles/smarts-emotion-trust-ai/)

**Cadres de référence**
- Microsoft HAX : 18 guidelines (CHI 2019), organisées en quatre moments : interaction initiale, pendant l'interaction, quand l'IA se trompe, dans la durée — [Microsoft HAX Toolkit](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/)
- Google PAIR Guidebook : chapitres Mental Models, Explainability + Trust, Feedback + Control, Errors + Graceful Failure (comparatif de 2020) — [arXiv 2010.11761](https://arxiv.org/pdf/2010.11761)

**EU AI Act : article 50**
- L'article 50 s'applique depuis le 2 août 2026 — [Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) (citée d'après les extraits de recherche ; page bloquée en lecture)
- Le Digital Omnibus (Règlement (UE) 2026/1744, en vigueur depuis le 27 juillet 2026) repousse l'Annexe III « haut risque » au 2 décembre 2027 et l'Annexe I au 2 août 2028. L'article 50 n'est pas décalé — [Usercentrics](https://usercentrics.com/knowledge-hub/eu-ai-act-high-risk-delay-article-50-transparency-consent/) ; [Gibson Dunn](https://www.gibsondunn.com/eu-ai-act-omnibus-agreement-postponed-high-risk-deadlines-and-other-key-changes/) ; [Jones Walker](https://www.joneswalker.com/en/insights/blogs/ai-law-blog/yes-august-2-still-matters-the-eu-approved-a-high-risk-ai-delay-but-most-trans.html)
- L'obligation de dire à l'utilisateur qu'il interagit avec une machine (art. 50(1)) n'a pas de période de grâce. Seul le marquage lisible par machine (art. 50(2)) bénéficie d'un délai jusqu'au 2 décembre 2026 pour les systèmes déjà sur le marché — [CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-article50-watermarking-deadline/) ; [Cookiebot](https://www.cookiebot.com/en/eu-ai-act-article-50-transparency-compliance/)
- Le Code de pratique sur la transparence des contenus générés par IA a été finalisé en juin 2026. Il est volontaire mais sert de référence probable pour les régulateurs. Il propose une étiquette UE standardisée, une taxonomie « entièrement généré par IA » / « assisté par IA », et trois icônes publiques conçues par l'AI Office pour les déployeurs — [Paul Weiss](https://www.paulweiss.com/insights/client-memos/eu-finalises-transparency-rules-for-ai-generated-content) ; [Orrick](https://www.orrick.com/en/Insights/2026/08/EU-AI-Act-Transparency-Obligations-for-AI-Generated-Content-Article-50) ; [Jones Day (projet, janvier 2026)](https://www.jonesday.com/en/insights/2026/01/european-commission-publishes-draft-code-of-practice-on-ai-labelling-and-transparency)
- Les sources divergent sur certaines dates (lignes directrices de la Commission datées du 20 juillet 2026 selon les uns, du 5 novembre 2026 selon les autres) — [artificialintelligenceact.eu](https://artificialintelligenceact.eu/transparency-rules-article-50/) ; [AI Narrative Observatory](https://observatory.cooperate.social/ai/explainers/ai-act-transparency-obligations)

### Inferences
- Oxerion devrait citer la source de chaque chiffre et de chaque recommandation : un clic ouvre la pièce (PDF de facture, ligne bancaire, mail) avec le passage surligné, comme chez Harvey. En finance, c'est probablement le marqueur de confiance qui compte le plus, et c'est conforme à l'esprit de l'AI Act.
- Pour l'article 50(1), il suffit d'un marquage d'agent clair et constant (nom et avatar d'agent, mention « Préparé par l'agent Comptable »). Cela suffit à se mettre en conformité sans recourir aux ✨. Les mails envoyés à des tiers au nom du client méritent une décision explicite (signature, mention) à valider juridiquement.
- Confiance : préférer des niveaux verbaux (« sûr », « à vérifier ») ou une phrase de doute (« le montant diffère de 3 € du devis ») aux pourcentages bruts, comme Zendesk avec High, moderate, low. La recommandation PAIR et HAX d'expliquer l'incertitude va dans le même sens.
- Erreurs : un bouton « Ce n'est pas correct » sur chaque action, qui annule et apprend (correction en un clic qui réentraîne, à la Digits), plus un message honnête quand l'agent est bloqué (« je n'ai pas accès au relevé Qonto depuis le 12 »).

### Gaps
- La portée exacte de l'exception de l'article 50(4) pour un texte soumis à « relecture humaine ou contrôle éditorial » n'a pas pu être vérifiée (texte du règlement et page de la Commission non accessibles).
- Les spécifications des icônes UE du Code de pratique (forme, placement) n'ont pas été lues.
- Le statut actuel du « Cite Check » de Harvey n'est pas confirmé.

## 5. Tendances visuelles 2025-2026 pour le B2B premium, et ce qui fait désormais « IA générique »

### Takeaway
Le premium 2026, c'est de la retenue : moins d'icônes, des bordures adoucies, des neutres chauds, un titrage serif sur une interface sans-serif, une densité bien structurée, et un mouvement qui sert à expliquer un état. Ce qui fait « IA générique » : dégradés violets, icône ✨, chat comme interface par défaut, interfaces interchangeables. Attention : un seul accent indigo sur fond clair est proche du cliché violet. Il faut une couleur ou une matière plus propre à la marque.

### Cited Findings
- Linear, « A calmer interface for a product in motion » (12 mars 2026) : moins d'icônes et des icônes plus petites, des bordures adoucies où la structure vient d'un contraste subtil plutôt que de séparateurs lourds. Avertissement : trop de chaleur rend l'interface « boueuse » — [Linear blog](https://linear.app/blog/behind-the-latest-design-refresh) (résumé de recherche ; page bloquée)
- Linear (2024) : génération des thèmes en LCH plutôt qu'en HSL, pour une luminosité perçue homogène et des élévations distinctes entre surfaces — [Linear, how we redesigned the UI](https://linear.app/blog/how-we-redesigned-the-linear-ui)
- Tendances 2026 citées par des agences : titres serif associés à une interface sans-serif (Inter, Geist, Söhne restent dominants), le serif migrant vers les surfaces produit (en-têtes, états vides). Neutres chauds (crème et encre) contre le gris froid « IA générique », avec Notion et Anthropic en exemple. Densité calme. Mouvement fonctionnel qui respecte « reduced motion ». Deux camps : sombre « techno-futuriste » avec néons, ou éditorial crème et serif — [AYDesign](https://www.aydesign.ai/blog/saas-ui-design-trends-2026) ; [Tubik](https://tubikstudio.com/blog/ui-design-trends-2026/) ; [Tenscope](https://www.tenscope.com/ui-ux-guide/saas-design-trends-2026-moving-from-complexity-to-confidence) ; [Locally Lost](https://locallylost.com/guides/human-centric-web-design-trends-2026/)
- NN/g : l'icône ✨ évoque « quelque chose d'un peu spécial », sans dire quoi. Elle n'est pas interprétée de façon fiable comme « IA » — [NN/g](https://www.nngroup.com/articles/ai-sparkles-icon-problem/) ; une conception devenue norme finit par devenir invisible — [Studio Output](https://www.studio-output.com/thought/when-did-ai-brands-become-just-a-sparkle/)
- Le violet dans l'IA comme cliché décoratif qui coûte de la crédibilité (opinion) — [Indie Hackers](https://www.indiehackers.com/post/the-ai-purple-problem-why-every-ai-brand-looks-the-same-6cb0aa2a02) ; contrepoint : le problème est l'uniformité, pas la teinte — [DEV](https://dev.to/jaainil/ai-purple-problem-make-your-ui-unmistakable-3ono)
- L'esthétique du « dégradé IA partout » est critiquée (Fast Company), tout comme le « design slop » d'interfaces interchangeables (Built In). En 2026, les créatifs en ont assez de ces tendances — [Fast Company](https://www.fastcompany.com/91545582/google-workspace-icons-redesign) ; [Built In](https://builtin.com/articles/ai-design-slop-era) ; [Creative Boom](https://www.creativeboom.com/insight/10-trends-creatives-are-so-over-in-2026/)
- Une étude empirique (arXiv 2026) qualifie les prototypes d'interface générés par IA d'« utilisables mais conventionnels » — [arXiv 2605.15124](https://arxiv.org/pdf/2605.15124)

### Inferences
- Clichés à éviter dans Oxerion : ✨ partout, dégradés violet-indigo, mascotte ou personnalité émotive (NN/g : on fait davantage confiance à l'IA qui paraît compétente), chat comme écran d'accueil, cartes « glassmorphism », compteurs animés de KPI.
- Pistes distinctives et crédibles pour un back-office français : une base éditoriale (titres serif sobres, chiffres tabulaires, fond chaud cassé), un accent non violet associé à la marque, et une couleur sémantique réservée aux seuls éléments qui demandent l'humain. Les agents se distinguent par une typographie ou une teinte (à la Granola), pas par des effets.
- Mouvement : uniquement pour montrer un agent qui travaille (état « en cours ») et la transition décision → fait (la carte approuvée rejoint le journal), ce qui rend le travail de l'IA visible sans bruit.

### Gaps
- Les tendances visuelles 2026 viennent surtout de blogs d'agences. Pas d'étude NN/g ou Figma Config lue directement (sites bloqués ou non trouvés).

## 6. Patterns mobile pour dirigeants

### Takeaway
Sur mobile, le dirigeant fait trois choses : approuver en un geste avec la recommandation sous les yeux, lire un brief, et poser une question. Ramp le documente pour l'approbation, Pulse pour le brief mobile d'abord. Les sources primaires sur le « swipe to approve » sont rares.

### Cited Findings
- Ramp mobile : approuver une demande, ajouter un justificatif, bloquer une carte. L'approbation en un clic affiche montant, motif et recommandation avant confirmation — [Ramp mobile app](https://ramp.com/mobile-app) ; les actions n'apparaissent que pour les demandes en attente de l'utilisateur — [Ramp support](https://support.ramp.com/hc/en-us/articles/5006739016211-Ramp-mobile-app)
- Pour les dirigeants, Ramp passe par des demandes pré-approuvées avec plafonds, une politique plutôt qu'une approbation à chaque dépense — [Ramp, cas Brigit](https://ramp.com/customers/brigit)
- ChatGPT Pulse a été lancé d'abord sur mobile, sous forme de cartes du matin — [MarkTechPost](https://www.marktechpost.com/2025/09/25/openai-releases-chatgpt-pulse-proactive-personalized-daily-briefings-for-pro-users/)
- Les citations en ligne deviennent du bruit tactile sur petit écran — [aiuxplayground](https://aiuxplayground.com/teardowns/perplexity/citations/)
- Moss (fintech européenne, étude de cas d'un designer) : approbations mobiles avec notifications temps réel et authentification forte pour les actions sensibles — [Contra / Moss](https://contra.com/p/WmgPeMPo-mobile-request-approvals-for-moss)

### Inferences
- Le mobile Oxerion devrait reposer sur trois écrans : Brief (fini), Décisions (cartes plein écran, approuver ou refuser au pouce, Face ID pour les paiements), et Demander (voix ou texte). Les sources s'ouvrent en feuille modale plutôt qu'en pastilles en ligne.
- Le pattern « politique plutôt qu'approbation » (Ramp et Brigit) est la version mobile du curseur d'autonomie : proposer depuis le mobile « toujours approuver ce type ».

### Gaps
- Pas de source primaire sur les actions de notification interactives (approuver depuis la notification) dans les fintech B2B.

## 7. Onboarding et time-to-value (premier moment « magique ») dans le SaaS IA

### Takeaway
Le consensus va vers une première valeur visible en quelques minutes, produite à partir des données de l'utilisateur, pas d'une configuration. Les chiffres attribués à Lenny ou Reforge circulent surtout via des blogs secondaires et ne sont pas vérifiés.

### Cited Findings
- Les meilleurs SaaS amènent l'utilisateur à la valeur en moins de 5 minutes. Un « aha » en moins de 5 minutes donnerait +40 % de rétention à 30 jours (attribué à Lenny et Reforge, non vérifié) — [Flowjam](https://www.flowjam.com/blog/saas-onboarding-best-practices-2025-guide-checklist)
- Activation moyenne de 34 % et médiane de 25 % selon une enquête de Lenny portant sur plus de 500 produits (cité de seconde main). D'autres chiffres (time-to-value moyen d'environ 1 jour et 12 heures, Userpilot 2025) ne concordent pas — [Shno](https://www.shno.co/marketing-statistics/saas-onboarding-statistics) ; [Techgreenhub](https://techgreenhub.com/saas-onboarding-metrics/)
- Un moment « magique » se termine toujours par l'utilisateur qui voit une sortie du système, pas par une configuration. Si l'IA produit un premier insight sur des données connectées en moins de 2 minutes, la complexité du produit devient invisible — [Prompts to Product](https://www.promptstoproduct.com/saas-onboarding-playbook) ; [ReadSignal](https://www.readsignal.io/article/onboarding-activation-sub-60-seconds)
- Laisser essayer l'IA avant même de créer un compte (B2B IA) — [AI Coder Squad](https://aicodersquad.com/en/blog/designing-b2b-ai-saas-that-sells/)

### Inferences
- Moment magique Oxerion : connecter la boîte mail et la banque (Open Banking, conformément à la consigne « zéro intervention humaine »), puis voir en moins de 3 minutes un premier brief réel. Exemple : « J'ai lu vos 90 derniers jours : 4 factures non payées (12 400 €), 1 échéance TVA le 19, 3 abonnements doublons. » C'est la démonstration de valeur, pas un tutoriel.
- Ne pas demander de configurer les agents au départ : les agents proposent leurs règles après observation (autonomie progressive).

### Gaps
- Aucune source primaire de Lenny's Newsletter lue. Les chiffres d'activation et de rétention restent à confirmer.
- Pas d'exemple documenté d'onboarding d'un concurrent direct (Pennylane, Digits, Rillet).
