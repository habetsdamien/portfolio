---
layout: default
title: CV complet
permalink: /cv/
---

<div class="cv-header">
  <a class="btn btn-primary" href="{{ '/' | relative_url }}">← Retour au portfolio</a>
  <button class="btn btn-ghost" type="button" onclick="window.print()">Imprimer / PDF</button>
</div>

<p class="eyebrow">CV complet</p>

<h2 class="first">Profil</h2>

Data & Cloud Platform Engineer senior avec **7 ans d'expérience** en ingénierie logicielle et data, dont **4 ans chez MP Data**. Spécialisé dans la conception, la mise en production et l'optimisation (fiabilité, coûts) de plateformes data et cloud, de l'architecture au run, je recherche un poste opérationnel et de référent technique axé sur l'industrialisation et la création de valeur.

**Recruteur et formateur interne auprès de 100 consultants**, j'interviens sur l'ensemble du cycle : cadrage, architecture, développement, industrialisation, supervision et transmission.

<div class="metrics">
  <article class="metric">
    <p class="metric-kicker">Airbus · FinOps</p>
    <span class="metric-value">1,1 <span class="metric-unit">M$</span></span>
    <span class="metric-label">économisés par an</span>
    <span class="metric-detail"><strong>Objectif :</strong> faire des économies sans ralentir les équipes.</span>
    <span class="metric-impact">Pour la direction et les équipes projet, qui repartent avec les bons réflexes FinOps.</span>
  </article>
  <article class="metric">
    <p class="metric-kicker">IB2 Bauxite · AVEVA PI System</p>
    <span class="metric-value">1 600 <span class="metric-unit">capteurs</span></span>
    <span class="metric-label">supervisés en temps réel</span>
    <span class="metric-detail"><strong>Objectif :</strong> suivre l'usine en direct, comme un tableau de bord géant.</span>
    <span class="metric-impact">Pour les ingénieurs procédés, le responsable de production et le comité de direction.</span>
  </article>
  <article class="metric">
    <p class="metric-kicker">France Télévisions · Media Cloud AI</p>
    <span class="metric-value">1 000 <span class="metric-unit">workflows IA/jour</span></span>
    <span class="metric-label">traités en production</span>
    <span class="metric-detail"><strong>Objectif :</strong> produire chaque jour les contenus dont les équipes ont besoin, sans temps mort.</span>
    <span class="metric-impact">Pour les journalistes et documentalistes, dont le sous-titrage des JO 2024.</span>
  </article>
  <article class="metric">
    <p class="metric-kicker">France Télévisions · JO 2024</p>
    <span class="metric-value">750 <span class="metric-unit">heures/mois</span></span>
    <span class="metric-label">de sous-titrage générées</span>
    <span class="metric-detail"><strong>Objectif :</strong> rendre chaque interview compréhensible par tous, en quelques minutes.</span>
    <span class="metric-impact">Pour les documentalistes et les journalistes, avec l'extrait vidéo accessible directement.</span>
  </article>
  <article class="metric">
    <p class="metric-kicker">France Télévisions · Perfect Memory</p>
    <span class="metric-value">1 <span class="metric-unit">pétaoctet</span></span>
    <span class="metric-label">de contenus TV traités</span>
    <span class="metric-detail"><strong>Objectif :</strong> garder des montagnes de vidéos et les retrouver facilement.</span>
    <span class="metric-impact">Pour les équipes éditoriales, avec une ingestion fiable à très grande échelle.</span>
  </article>
  <article class="metric">
    <p class="metric-kicker">Zydus · Lakehouse AWS</p>
    <span class="metric-value">5 <span class="metric-unit">sources/jour</span></span>
    <span class="metric-label">ingérées pour 200 $/mois d'infrastructure</span>
    <span class="metric-detail"><strong>Objectif :</strong> rassembler toutes les données de l'entreprise au même endroit, pour presque rien.</span>
    <span class="metric-impact">Pour les équipes métier, avec une facture cloud maîtrisée.</span>
  </article>
</div>

<h2>Compétences clés</h2>

