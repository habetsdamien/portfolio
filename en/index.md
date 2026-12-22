---
layout: default
title: "Senior Data Engineer"
permalink: /en/
lang: en-US
description: "Senior Data Engineer, 7 years of experience (4 in data engineering). Data platforms on AWS, Azure and Databricks: ingestion, lakehouse, streaming, FinOps."
translation: /
translation_lang: fr
---

<h2 id="profil" class="first">Profile</h2>

<div class="hero">
  <p class="lead">
    Senior Data Engineer with 7 years of experience in software, platform and data engineering, including 4 years in data engineering at MP Data. I design and run reliable, cost-efficient data platforms in production on AWS, Azure and Databricks: batch and streaming ETL / ELT pipelines, data lakehouse, data warehouse, data quality, governance and FinOps. My Platform Engineer skills (Kubernetes, Terraform, CI/CD) let me industrialize them end to end. As a technical lead, I mentor junior Data Engineers and own architecture decisions. I am looking for a Senior Data Engineer or Data Tech Lead role.
  </p>
  <div class="hero-actions">
    <a class="btn btn-primary" href="{{ '/cv/' | relative_url }}">Full CV (in French)</a>
    <a class="btn btn-ghost" href="#experience">Explore my experience</a>
  </div>
</div>

<h2 id="resultats">Key results</h2>

<div class="metrics">
  <article class="metric"><p class="metric-kicker">Airbus · FinOps</p><span class="metric-value">$1.1M</span> <span class="metric-label">saved per year ($92k/month)</span>
    <span class="metric-detail">For: IT leadership and project teams.</span> <span class="metric-expertise">Cloud cost optimization with PySpark and SQL on Palantir Foundry</span></article>
  <article class="metric"><p class="metric-kicker">IB2 Bauxite · Real time</p><span class="metric-value">1,600 sensors</span> <span class="metric-label">monitored in real time</span>
    <span class="metric-detail">For: process engineers and the production manager.</span> <span class="metric-expertise">Streaming ingestion and data quality with AVEVA PI System and OPC UA</span></article>
  <article class="metric"><p class="metric-kicker">France Télévisions · Olympics 2024</p><span class="metric-value">750 hours/month</span> <span class="metric-label">of subtitles generated</span>
    <span class="metric-detail">For: journalists and video editors.</span> <span class="metric-expertise">AI models in production on GPU, AWS and Kubernetes</span></article>
  <article class="metric"><p class="metric-kicker">France Télévisions · Media Cloud AI</p><span class="metric-value">1,000 AI workflows/day</span> <span class="metric-label">in production, SLA &gt; 99%</span>
    <span class="metric-detail">For: editorial teams.</span> <span class="metric-expertise">Microservices, Kubernetes (EKS), DAGs and SRE</span></article>
  <article class="metric"><p class="metric-kicker">France Télévisions · Perfect Memory</p><span class="metric-value">1 petabyte</span> <span class="metric-label">of TV content processed</span>
    <span class="metric-detail">For: archivists.</span> <span class="metric-expertise">Idempotent ingestion with AWS Lambda and S3</span></article>
  <article class="metric"><p class="metric-kicker">Zydus · AWS Lakehouse</p><span class="metric-value">5 sources/day</span> <span class="metric-label">ingested for $200/month of infrastructure</span>
    <span class="metric-detail">For: business teams.</span> <span class="metric-expertise">ETL, Apache Iceberg, dbt and Terraform</span></article>
</div>

<h2 id="experience">Experience</h2>

<div class="company">
  <div class="company-head">
    <h3>MP Data <span>· Senior Data Engineer</span></h3>
    <span class="period">January 2023 – present · 4 years · Paris</span>
  </div>
  <p class="company-intro">Successive data engineering missions for clients in aerospace, media, pharmaceuticals and energy.</p>
</div>

<article class="mission">
  <div class="mission-head"><div><h4>IB2 Bauxite · AVEVA PI System</h4><p class="mission-subtitle">Senior Data Engineer · Real time · Industrial site in China</p></div><span class="period">Sept. 2026 – present · 4 months</span></div>
  <ul>
    <li>Restored the real-time ingestion pipeline for 1,600 pressure, temperature and flow sensors (OPC UA, Edge Data Store, PI Data Archive).</li>
    <li>Improved data quality: acquisition rates, noise filtering, compression/deviation and typing of physical quantities.</li>
    <li>Modeled the refinery in Asset Framework, with PI Vision displays and a daily KPI report through a Teams webhook.</li>
    <li>Monitor the China–Europe platform and govern user access.</li>
  </ul>
</article>

