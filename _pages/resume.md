---
layout: page
title: Resume
hidetitle: true
permalink: /resume/
---

Engineering leader with 12+ years across regulated environments (genomics, biosecurity, clinical data), most recently managing platform and product teams at an early-stage biotech. Returning from a career break; comfortable operating as a hands-on architect, individual contributor, or player-coach as required.

# Employment

### Meaning-seeking
**06.2024 - present**

Realized I needed to move back to a big city, deliberated London vs. NYC, chose NYC. Built an ecstatic dance practice, travelled internationally taking dance workshops, taught myself to DJ, supported my friends going through a divorce. A welcome break from tech world but one thing you don't get with dance hippies is intellectual rigor.

AI-assisted projects (on a $20/mo subscription):
* [zer0.social](https://zer0.social), a Twitter-like journalling platform with all data encrypted client-side. Fully serverless, costs $0.06/month
* Trained a model to categorize and tag songs in my DJ collection according to my personal tag ontology (partial success, insufficient data for low-occurrence tags)
* Android app to assist tagging tracks while on the subway
* Decompiled and byte-edited DJ software executable to fix lingering bugs

---

### Senior Software Engineering Manager, Ginkgo Biosecurity
**05.2022 - 06.2024**

Ginkgo Biosecurity pivoted from COVID testing to schools with data reporting to CDC, to pathogen surveillance, primarily aircraft wastewater testing. Managed two teams sequentially (Analytics Platform, 3 reports; Testing Platform, up to 6\) in a \~25-person eng org. Remit spanned data ingestion/replication, data delivery, bioinformatics workflows, and the company-wide sample / lab integration / portal app.

Tech: Tableau, Apache Superset, Immuta, Snowflake, Airbyte, dbt, Nextflow, AWS, Flask / React

Technical and product:

* **Built data platform out of an ad-hoc ETL codebase**: replication through calling application APIs(\!) →AWS DMS into Snowflake w/ materialized views → analytics team writes dbt  
* **Transitioned bioinformatics workflow stack** from self-hosted Nextflow on ECS to third-party BFX platform  
* **Led bioinformatics pipeline platform evaluation**: recommendation was ultimately adopted  
* **Product discovery for greenfield sample tracking system**: interviewed stakeholders, mapped full sample lifecycle: collection, logistics, lab, and data teams; built requirements to replace manual spreadsheet workflows  
* **Cut \$30k/year in infrastructure spend**: auto-provisioned review environments with no teardown  
* **Technical due diligence for an acquisition**: assessed a target's codebase and docs as part of a deal that closed

Leadership and org:

* **Drove team's first roadmap**: led strategy sessions with director- and VP-level, created project structure / capacity tracking, team updates  
* **Process building:** built culture of design docs, review, scoping, and planning work by capacity; emergency reprioritization process; clear roles and responsibilities. Visible uptick in morale expressed at retro  
* **Grew two reports into EMs**: each took over my team as I moved on, both formal internal promotions  
* **Co-designed and ran hiring process** across both tenures; \~20–30 interviews over two years, including two search cycles for an analytics director role

---

### Sabbatical
**04.2021 - 05.2022**

Time to decompress and reset. (Best decision I've ever made!)

---

### Principal Software Engineer - Foundation Medicine Inc.
**04.2020 - 04.2021**

I worked as a **Tech Lead for a contractor-based team** for a few months before switching over to a development team building v2 of FMI’s core Medical Reporting microservices.

As **Tech Lead**:
* **Upgraded a wacky\* build process** to a Gitflow-like model, and built out associated Jenkins pipelines
* **Eliminated long merge freezes** from FDA-mandated development process by splitting “build an artifact” from “deploy the artifact”
* Debugging critical issues that caused validation failures (QA deleting data during tests; dropped promises)

<small>*I really mean it. One branch per sprint, manual build and promote, dependencies on packages that no longer exist. Oh, and the build system was a zip file copy of a devops repo from a deleted GitLab instance.</small>

As **IC**:
* Gathered requirements across multiple groups and stakeholders for a rules engine implementation (project shelved for later)
* **Rapid developed microservice** on top of open-source software to extract approval process from the store of record
* Became **_de facto_ DevOps liaison**; wrote CloudFormation and Jenkins pipelines to build and deploy the team’s services

---

### Principal Software Engineer - Broad Institute of MIT and Harvard
**01.2017 - 04.2020**

I worked on [Terra](https://terra.bio){:target="_blank"} and its ecosystem since their inception in 2015. It’s a cloud-based platform that gets compute and data management out of the way of genomics researchers so they can focus on the science and run their analyses at large scale.

I contributed as an engineer, did systems design, led a team, mentored junior engineers, did R&D, and championed career advancement and learning inside our organization. I’ve found leading teams and mentoring and growing developers the most rewarding part of my career so far.

* As **Advancement and Learning Facilitator**, built out **new career leveling rubrics** for Associate to Principal SWE, and **created 10% time program** for self-driven projects
* As **Tech Lead** for four developers, built [Leonardo](https://github.com/DataBiosphere/leonardo){:target="_blank"}, a microservice to **spin up Spark clusters on Google Cloud** Dataproc installed with [**Jupyter**](https://jupyter.org/){:target="_blank"} and [Hail](https://hail.is/){:target="_blank"} to enable analysts to explore and compute against their data interactively; handed off project to another TL once it was stable
* **Dropped integration test runtime from 55 to 15 minutes** by rapid developing a microservice to pool Google Cloud Platform projects
* **Created compressed file format** for sequencing data, dropping file sizes to 4% of original, and presented it at the Global Alliance for Genomic Health 6th Plenary Meeting
* **Presented at GATK Workshop in Pretoria, South Africa**; put together a series of exercises to walk attendees through learning [WDL](https://openwdl.org/)
* Built out a new Python microservice on Google App Engine on a tight deadline
* Reached **#1 ranking of Slack messages**, with over 115,000 messages posted over ~4.5 years

#### Senior Software Engineer - Broad Institute of MIT and Harvard
**09.2013 - 12.2016**

* Wrote much of the workspace and analysis-submission service for Terra
* **Scrum master** fill-in for six months (including Scrum Alliance cert)
* Ancient history: built a 3-month rapid prototype of a cloud-based workflow execution engine backed by Apache Aurora and Mesos; analysis for a $4m project to determine the statistical power of a new sequencing technique; development and support for the internal predecessor to terra.bio

---

### Gameplay Programmer - Splash Damage
**06.2011 - 05.2013**

* Titles worked on: [redacted secret project], _Batman: Arkham Origins_
* Hired for expertise with Unreal Engine as studio was transitioning from other technology. Documented common pitfalls and best practices; first point of contact for programmers asking advice about engine features and quirks
* Wrote networked, scriptable, **automated functional testing framework** which runs on every CI build and has been ported to multiple projects
* Prototyping and implementing gameplay mechanics, in collaboration with designers
* Responsible for **monitoring and improving performance**, identifying hotspots and handing out or implementing optimizations

---

### Gameplay Programmer - Ninja Theory
**10.2008 - 06.2011**

* Titles worked on: _Enslaved: Odyssey to the West_, _DmC: Devil May Cry_
* Wrote **save game system including custom serializer**, stat tracking and achievement systems
* Performance profiling and resulting optimizations

# Education

### M.Eng. Computing, 1st Class Honors, Imperial College London 
**2004 – 2008**

Won Departmental Project Prize for Excellence and Best Presentation award for final year project on [dynamically modifying MIDI files during playback to suit mood](https://doczz.net/doc/444358/acronym---a-computational-re-orchestration-to-nuance-your...){:target="_blank"}.

### Introduction to Biochemistry - Harvard Extension School
**Fall 2014**