<div class="skills">
  <div class="skill-card">
    <h3>Data engineering</h3>
    <p>Python, SQL, PySpark / Spark, Spark UI, Polars, ETL, streaming, Data Model, Star Schema, architecture médaillon, ingestion idempotente.</p>
  </div>
  <div class="skill-card">
    <h3>Cloud & infrastructure</h3>
    <p>AWS (Glue, Lambda, S3, EKS, EC2, CloudWatch), Azure (IoT Hub, Azure Data Explorer, Functions, Managed Grafana), Terraform, Kubernetes, Docker, Ansible, AWX, HashiCorp Vault, GPU T4.</p>
  </div>
  <div class="skill-card">
    <h3>Plateformes data</h3>
    <p>Databricks, Palantir Foundry / Skywise, Apache Iceberg, dbt, Power BI, AVEVA PI System.</p>
  </div>
  <div class="skill-card">
    <h3>Développement</h3>
    <p>FastAPI, SQLAlchemy, boto3, PyIceberg, PostgreSQL, SQLite, Odoo, PowerShell.</p>
  </div>
  <div class="skill-card">
    <h3>Production & qualité</h3>
    <p>CI/CD (GitLab CI, GitHub Actions, Bitbucket), tests unitaires et d'intégration, supervision, alerting, SLA, FinOps, optimisation des coûts cloud.</p>
  </div>
  <div class="skill-card">
    <h3>Langues</h3>
    <p>Français natif · Anglais C1.</p>
  </div>
</div>

<h2>Expérience professionnelle</h2>

<div class="company">
  <div class="company-head">
    <h3>MP Data <span>· Data Engineer</span></h3>
    <span class="period">Janvier 2023 – aujourd'hui · Paris</span>
  </div>
  <p class="company-intro">Missions successives pour des clients en aéronautique, média, pharmaceutique et énergie.</p>
</div>

<article class="mission">
  <div class="mission-head">
    <div>
      <h4>IB2 Bauxite · AVEVA PI System</h4>
      <p class="mission-subtitle">Mission data engineering temps réel · Site industriel en Chine</p>
    </div>
    <span class="period">Septembre 2026 – aujourd'hui</span>
  </div>
  <p class="mission-result"><span>Résultat</span> 1 600 capteurs temps réel supervisés, de l'usine chinoise jusqu'aux équipes en Europe.</p>
  <ul>
    <li>Remettre en service le pipeline d'ingestion temps réel (OPC UA via Edge Data Store vers PI Data Archive) : configuration des fréquences d'acquisition, filtrage anti-bruit, compression/déviation et typage des grandeurs physiques (continues vs discrètes).</li>
    <li>Modéliser l'usine de raffinage dans Asset Framework (templatisation des Assets et calculs d'analyses) et concevoir les vues PI Vision ainsi que le reporting quotidien de KPI exporté via webhook Teams.</li>
    <li>Assurer le health monitoring de la plateforme couplée (flux Chine–Europe) et gérer les accès utilisateurs.</li>
  </ul>
  <p class="tags">
    <span class="tag">AVEVA PI System</span>
    <span class="tag">OPC UA</span>
    <span class="tag">Asset Framework</span>
    <span class="tag">PI Vision</span>
    <span class="tag">Temps réel</span>
  </p>
</article>

<article class="mission">
  <div class="mission-head">
    <div>
      <h4>Airbus · FinOps Cloud sur Skywise</h4>
      <p class="mission-subtitle">Palantir Foundry · 6 mois</p>
    </div>
    <span class="period">Mars – Septembre 2026</span>
  </div>
  <p class="mission-result"><span>Résultat</span> 1,1 M$ économisés sur l'année, avec 10 responsables de projets embarqués.</p>
  <ul>
    <li>Analyser les coûts cloud et piloter les optimisations avec PySpark et SQL : <strong>90 k$/mois d'économies</strong> générées sur la mission, soit plus de 1,1 M$ annualisés.</li>
    <li>Accompagner 10 responsables de projets dans la mise en œuvre des optimisations et la réalisation des gains.</li>
    <li>Encadrer 3 Data Engineers juniors (équipe de 10) : revues de code, bonnes pratiques et montée en compétence.</li>
    <li>Déployer des dashboards financiers pour la direction et techniques pour les développeurs avec SQL et Contour.</li>
  </ul>
  <p class="tags">
    <span class="tag">FinOps</span>
    <span class="tag">PySpark</span>
    <span class="tag">SQL</span>
    <span class="tag">Palantir Foundry</span>
    <span class="tag">Skywise</span>
    <span class="tag">Contour</span>
  </p>
</article>