<article class="mission">
  <div class="mission-head"><div><h4>Airbus · Cloud FinOps on Skywise</h4><p class="mission-subtitle">Senior Data Engineer · FinOps strategy lead · Palantir Foundry</p></div><span class="period">March – Sept. 2026 · 6 months</span></div>
  <ul>
    <li>Cut cloud costs by $92k/month ($1.1M annualized) through analysis and optimization with PySpark and SQL.</li>
    <li>Set up cost governance with 10 project managers and supported them until savings were realized.</li>
    <li>Mentored 3 junior Data Engineers in a team of 10: code reviews, best practices and upskilling.</li>
    <li>Deployed financial dashboards for leadership and technical dashboards for developers with SQL and Contour.</li>
  </ul>
</article>

<article class="mission">
  <div class="mission-head"><div><h4>Zydus · AWS Lakehouse</h4><p class="mission-subtitle">Senior Data Engineer · Pharmaceutical company · Autonomous architecture and delivery</p></div><span class="period">Sept. 2025 – Feb. 2026 · 6 months</span></div>
  <ul>
    <li>Designed and delivered an AWS lakehouse autonomously, from ingestion to reporting tables, as the client's main technical contact.</li>
    <li>Built the daily ETL of 5 sources (API, PostgreSQL, SQLite, Excel, SFTP) with AWS Glue, Lambda and idempotent Python PyIceberg connectors.</li>
    <li>Built the data warehouse on Apache Iceberg tables (medallion architecture), with silver and gold transformations in dbt.</li>
    <li>Industrialized the platform: 100% Terraform, Bitbucket CI/CD, CloudWatch alerts and Power BI gateway, for about $200/month.</li>
  </ul>
</article>

<article class="mission">
  <div class="mission-head"><div><h4>Urbasolar · Real-time streaming</h4><p class="mission-subtitle">Senior Data Engineer · Solar sensors · Databricks</p></div><span class="period">Jan. – June 2025 · 6 months</span></div>
  <ul>
    <li>Designed streaming ingestion of solar sensor data with Azure IoT Hub and Azure Data Explorer, for continuous and reliable collection.</li>
    <li>Developed medallion transformations on Delta Lake with Databricks (PySpark, Auto Loader).</li>
    <li>Exposed production data in real time through Python Azure Functions and a FastAPI service on PostgreSQL.</li>
    <li>Set up observability (Azure Managed Grafana) and automated deployments with Terraform and GitHub Actions.</li>
  </ul>
</article>

<article class="mission">
  <div class="mission-head"><div><h4>France Télévisions · Media Cloud AI</h4><p class="mission-subtitle">Senior Data Engineer · AI platform in production · Data, SRE and DevOps</p></div><span class="period">Jan. 2023 – Dec. 2024 · 2 years</span></div>
  <ul>
    <li><strong>Data:</strong> processed 1 petabyte of TV content for Perfect Memory through idempotent ingestion with AWS Lambda and S3.</li>
    <li><strong>AI:</strong> Product Owner (Agile/Scrum), paired with a junior, for Olympics 2024 transcription and translation: 25 hours of subtitles per day, within 5 minutes for 20 to 40-minute interviews, 10 users.</li>
    <li><strong>Production:</strong> maintained an SLA &gt; 99% on Media Cloud AI, a France Télévisions flagship product: 1,000 AI workflows/day, 100 users.</li>
    <li><strong>Migration:</strong> moved the on-premises Kubernetes cluster to AWS EKS in 3 months with no downtime: 10 nodes, 30 microservices and numerous databases.</li>
    <li><strong>Cost and security:</strong> optimized AWS costs (EC2 auto-scaling, T4 GPUs, S3 lifecycle), centralized logs (Fluent Bit / Elasticsearch), CloudWatch monitoring and secrets in Vault.</li>
    <li><strong>Automation:</strong> deployed Kubernetes nodes with Ansible and AWX, infrastructure in Terraform.</li>
  </ul>
</article>

<div class="company">
  <div class="company-head">
    <h3>XCG <span>· Software Engineer &amp; Platform Engineer</span></h3>
    <span class="period">January 2020 – December 2022 · 3 years · Paris</span>
  </div>
  <p class="company-intro">Custom Odoo modules for media and services clients, with responsibility for Kubernetes production.</p>
  <ul>
    <li>Developed Python Odoo modules (sales, invoicing, CRM, multi-year budget) for Le Parisien – Les Échos and Leyton, from specifications to data models.</li>
    <li>Containerized with Docker, deployed on Kubernetes and maintained the production cluster.</li>
    <li>Administered PostgreSQL, migration scripts, unit and integration tests, GitLab CI/CD.</li>
  </ul>
</div>

<h2 id="competences">Skills</h2>

