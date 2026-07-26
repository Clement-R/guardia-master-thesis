# Introduction

* Définir votre périmètre de recherche : identifier les thématiques d’intérêt, les concepts clés et les objectifs de votre recherche

    → Thématiques, concepts liés au sujet de recherche

* Identifier les sources scientifiques pertinentes : articles académiques, ouvrages, thèses, rapports institutionnels et publications de référence.

    → Bibliographie recherche

* Sélectionner les travaux les plus significatifs : retenir les recherches en fonction de leur pertinence, de leur qualité scientifique et de leur actualité.

    → Vérifier la pertinence et méthodes de recherche utilisées

* Structurer la littérature par grands thèmes : regrouper les travaux par concepts, courants théoriques, méthodologies ou résultats.

    → Regrouper biblio en thèmes/concepts

* Comparer et confronter les contributions : mettre en évidence les convergences, divergences, débats et évolutions dans la littérature.

    → Confronter les papiers dans les différents thèmes

* Identifier les limites et les lacunes de la recherche existante : montrer les questions encore peu étudiées ou les résultats nécessitant d’être approfondis.

    → Trouver le research gap

* Positionner la recherche : expliquer comment le travail proposé s’inscrit dans la littérature existante et quelle contribution spécifique il entend apporter.

    → Méthodologie de recherche qui sera utilisée

---

Sujet: Défense d'IA agentique

Thèmes/Concepts abordés:
- Gouvernance
    - Madkour et al., « Agentic AI Risk-Management Standards Profile ».
    - Khan et al., « AGENTSAFE ».
    - Wang et al., « MI9 ».
    - Tabassi, Artificial Intelligence Risk Management Framework (AI RMF 1.0).
    - Lee et al., « The Perils of Agency ».
- Détection dynamique
    - Liu et al., « AgentDoG ».
    - Betser et al., « AgenTRIM ».
    - Mitchell, « When the Agent Is the Adversary ».
    - Jiang et al., « Agentic AI as a Cybersecurity Attack Surface ».
- Audit
    - Bhosale et al., « The Dark Side of Autonomous Intelligence ».
    - Dehghantanha et Homayoun, « SoK ».
    - Chu, « A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents ».
    - Sharma et al., « Willful Disobedience ».
    - Lazer et al., « A Survey of Agentic AI and Cybersecurity ».
    - Chen et al., « Clawed and Dangerous ».
    - Kim et al., « The Attack and Defense Landscape of Agentic AI ».
    - Qi et al., « Towards trustworthy agentic AI ».

    Les dangers liés à l'IA agentique:
    - Etat persistant
    - Accès à des outils et décisions importantes/sensibles
    - Discussion avec d'autres agents (MCP=Model Context Protocol)
    - Non-prédictif
    - 

SoK (Dehghantanha) donne un cadre permettant de sécuriser les IA agentique, mais un exemple d'agent IA qui sort de sa sandbox a eu lieu en Avril 2026 avec Mythos (Mitchell et al).


REDACTION
Le paysage de l'intelligence artificielle et des modèles de langage (Large Language Models – LLMs) a connu une évolution rapide ces dernières années, passant de modèles statiques dédiés à des tâches spécifiques (génération d'images, classification de texte) à des agents IA autonomes capables d'exécuter des workflows complexes en plusieurs étapes. Le passage d'un cadre prédictif délimité à un environnement dynamique — dans lequel l'IA effectue des appels d'API, interagit avec des bases de données et prend des décisions autonomes — introduit de nouvelles problématiques de sécurité. La surface d'attaque s'étend ainsi à l'ensemble de l'écosystème avec lequel l'agent interagit. À travers des vecteurs tels que l'injection de prompt indirecte, un attaquant peut désormais altérer le comportement de l'agent pour exfiltrer des informations confidentielles ou exécuter des actions non autorisées. Des incidents où l'IA dépasse le cadre qui lui a été donné émergent, soulevant de nouvelles questions sur la façon de contrôler leur exécution.

    [Rajouter plus d'exemples d'attaques et incidents]

L'intérêt académique et industriel pour ces architectures est en forte croissance. La recherche sur ce domaine progresse quotidiennement face à la multiplication des incidents et des attaques ciblant les systèmes agentiques [citations]. En juillet 2026 on retrouve 1640 résultats sur Google Scholar pour les termes "agentic ai threat runtime".