<article class="mission">
  <div class="mission-head">
    <div>
      <h4>Zydus · Lakehouse AWS</h4>
      <p class="mission-subtitle">Laboratoire pharmaceutique · Architecture et delivery en autonomie</p>
    </div>
    <span class="period">Septembre 2025 – Février 2026</span>
  </div>
  <p class="mission-result"><span>Résultat</span> 5 sources ingérées chaque jour pour environ 200 $/mois d'infrastructure.</p>
  <ul>
    <li>Définir l'architecture, de l'ingestion aux tables de restitution, et être l'interlocuteur privilégié du client.</li>
    <li>Concevoir l'ingestion quotidienne de 5 sources hétérogènes (API, PostgreSQL, SQLite, Excel, SFTP) avec AWS Glue, Lambda et des connecteurs Python PyIceberg idempotents.</li>
    <li>Structurer les tables Iceberg en architecture médaillon et développer les transformations silver et gold avec dbt.</li>
    <li>Industrialiser le déploiement (100 % Terraform, CI/CD Bitbucket) et la supervision (alertes CloudWatch, passerelle Power BI) tout en maintenant le coût d'infrastructure autour de <strong>200 $/mois</strong>.</li>
  </ul>
  <p class="tags">
    <span class="tag">AWS</span>
    <span class="tag">Terraform</span>
    <span class="tag">Apache Iceberg</span>
    <span class="tag">dbt</span>
    <span class="tag">Glue</span>
    <span class="tag">Lambda</span>
    <span class="tag">Power BI</span>
  </p>
</article>

<article class="mission">
  <div class="mission-head">
    <div>
      <h4>Urbasolar · Streaming temps réel</h4>
      <p class="mission-subtitle">Données de capteurs solaires · Databricks</p>
    </div>
    <span class="period">Janvier – Juin 2025</span>
  </div>
  <p class="mission-result"><span>Résultat</span> Une collecte temps réel fiabilisée, de l'ingestion IoT jusqu'à l'API de production.</p>
  <ul>
    <li>Concevoir l'ingestion temps réel des capteurs solaires (Azure IoT Hub, Data Explorer) et les transformations médaillon sous Databricks (PySpark, Auto Loader) pour fiabiliser la collecte continue.</li>
    <li>Développer des Azure Functions Python et une API FastAPI sur PostgreSQL pour exposer les données de production en temps réel.</li>
    <li>Mettre en place l'observabilité (Azure Managed Grafana) et automatiser les déploiements (Terraform, GitHub Actions) afin de sécuriser les livraisons.</li>
  </ul>
  <p class="tags">
    <span class="tag">Azure</span>
    <span class="tag">Databricks</span>
    <span class="tag">PySpark</span>
    <span class="tag">FastAPI</span>
    <span class="tag">Terraform</span>
    <span class="tag">Grafana</span>
  </p>
</article>

<article class="mission">
  <div class="mission-head">
    <div>
      <h4>France Télévisions · Media Cloud AI</h4>
      <p class="mission-subtitle">Plateforme IA en production · SRE / DevOps / Data</p>
    </div>
    <span class="period">Janvier 2023 – Décembre 2024</span>
  </div>
  <p class="mission-result"><span>Résultat</span> 1 000 workflows IA par jour pour 100 utilisateurs, dont le sous-titrage des JO 2024 en moins de 5 minutes.</p>
  <ul>
    <li>Piloter la production de Media Cloud AI (produit phare de France Télévisions) : 1 000 workflows/jour, 100 utilisateurs, et maîtrise des coûts cloud sur AWS (Terraform, EKS, GPU T4) via l'auto-scaling EC2, les lifecycle policies S3, la centralisation des logs (Fluent Bit / Elasticsearch), le monitoring CloudWatch et la sécurisation des secrets (Vault).</li>
    <li>Migrer le cluster Kubernetes on-premise vers AWS EKS en 3 mois, sans interruption de service : 10 nœuds, 30 microservices et de nombreuses bases de données.</li>
    <li>Piloter en rôle de Product Owner la transcription et la traduction des interviews sportives des JO 2024, soit 25 h de sous-titrage générées par jour : interviews de 20 à 40 minutes, résultat en 5 minutes maximum grâce au GPU, pour 10 utilisateurs.</li>
    <li>Traiter 1 pétaoctet de contenus TV pour le projet Perfect Memory avec AWS Lambda et S3, en ingestion idempotente.</li>
    <li>Automatiser le déploiement des nœuds Kubernetes avec AWX et Ansible.</li>
  </ul>
  <p class="tags">
    <span class="tag">AWS</span>
    <span class="tag">EKS</span>
    <span class="tag">Kubernetes</span>
    <span class="tag">Terraform</span>
    <span class="tag">Vault</span>
    <span class="tag">GPU T4</span>
    <span class="tag">SRE</span>
  </p>
</article>

