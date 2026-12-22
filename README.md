# Zakaria Khchiche

### Tech Lead Data & IA · Agents IA · Data Engineering

J'aide les grands comptes à transformer leurs cas d'usage IA en solutions **en production** : fiables, sécurisées et aux coûts maîtrisés.

[![Carte des compétences](assets/carte-competences-zakaria-khchiche.png)](assets/carte-competences-zakaria-khchiche.png)

📄 [Télécharger le carrousel (PDF, 6 slides)](assets/carrousel-linkedin-zakaria-khchiche.pdf)

## Ce que je fais

- **Agents IA & IA générative** : conception d'agents et d'assistants conversationnels (Azure AI Foundry, Azure OpenAI, Copilot Studio, Mistral AI), orchestration d'agents, intégration au SI (SharePoint, Dataverse, API métiers)
- **Socle IA** : AI Gateway, routage multi-LLM (coût, latence, sensibilité des données), observabilité, évaluation, maîtrise des coûts
- **Data Engineering** : pipelines Databricks, Spark, Airflow, Prefect, Lakehouse Delta, gouvernance Unity Catalog, Denodo
- **Cloud & DevOps** : Azure, AWS, Docker, Kubernetes, CI/CD
- **Automatisation & BI** : Power Platform, Power Automate, Power BI

## Livre