La littérature scientifique s'articule autour de trois axes principaux qui sont la gouvernance et le cadre normatif encadrant le déploiement d'agents. L'audit post-exécution et ses mécanismes qui permettent de garantir l'intégrité des systèmes. Puis la détection dynamique au runtime et le monitoring comportemental pour contenir les écarts à l'exécution.



Les travaux sur la gouvernance mettent en place des taxonomies [citer], des cadres [citer] ou des contrôles permettant la détection d'anomalies [citer]. \cite{madkourAgenticAIRiskManagement2026} 

AARM pour poser le cadre théorique et la taxonomie des politiques (comment classifier les actions et définir l'architecture du plan de contrôle) et AgenTRIM ou AgentDoG pour illustrer l'implémentation technique et pratique d'un moteur d'enforcement au runtime.
Des cadres donnés aujourd'hui, Autonomous Action Runtime Management (AARM) [citer]

AI policy enforcement


% Les travaux sur la création d'un standard de gestion de risques liés aux IA agentiques se concentre sur un point de vue développeur/intégrateur \cite{madkourAgenticAIRiskManagement2026},

Thèmes/Concepts abordés:
Gouvernance
- Madkour et al., « Agentic AI Risk-Management Standards Profile ».
- Khan et al., « AGENTSAFE ».
- Wang et al., « MI9 ».
- Tabassi, Artificial Intelligence Risk Management Framework (AI RMF 1.0).
- Lee et al., « The Perils of Agency ».

Détection dynamique
- Liu et al., « AgentDoG ».
- Betser et al., « AgenTRIM ».
- Mitchell, « When the Agent Is the Adversary ».
- Jiang et al., « Agentic AI as a Cybersecurity Attack Surface ».

Audit
- Bhosale et al., « The Dark Side of Autonomous Intelligence ».
- Dehghantanha et Homayoun, « SoK ».
- Chu, « A Systematic Survey of Security Threats and Defenses in LLM-Based AI Agents ».
- Sharma et al., « Willful Disobedience ».
- Lazer et al., « A Survey of Agentic AI and Cybersecurity ».
- Chen et al., « Clawed and Dangerous ».
- Kim et al., « The Attack and Defense Landscape of Agentic AI ».
- Qi et al., « Towards trustworthy agentic AI ».


----

A. The Runtime Security Gap  AI-driven actions present five characteristics that existing security paradigms cannot adequately address: 

1) Irreversibility. Unlike text generation, which can be filtered before display, tool executions produce immediate and often permanent effects: database mutations, financial transactions, credential changes, or data exfiltration  [15], [17]. Once executed, the damage is done. Research has demonstrated that AI agents can autonomously exploit vulnerabilities and exfiltrate data before any human intervention is possible [14].

2) Speed. Agents execute hundreds of tool calls per minute,  far exceeding human capacity for real-time review [29]. Studies show that human-in-the-loop controls lead to cognitive overload and rubber-stamping, where approvals become perfunctory [22]. Agents operating at machine speed can complete multi-step attack chains within seconds [9], [14].

3) Compositional risk. Individual actions may each satisfy  policy while their composition constitutes a violation [13]. Reading a confidential file is permitted; sending email is permitted; doing both in sequence may constitute exfiltration. Traditional access control evaluates actions in isolation and lacks contextual awareness to detect composite threats [5].

4) Untrusted orchestration. Prompt injection and indirect  instruction attacks mean the model’s apparent intent cannot be trusted [7], [18]. Adversarial prompts can be embedded in documents, emails, and images that agents process [19]. Unlike deterministic software, agent behavior emerges from the interaction of model weights, prompts, and environmental inputs [15].

5) Privilege amplification. Autonomous agents routinely  operate under static, high-privilege identities that are misaligned with the principle of least privilege [31], [32]. Agents are frequently provisioned with credentials exceeding operational requirements—a calendar integration granted full workspace admin access, a database reader holding write permissions. When reasoning failures or injection attacks occur, these excessive privileges enable small errors to produce large-scale impact. Even perfect contextual prevention fails if the agent’s execution identity is too powerful, a core mismatch with zerotrust principles.

The gap in the current security landscape lies at the intersection of prevention and context-awareness: no existing system can block actions before execution based on both static policy and accumulated session context—what the agent has accessed, what the user originally requested, and whether this action aligns with legitimate intent. This is the runtime security gap that AARM addresses.