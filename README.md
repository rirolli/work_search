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
_Aggiornato il 16/12/2026 08:12 (ora di Roma) · 122 offerte in linea con il profilo su 11471 scaricate · **2 alta**, 48 media, 72 bassa · **42 nuove**_

Filtri e ordinamento: [`docs/index.html`](docs/index.html) · Excel: [`docs/offerte.xlsx`](docs/offerte.xlsx)

| Priorità | Score | | Azienda | Ruolo | Sede | Pubblicata |
|---|---:|---|---|---|---|---|
| Alta | 111 |  | LiveEO | [Senior ML Engineer (f/m/x) - Computer Vision and Vision-Language Mode…](https://liveeo-gmbh.jobs.personio.com/job/2934735) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-14 |
| Alta | 78 |  | ESA | [EO Atmospheric Scientist](https://jobs.esa.int/job/Frascati-EO-Atmospheric-Scientist/1462958633/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-12-03 |
| Media | 73 |  | Wayve | [Sensor Calibration Engineering Manager](https://jobs.ashbyhq.com/wayve/235cf33e-48ae-45f2-b0a8-7580912d329a) | Sunnyvale, California USA / London, United Kingdom | 2026-12-09 |
| Media | 73 |  | ICEYE | [Harness Manufacturing Team Lead](https://jobs.ashbyhq.com/iceye/7b6576da-319d-4819-8aff-945974181b3b) | Espoo | 2026-12-08 |
| Media | 73 |  | ICEYE | [Engineering Team Lead, Flood Observation](https://jobs.ashbyhq.com/iceye/2b6f4ed5-daee-4c4e-aa8f-1a441b600c45) | Espoo | 2026-11-23 |
| Media | 73 |  | ICEYE | [Mission Management Team Lead](https://jobs.ashbyhq.com/iceye/bcb9940b-58cd-4c23-8671-7b67f011d07d) | Espoo | 2026-11-11 |
| Media | 70 | 🆕 | Jobgether | [Machine Learning Engineer](https://jobs.lever.co/jobgether/0cac3941-3acd-4091-84c2-07028ddd9552) | UK / Belgium / France / Germany / Ireland / Poland / Spain / Austria … | 2026-12-15 |
| Media | 70 |  | Leaf Space | [Project Manager – ESA/EU/ASI Space Projects](https://leafspace.teamtailor.com/jobs/8638002-project-manager-esa-eu-asi-space-projects) | Lomazzo, Italy | 2026-10-29 |
| Media | 69 |  | ICEYE | [Engineering Manager - Platform Engineering](https://jobs.ashbyhq.com/iceye/c880a66c-e686-4623-ac28-72926d73f06d) | Espoo | 2026-12-08 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist (H/F)](https://jobs.lever.co/safran-ai/f272d7d4-d63f-4d13-947f-b572fd974d80) | Paris | 2026-11-13 |
| Media | 68 |  | Wayve | [Principal Machine Learning Engineer GAIA](https://jobs.ashbyhq.com/wayve/e781b706-4494-472d-8831-74140ad1a10e) | London, United Kingdom | 2026-10-06 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist - IMINT (H/F)](https://jobs.lever.co/safran-ai/5875c7a8-54f8-4e6f-bc6e-1e3a5a3e8ae8) | Paris | 2026-09-14 |
| Media | 67 |  | ICEYE | [Production Team Lead](https://jobs.ashbyhq.com/iceye/0eb95e83-1fa9-4055-bfc9-93a70d680c91) | Warsaw | 2026-12-03 |
| Media | 67 |  | Hydrosat | [Engineering Manager, Applied Analytics](https://careers.hydrosat.com/o/engineering-manager-applied-analytics) | Remote job | 2026-11-11 |
| Media | 67 |  | Wayve | [Senior Machine Learning Engineer, ADAS](https://jobs.ashbyhq.com/wayve/e43c1c44-787e-471b-89fb-ff986c3ab588) | London, United Kingdom | 2026-10-16 |
| Media | 67 |  | ICEYE | [AIT Engineering Team Lead](https://jobs.ashbyhq.com/iceye/551ed47a-6af8-48ef-8275-4273e635b909) | Warsaw | 2026-09-21 |
| Media | 65 |  | ICEYE | [Staff Image Processing Engineer](https://jobs.ashbyhq.com/iceye/5613d6f6-24be-4ebf-9b0e-a2284fd21650) | Warsaw | 2026-11-24 |
| Media | 64 |  | LiveEO | [Engineering Manager for Government Solutions (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2921469) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-04 |
| Media | 64 |  | LiveEO | [Geospatial Software Engineer (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2864893) | LiveEO GmbH Berlin Office (Hybrid) | 2026-10-28 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Peripheral Services](https://jobs.lever.co/loftorbital/e2428032-ee1a-4e34-a331-914aea52a93f) | Toulouse, Occitanie | 2026-09-22 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Hyperdrive](https://jobs.lever.co/loftorbital/9182f41f-2d8c-48ff-b914-49a408426e9e) | Toulouse, Occitanie | 2026-09-22 |
| Media | 62 | 🆕 | Jobgether | [Engineering Manager, Enterprise Delivery](https://jobs.lever.co/jobgether/2c504ecb-89fb-4f5e-88e6-bc1064de176b) | Italy / Portugal / Belgium / Ireland / Netherlands / Poland / Spain /… | 2026-12-15 |
| Media | 62 | 🆕 | Jobgether | [Engineering Manager (Web & Mobile Terminal)](https://jobs.lever.co/jobgether/4af6acb5-4630-4afd-944f-97f98b140294) | Italy / Germany | 2026-12-10 |
| Media | 62 |  | Airbus | [Synthetic Aperture Radar (SAR) Performance Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Synthetic-Aperture-Radar--SAR--Performance-Engineer_JR10448575-1) | Getafe Area | Posted 30+ Days Ago |
| Media | 61 | 🆕 | Apaleo | [Engineering Manager - IAM (f/m/d)](https://www.arbeitnow.com/jobs/companies/apaleo/engineering-manager-iam-berlin-61931) | Berlin, Germany | 2026-12-15 |
| Media | 61 |  | ICEYE | [Senior MLOps Engineer, ISR](https://jobs.ashbyhq.com/iceye/89154c8e-6501-4012-b71b-8c6711588ffb) | Berlin | 2026-10-05 |
| Media | 60 | 🆕 | ICEYE | [Program Manager](https://jobs.ashbyhq.com/iceye/4a1a3b22-abfc-478f-9897-f20bb7a959a4) | Espoo | 2026-12-16 |
| Media | 60 |  | Eutelsat OneWeb | [Data Engineering Manager](https://careers.eutelsat.com/job/London-Data-Engineering-Manager-E18RU/1378948957/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | London, GB, E18RU | 2026-12-01 |
| Media | 60 |  | Airbus | [Earth Observation Satellite System Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Earth-Observation-Satellite-System-Engineer_JR10423783) | Getafe Area | Posted 30+ Days Ago |
| Media | 59 | 🆕 | Scandit | [Senior Backend Engineer (Python) - Computer Vision Platform](https://www.scandit.com/careers/job-description/?gh_jid=8437374) | Zurich / Tampere | 2026-12-02 |
| Media | 59 |  | Planet | [Senior Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8306456) | Berlin, Germany | 2026-10-27 |
| Media | 58 |  | LiveEO | [Senior Project Manager (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2873911) | LiveEO GmbH Berlin (Onsite) | 2026-11-03 |
| Media | 57 |  | Helsing | [Staff AI Research Engineer -  3D Computer Vision](https://helsing.ai/jobs/5028718101?gh_jid=5028718101) | Munich - Berlin - London - Paris | 2026-11-06 |
| Media | 57 |  | Wayve | [Senior Machine Learning Engineer, AV Core](https://jobs.ashbyhq.com/wayve/c65879b5-065c-4c29-87ae-3b74f4be2f98) | London, United Kingdom | 2026-10-02 |
| Media | 56 |  | Wayve | [Engineering Manager, Runtime Platform, Robot Software](https://jobs.ashbyhq.com/wayve/34758430-ea52-4ebd-a850-0ea518a41385) | London, United Kingdom | 2026-12-06 |
| Media | 56 |  | Wayve | [Principal Research Scientist – Multimodal Reasoning & Embodied AI](https://jobs.ashbyhq.com/wayve/a4bd512b-36de-4a28-96b4-80e6b056ee4b) | Sunnyvale, California USA / London, United Kingdom | 2026-11-10 |
| Media | 55 | 🆕 | Mistral AI | [Research Engineer, Machine Learning](https://www.arbeitnow.fr/jobs/companies/mistralai/research-engineer-machine-learning-paris-58009) | Paris | 2026-12-15 |
| Media | 55 |  | Wayve | [Engineering Manager, Experiment Platform, Robot Software](https://jobs.ashbyhq.com/wayve/438bc870-6abc-42a2-be78-1bc746a56a90) | London, United Kingdom | 2026-10-19 |
| Media | 55 |  | ICEYE | [Program Manager - Germany](https://jobs.ashbyhq.com/iceye/4470b416-a308-41a3-a967-293389b62beb) | Berlin / Munich | 2026-10-06 |
| Media | 54 |  | Wayve | [Engineering Manager, Data Enrichment](https://jobs.ashbyhq.com/wayve/f0c54810-4391-4965-93ca-2000a24199b6) | London, United Kingdom | 2026-10-14 |
| Media | 53 |  | Thales | [Ingénieur Computer Vision et Deep Learning](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Computer-Vision-et-Deep-Learning_R0350795-1) | Elancourt | 2026-12-09 |
| Media | 52 |  | ICEYE | [Lead, AI Hardware Design Skunkworks](https://jobs.ashbyhq.com/iceye/7270373f-9e9c-4608-b492-39afa380fb48) | Valencia | 2026-11-11 |
| Media | 52 |  | Wayve | [Tech Lead - Remote Assist, Robotaxi](https://jobs.ashbyhq.com/wayve/bdf6686e-52e9-45b6-9cf3-3de9645a9b04) | London, United Kingdom | 2026-10-04 |
| Media | 51 | 🆕 | mirakllabs | [Senior Engineering Manager - Multichannel Commerce](https://www.arbeitnow.fr/jobs/companies/mirakllabs/senior-engineering-manager-multichannel-commerce-paris-256615) | Paris / Bordeaux | 2026-12-15 |
| Media | 51 | 🆕 | mirakllabs | [Senior Engineering Manager - Marketplace](https://www.arbeitnow.fr/jobs/companies/mirakllabs/senior-engineering-manager-marketplace-bordeaux-202193) | Bordeaux / Paris | 2026-12-15 |
| Media | 51 | 🆕 | mirakllabs | [Senior Engineering Manager Java](https://www.arbeitnow.fr/jobs/companies/mirakllabs/senior-engineering-manager-java-paris-466189) | Paris / Bordeaux | 2026-12-15 |
| Media | 51 | 🆕 | mirakllabs | [Senior Engineering Manager](https://www.arbeitnow.fr/jobs/companies/mirakllabs/senior-engineering-manager-bordeaux-250956) | Bordeaux / Paris | 2026-12-15 |
| Media | 51 |  | Thales | [Bid & Project Manager of Earth Observation programs H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Project-Manager-H-F_R0335745) | Toulouse | 2026-12-03 |
| Media | 51 | 🆕 | Planet | [Senior Director of Engineering - Civil Government and Commercial](https://job-boards.greenhouse.io/planetlabs/jobs/8324236) | Ljubljana, Slovenia / Berlin, Germany / Haarlem, Netherlands | 2026-10-27 |
| Media | 50 |  | Wayve | [Engineering Manager - Compute and Data Platform](https://jobs.ashbyhq.com/wayve/6ac4d9d0-f0e2-47a1-b0ef-712c9bde1d4d) | London, United Kingdom | 2026-11-04 |
| Bassa | 49 | 🆕 | Rivercell | [Senior Machine Learning Scientist - AI Virtual Cells](https://www.arbeitnow.fr/jobs/companies/rivercell/senior-machine-learning-scientist-ai-virtual-cells-paris-259131) | Paris | 2026-12-15 |
| Bassa | 49 |  | QinetiQ | [Inzpire - Geospatial Data Engineer](https://careers.qinetiq.com/inzpire/job/Lincoln-Inzpire-Geospatial-Data-Engineer-Engl/1465780833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Lincoln, England, United Kingdom | 2026-12-14 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Finland](https://jobs.ashbyhq.com/iceye/b6afce4f-317c-4154-82c6-dcd5fa9895ae) | Espoo | 2026-10-19 |
| Bassa | 49 |  | Wayve | [Principal Machine Learning Engineer, Driving Product](https://jobs.ashbyhq.com/wayve/9e02479e-88c0-4e01-bb43-993d9ad5d5c7) | London, United Kingdom | 2026-10-15 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Germany](https://jobs.ashbyhq.com/iceye/f1923306-9ffa-4b2f-bee3-c7472c711167) | Munich / Neuss / Berlin | 2026-08-21 |
| Bassa | 47 | 🆕 | Jobgether | [Lead AI Engineer](https://jobs.lever.co/jobgether/0b4a8349-f240-45ef-adcd-e94ef01b0469) | Germany / Romania / Switzerland / Spain / Italy / France / Netherland… | 2026-12-15 |
| Bassa | 45 | 🆕 | Lilt Corporate | [Research Scientist](https://www.arbeitnow.com/jobs/companies/lilt-corporate/remote-research-scientist-120472) | Remote | 2026-12-15 |
| Bassa | 45 |  | Planet | [Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8396499) | Ljubljana, Slovenia | 2026-11-24 |
| Bassa | 45 |  | Wayve | [Machine Learning Engineer, Synthetic Data](https://jobs.ashbyhq.com/wayve/b52585d5-ed8a-4ec8-90f5-2cd06b766e73) | London, United Kingdom | 2026-10-28 |
| Bassa | 45 |  | Wayve | [Tech Lead - Autonomy Performance, Robotaxi](https://jobs.ashbyhq.com/wayve/e457992b-17a7-44eb-8e08-0482a5632386) | London, United Kingdom | 2026-10-09 |
| Bassa | 45 |  | Thales | [Digital Ground Architect for Earth Observation](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Digital-Ground-Architect-for-Earth-Observation_R0322925-1) | Toulouse | Posted 30+ Days Ago |
| Bassa | 44 | 🆕 | Pigment | [Senior AI Scientist](https://www.arbeitnow.fr/jobs/companies/pigment/senior-ai-scientist-france-111168) | France | 2026-12-15 |
| Bassa | 44 | 🆕 | Mistral AI | [AI Scientist - AI4Science (Quantum Physics)](https://www.arbeitnow.fr/jobs/companies/mistralai/ai-scientist-ai4science-quantum-physics-paris-116872) | Paris | 2026-12-15 |
| Bassa | 44 |  | QinetiQ | [Naimuri - Technical Lead Defence](https://careers.qinetiq.com/job/Manchester-Naimuri-Technical-Lead-Defence-Engl/1452198533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-11-26 |
| Bassa | 43 | 🆕 | Datapao | [Senior AI Engineer (Databricks) - UK](https://www.arbeitnow.co.uk/jobs/companies/datapao/senior-ai-engineer-databricks-uk-384608) |  | 2026-12-15 |
| Bassa | 43 | 🆕 | Malt | [Senior Engineering Manager - Payment](https://www.arbeitnow.fr/jobs/companies/malt/senior-engineering-manager-payment-paris-372111) | Paris | 2026-12-15 |
| Bassa | 43 | 🆕 | Mistral AI | [AI Scientist, Robotics](https://www.arbeitnow.fr/jobs/companies/mistralai/ai-scientist-robotics-paris-39602) | Paris | 2026-12-15 |
| Bassa | 43 |  | Channable | [Senior Engineering Manager - Core](https://www.arbeitnow.nl/jobs/companies/channable/senior-engineering-manager-core-utrecht-406479) | Utrecht, Utrecht, Netherlands | 2026-12-14 |
| Bassa | 43 |  | Jobgether | [Staff Data Scientist](https://jobs.lever.co/jobgether/00dcf8e1-fa1b-4589-8183-284627f97840) | Germany / Ireland / Portugal / Spain / Netherlands / Austria / France… | 2026-12-09 |
| Bassa | 43 |  | Jobgether | [Engineering Manager](https://jobs.lever.co/jobgether/50b1fe35-6e7c-4574-8c4e-f441da691084) | Switzerland / Netherlands / Germany / UK / Spain / France | 2026-12-09 |
| Bassa | 43 |  | Wayve | [Lead Technical Program Manager, Data](https://jobs.ashbyhq.com/wayve/192550ad-e0f6-42d1-a704-414671527a05) | Sunnyvale, California USA / London, United Kingdom | 2026-10-02 |
| Bassa | 42 |  | Safran.AI | [Engineering Manager DevOps (H/F)](https://jobs.lever.co/safran-ai/9304b7d7-69c2-4e54-80cf-8cdd47fdb007) | Paris | 2026-11-24 |
| Bassa | 42 |  | Wayve | [Staff Machine Learning Engineer - Ops](https://jobs.ashbyhq.com/wayve/929b2cb4-a3da-4038-ab3c-62cf6f220adb) | London, United Kingdom | 2026-10-02 |
| Bassa | 41 | 🆕 | Getyourguide | [Data Science Manager, Activity Ranking](https://www.arbeitnow.com/jobs/companies/getyourguide/data-science-manager-activity-ranking-berlin-46154) | Berlin | 2026-12-15 |
| Bassa | 41 | 🆕 | Quantum-Systems GmbH | [Software Engineer - Perception (m/f/d)](https://www.arbeitnow.com/jobs/companies/quantum-systems-gmbh/software-engineer-perception-gilching-181887) | Gilching, Bayern, Germany | 2026-12-15 |
| Bassa | 40 | 🆕 | Jobgether | [Senior/Lead Salesforce AI Engineer](https://jobs.lever.co/jobgether/67cfa41d-3d47-404b-952b-70317f9f9faa) | UK / Germany / Italy / Netherlands | 2026-12-09 |
| Bassa | 39 | 🆕 | Airbus | [Onboard Safety Critical Software Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Onboard-Safety-Critical-Software-Engineer_JR10465132-1) | Getafe Area | 2026-12-16 |
| Bassa | 39 | 🆕 | Vinteden | [Senior Technical Program Manager, Frontend Technologies](https://www.arbeitnow.nl/jobs/companies/vinteden/senior-technical-program-manager-frontend-technologies-amsterdam-150272) | Amsterdam | 2026-12-15 |
| Bassa | 39 | 🆕 | Ppro | [Engineering Manager - Transaction Processing](https://www.arbeitnow.com/jobs/companies/ppro/engineering-manager-transaction-processing-berlin-408537) | Berlin | 2026-12-15 |
| Bassa | 39 |  | Planet | [Program Manager, German Civil Government](https://job-boards.greenhouse.io/planetlabs/jobs/8226128) | Berlin, Germany | 2026-09-30 |
| Bassa | 38 | 🆕 | Uncovr | [Data Scientist](https://www.arbeitnow.fr/jobs/companies/uncovr/data-scientist-paris-446765) | Paris | 2026-12-16 |
| Bassa | 38 | 🆕 | Quberesearchandtechnologies | [Senior Data Scientist - Agricultural Commodities](https://www.arbeitnow.ch/jobs/companies/quberesearchandtechnologies/senior-data-scientist-agricultural-commodities-geneva-286725) | Geneva | 2026-12-15 |
| Bassa | 38 |  | Jobgether | [Middle AI/ML Engineer](https://jobs.lever.co/jobgether/14a4a99c-de12-40b1-b445-74bfa6f7f69a) | Switzerland / UK / Germany / Netherlands / Spain / France / Ireland | 2026-12-11 |
| Bassa | 38 |  | Thales | [Artificial Intelligence Space Engineer](https://thales.wd3.myworkdayjobs.com/Careers/job/Roma/Artificial-Intelligence-Space-Engineer_R0210027) | Roma | Posted 30+ Days Ago |
| Bassa | 38 |  | Astroscale | [Computer Vision Engineer (M/F)](https://astroscale.bamboohr.com/careers/739) | France, Toulouse | non indicata |
| Bassa | 37 | 🆕 | Rolls-Royce | [Research Engineer - Physical AI and Computer Vision](https://rollsroyce.wd3.myworkdayjobs.com/professional/job/Derby/Research-Engineer---Physical-AI-and-Computer-Vision_JR6163731-1) | Derby | 2026-12-16 |
| Bassa | 37 | 🆕 | Jobgether | [Senior IT Project Manager – Technology Integration](https://jobs.lever.co/jobgether/3347d2f7-b418-4cfe-a6a3-3cb9fd44d8c9) | Spain / UK / Switzerland / Germany / Ireland / Netherlands / France | 2026-12-15 |
| Bassa | 37 | 🆕 | Rockstardevelopers GmbH | [ML Engineer / MLOps – Kubernetes-Betrieb und ML-Modelle in Produktion…](https://www.arbeitnow.com/jobs/companies/rockstardevelopers-gmbh/ml-engineer-mlops-kubernetes-betrieb-und-ml-modelle-in-produktion-python-stuttgart-135958) | Berlin | 2026-12-15 |
| Bassa | 37 | 🆕 | Jobgether | [Senior IT Infrastructure Project Manager – Active Directory / Windows…](https://jobs.lever.co/jobgether/0d6459de-17dc-4296-8b7b-dec9514dc9a6) | France / Netherlands / Spain / UK / Ireland / Germany / Switzerland | 2026-12-15 |
| Bassa | 37 |  | Boeing | [Software Engineer, Machine Learning (ML), (Associate, Experienced, or…](https://boeing.wd1.myworkdayjobs.com/EXTERNAL_CAREERS/job/USA---Berkeley-MO/Software-Engineer--Machine-Learning--ML----Associate--Experienced--or-Senior-_JR2026529341-1) | 2 Locations | 2026-12-12 |
| Bassa | 37 |  | Airbus | [SAR Systems Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Portsmouth/Systems-Engineer_JR10433681) | Portsmouth | 2026-12-09 |
| Bassa | 37 |  | Safran.AI | [AI Engineer (H/F)](https://jobs.lever.co/safran-ai/866e50ff-b50d-4f57-9725-ce42f3008f05) | Paris | 2026-11-19 |
| Bassa | 37 |  | Wayve | [Staff Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/000a7973-cec6-401c-818a-06781f1f6644) | London, United Kingdom | 2026-10-14 |
| Bassa | 37 |  | Wayve | [Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/82f389e1-b856-4157-ab24-f83f467329e5) | London, United Kingdom | 2026-10-05 |
| Bassa | 37 |  | Wayve | [Staff Validation Systems Engineer, AI Validation](https://jobs.ashbyhq.com/wayve/eef6a32a-f223-4072-8db0-6bf1ca03f3c7) | London, United Kingdom | 2026-10-03 |
| Bassa | 37 |  | Thales | [Ingénieur Docteur en traitement du signal RADAR-SAR H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Docteur-en-traitement-du-signal-RADAR-SAR-H-F_R0324957-1) | Elancourt | Posted 30+ Days Ago |
| Bassa | 36 |  | Airbus | [Thèse CIFRE : Réduction de dimension non linéaire et Machine Learning…](https://ag.wd3.myworkdayjobs.com/Airbus/job/Paris-Area/Thse-CIFRE---Rduction-de-dimension-non-linaire-et-Machine-Learning-pour-la-simulation-numrique--H-F-_JR10459513-1) | Paris Area | 2026-12-15 |
| Bassa | 35 | 🆕 | Decathlontechnology | [Engineering Manager – Customs & Compliance (Permanent - CDI) (f/m/d) …](https://www.arbeitnow.fr/jobs/companies/decathlontechnology/engineering-manager-customs-compliance-permanent-cdi-3551-france-decathlon-digital-paris-paris-219571) | Paris, Paris | 2026-12-15 |
| Bassa | 35 | 🆕 | Ppro | [Engineering Manager - Local Payments](https://www.arbeitnow.com/jobs/companies/ppro/engineering-manager-local-payments-berlin-385644) | Berlin | 2026-12-15 |
| Bassa | 35 |  | Jobgether | [Senior Software Engineer (AI Tooling Platform)](https://jobs.lever.co/jobgether/2716e776-ece3-4d05-a8d7-92a44c99763c) | Ireland / Netherlands / Spain / UK / Switzerland / France / Germany | 2026-12-14 |
| Bassa | 35 |  | Isar Aerospace | [Senior Program Manager, Avionics (m/f/d)](https://job-boards.eu.greenhouse.io/isaraerospace/jobs/5060251101) | Parsdorf, Bavaria, Germany | 2026-12-07 |
| Bassa | 34 | 🆕 | Airbus | [Airbus On Board - Structures Assembler / Electrical Installer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Mobile-Area-AL/Airbus-On-Board---Structures-Assembler---Electrical-Installer_JR10466115) | Mobile Area, AL | 2026-12-16 |
| Bassa | 34 | 🆕 | Jobgether | [Senior AI Engineer - Resource Navigation & Agent Systems](https://jobs.lever.co/jobgether/1615ffa0-5af3-4e46-9816-c3a6b5542387) | Germany / Switzerland / Spain / Ireland / Netherlands / France / UK | 2026-12-15 |
| Bassa | 34 |  | Airbus | [Geospatial Commercial & Bid Manager](https://ag.wd3.myworkdayjobs.com/Airbus/job/Barcelona/Geospatial-Commercial---Bid-Manager_JR10350385) | Barcelona | Posted 30+ Days Ago |
| Bassa | 33 | 🆕 | INDG | [Senior Creative Project Manager](https://www.arbeitnow.nl/jobs/companies/indg/remote-senior-creative-project-manager-amsterdam-371582) | Remote job | 2026-12-15 |
| Bassa | 33 |  | Airbus | [Senior Artificial Intelligence/Machine Learning Engineer (d/f/m)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Ulm-Area/Senior-Artificial-Intelligence-Machine-Learning-Engineer--d-f-m-_JR10443053-1) | Ulm Area | 2026-11-25 |
| Bassa | 32 | 🆕 | autoscout24 | [Engineering Manager - Data Platform (m/f/d)](https://www.arbeitnow.com/jobs/companies/autoscout24/engineering-manager-data-platform-120158) |  | 2026-12-16 |
| Bassa | 32 | 🆕 | Taskray | [Staff Applied AI Scientist](https://www.arbeitnow.com/jobs/companies/taskray/remote-staff-applied-ai-scientist-449442) | Remote | 2026-12-15 |
| Bassa | 32 |  | GE Aerospace | [Senior Director - Manufacturing AI Leader](https://geaerospace.wd5.myworkdayjobs.com/GE_ExternalSite/job/Remote/Senior-Director---Manufacturing-AI-Leader_R5044364-1) | Remote | 2026-12-12 |
| Bassa | 32 |  | Jobgether | [(Contractor) Software Engineering Manager](https://jobs.lever.co/jobgether/aa8966f0-7a13-4a7a-b29a-92dba1c9efc0) | Italy | 2026-12-09 |
| Bassa | 32 |  | Boeing | [AI Technical Lead](https://boeing.wd1.myworkdayjobs.com/EXTERNAL_CAREERS/job/USA---Denver-CO/AI-Technical-Lead_JR2026529769-1) | 2 Locations | 2026-12-05 |
| Bassa | 32 |  | Northrop Grumman | [Principal Data Scientist - Machine Learning](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-California-San-Diego/Principal-Data-Scientist---Machine-Learning_R10258252-1) | 2 Locations | 2026-12-03 |
| Bassa | 32 |  | Thales | [Tech Lead IA F/H](https://thales.wd3.myworkdayjobs.com/Careers/job/Vlizy-Villacoublay/Tech-Lead-IA-F-H_R0344884-1) | Vélizy-Villacoublay | 2026-11-19 |
| Bassa | 32 |  | Wayve | [Release Manager - AI Models](https://jobs.ashbyhq.com/wayve/c8056c08-472a-4d64-8d69-a6520083bf80) | London, United Kingdom | 2026-10-21 |
| Bassa | 32 |  | RTX | [Principal Data Scientist & Machine Learning Researcher](https://globalhr.wd5.myworkdayjobs.com/REC_RTX_Ext_Gateway/job/Gloucester-South-Gloucestershire/Principal-Data-Scientist---Machine-Learning-Researcher_01804570) | 3 Locations | Posted 30+ Days Ago |
| Bassa | 31 | 🆕 | Mistral AI | [AI Scientist, Agentic CAD (AI4Engineering)](https://www.arbeitnow.fr/jobs/companies/mistralai/ai-scientist-agentic-cad-ai4engineering-paris-452447) | Paris | 2026-12-15 |
| Bassa | 30 | 🆕 | Jobgether | [Senior AI / Agent Engineer / NDA](https://jobs.lever.co/jobgether/b5e8bff3-77ec-4f82-9a4f-61eb7c16c27e) | Germany | 2026-12-16 |
| Bassa | 30 | 🆕 | mirakllabs | [Senior AI Engineer](https://www.arbeitnow.fr/jobs/companies/mirakllabs/senior-ai-engineer-paris-189861) | Paris | 2026-12-15 |
| Bassa | 30 |  | Jobgether | [Project Manager](https://jobs.lever.co/jobgether/f970bae8-8d6a-40d3-9cdf-0b4e23c0cf9d) | Italy | 2026-12-10 |
| Bassa | 30 |  | Airbus | [Spécialiste principal – Optimisation des agents IA et capture des con…](https://ag.wd3.myworkdayjobs.com/Airbus/job/Mirabel/Spcialiste-principal---Optimisation-des-agents-IA-et-capture-des-connaissances---Senior-Specialist---AI-Agent-Optimization---Knowledge-Capture_JR10464280) | Mirabel | 2026-12-10 |
| Bassa | 30 |  | Wayve | [Applied Scientist/Machine Learning Engineer, Gaia](https://jobs.ashbyhq.com/wayve/5d3baafc-4af6-47db-91a0-ee5cb2cf3e04) | London, United Kingdom | 2026-10-02 |
| Bassa | 30 |  | ClearSpace | [On-board Data Handling Engineer](https://clearspace.bamboohr.com/careers/81) | London, London, City of | non indicata |

⚠️ Fonti in errore (1): Open Cosmos · Teamtailor. Dettagli nel foglio *Fonti*.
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
