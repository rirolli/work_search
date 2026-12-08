# work_search – ricerca lavoro automatica (Earth Observation / ML)

Una GitHub Action esegue la ricerca **alle 8:00 e alle 20:00 (ora di Roma)**. A ogni esecuzione:

1. scarica le offerte dalle pagine carriere delle aziende in `config/companies.json` e dagli aggregatori in `config/searches.json`;
2. tiene solo quelle in linea con il profilo (`config/profile.json`) e assegna a ciascuna un punteggio e una priorità;
3. confronta il risultato con le esecuzioni precedenti (`data/state.json`): segna le offerte **nuove** e **rimuove** quelle che le fonti non elencano più;
4. pubblica in `docs/`:
   - `index.html`: pagina autonoma con filtri (testo, priorità, aerospaziale sì/no, solo nuove, solo Italia/Roma) e ordinamento per colonna;
   - `offerte.xlsx`: fogli *Offerte*, *Fonti* (esito di ogni fonte) e *Info* (criteri);
   - `offerte.json`: gli stessi dati in formato JSON.

I file vengono committati nel repository e allegati all'esecuzione come artefatto (`ricerca-lavoro`). Tutte le offerte compaiono anche qui sotto, nella sezione **Risultati**, che la routine riscrive a ogni esecuzione (non modificare il testo tra i due marcatori).

## Risultati

<!-- RISULTATI:INIZIO -->
_Aggiornato il 08/12/2026 20:05 (ora di Roma) · 120 offerte in linea con il profilo su 11882 scaricate · **3 alta**, 44 media, 73 bassa · **31 nuove**_

Filtri e ordinamento: [`docs/index.html`](docs/index.html) · Excel: [`docs/offerte.xlsx`](docs/offerte.xlsx)