<div class="company">
  <div class="company-head">
    <h3>XCG <span>· Data Engineer</span></h3>
    <span class="period">Janvier 2020 – Décembre 2022 · Paris</span>
  </div>
  <p class="company-intro">Modules Odoo sur mesure pour des clients média et services, avec responsabilité sur la production Kubernetes.</p>
  <ul>
    <li>Développer en Python des modules Odoo (ventes, facturation, CRM, budget pluriannuel) pour le groupe Le Parisien – Les Échos et Leyton, des cahiers des charges aux modèles de données.</li>
    <li>Conteneuriser avec Docker, déployer sur Kubernetes et maintenir le cluster de production.</li>
    <li>Administrer PostgreSQL, les scripts de migration, les tests unitaires et d'intégration et la CI/CD GitLab.</li>
  </ul>
  <p class="tags">
    <span class="tag">Python</span>
    <span class="tag">Odoo</span>
    <span class="tag">PostgreSQL</span>
    <span class="tag">Docker</span>
    <span class="tag">Kubernetes</span>
    <span class="tag">GitLab CI</span>
  </p>
</div>

<h2>Leadership technique et engagement interne</h2>

<div class="leadership-grid">
  <div class="leadership-item">
    <h3>Mentorat et formation</h3>
    <p>Encadrement de 3 Data Engineers juniors, formation de 2 collaborateurs et création d'une formation interne « Software Engineer » pour 100 consultants, du junior au senior, avec plusieurs mois de préparation.</p>
  </div>
  <div class="leadership-item">
    <h3>Avant-vente</h3>
    <p>2 avant-ventes clients, avec présentation des références.</p>
  </div>
  <div class="leadership-item">
    <h3>Recrutement</h3>
    <p>4 entretiens techniques menés au nom de la Direction technique : 2 embauches et 2 refus.</p>
  </div>
  <div class="leadership-item">
    <h3>Pilotage d'équipe</h3>
    <p>Réunions et daily meetings, gestion du backlog, découpage des tâches, arbitrages, décisions d'architecture et transmission des connaissances.</p>
  </div>
</div>

<h2>Formation et certifications</h2>

<div class="two-col">
  <div>
    <h3>Formation</h3>
    <ul class="clean-list">
      <li>
        <strong>Diplôme d'ingénieur, Mines de Douai (IMT Nord Europe)</strong>
        <span>2016 – 2019 · Douai</span>
      </li>
      <li>
        <strong>Classe préparatoire MP, Fénelon Sainte-Marie</strong>
        <span>2014 – 2016 · Paris</span>
      </li>
      <li>
        <strong>Baccalauréat S, option mathématiques, mention Très bien</strong>
        <span>2014 · Lycée Notre-Dame Les Oiseaux, Verneuil-sur-Seine</span>
      </li>
    </ul>
  </div>
  <div>
    <h3>Certifications</h3>
    <div class="cert-grid">
      <a class="cert-card" href="https://www.credly.com/badges/ab8aec61-4416-426d-a5d5-9a8daa966601" target="_blank" rel="noopener">
        <img src="{{ '/images/badges/aws-solutions-architect-associate.png' | relative_url }}" alt="Badge AWS Certified Solutions Architect – Associate" loading="lazy">
        <span class="cert-body">
          <strong>AWS Certified Solutions Architect – Associate</strong>
          <span class="cert-meta">Amazon Web Services · 2025 · valide jusqu'en 2028</span>
          <span class="cert-link">Vérifier le badge →</span>
        </span>
      </a>
      <a class="cert-card" href="https://credentials.databricks.com/666cf6c4-edf8-427f-8199-f632b300f29d" target="_blank" rel="noopener">
        <img src="{{ '/images/badges/databricks-data-engineer-associate.png' | relative_url }}" alt="Badge Databricks Certified Data Engineer Associate" loading="lazy">
        <span class="cert-body">
          <strong>Databricks Certified Data Engineer Associate</strong>
          <span class="cert-meta">Databricks Academy · 2025 · valide jusqu'en 2027</span>
          <span class="cert-link">Vérifier le badge →</span>
        </span>
      </a>
    </div>
  </div>
</div>

<h2>Langues</h2>

- **Français** — langue maternelle
- **Anglais** — C1

<h2>Contact</h2>

<div class="contact-card">
  <h3>Parlons de vos enjeux data et cloud.</h3>
  <p>Ouvert aux opportunités de Senior Data Engineer / Tech Lead.</p>
  <div class="contact-grid">
    <a href="mailto:{{ site.email }}">
      <span>Email</span>
      <strong>{{ site.email }}</strong>
    </a>
    <a href="{{ site.linkedin }}" target="_blank" rel="noopener">
      <span>LinkedIn</span>
      <strong>Damien Habets</strong>
    </a>
    <a href="{{ site.github_url }}" target="_blank" rel="noopener">
      <span>GitHub</span>
      <strong>habetsdamien</strong>
    </a>
  </div>
</div>