📘 **[Agents Copilot en production](https://github.com/Zakariakhchiche/agents-copilot-en-production)** : la stratégie Microsoft pour des agents IA fiables, gouvernés et sobres en coûts (PDF gratuit, 100 pages, octobre 2026). Cadrage et business case, conception, connaissances, évaluation, sécurité et AI Act, coût en crédits Copilot, un premier agent en 90 jours. [Page du livre](https://zakariakhchiche.github.io/livre/)

## Formations

Formateur IA avec **Spar-x** (organisme certifié Qualiopi, formations finançables par votre OPCO), en sessions de 20 personnes maximum :

- [Formation Copilot Studio : créer des agents IA en production](https://zakariakhchiche.github.io/formation-copilot-studio/)
- [Formation IA générative en entreprise](https://zakariakhchiche.github.io/formation-ia-generative/)
- [Kit AI Act article 4 gratuit](https://zakariakhchiche.github.io/kit-ai-act/) : diagnostic en 10 questions et registre des formations IA
Vidéos et podcast « Agents IA en production » : [youtube.com/@zakariakhchiche](https://www.youtube.com/@zakariakhchiche)


## Références

SUEZ · TotalEnergies · Groupe SNCF · La Banque Postale · Les Mousquetaires (Stime) · Volvo Group · SAUR

## Contributions open source

**Microsoft Agent Framework** ([dépôt](https://github.com/microsoft/agent-framework) ; correctifs détaillés dans les articles ci-dessous) : contributeur au framework d'agents officiel de Microsoft. Le connecteur TypeSafe (Jev) ignorait les variables de proxy (`HTTPS_PROXY`, `NO_PROXY`…) et ne pouvait pas joindre l'API derrière un proxy d'entreprise : correctif et tests sur l'en-tête réellement envoyé → PR #8984 ✅ fusionnée par l'équipe Microsoft le 6 octobre 2026

Deuxième correctif : en mode non streamé, les agents Azure AI Foundry perdaient la demande de consentement OAuth des outils (l'utilisateur ne recevait jamais le lien d'autorisation) → PR #8976 ✅ fusionnée par l'équipe Microsoft le 13 octobre 2026

Troisième correctif : le client Anthropic ignorait `allow_multiple_tool_calls=False` quand `tool_choice` n'était pas défini (appels d'outils en parallèle non désactivés) → PR #8980 ✅ fusionnée par l'équipe Microsoft le 23 octobre 2026

Quatrième correctif : le client Anthropic perdait les citations en streaming (`citations_delta` ignorées) → PR #9898 ✅ fusionnée par l'équipe Microsoft le 2 novembre 2026 (remplace la PR #8978).

Aussi : filtres null/présence Qdrant sur Qdrant 1.19 → PR #8982 🔍 en revue

Jev 1.14 : prise en charge des images et des questions `Box` (localisation d'un élément dans une image) dans le connecteur TypeSafe → PR #9411 proposée, en attente de revue

Article : [Microsoft Agent Framework derrière un proxy d'entreprise : le transport HTTP qui ignorait HTTPS_PROXY](https://medium.com/@ZKHCHICHE/microsoft-agent-framework-derri%C3%A8re-un-proxy-dentreprise-le-transport-http-qui-ignorait-41d6de99876b) (FR) · [Microsoft Agent Framework behind a corporate proxy: the HTTP transport that ignored HTTPS_PROXY](https://dev.to/zakaria_khchiche_490919ed/microsoft-agent-framework-behind-a-corporate-proxy-the-http-transport-that-ignored-httpsproxy-2od4) (EN)

**OGX (ex-Llama Stack, Meta)** : audit du framework et correction de 3 bugs silencieux en production. Les deux correctifs ont été **fusionnés par les mainteneurs** le 1er octobre 2026.

- Recherche hybride Elasticsearch : paramètre RRF ignoré → [PR #6697](https://github.com/ogx-ai/ogx/pull/6697) ✅ fusionnée
- RAG pgvector : filtres IN / NOT IN inopérants sur booléens et nombres → [PR #6698](https://github.com/ogx-ai/ogx/pull/6698) ✅ fusionnée
- API Responses : tokens en cache et de raisonnement sous-comptés → [issue #6699](https://github.com/ogx-ai/ogx/issues/6699) ✅ résolue
- RAG Weaviate : réindexer un document créait des doublons au lieu de remplacer l'ancienne version → [PR #6705](https://github.com/ogx-ai/ogx/pull/6705) ✅ fusionnée

Article : [3 bugs silencieux dans un framework d'agents IA open source](https://medium.com/@ZKHCHICHE/3-bugs-silencieux-dans-un-framework-dagents-ia-open-source-10a86cd31dff) (FR) · [Three silent bugs in an open-source AI agent framework](https://dev.to/zakaria_khchiche_490919ed/three-silent-bugs-in-an-open-source-ai-agent-framework-igd) (EN)

**Thales · Fred** (plateforme open source d'agents IA de Thales) : audit des chemins de recherche RAG et d'ingestion, 4 bugs signalés ; 3 corrigés par les mainteneurs de Thales à partir des signalements :

- pgvector : un filtre de métadonnées multi-valeurs n'appliquait que la première valeur → [issue #3002](https://github.com/ThalesGroup/fred/issues/3002) ✅ corrigée ([PR #3008](https://github.com/ThalesGroup/fred/pull/3008), 8 octobre 2026)
- API compatible OpenAI `/v1/chat/completions` : réponse finale perdue quand elle n'était pas streamée → [issue #3003](https://github.com/ThalesGroup/fred/issues/3003) ✅ corrigée ([PR #3074](https://github.com/ThalesGroup/fred/pull/3074), 13 octobre 2026)
- Ingestion texte : fichiers cp1252 en échec et accents supprimés → [issue #3004](https://github.com/ThalesGroup/fred/issues/3004) ✅ corrigée ([PR #3075](https://github.com/ThalesGroup/fred/pull/3075), 13 octobre 2026)
- Chroma : recherche limitée à une bibliothèque sans résultats → [issue #3001](https://github.com/ThalesGroup/fred/issues/3001) ouverte

**Microsoft Copilot Studio × Jev (TypeSafe)** : agents Copilot Studio qui répondent sur un grand corpus documentaire uniquement quand un passage le justifie, et qui s'abstiennent sinon. Serveur MCP + connecteur Power Platform → [copilot-studio-jev](https://github.com/Zakariakhchiche/copilot-studio-jev) · exemple proposé au dépôt officiel Microsoft : [CopilotStudioSamples PR #539](https://github.com/microsoft/CopilotStudioSamples/pull/539) (proposé, en attente de revue) · correctif du même dépôt : génération d'un hôte valide pour les environnements par défaut dans l'exemple `pcf-canvas-app` → [PR #563](https://github.com/microsoft/CopilotStudioSamples/pull/563) ⏳ en attente de revue

**Copilot Studio : choisir les 15 extraits que l'agent lit** : recherche personnalisée via `OnKnowledgeRequested`, Azure AI Search filtré sur les droits d'accès, Jev qui ne garde que les passages qui répondent vraiment, et banc d'évaluation (recherche seule, classement sémantique natif, Jev) → [copilot-studio-knowledge-rerank](https://github.com/Zakariakhchiche/copilot-studio-knowledge-rerank)

**Mistral AI** : audit de [mistral-common](https://github.com/mistralai/mistral-common) et du SDK Python [`mistralai`](https://github.com/mistralai/client-python), bugs silencieux reproduits, corrigés et testés, **5 correctifs fusionnés** dans mistral-common :

- `create_tool_call` : paramètres optionnels `Annotated[..., Field(...)] = défaut` rendus obligatoires → [issue #632](https://github.com/mistralai/client-python/issues/632) ✅ corrigée par Mistral AI dans la version 3.8.0 du SDK
- Sorties structurées strictes : les champs `dict[str, T]` ne peuvent plus contenir aucune clé → [issue #633](https://github.com/mistralai/client-python/issues/633) ✅ corrigée par Mistral AI dans la version 3.8.0 du SDK
- Tokenizers hors ligne : `cache_dir` ignoré quand le Hub est injoignable → [PR #349](https://github.com/mistralai/mistral-common/pull/349) ✅ fusionnée par les mainteneurs de Mistral AI
- Définitions d'outils OpenAI avec `"strict": null` (format par défaut du SDK OpenAI) rejetées par `Function.from_openai` → [PR #396](https://github.com/mistralai/mistral-common/pull/396) ✅ fusionnée par les mainteneurs de Mistral AI le 21 octobre 2026
- `Tekkenizer.id_to_byte_piece` : anciennes politiques de jetons spéciaux en entier rejetées → [issue #395](https://github.com/mistralai/mistral-common/issues/395) ✅ corrigée par les mainteneurs de Mistral AI à partir du signalement ([PR #402](https://github.com/mistralai/mistral-common/pull/402), 21 octobre 2026)
- Images en data URL dans `ImageChunk` : signalé ([PR #397](https://github.com/mistralai/mistral-common/pull/397)) ✅ corrigé par les mainteneurs de Mistral AI ([PR #405](https://github.com/mistralai/mistral-common/pull/405), 26 octobre 2026)
- `ChatCompletionRequest.from_openai` : `tool_choice` ou `response_format` à `null` (format OpenAI) rejetés → [PR #458](https://github.com/mistralai/mistral-common/pull/458) ✅ fusionnée par les mainteneurs de Mistral AI le 17 novembre 2026
- Application expérimentale : erreur 500 au lieu de 400 sur une requête invalide → [PR #457](https://github.com/mistralai/mistral-common/pull/457) ✅ fusionnée par les mainteneurs de Mistral AI le 22 décembre 2026
- Gabarits de chat v15 : résultat d'outil sans contenu refusé alors que le tokenizer l'accepte → [PR #609](https://github.com/mistralai/mistral-common/pull/609) ✅ fusionnée par les mainteneurs de Mistral AI le 22 décembre 2026
- Schéma JSON vide `{}` traité comme une absence de schéma (la grammaire acceptait n'importe quel texte) → [PR #604](https://github.com/mistralai/mistral-common/pull/604) ✅ fusionnée le 21 décembre 2026 ; le mainteneur de Mistral AI a repris ma [PR #351](https://github.com/mistralai/mistral-common/pull/351) et m'a crédité comme co-auteur
- Cookbook officiel Mistral : notebook de vérification préalable des requêtes au format OpenAI avec mistral-common → [PR #480](https://github.com/mistralai/cookbook/pull/480) ⏳ en attente de revue

Article : [3 bugs silencieux dans les bibliothèques Python de Mistral AI](https://medium.com/@ZKHCHICHE/3-bugs-silencieux-dans-les-biblioth%C3%A8ques-python-de-mistral-ai-72d061df6aa7) (FR) · [Three silent bugs in Mistral AI's Python libraries](https://dev.to/zakaria_khchiche_490919ed/three-silent-bugs-in-mistral-ais-python-libraries-1gf) (EN)

**Nace.AI · Drex** (modèles de décision open source) : le score de confiance des questions `score` n'était pas calculé de la même façon selon le runtime de Drex Max (0,48 ou 0,83 pour les mêmes probabilités), et une échelle à un seul niveau provoquait une division par zéro → [issue #16](https://github.com/nace-ai/drex-decision-models/issues/16) · [PR #17](https://github.com/nace-ai/drex-decision-models/pull/17) proposée, en attente de revue

**Microsoft HVE Core** (Hypervelocity Engineering, le cadre de Microsoft pour le développement assisté par l'IA dans GitHub Copilot) : 2 correctifs proposés, en attente de revue.

- Skill GitLab : la commande `pipeline-jobs` ne listait que les 20 premiers jobs d'un pipeline, un job en échec plus loin n'apparaissait pas → [PR #3702](https://github.com/microsoft/hve-core/pull/3702) ⏳ en attente de revue
- Feuille de route : la section « Current State » décrivait encore la v1.1.0 (projet en 3.2.2) → [PR #3701](https://github.com/microsoft/hve-core/pull/3701) ⏳ en attente de revue

Article : [Qu'est-ce que le Hypervelocity Engineering de Microsoft ?](https://medium.com/@ZKHCHICHE/quest-ce-que-le-hypervelocity-engineering-de-microsoft-32035b3478bd) (FR) · [What is Microsoft's Hypervelocity Engineering (HVE)?](https://dev.to/zakaria_khchiche_490919ed/what-is-microsofts-hypervelocity-engineering-hve-a-reading-of-the-repository-not-the-hype-2baa) (EN)

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?logo=microsoftazure&logoColor=white)
![OpenAI](https://img.shields.io/badge/Azure_OpenAI-412991?logo=openai&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black)
![Mistral AI](https://img.shields.io/badge/Mistral_AI-FA520F?logo=mistralai&logoColor=white)

## Me contacter

Disponible pour des missions de Tech Lead IA/Data, de conception d'agents IA et d'industrialisation de POC d'IA générative (Paris ou hybride).
 · [YouTube](https://www.youtube.com/@zakariakhchiche)
[Mon profil Malt](https://www.malt.fr/profile/zakariakhchiche) · [LinkedIn](https://www.linkedin.com/in/zakariakhchiche) · [Medium](https://medium.com/@ZKHCHICHE)

proofseen-verification=d96e7a1370a2bb39f71a79b491795bb0