| Priorità | Score | | Azienda | Ruolo | Sede | Pubblicata |
|---|---:|---|---|---|---|---|
| Alta | 83 |  | ESA | [EO Atmospheric Scientist](https://jobs.esa.int/job/Frascati-EO-Atmospheric-Scientist/1462958633/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-12-03 |
| Alta | 81 |  | ICEYE | [Senior Software Engineer - SAR Processing Platform](https://jobs.ashbyhq.com/iceye/3662acb4-316e-4b9b-aa2d-71ba9f84a85d) | Espoo | 2026-11-13 |
| Alta | 78 |  | ESA | [Earth Observation Campaign Scientist](https://jobs.esa.int/job/Noordwijk-Earth-Observation-Campaign-Scientist/1458757833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-11-19 |
| Media | 74 | 🆕 | ICEYE | [Engineering Manager - Platform Engineering](https://jobs.ashbyhq.com/iceye/c880a66c-e686-4623-ac28-72926d73f06d) | Espoo | 2026-12-08 |
| Media | 73 |  | ICEYE | [Engineering Team Lead, Flood Observation](https://jobs.ashbyhq.com/iceye/2b6f4ed5-daee-4c4e-aa8f-1a441b600c45) | Espoo | 2026-11-23 |
| Media | 73 |  | ESA | [ERS-EO/Downstream Ground System Engineer](https://jobs.esa.int/job/Frascati-ERS-EODownstream-Ground-System-Engineer/1458807533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-11-19 |
| Media | 73 |  | ICEYE | [Software Engineer - SAR Processing Platform](https://jobs.ashbyhq.com/iceye/de792d17-acf3-4c8a-bf3f-f582ad84ea0a) | Espoo | 2026-11-13 |
| Media | 73 |  | ICEYE | [Mission Management Team Lead](https://jobs.ashbyhq.com/iceye/bcb9940b-58cd-4c23-8671-7b67f011d07d) | Espoo | 2026-11-11 |
| Media | 73 |  | ICEYE | [AIT Engineering Team Lead](https://jobs.ashbyhq.com/iceye/471cf438-9c29-4167-9c18-be4cc5f4e115) | Lisbon / Warsaw | 2026-08-14 |
| Media | 72 |  | ICEYE | [Production Team Lead](https://jobs.ashbyhq.com/iceye/0eb95e83-1fa9-4055-bfc9-93a70d680c91) | Warsaw | 2026-12-03 |
| Media | 71 | 🆕 | Open Cosmos | [Edge Computing Software Engineer, Earth Observation](https://careers.open-cosmos.com/jobs/8478374-edge-computing-software-engineer-earth-observation) | Didcot, United Kingdom | 2026-09-30 |
| Media | 70 |  | Leaf Space | [Project Manager – ESA/EU/ASI Space Projects](https://leafspace.teamtailor.com/jobs/8638002-project-manager-esa-eu-asi-space-projects) | Lomazzo, Italy | 2026-10-29 |
| Media | 69 |  | LiveEO | [Engineering Manager for Government Solutions (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2921469) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-04 |
| Media | 68 |  | Jobgether | [Computer Vision Engineer – Features & Products - Remote (San Diego)](https://jobs.lever.co/jobgether/14e6b28e-d2e6-40a9-ad88-7c923bcc3abb) | San Diego | 2026-12-01 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist (H/F)](https://jobs.lever.co/safran-ai/f272d7d4-d63f-4d13-947f-b572fd974d80) | Paris | 2026-11-13 |
| Media | 68 |  | Wayve | [Principal Machine Learning Engineer GAIA](https://jobs.ashbyhq.com/wayve/e781b706-4494-472d-8831-74140ad1a10e) | London, United Kingdom | 2026-10-06 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist - IMINT (H/F)](https://jobs.lever.co/safran-ai/5875c7a8-54f8-4e6f-bc6e-1e3a5a3e8ae8) | Paris | 2026-09-14 |
| Media | 67 | 🆕 | Jobgether | [Senior Machine Learning Engineer: ML Recall / Search Quality](https://jobs.lever.co/jobgether/14c892db-590d-4a16-afa1-1e090c8f19ef) | Ireland / Portugal / Switzerland / South Africa / France / Romania / … | 2026-12-07 |
| Media | 67 |  | Hydrosat | [Engineering Manager, Applied Analytics](https://careers.hydrosat.com/o/engineering-manager-applied-analytics) | Remote job | 2026-11-11 |
| Media | 67 |  | Wayve | [Senior Machine Learning Engineer, ADAS](https://jobs.ashbyhq.com/wayve/e43c1c44-787e-471b-89fb-ff986c3ab588) | London, United Kingdom | 2026-10-16 |
| Media | 65 |  | ICEYE | [Staff Image Processing Engineer](https://jobs.ashbyhq.com/iceye/5613d6f6-24be-4ebf-9b0e-a2284fd21650) | Warsaw | 2026-11-24 |
| Media | 64 |  | LiveEO | [Geospatial Software Engineer (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2864893) | LiveEO GmbH Berlin Office (Hybrid) | 2026-10-28 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Peripheral Services](https://jobs.lever.co/loftorbital/e2428032-ee1a-4e34-a331-914aea52a93f) | Toulouse, Occitanie | 2026-09-22 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Hyperdrive](https://jobs.lever.co/loftorbital/9182f41f-2d8c-48ff-b914-49a408426e9e) | Toulouse, Occitanie | 2026-09-22 |
| Media | 64 | 🆕 | Scandit | [Senior Backend Engineer (Python) - Computer Vision Platform](https://www.scandit.com/careers/job-description/?gh_jid=8179821) | Tampere / Zurich | 2026-09-04 |
| Media | 62 |  | Airbus | [Synthetic Aperture Radar (SAR) Performance Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Synthetic-Aperture-Radar--SAR--Performance-Engineer_JR10448575-1) | Getafe Area | Posted 30+ Days Ago |
| Media | 61 |  | Wayve | [Engineering Manager, Runtime Platform, Robot Software](https://jobs.ashbyhq.com/wayve/34758430-ea52-4ebd-a850-0ea518a41385) | London, United Kingdom | 2026-12-06 |
| Media | 61 |  | ICEYE | [Senior MLOps Engineer, ISR](https://jobs.ashbyhq.com/iceye/89154c8e-6501-4012-b71b-8c6711588ffb) | Berlin | 2026-10-05 |
| Media | 60 |  | Eutelsat OneWeb | [Data Engineering Manager](https://careers.eutelsat.com/job/London-Data-Engineering-Manager-E18RU/1378948957/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | London, GB, E18RU | 2026-12-01 |
| Media | 60 |  | Airbus | [Earth Observation Satellite System Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Earth-Observation-Satellite-System-Engineer_JR10423783) | Getafe Area | Posted 30+ Days Ago |
| Media | 59 |  | Jobgether | [Group engineering manager of ML & AI Platform](https://jobs.lever.co/jobgether/43c36516-224f-4f5d-9a44-edf7f402b064) | France / Spain / UK / Switzerland / Ireland / Germany / Netherlands | 2026-12-04 |
| Media | 59 |  | Planet | [Senior Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8306456) | Berlin, Germany | 2026-10-27 |
| Media | 58 | 🆕 | Thales | [Ingénieur Computer Vision et Deep Learning](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Computer-Vision-et-Deep-Learning_R0350795-1) | Elancourt | 2026-12-08 |
| Media | 58 |  | LiveEO | [Senior Project Manager (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2873911) | LiveEO GmbH Berlin (Onsite) | 2026-11-03 |
| Media | 57 |  | Helsing | [Staff AI Research Engineer -  3D Computer Vision](https://helsing.ai/jobs/5028718101?gh_jid=5028718101) | Munich - Berlin - London - Paris | 2026-11-06 |
| Media | 57 |  | Wayve | [Senior Machine Learning Engineer, AV Core](https://jobs.ashbyhq.com/wayve/c65879b5-065c-4c29-87ae-3b74f4be2f98) | London, United Kingdom | 2026-10-02 |
| Media | 56 |  | Thales | [Bid & Project Manager of Earth Observation programs H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Project-Manager-H-F_R0335745) | Toulouse | 2026-12-02 |
| Media | 56 |  | Wayve | [Principal Research Scientist – Multimodal Reasoning & Embodied AI](https://jobs.ashbyhq.com/wayve/a4bd512b-36de-4a28-96b4-80e6b056ee4b) | Sunnyvale, California USA / London, United Kingdom | 2026-11-10 |
| Media | 55 |  | Wayve | [Engineering Manager, Experiment Platform, Robot Software](https://jobs.ashbyhq.com/wayve/438bc870-6abc-42a2-be78-1bc746a56a90) | London, United Kingdom | 2026-10-19 |
| Media | 55 |  | ICEYE | [Program Manager - Germany](https://jobs.ashbyhq.com/iceye/4470b416-a308-41a3-a967-293389b62beb) | Berlin / Munich | 2026-10-06 |
| Media | 54 |  | ESA | [FORUM Project Manager](https://jobs.esa.int/job/Noordwijk-FORUM-Project-Manager/1458816433/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-11-19 |
| Media | 54 |  | Wayve | [Engineering Manager, Data Enrichment](https://jobs.ashbyhq.com/wayve/f0c54810-4391-4965-93ca-2000a24199b6) | London, United Kingdom | 2026-10-14 |
| Media | 52 |  | ICEYE | [Lead, AI Hardware Design Skunkworks](https://jobs.ashbyhq.com/iceye/7270373f-9e9c-4608-b492-39afa380fb48) | Valencia | 2026-11-11 |
| Media | 52 |  | Wayve | [Tech Lead - Remote Assist, Robotaxi](https://jobs.ashbyhq.com/wayve/bdf6686e-52e9-45b6-9cf3-3de9645a9b04) | London, United Kingdom | 2026-10-04 |
| Media | 51 | 🆕 | I6 | [Tech Lead - Android](https://www.arbeitnow.co.uk/jobs/companies/i6/tech-lead-android-united-kingdom-54996) | United Kingdom | 2026-12-08 |
| Media | 51 | 🆕 | Planet | [Senior Director of Engineering - Civil Government and Commercial](https://job-boards.greenhouse.io/planetlabs/jobs/8324236) | Ljubljana, Slovenia / Berlin, Germany / Haarlem, Netherlands | 2026-10-27 |
| Media | 50 |  | Wayve | [Engineering Manager - Compute and Data Platform](https://jobs.ashbyhq.com/wayve/6ac4d9d0-f0e2-47a1-b0ef-712c9bde1d4d) | London, United Kingdom | 2026-11-04 |
| Bassa | 49 | 🆕 | Gigs | [Senior Engineering Manager (Connect)](https://www.arbeitnow.com/jobs/companies/gigs/senior-engineering-manager-connect-berlin-267416) | Berlin | 2026-12-08 |
| Bassa | 49 | 🆕 | Vibe | [Staff / Senior Data Scientist - Performance](https://www.arbeitnow.fr/jobs/companies/vibe/staff-senior-data-scientist-performance-paris-218873) | Paris | 2026-12-08 |
| Bassa | 49 |  | databricks | [Lead Solutions Architect - Generative AI (EMEA Emerging DNB)](https://www.arbeitnow.nl/jobs/companies/databricks/lead-solutions-architect-generative-ai-emea-emerging-dnb-amsterdam-228633) | Amsterdam | 2026-12-05 |
| Bassa | 49 |  | Jobgether | [Machine Learning Scientist](https://jobs.lever.co/jobgether/f7dc43fb-4f26-453c-a878-8aa814608915) | Romania | 2026-12-01 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Finland](https://jobs.ashbyhq.com/iceye/b6afce4f-317c-4154-82c6-dcd5fa9895ae) | Espoo | 2026-10-19 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Portugal](https://jobs.ashbyhq.com/iceye/2ef68fcc-6ce8-476e-8c94-6e7b099842e9) | Lisbon / Portugal | 2026-10-15 |
| Bassa | 49 |  | Wayve | [Principal Machine Learning Engineer, Driving Product](https://jobs.ashbyhq.com/wayve/9e02479e-88c0-4e01-bb43-993d9ad5d5c7) | London, United Kingdom | 2026-10-15 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Germany](https://jobs.ashbyhq.com/iceye/f1923306-9ffa-4b2f-bee3-c7472c711167) | Munich / Neuss / Berlin | 2026-08-21 |
| Bassa | 48 |  | Jobgether | [Engineering Manager - Data API](https://jobs.lever.co/jobgether/1933065c-6775-419e-86b1-d04963380b9c) | South Africa / Sweden / Switzerland / Germany / Poland / Italy / Belg… | 2026-12-03 |
| Bassa | 48 |  | Jobgether | [Generative AI Specialist (content creation platform)](https://jobs.lever.co/jobgether/11b86d19-0e49-4611-8167-ec0a0224a00b) | Romania / UK / Switzerland / Netherlands / Portugal / France / Irelan… | 2026-12-03 |
| Bassa | 48 |  | Jobgether | [Engineering Manager - Warehouse](https://jobs.lever.co/jobgether/0d74e560-aac9-4dbb-adf2-d70a48df9867) | Germany / Czechia / Hungary / Argentina / Poland / Estonia / Kenya / … | 2026-12-03 |
| Bassa | 47 | 🆕 | Physicsx | [Machine Learning Engineer](https://www.arbeitnow.co.uk/jobs/companies/physicsx/machine-learning-engineer-london-435739) | London | 2026-12-08 |
| Bassa | 47 | 🆕 | Ekimetrics | [Tech Lead Data Engineer – Product Engineering (R&PD)](https://www.arbeitnow.fr/jobs/companies/ekimetrics/tech-lead-data-engineer-product-engineering-rpd-paris-303429) | Paris | 2026-12-08 |
| Bassa | 46 | 🆕 | Wypoon | [Machine Learning Engineer – Cloud / MLOps / GenAI (Relocation provide…](https://www.arbeitnow.nl/jobs/companies/wypoon/machine-learning-engineer-cloud-mlops-genai-relocation-provided-amsterdam-126520) | Amsterdam | 2026-12-08 |
| Bassa | 46 |  | Signal Processing Engineer (RF Processing & Analytics) | [Computer Vision Engineer](https://www.arbeitnow.fr/jobs/companies/signal-processing-engineer-rf-processing-analytics/computer-vision-engineer-paris-383508) | Paris | 2026-12-06 |
| Bassa | 45 |  | Harmattan Ai | [Computer Vision Engineer](https://www.arbeitnow.ch/jobs/companies/harmattan-ai/computer-vision-engineer-lausanne-327878) | Lausanne / Zurich | 2026-12-06 |
| Bassa | 45 |  | Jobgether | [Senior Director – Lead Architect (Agentic AI & Agentic Commerce Archi…](https://jobs.lever.co/jobgether/7a16b693-16a8-4718-b725-2d64b747db7e) | Spain | 2026-12-02 |
| Bassa | 45 |  | Planet | [Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8396499) | Ljubljana, Slovenia | 2026-11-24 |
| Bassa | 45 |  | Wayve | [Machine Learning Engineer, Synthetic Data](https://jobs.ashbyhq.com/wayve/b52585d5-ed8a-4ec8-90f5-2cd06b766e73) | London, United Kingdom | 2026-10-28 |
| Bassa | 45 |  | Wayve | [Tech Lead - Autonomy Performance, Robotaxi](https://jobs.ashbyhq.com/wayve/e457992b-17a7-44eb-8e08-0482a5632386) | London, United Kingdom | 2026-10-09 |
| Bassa | 45 |  | Thales | [Digital Ground Architect for Earth Observation](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Digital-Ground-Architect-for-Earth-Observation_R0322925-1) | Toulouse | Posted 30+ Days Ago |
| Bassa | 44 |  | QinetiQ | [Naimuri - Technical Lead Defence](https://careers.qinetiq.com/job/Manchester-Naimuri-Technical-Lead-Defence-Engl/1452198533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-11-26 |
| Bassa | 44 | 🆕 | Open Cosmos | [Project Manager, Software Engineering](https://careers.open-cosmos.com/jobs/8751178-project-manager-software-engineering) | Didcot, United Kingdom / Pallini, Greece / Barcelona, Spain / Coimbra… | 2026-11-16 |
| Bassa | 44 |  | Loft Orbital | [Full Stack Engineer - AI Marketplace](https://jobs.lever.co/loftorbital/f5f9edbc-3e8c-4eb3-b757-25cfcbf8e7fa) | Toulouse, Occitanie | 2026-09-07 |
| Bassa | 43 | 🆕 | Lightly AG | [AI Operations Monitor – Digital Operations & Incident Response](https://www.arbeitnow.ch/jobs/companies/lightly-ag/ai-operations-monitor-digital-operations-incident-response-zurich-389442) | Zürich | 2026-12-08 |
| Bassa | 43 | 🆕 | Jobgether | [Group Engineering Manager (Data Science)](https://jobs.lever.co/jobgether/161115d6-45a5-4755-9113-8f8c6a6b3378) | France / Ireland / Spain / UK / Netherlands / Germany / Switzerland | 2026-12-08 |
| Bassa | 43 |  | Jobgether | [Senior Project Manager](https://jobs.lever.co/jobgether/162bccfe-eb5b-4e90-ad80-f1153d7b6b71) | France / Netherlands / Spain / Switzerland / UK / Ireland / Germany | 2026-12-07 |
| Bassa | 43 |  | QinetiQ | [Technical Lead](https://careers.qinetiq.com/job/Manchester-Technical-Lead-Engl/1266596701/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-12-07 |
| Bassa | 43 |  | Wayve | [Lead Technical Program Manager, Data](https://jobs.ashbyhq.com/wayve/192550ad-e0f6-42d1-a704-414671527a05) | Sunnyvale, California USA / London, United Kingdom | 2026-10-02 |
| Bassa | 43 |  | Astroscale | [Senior Computer Vision Engineer](https://astroscale.bamboohr.com/careers/689) | Oxfordshire UK, Didcot | non indicata |
| Bassa | 42 | 🆕 | virtual7 GmbH | [AI Solution Architect (m/w/d)](https://www.arbeitnow.com/jobs/companies/virtual7-gmbh/remote-ai-solution-architect-nurnberg-mittelfranken-50126) | Homeoffice | 2026-12-08 |
| Bassa | 42 |  | Airbus | [SAR Systems Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Portsmouth/Systems-Engineer_JR10433681) | Portsmouth | 2026-12-08 |
| Bassa | 42 |  | Safran.AI | [Engineering Manager DevOps (H/F)](https://jobs.lever.co/safran-ai/9304b7d7-69c2-4e54-80cf-8cdd47fdb007) | Paris | 2026-11-24 |
| Bassa | 42 |  | Wayve | [Staff Machine Learning Engineer - Ops](https://jobs.ashbyhq.com/wayve/929b2cb4-a3da-4038-ab3c-62cf6f220adb) | London, United Kingdom | 2026-10-02 |
| Bassa | 41 | 🆕 | Gigs | [Engineering Manager (Usage)](https://www.arbeitnow.com/jobs/companies/gigs/engineering-manager-usage-berlin-127861) | Berlin | 2026-12-08 |
| Bassa | 41 |  | Tomtom | [Senior AI Full Stack Engineer](https://www.arbeitnow.nl/jobs/companies/tomtom/senior-ai-full-stack-engineer-amsterdam-the-netherlands-207347) | Amsterdam, The Netherlands | 2026-12-07 |
| Bassa | 41 |  | Jobgether | [Technical Lead (AWS & AI Engineering) Remote (Philadelphia)](https://jobs.lever.co/jobgether/1ab7d239-5e2a-4dc0-8ad0-c5bf431303e8) | Philadelphia | 2026-12-01 |
| Bassa | 40 | 🆕 | Isar Aerospace | [Senior Program Manager, Avionics (m/f/d)](https://job-boards.eu.greenhouse.io/isaraerospace/jobs/5060251101) | Parsdorf, Bavaria, Germany | 2026-12-07 |
| Bassa | 40 |  | Jobgether | [AI Customer Service Consultant](https://jobs.lever.co/jobgether/11362934-e818-444d-8b95-ba0268deee39) | Spain / France / Romania / Ireland / Italy / Germany / Portugal / Net… | 2026-12-07 |
| Bassa | 39 |  | Planet | [Program Manager, German Civil Government](https://job-boards.greenhouse.io/planetlabs/jobs/8226128) | Berlin, Germany | 2026-09-30 |
| Bassa | 38 | 🆕 | Jobgether | [Middle AI Security Engineer](https://jobs.lever.co/jobgether/37feb11a-f1a2-442e-902f-c0c8f2a6cb91) | UK / Spain / France / Switzerland / Netherlands / Germany / Ireland | 2026-12-08 |
| Bassa | 38 |  | Signal Processing Engineer (RF Processing & Analytics) | [Computer Vision Engineer (VIO)](https://www.arbeitnow.fr/jobs/companies/signal-processing-engineer-rf-processing-analytics/computer-vision-engineer-vio-paris-238499) | Paris | 2026-12-06 |
| Bassa | 38 | 🆕 | Nebius | [Senior ML Engineer (Agentic Search)](https://www.arbeitnow.ch/jobs/companies/nebius/senior-ml-engineer-agentic-search-zurich-360348) | Zurich / Amsterdam | 2026-12-06 |
| Bassa | 38 |  | Thales | [Artificial Intelligence Space Engineer](https://thales.wd3.myworkdayjobs.com/Careers/job/Roma/Artificial-Intelligence-Space-Engineer_R0210027) | Roma | Posted 30+ Days Ago |
| Bassa | 38 |  | Astroscale | [Computer Vision Engineer (M/F)](https://astroscale.bamboohr.com/careers/739) | France, Toulouse | non indicata |
| Bassa | 37 | 🆕 | Quantum-Systems GmbH | [(Senior) Real Estate & Construction Project Manager Germany (m/f/d)](https://www.arbeitnow.com/jobs/companies/quantum-systems-gmbh/senior-real-estate-construction-project-manager-germany-gilching-333261) | Gilching, Bayern, Germany | 2026-12-07 |
| Bassa | 37 |  | Harmattan Ai | [Computer Vision Engineer (VIO)](https://www.arbeitnow.ch/jobs/companies/harmattan-ai/computer-vision-engineer-vio-lausanne-324598) | Lausanne / Zurich | 2026-12-05 |
| Bassa | 37 |  | Boeing | [AI Technical Lead](https://boeing.wd1.myworkdayjobs.com/EXTERNAL_CAREERS/job/USA---Denver-CO/AI-Technical-Lead_JR2026529769-1) | 2 Locations | 2026-12-04 |
| Bassa | 37 |  | Northrop Grumman | [Principal Data Scientist - Machine Learning](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-California-San-Diego/Principal-Data-Scientist---Machine-Learning_R10258252-1) | 2 Locations | 2026-12-02 |
| Bassa | 37 | 🆕 | Safran.AI | [AI Solutions Engineer (H/F)](https://jobs.lever.co/safran-ai/866e50ff-b50d-4f57-9725-ce42f3008f05) | Paris | 2026-11-19 |
| Bassa | 37 |  | Wayve | [Staff Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/000a7973-cec6-401c-818a-06781f1f6644) | London, United Kingdom | 2026-10-14 |
| Bassa | 37 |  | Safran.AI | [AI Engineer (H/F)](https://jobs.lever.co/safran-ai/3eedd99a-7f79-4bff-8b8c-46b195ead6c3) | Paris | 2026-10-13 |
| Bassa | 37 |  | Wayve | [Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/82f389e1-b856-4157-ab24-f83f467329e5) | London, United Kingdom | 2026-10-05 |
| Bassa | 37 |  | Wayve | [Staff Validation Systems Engineer, AI Validation](https://jobs.ashbyhq.com/wayve/eef6a32a-f223-4072-8db0-6bf1ca03f3c7) | London, United Kingdom | 2026-10-03 |
| Bassa | 37 |  | Thales | [Ingénieur Docteur en traitement du signal RADAR-SAR H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Docteur-en-traitement-du-signal-RADAR-SAR-H-F_R0324957-1) | Elancourt | Posted 30+ Days Ago |
| Bassa | 36 | 🆕 | Relationrx | [Research Engineer](https://www.arbeitnow.co.uk/jobs/companies/relationrx/research-engineer-london-121463) | London | 2026-12-08 |
| Bassa | 35 | 🆕 | Datatonic | [Pod Lead, AI](https://www.arbeitnow.co.uk/jobs/companies/datatonic/pod-lead-ai-london-373986) | London | 2026-12-08 |
| Bassa | 35 | 🆕 | Alta Ares | [Tech Lead Hardware](https://www.arbeitnow.fr/jobs/companies/alta-ares/tech-lead-hardware-paris-229943) | Paris | 2026-12-08 |
| Bassa | 35 | 🆕 | Ekimetrics | [Senior MLOps Engineer – R&PD](https://www.arbeitnow.fr/jobs/companies/ekimetrics/senior-mlops-engineer-rpd-paris-52013) | Paris | 2026-12-08 |
| Bassa | 34 | 🆕 | MAIA | [Lead AI Engineer (m/w/d) – Remote](https://www.arbeitnow.com/jobs/companies/maia/lead-ai-engineer-remote-berlin-47925) | Berlin | 2026-12-08 |
| Bassa | 34 | 🆕 | Artificial Societies | [ML Engineer](https://www.arbeitnow.co.uk/jobs/companies/artificial-societies/ml-engineer-london-459013) | London | 2026-12-08 |
| Bassa | 34 |  | Airbus | [Geospatial Commercial & Bid Manager](https://ag.wd3.myworkdayjobs.com/Airbus/job/Barcelona/Geospatial-Commercial---Bid-Manager_JR10350385) | Barcelona | Posted 30+ Days Ago |
| Bassa | 33 | 🆕 | Ariesglobal | [GroupCo - Tech Lead](https://www.arbeitnow.co.uk/jobs/companies/ariesglobal/groupco-tech-lead-london-156267) | London | 2026-12-08 |
| Bassa | 33 |  | Airbus | [Senior Artificial Intelligence/Machine Learning Engineer (d/f/m)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Ulm-Area/Senior-Artificial-Intelligence-Machine-Learning-Engineer--d-f-m-_JR10443053-1) | Ulm Area | 2026-11-24 |
| Bassa | 32 | 🆕 | Jobgether | [Senior Platform Engineer - AI Resilience & Security Enhancements (Con…](https://jobs.lever.co/jobgether/e0999270-2a00-48b1-9a83-0524a6e19ee4) | Italy | 2026-12-07 |
| Bassa | 32 |  | Thales | [Tech Lead IA F/H](https://thales.wd3.myworkdayjobs.com/Careers/job/Vlizy-Villacoublay/Tech-Lead-IA-F-H_R0344884-1) | Vélizy-Villacoublay | 2026-11-18 |
| Bassa | 32 |  | Wayve | [Release Manager - AI Models](https://jobs.ashbyhq.com/wayve/c8056c08-472a-4d64-8d69-a6520083bf80) | London, United Kingdom | 2026-10-21 |
| Bassa | 32 |  | RTX | [Principal Data Scientist & Machine Learning Researcher](https://globalhr.wd5.myworkdayjobs.com/REC_RTX_Ext_Gateway/job/Gloucester-South-Gloucestershire/Principal-Data-Scientist---Machine-Learning-Researcher_01804570) | 3 Locations | Posted 30+ Days Ago |
| Bassa | 31 | 🆕 | Mistral AI | [Research Engineer, Reinforcement Learning Systems](https://www.arbeitnow.fr/jobs/companies/mistralai/research-engineer-reinforcement-learning-systems-paris-111601) | Paris | 2026-12-06 |
| Bassa | 31 |  | Airbus | [Thèse CIFRE : Réduction de dimension non linéaire et Machine Learning…](https://ag.wd3.myworkdayjobs.com/Airbus/job/Paris-Area/Thse-CIFRE---Rduction-de-dimension-non-linaire-et-Machine-Learning-pour-la-simulation-numrique--H-F-_JR10459513-1) | Paris Area | 2026-11-26 |
| Bassa | 30 |  | Jobgether | [Head of AI Filmmaking & Creative Production – naoo Originals](https://jobs.lever.co/jobgether/7379cd8f-e3c0-4641-9929-be3c3d9681b1) | South Africa | 2026-12-01 |
| Bassa | 30 |  | Wayve | [Applied Scientist/Machine Learning Engineer, Gaia](https://jobs.ashbyhq.com/wayve/5d3baafc-4af6-47db-91a0-ee5cb2cf3e04) | London, United Kingdom | 2026-10-02 |
| Bassa | 30 |  | ClearSpace | [On-board Data Handling Engineer](https://clearspace.bamboohr.com/careers/81) | London, London, City of | non indicata |
<!-- RISULTATI:FINE -->

## Primo avvio

1. **Actions → Ricerca lavoro → Run workflow** per lanciarla subito a mano.
2. Apri il foglio **Fonti** (o la sezione *Stato delle fonti* dell'HTML): le fonti segnate *(endpoint da verificare)* sono identificativi presunti. Se danno errore, correggi `id`/`domain` in `companies.json` o rimuovi la fonte.
3. *(consigliato)* Aggiungi le chiavi gratuite degli aggregatori in **Settings → Secrets and variables → Actions**. Senza chiavi quelle ricerche vengono saltate. Sono soprattutto loro a coprire le aziende italiane senza API pubblica (Telespazio, Thales Alenia Space, ESA, Eni, Enel, Sky…):
   - `ADZUNA_APP_ID`, `ADZUNA_APP_KEY` – registrazione su developer.adzuna.com (copre Italia, Germania, Francia, Olanda, Spagna, UK…);
   - `JOOBLE_API_KEY` – richiesta su jooble.org/api/about.
4. *(facoltativo)* Per vedere l'HTML come sito: **Settings → Pages → Deploy from a branch → `main` / `docs`**. Attenzione: con il repository pubblico la pagina sarà pubblica.

## Fonti supportate

| Tipo | Campi in `sources` | Note |
|---|---|---|
| `greenhouse` | `id` (board token), `region: "eu"` facoltativo | es. Planet `planetlabs`, DeepMind `deepmind`, Scandit `scandit` |
| `lever` | `id`, `region: "eu"` facoltativo | es. Loft Orbital, Black Shark (EU) |
| `ashby` | `id` | es. ICEYE, Overstory |
| `personio` | `id`, `domain: "de"/"com"` | feed XML pubblico, es. LiveEO |
| `recruitee` | `id` | |
| `workable` | `id` (account) | |
| `smartrecruiters` | `id` (company identifier) | |
| `workday` | `domain`, `tenant`, `site`, `queries` | pagine `*.myworkdayjobs.com` (Airbus, Thales); pubblicazione solo relativa |
| `teamtailor` | `domain` | feed `/jobs.rss`, es. Open Cosmos, Kuva Space |
| `pinpoint` | `domain` | es. osapiens |
| `successfactors` | `domain`, `queries` facoltativo | feed RSS di SAP SuccessFactors, es. ESA (`jobs.esa.int`) |
| `bamboohr`, `breezy` | `id` | |
| aggregatori | in `searches.json`: `adzuna`, `jooble`, `arbeitnow`, `remotive` | Adzuna/Jooble con chiave |

Un'azienda senza `sources` viene comunque riconosciuta nei risultati degli aggregatori tramite `name`/`aliases` e riceve settore e rating. `exclude: true` la scarta (è impostato per e-GEOS, il datore di lavoro attuale).

## Aggiungere aziende: scoperta automatica delle fonti

1. Aggiungi l'azienda in `config/candidates.json` (nome, eventuali `slugs` alternativi e `domains` del sito carriere).
2. Lancia **Actions → Scoperta fonti → Run workflow** (campo facoltativo per filtrare per nome).
3. Nel riepilogo dell'esecuzione trovi, per ogni azienda, le API che hanno risposto, con il numero di offerte, alcuni titoli di esempio e lo snippet da copiare in `sources` di `config/companies.json`. Controlla i titoli di esempio: un nome generico può corrispondere a un'altra azienda omonima.

Le aziende senza API pubblica (Telespazio, Leonardo, Thales Alenia Space a parte Workday, Eni, Enel, ECMWF, EUMETSAT, DeepMind…) restano in `companies.json` senza `sources`: vengono riconosciute nei risultati di Adzuna e Jooble, che però richiedono le chiavi.

## Punteggio

- Il titolo deve contenere un termine "core" di `title_required_any` (ML, computer vision, EO, SAR, geospatial…) e nessuno di `title_exclude`.
- In alternativa può essere un ruolo gestionale (`title_manager_any`: team lead, engineering/technical manager, project manager…), ma solo se titolo o descrizione citano un ambito di `manager_requires_any` (ML, AI, EO, remote sensing…).
- Ogni parola chiave vale `peso × 2` nel titolo e `peso` nella descrizione; i punti dalla descrizione hanno un tetto (`description_max`, 30), così le aziende spaziali non salgono solo per il gergo del settore.
- Si aggiungono il peso della sede (Roma 30, Frascati 26, Italia 15, Europa 4–8, remoto 10), il rating dell'azienda e un bonus se l'offerta è recente.
- Le sedi in `location_exclude` (USA e sigle degli stati, India, Giappone…) vengono scartate, a meno che la stessa offerta indichi anche una sede europea.
- Lo stesso annuncio pubblicato in più sedi diventa una sola riga, con le sedi unite.
- Priorità **Alta** ≥ 75, **Media** ≥ 50; sotto 30 l'offerta non compare. Tutte le soglie si cambiano in `profile.json`.

I termini si confrontano come parole intere: `ai` non corrisponde dentro "maintenance".

## Limiti

- **Offerte rimosse**: un'offerta che la fonte non elenca più sparisce da README, HTML ed Excel alla prima esecuzione successiva. Se invece la fonte è in errore, le sue offerte non compaiono in quell'esecuzione ma restano in memoria per 7 giorni (`state_retention_days`), così al ritorno non vengono segnate come nuove.
- **Data di scadenza**: quasi nessuna API la espone, quindi la colonna riporta "non indicata". *Prima vista* indica quando la routine ha trovato l'offerta.
- **LinkedIn** non viene interrogato: non offre un'API pubblica per le offerte.
- Il cron di GitHub è in UTC e può partire con qualche minuto di ritardo. Il workflow pianifica entrambi gli orari (ora solare e legale) e tiene solo quello che corrisponde alle 8 o alle 20 a Roma.
- GitHub sospende i workflow pianificati dopo 60 giorni senza attività nel repository. I commit giornalieri dei risultati di norma bastano; se succede, riattivalo dalla scheda Actions.

## Esecuzione locale

```bash
go test ./...
go run ./cmd/jobsearch -config config -out docs -state data/state.json
go run ./cmd/jobsearch -only iceye      # solo le fonti il cui nome contiene "iceye" (debug)
```

Il programma usa solo la libreria standard di Go (1.22+), senza dipendenze esterne.

## Struttura

```
cmd/jobsearch/        comando principale
cmd/discover/         scoperta delle API delle pagine carriere
internal/sources/     connettori ATS e aggregatori
internal/score/       filtro e punteggio
internal/state/       memoria delle offerte già viste
internal/report/      HTML (template.html) e Excel
internal/xlsx/        writer .xlsx minimale
config/               aziende, ricerche, profilo
data/state.json       stato (aggiornato dalla routine)
docs/                 output (aggiornato dalla routine)
.github/workflows/    job-search.yml (8:00/20:00), discover.yml (manuale)
```