<div class="skills">
  <div class="skill-card"><h3>Data engineering</h3><p>Python, SQL, PySpark / Apache Spark, Spark UI, Polars, batch and streaming pipelines, ETL / ELT, data lakehouse, data warehouse, data modeling (star schema), medallion architecture, data quality, data governance.</p></div>
  <div class="skill-card"><h3>Cloud &amp; infrastructure</h3><p>AWS (Glue, Lambda, S3, EKS, EC2, CloudWatch), Azure (IoT Hub, Data Explorer, Functions, Managed Grafana), Terraform (Infrastructure as Code), Kubernetes, Docker, Ansible, AWX, HashiCorp Vault.</p></div>
  <div class="skill-card"><h3>Data platforms</h3><p>Databricks, Delta Lake, Palantir Foundry / Skywise, Apache Iceberg, dbt, Power BI, AVEVA PI System.</p></div>
  <div class="skill-card"><h3>Software &amp; quality</h3><p>FastAPI, SQLAlchemy, boto3, PyIceberg, PostgreSQL, CI/CD (GitLab CI, GitHub Actions, Bitbucket), unit and integration testing, observability, monitoring, alerting, logs (Fluent Bit / Elasticsearch), microservices, SRE, SLAs, FinOps, Agile / Scrum.</p></div>
  <div class="skill-card"><h3>Personal practice (outside missions)</h3><p>Apache Airflow, Apache Kafka, Snowflake, Great Expectations (about 1 month), Unity Catalog, Change Data Capture (CDC). Not yet used in a client mission.</p></div>
  <div class="skill-card"><h3>Languages</h3><p>French (native) · English (C1).</p></div>
</div>

<h2 id="leadership">Technical leadership</h2>

<div class="leadership-grid">
  <div class="leadership-item"><h3>Mentoring &amp; training</h3><p>Internal "Software Engineer" training for 100 consultants, 2 colleagues trained, 3 junior Data Engineers mentored.</p></div>
  <div class="leadership-item"><h3>Pre-sales &amp; hiring</h3><p>2 client pre-sales. 4 technical interviews, 2 of which led to a hire.</p></div>
  <div class="leadership-item"><h3>Team leadership (Agile / Scrum)</h3><p>Dailies, backlog, task breakdown, trade-offs and architecture decisions.</p></div>
</div>

<h2 id="formation">Education &amp; certifications</h2>

<div class="two-col">
  <div>
    <h3>Education</h3>
    <ul class="clean-list">
      <li><strong>Engineering degree, Mines de Douai (IMT Nord Europe)</strong> <span>2016 – 2019 · Douai, France</span></li>
      <li><strong>Preparatory classes (MP), Fénelon Sainte-Marie</strong> <span>2014 – 2016 · Paris · after a science baccalaureate with highest honors</span></li>
    </ul>
  </div>
  <div>
    <h3>Certifications</h3>
    <div class="cert-grid">
      <a class="cert-card" href="https://www.credly.com/badges/ab8aec61-4416-426d-a5d5-9a8daa966601" target="_blank" rel="noopener"><img src="{{ '/images/badges/aws-solutions-architect-associate.png' | relative_url }}" alt="AWS Certified Solutions Architect – Associate badge" loading="lazy"><span class="cert-body"><strong>AWS Certified Solutions Architect – Associate</strong> <span class="cert-meta">Amazon Web Services · 2025 · valid until 2028</span> <span class="cert-link">Verify badge →</span></span></a>
      <a class="cert-card" href="https://credentials.databricks.com/666cf6c4-edf8-427f-8199-f632b300f29d" target="_blank" rel="noopener"><img src="{{ '/images/badges/databricks-data-engineer-associate.png' | relative_url }}" alt="Databricks Certified Data Engineer Associate badge" loading="lazy"><span class="cert-body"><strong>Databricks Certified Data Engineer Associate</strong> <span class="cert-meta">Databricks Academy · 2025 · valid until 2027</span> <span class="cert-link">Verify badge →</span></span></a>
    </div>
  </div>
</div>

<h2 id="contact">Contact</h2>

<div class="contact-card">
  <h3>Let's talk about your data challenges.</h3>
  <p>Open to Senior Data Engineer and Data Tech Lead opportunities.</p>
  <div class="contact-grid">
    <a href="mailto:{{ site.email }}"><span>Email</span> <strong>{{ site.email }}</strong></a>
    <a href="{{ site.linkedin }}" target="_blank" rel="noopener"><span>LinkedIn</span> <strong>linkedin.com/in/damien-habets</strong></a>
    <a href="{{ site.github_url }}" target="_blank" rel="noopener"><span>GitHub</span> <strong>github.com/habetsdamien</strong></a>
  </div>
</div>
