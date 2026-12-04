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
_Aggiornato il 04/12/2026 08:14 (ora di Roma) · 150 offerte in linea con il profilo su 12191 scaricate · **3 alta**, 55 media, 92 bassa · **42 nuove**_

Filtri e ordinamento: [`docs/index.html`](docs/index.html) · Excel: [`docs/offerte.xlsx`](docs/offerte.xlsx)

| Priorità | Score | | Azienda | Ruolo | Sede | Pubblicata |
|---|---:|---|---|---|---|---|
| Alta | 83 | 🆕 | ESA | [EO Atmospheric Scientist](https://jobs.esa.int/job/Frascati-EO-Atmospheric-Scientist/1462958633/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-12-03 |
| Alta | 81 |  | ICEYE | [Senior Software Engineer - SAR Processing Platform](https://jobs.ashbyhq.com/iceye/3662acb4-316e-4b9b-aa2d-71ba9f84a85d) | Espoo | 2026-11-13 |
| Alta | 78 |  | ESA | [Earth Observation Campaign Scientist](https://jobs.esa.int/job/Noordwijk-Earth-Observation-Campaign-Scientist/1458757833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-11-19 |
| Media | 73 |  | Jobgether | [Computer Vision Engineer – Features & Products - Remote (San Diego)](https://jobs.lever.co/jobgether/14e6b28e-d2e6-40a9-ad88-7c923bcc3abb) | San Diego | 2026-12-01 |
| Media | 73 |  | ICEYE | [Engineering Team Lead, Flood Observation](https://jobs.ashbyhq.com/iceye/2b6f4ed5-daee-4c4e-aa8f-1a441b600c45) | Espoo | 2026-11-23 |
| Media | 73 |  | ESA | [ERS-EO/Downstream Ground System Engineer](https://jobs.esa.int/job/Frascati-ERS-EODownstream-Ground-System-Engineer/1458807533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-11-19 |
| Media | 73 |  | ICEYE | [Software Engineer - SAR Processing Platform](https://jobs.ashbyhq.com/iceye/de792d17-acf3-4c8a-bf3f-f582ad84ea0a) | Espoo | 2026-11-13 |
| Media | 73 |  | ICEYE | [Mission Management Team Lead](https://jobs.ashbyhq.com/iceye/bcb9940b-58cd-4c23-8671-7b67f011d07d) | Espoo | 2026-11-11 |
| Media | 73 |  | ICEYE | [AIT Engineering Team Lead](https://jobs.ashbyhq.com/iceye/471cf438-9c29-4167-9c18-be4cc5f4e115) | Lisbon / Warsaw | 2026-08-14 |
| Media | 72 | 🆕 | Graphcore | [Machine Learning Engineering Manager](https://www.arbeitnow.co.uk/jobs/companies/graphcore/machine-learning-engineering-manager-bristol-london-99883) | Bristol; London | 2026-12-03 |
| Media | 72 | 🆕 | ICEYE | [Production Team Lead](https://jobs.ashbyhq.com/iceye/0eb95e83-1fa9-4055-bfc9-93a70d680c91) | Warsaw | 2026-12-03 |
| Media | 71 | 🆕 | Woven By Toyota | [Senior Machine Learning Engineer, MLOps](https://www.arbeitnow.co.uk/jobs/companies/woven-by-toyota/senior-machine-learning-engineer-mlops-london-250074) | London | 2026-12-04 |
| Media | 71 |  | Open Cosmos | [Edge Computing Software Engineer, Earth Observation](https://careers.open-cosmos.com/jobs/8478374-edge-computing-software-engineer-earth-observation) | Didcot, United Kingdom | 2026-09-30 |
| Media | 70 |  | Leaf Space | [Project Manager – ESA/EU/ASI Space Projects](https://leafspace.teamtailor.com/jobs/8638002-project-manager-esa-eu-asi-space-projects) | Lomazzo, Italy | 2026-10-29 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist (H/F)](https://jobs.lever.co/safran-ai/f272d7d4-d63f-4d13-947f-b572fd974d80) | Paris | 2026-11-13 |
| Media | 68 |  | Wayve | [Principal Machine Learning Engineer GAIA](https://jobs.ashbyhq.com/wayve/e781b706-4494-472d-8831-74140ad1a10e) | London, United Kingdom | 2026-10-06 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist - IMINT (H/F)](https://jobs.lever.co/safran-ai/5875c7a8-54f8-4e6f-bc6e-1e3a5a3e8ae8) | Paris | 2026-09-14 |
| Media | 67 |  | Hydrosat | [Engineering Manager, Applied Analytics](https://careers.hydrosat.com/o/engineering-manager-applied-analytics) | Remote job | 2026-11-11 |
| Media | 67 |  | Wayve | [Senior Machine Learning Engineer, ADAS](https://jobs.ashbyhq.com/wayve/e43c1c44-787e-471b-89fb-ff986c3ab588) | London, United Kingdom | 2026-10-16 |
| Media | 65 |  | Scandit | [Senior Backend Engineer (Python) - Computer Vision Platform](https://www.scandit.com/careers/job-description/?gh_jid=8437325) | Germany / Tampere / Zurich / UK | 2026-12-02 |
| Media | 65 |  | Eutelsat OneWeb | [Data Engineering Manager](https://careers.eutelsat.com/job/London-Data-Engineering-Manager-E18RU/1378948957/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | London, GB, E18RU | 2026-12-01 |
| Media | 65 |  | ICEYE | [Staff Image Processing Engineer](https://jobs.ashbyhq.com/iceye/5613d6f6-24be-4ebf-9b0e-a2284fd21650) | Warsaw | 2026-11-24 |
| Media | 64 |  | LiveEO | [Geospatial Software Engineer (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2864893) | LiveEO GmbH Berlin Office (Hybrid) | 2026-10-28 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Peripheral Services](https://jobs.lever.co/loftorbital/e2428032-ee1a-4e34-a331-914aea52a93f) | Toulouse, Occitanie | 2026-09-22 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Hyperdrive](https://jobs.lever.co/loftorbital/9182f41f-2d8c-48ff-b914-49a408426e9e) | Toulouse, Occitanie | 2026-09-22 |
| Media | 63 | 🆕 | Woven By Toyota | [Machine Learning Engineer, MLOps](https://www.arbeitnow.co.uk/jobs/companies/woven-by-toyota/machine-learning-engineer-mlops-london-496407) | London | 2026-12-04 |
| Media | 62 |  | ICEYE | [GIS Analyst](https://jobs.ashbyhq.com/iceye/dfa0bbaf-5c61-4127-a2e8-e55d06769a1d) | Espoo | 2026-11-30 |
| Media | 62 |  | Airbus | [Synthetic Aperture Radar (SAR) Performance Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Synthetic-Aperture-Radar--SAR--Performance-Engineer_JR10448575-1) | Getafe Area | 2026-11-05 |
| Media | 61 |  | ICEYE | [Senior MLOps Engineer, ISR](https://jobs.ashbyhq.com/iceye/89154c8e-6501-4012-b71b-8c6711588ffb) | Berlin | 2026-10-05 |
| Media | 60 | 🆕 | Graphcore | [Senior Machine Learning Engineer (Large Systems)](https://www.arbeitnow.co.uk/jobs/companies/graphcore/senior-machine-learning-engineer-large-systems-cambridge-370243) | Cambridge / London / Bristol | 2026-12-03 |
| Media | 60 |  | Airbus | [Earth Observation Satellite System Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Earth-Observation-Satellite-System-Engineer_JR10423783) | Getafe Area | Posted 30+ Days Ago |
| Media | 59 | 🆕 | Jobgether | [Group engineering manager of ML & AI Platform](https://jobs.lever.co/jobgether/c2b4da8d-9742-4402-b91c-0dd6016acd0f) | Germany | 2026-12-04 |
| Media | 59 |  | Planet | [Senior Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8306456) | Berlin, Germany | 2026-10-27 |
| Media | 58 |  | LiveEO | [Senior Project Manager (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2873911) | LiveEO GmbH Berlin (Onsite) | 2026-11-03 |
| Media | 57 |  | Jobgether | [Senior Data Scientist](https://jobs.lever.co/jobgether/8aa3363f-5557-4d3a-b2e9-2f6f348503f8) | Sweden | 2026-11-30 |
| Media | 57 |  | Helsing | [Staff AI Research Engineer -  3D Computer Vision](https://helsing.ai/jobs/5028718101?gh_jid=5028718101) | Munich - Berlin - London - Paris | 2026-11-06 |
| Media | 57 |  | Wayve | [Senior Machine Learning Engineer, AV Core](https://jobs.ashbyhq.com/wayve/c65879b5-065c-4c29-87ae-3b74f4be2f98) | London, United Kingdom | 2026-10-02 |
| Media | 56 |  | Thales | [Bid & Project Manager of Earth Observation programs H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Project-Manager-H-F_R0335745) | Toulouse | 2026-12-03 |
| Media | 56 |  | Wayve | [Principal Research Scientist – Multimodal Reasoning & Embodied AI](https://jobs.ashbyhq.com/wayve/a4bd512b-36de-4a28-96b4-80e6b056ee4b) | Sunnyvale, California USA / London, United Kingdom | 2026-11-10 |
| Media | 56 |  | Wayve | [Engineering Manager, Runtime Platform, Robot Software](https://jobs.ashbyhq.com/wayve/34758430-ea52-4ebd-a850-0ea518a41385) | London, United Kingdom | 2026-10-02 |
| Media | 55 |  | Jobgether | [Staff Engineer/ Tech Lead](https://jobs.lever.co/jobgether/b30dbe80-47a7-46ac-89de-f54ce74968dc) | Switzerland | 2026-12-02 |
| Media | 55 |  | Jobgether | [Technical Project Manager (Managed Kubernetes)](https://jobs.lever.co/jobgether/147d3f58-4d42-4279-b521-12e52f4f68d3) | France / Switzerland / Germany / Netherlands | 2026-11-30 |
| Media | 55 |  | Wayve | [Engineering Manager, Experiment Platform, Robot Software](https://jobs.ashbyhq.com/wayve/438bc870-6abc-42a2-be78-1bc746a56a90) | London, United Kingdom | 2026-10-19 |
| Media | 55 |  | ICEYE | [Program Manager - Germany](https://jobs.ashbyhq.com/iceye/4470b416-a308-41a3-a967-293389b62beb) | Berlin / Munich | 2026-10-06 |
| Media | 54 | 🆕 | Imc | [Graduate Deep Learning Researcher  - London](https://www.arbeitnow.co.uk/jobs/companies/imc/graduate-deep-learning-researcher-london-372417) | London | 2026-12-03 |
| Media | 54 |  | Jobgether | [Machine Learning Scientist](https://jobs.lever.co/jobgether/f7dc43fb-4f26-453c-a878-8aa814608915) | Romania | 2026-12-01 |
| Media | 54 |  | Jobgether | [Engineering Manager - Payroll](https://jobs.lever.co/jobgether/e73979c2-586f-42e6-a55c-a5bfda43ec05) | UK | 2026-11-30 |
| Media | 54 |  | ESA | [FORUM Project Manager](https://jobs.esa.int/job/Noordwijk-FORUM-Project-Manager/1458816433/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-11-19 |
| Media | 54 |  | Wayve | [Engineering Manager, Data Enrichment](https://jobs.ashbyhq.com/wayve/f0c54810-4391-4965-93ca-2000a24199b6) | London, United Kingdom | 2026-10-14 |
| Media | 53 | 🆕 | Harmattan Ai | [Machine Learning Engineer (Detect & Track Distillation)](https://www.arbeitnow.ch/jobs/companies/harmattan-ai/machine-learning-engineer-detect-track-distillation-zurich-187042) | Zurich / Lausanne | 2026-12-03 |
| Media | 52 | 🆕 | Prosus | [Senior Machine Learning Engineer – LLMs](https://www.arbeitnow.nl/jobs/companies/prosus/senior-machine-learning-engineer-llms-amsterdam-394348) | Amsterdam | 2026-12-03 |
| Media | 52 |  | ICEYE | [Lead, AI Hardware Design Skunkworks](https://jobs.ashbyhq.com/iceye/7270373f-9e9c-4608-b492-39afa380fb48) | Valencia | 2026-11-11 |
| Media | 52 |  | Wayve | [Tech Lead - Remote Assist, Robotaxi](https://jobs.ashbyhq.com/wayve/bdf6686e-52e9-45b6-9cf3-3de9645a9b04) | London, United Kingdom | 2026-10-04 |
| Media | 51 | 🆕 | Skdse | [GNC / Autopilot Engineering Manager (All Genders)](https://www.arbeitnow.com/jobs/companies/skdse/gnc-autopilot-engineering-manager-all-genders-191561) |  | 2026-12-03 |
| Media | 51 |  | Jobgether | [Senior Engineering Manager](https://jobs.lever.co/jobgether/5670ec9b-541d-4a59-b42b-48e24fe3638c) | Belgium / Austria | 2026-11-30 |
| Media | 51 | 🆕 | Planet | [Senior Director of Engineering - Civil Government and Commercial](https://job-boards.greenhouse.io/planetlabs/jobs/8324236) | Ljubljana, Slovenia / Haarlem, Netherlands / Berlin, Germany | 2026-10-27 |
| Media | 50 | 🆕 | Planet | [Data Scientist, Product](https://job-boards.greenhouse.io/planetlabs/jobs/8433106) | Graz, Austria / Ljubljana, Slovenia / Haarlem, Netherlands | 2026-12-01 |
| Media | 50 |  | Wayve | [Engineering Manager - Compute and Data Platform](https://jobs.ashbyhq.com/wayve/6ac4d9d0-f0e2-47a1-b0ef-712c9bde1d4d) | London, United Kingdom | 2026-11-04 |
| Bassa | 49 |  | Jobgether | [Expert AI Engineer](https://jobs.lever.co/jobgether/6ebff4e5-14ce-4b0b-b25f-c67299ee8f72) | Poland | 2026-11-30 |
| Bassa | 49 |  | Jobgether | [Staff DevOps Engineer, AI Security](https://jobs.lever.co/jobgether/1f1d710f-a2b1-4f8e-a997-bfab528dd22e) | Netherlands | 2026-11-27 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Finland](https://jobs.ashbyhq.com/iceye/b6afce4f-317c-4154-82c6-dcd5fa9895ae) | Espoo | 2026-10-19 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Portugal](https://jobs.ashbyhq.com/iceye/2ef68fcc-6ce8-476e-8c94-6e7b099842e9) | Lisbon / Portugal | 2026-10-15 |
| Bassa | 49 |  | Wayve | [Principal Machine Learning Engineer, Driving Product](https://jobs.ashbyhq.com/wayve/9e02479e-88c0-4e01-bb43-993d9ad5d5c7) | London, United Kingdom | 2026-10-15 |
| Bassa | 49 |  | Planet | [Senior Engineering Program Manager](https://job-boards.greenhouse.io/planetlabs/jobs/8221607) | Berlin, Germany | 2026-09-23 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Germany](https://jobs.ashbyhq.com/iceye/f1923306-9ffa-4b2f-bee3-c7472c711167) | Munich / Neuss / Berlin | 2026-08-21 |
| Bassa | 48 | 🆕 | Jobgether | [Engineering Manager - Data API](https://jobs.lever.co/jobgether/1933065c-6775-419e-86b1-d04963380b9c) | South Africa / Sweden / Switzerland / Germany / Poland / Italy / Belg… | 2026-12-03 |
| Bassa | 48 | 🆕 | Jobgether | [Generative AI Specialist (content creation platform)](https://jobs.lever.co/jobgether/11b86d19-0e49-4611-8167-ec0a0224a00b) | Romania / UK / Switzerland / Netherlands / Portugal / France / Irelan… | 2026-12-03 |
| Bassa | 48 | 🆕 | Jobgether | [Engineering Manager - Warehouse](https://jobs.lever.co/jobgether/0d74e560-aac9-4dbb-adf2-d70a48df9867) | Germany / Czechia / Hungary / Argentina / Poland / Estonia / Kenya / … | 2026-12-03 |
| Bassa | 47 |  | Jobgether | [Engineering Manager](https://jobs.lever.co/jobgether/c81e9b0a-ec2a-4934-a5f3-15d56f3a7f5b) | Poland | 2026-11-30 |
| Bassa | 46 | 🆕 | Doctolib | [Engineering Manager – Data Transformation (x/f/m)](https://www.arbeitnow.fr/jobs/companies/doctolib/engineering-manager-data-transformation-levallois-perret-486647) | Paris | 2026-12-03 |
| Bassa | 46 | 🆕 | DeepHealth | [Senior Machine Learning Engineer, ML Platform](https://www.arbeitnow.fr/jobs/companies/deephealth/senior-machine-learning-engineer-ml-platform-paris-452091) | Paris, Île-de-France, France | 2026-12-03 |
| Bassa | 46 |  | Jobgether | [Team Lead: Engineers - Remote (Chicago)](https://jobs.lever.co/jobgether/464ef6ee-c9b6-4b83-ae4f-7df7861f8ad2) | Chicago | 2026-12-01 |
| Bassa | 46 |  | Jobgether | [Technical Lead (AWS & AI Engineering) Remote (Philadelphia)](https://jobs.lever.co/jobgether/1ab7d239-5e2a-4dc0-8ad0-c5bf431303e8) | Philadelphia | 2026-12-01 |
| Bassa | 46 |  | Jobgether | [Principal Software Engineer (Cloud and AI Platforms) - Remote (Dallas)](https://jobs.lever.co/jobgether/6fd64f4d-86db-4c87-b6ca-1d0f3276ce49) | Dallas | 2026-11-30 |
| Bassa | 46 |  | Jobgether | [Senior Data Scientist - Research EU/UK (m/f/x)](https://jobs.lever.co/jobgether/30efe880-0fd1-49b9-8181-5ac2c4b44185) | Germany | 2026-11-27 |
| Bassa | 45 | 🆕 | Elastic | [Software Engineering Manager - Search Relevance - Elasticsearch](https://www.arbeitnow.ch/jobs/companies/elastic/software-engineering-manager-search-relevance-elasticsearch-476935) |  | 2026-12-03 |
| Bassa | 45 | 🆕 | Holidu | [Team Lead Payments & Risk (all genders)](https://www.arbeitnow.com/jobs/companies/holidu/team-lead-payments-risk-all-genders-munich-153300) | Munich | 2026-12-03 |
| Bassa | 45 |  | Jobgether | [Senior Director – Lead Architect (Agentic AI & Agentic Commerce Archi…](https://jobs.lever.co/jobgether/7a16b693-16a8-4718-b725-2d64b747db7e) | Spain | 2026-12-02 |
| Bassa | 45 |  | Planet | [Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8396499) | Ljubljana, Slovenia | 2026-11-24 |
| Bassa | 45 |  | Wayve | [Machine Learning Engineer, Synthetic Data](https://jobs.ashbyhq.com/wayve/b52585d5-ed8a-4ec8-90f5-2cd06b766e73) | London, United Kingdom | 2026-10-28 |
| Bassa | 45 |  | Wayve | [Tech Lead - Autonomy Performance, Robotaxi](https://jobs.ashbyhq.com/wayve/e457992b-17a7-44eb-8e08-0482a5632386) | London, United Kingdom | 2026-10-09 |
| Bassa | 45 |  | Thales | [Digital Ground Architect for Earth Observation](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Digital-Ground-Architect-for-Earth-Observation_R0322925-1) | Toulouse | Posted 30+ Days Ago |
| Bassa | 44 |  | QinetiQ | [Naimuri - Technical Lead Defence](https://careers.qinetiq.com/job/Manchester-Naimuri-Technical-Lead-Defence-Engl/1452198533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-11-26 |
| Bassa | 44 |  | Open Cosmos | [Project Manager, Software Engineering](https://careers.open-cosmos.com/jobs/8751178-project-manager-software-engineering) | Didcot, United Kingdom / Pallini, Greece / Barcelona, Spain / Coimbra… | 2026-11-16 |
| Bassa | 44 |  | Loft Orbital | [Full Stack Engineer - AI Marketplace](https://jobs.lever.co/loftorbital/f5f9edbc-3e8c-4eb3-b757-25cfcbf8e7fa) | Toulouse, Occitanie | 2026-09-07 |
| Bassa | 43 | 🆕 | Alephalpha | [Senior AI Researcher- Pre-training (f/m/d)](https://www.arbeitnow.com/jobs/companies/alephalpha/senior-ai-researcher-pre-training-heidelberg-396505) | Heidelberg | 2026-12-03 |
| Bassa | 43 |  | Jobgether | [Media Buyer Team Lead (FB) / Partner Company](https://jobs.lever.co/jobgether/08422713-3330-445c-ac50-0fbee49478ec) | Netherlands / Portugal / France / Switzerland / Germany | 2026-12-02 |
| Bassa | 43 |  | Jobgether | [Tech Lead – Full Stack - Transport - Nantes](https://jobs.lever.co/jobgether/78f3e42f-e595-4fd5-b1db-2a117a94abea) | France | 2026-12-02 |
| Bassa | 43 |  | Jobgether | [Engineering Manager – Customer Experience](https://jobs.lever.co/jobgether/48771e61-2c45-43e8-ac83-f18ec06dd153) | Argentina / Colombia | 2026-11-30 |
| Bassa | 43 | 🆕 | Jobgether | [Head of Data & Analytics (iGaming)](https://jobs.lever.co/jobgether/3fe4d00a-4a2e-4660-b282-fe9e00d3ddd6) | UK / Netherlands / Switzerland / Spain / Germany / Italy / Portugal | 2026-11-27 |
| Bassa | 43 |  | Wayve | [Lead Technical Program Manager, Data](https://jobs.ashbyhq.com/wayve/192550ad-e0f6-42d1-a704-414671527a05) | Sunnyvale, California USA / London, United Kingdom | 2026-10-02 |
| Bassa | 43 |  | Astroscale | [Senior Computer Vision Engineer](https://astroscale.bamboohr.com/careers/689) | Oxfordshire UK, Didcot | non indicata |
| Bassa | 42 |  | Airbus | [SAR Systems Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Portsmouth/Systems-Engineer_JR10433681) | Portsmouth | 2026-12-04 |
| Bassa | 42 | 🆕 | virtual7 GmbH | [AI Solution Architect (m/w/d)](https://www.arbeitnow.com/jobs/companies/virtual7-gmbh/remote-ai-solution-architect-nurnberg-mittelfranken-327827) | Homeoffice | 2026-12-03 |
| Bassa | 42 | 🆕 | Prosus | [Machine Learning Engineer - LLMs](https://www.arbeitnow.nl/jobs/companies/prosus/machine-learning-engineer-llms-amsterdam-257527) | Amsterdam | 2026-12-03 |
| Bassa | 42 |  | Safran.AI | [Engineering Manager DevOps (H/F)](https://jobs.lever.co/safran-ai/9304b7d7-69c2-4e54-80cf-8cdd47fdb007) | Paris | 2026-11-24 |
| Bassa | 42 |  | Wayve | [Staff Machine Learning Engineer - Ops](https://jobs.ashbyhq.com/wayve/929b2cb4-a3da-4038-ab3c-62cf6f220adb) | London, United Kingdom | 2026-10-02 |
| Bassa | 41 | 🆕 | Fleek | [Head of Data](https://www.arbeitnow.co.uk/jobs/companies/fleek/head-of-data-london-7778) | London | 2026-12-03 |
| Bassa | 41 | 🆕 | Alephalpha | [AI Researcher - Pre-training (f/m/d)](https://www.arbeitnow.com/jobs/companies/alephalpha/ai-researcher-pre-training-berlin-195875) | Berlin | 2026-12-03 |
| Bassa | 41 | 🆕 | Nebius | [Senior Applied Scientist, Efficient LLM Inference & Model Optimization](https://www.arbeitnow.ch/jobs/companies/nebius/senior-applied-scientist-efficient-llm-inference-model-optimization-zurich-132228) | Zurich | 2026-12-02 |
| Bassa | 41 |  | Jobgether | [Clinical Lead Project Manager](https://jobs.lever.co/jobgether/b01aa2c5-6cf5-4b91-a406-62f6fd04cd9c) | Greece | 2026-11-30 |
| Bassa | 40 | 🆕 | Deliveroo | [Senior Machine Learning Engineer - Search](https://www.arbeitnow.co.uk/jobs/companies/deliveroo/senior-machine-learning-engineer-search-london-310257) | London, England, United Kingdom | 2026-12-03 |
| Bassa | 40 | 🆕 | Vesoma | [AI Engineer - Large Scale Pre-Training](https://www.arbeitnow.com/jobs/companies/vesoma/ai-engineer-large-scale-pre-training-garching-bei-munchen-97759) | Munich | 2026-12-03 |
| Bassa | 40 |  | Jobgether | [Senior AI Engineer](https://jobs.lever.co/jobgether/e157dd36-aec8-461d-8525-227e230c38ac) | Bulgaria | 2026-11-30 |
| Bassa | 39 | 🆕 | Mistral AI | [Applied AI Engineer](https://www.arbeitnow.fr/jobs/companies/mistralai/applied-ai-engineer-paris-437272) | Paris | 2026-12-03 |
| Bassa | 39 |  | Jobgether | [Head of Data Warehouse (gn)](https://jobs.lever.co/jobgether/8ef78cfe-583a-4fae-befc-c754b9b812b7) | Germany | 2026-12-02 |
| Bassa | 39 |  | Jobgether | [Senior DevOps Engineer — AI-Native Automation Platforms](https://jobs.lever.co/jobgether/65328240-ba24-49a3-b8a8-fe3fb2e0a9aa) | Belgium / Italy / South Africa / Nigeria | 2026-12-01 |
| Bassa | 39 |  | Jobgether | [Engineering Manager - Frontend - Consumer](https://jobs.lever.co/jobgether/7fc3f08c-9772-45d2-a356-92f0b8c7112a) | Switzerland | 2026-11-30 |
| Bassa | 39 |  | Jobgether | [Senior Applied Scientist - Remote (Portland)](https://jobs.lever.co/jobgether/e7d21bae-6600-4af9-a50e-ca9baa2c507b) | Portland | 2026-11-27 |
| Bassa | 39 |  | Jobgether | [Senior Applied Scientist - Remote (Philadelphia)](https://jobs.lever.co/jobgether/f3e9b1f4-d23f-45c6-8fcc-0ac1f617cd1c) | Philadelphia | 2026-11-27 |
| Bassa | 39 |  | Planet | [Program Manager, German Civil Government](https://job-boards.greenhouse.io/planetlabs/jobs/8226128) | Berlin, Germany | 2026-09-30 |
| Bassa | 38 |  | QinetiQ | [Technical Lead](https://careers.qinetiq.com/job/Manchester-Technical-Lead-Engl/1266596701/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-11-08 |
| Bassa | 38 |  | Thales | [Artificial Intelligence Space Engineer](https://thales.wd3.myworkdayjobs.com/Careers/job/Roma/Artificial-Intelligence-Space-Engineer_R0210027) | Roma | Posted 30+ Days Ago |
| Bassa | 38 |  | Astroscale | [Computer Vision Engineer (M/F)](https://astroscale.bamboohr.com/careers/739) | France, Toulouse | non indicata |
| Bassa | 37 | 🆕 | Sohohouseco | [Lead Data Scientist](https://www.arbeitnow.co.uk/jobs/companies/sohohouseco/lead-data-scientist-london-487573) | London | 2026-12-03 |
| Bassa | 37 | 🆕 | Imc | [Principal Research Scientist - Machine Learning](https://www.arbeitnow.co.uk/jobs/companies/imc/principal-research-scientist-machine-learning-london-42962) | London | 2026-12-03 |
| Bassa | 37 | 🆕 | Northrop Grumman | [Principal Data Scientist - Machine Learning](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-California-San-Diego/Principal-Data-Scientist---Machine-Learning_R10258252-1) | 2 Locations | 2026-12-03 |
| Bassa | 37 |  | Jobgether | [Contractor - Senior Project Manager (Data)](https://jobs.lever.co/jobgether/7486896c-1ed3-4c38-a1eb-99b5cf662bd9) | UK | 2026-11-30 |
| Bassa | 37 |  | Jobgether | [Senior IT Project Manager - Commercial Transformation & eCommerce (Ph…](https://jobs.lever.co/jobgether/43a237c2-378c-46c8-ae92-d833341db792) | Poland | 2026-11-30 |
| Bassa | 37 |  | Wayve | [Staff Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/000a7973-cec6-401c-818a-06781f1f6644) | London, United Kingdom | 2026-10-14 |
| Bassa | 37 |  | Safran.AI | [AI Engineer (H/F)](https://jobs.lever.co/safran-ai/3eedd99a-7f79-4bff-8b8c-46b195ead6c3) | Paris | 2026-10-13 |
| Bassa | 37 |  | Wayve | [Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/82f389e1-b856-4157-ab24-f83f467329e5) | London, United Kingdom | 2026-10-05 |
| Bassa | 37 |  | Wayve | [Staff Validation Systems Engineer, AI Validation](https://jobs.ashbyhq.com/wayve/eef6a32a-f223-4072-8db0-6bf1ca03f3c7) | London, United Kingdom | 2026-10-03 |
| Bassa | 37 |  | Thales | [Ingénieur Docteur en traitement du signal RADAR-SAR H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Docteur-en-traitement-du-signal-RADAR-SAR-H-F_R0324957-1) | Elancourt | Posted 30+ Days Ago |
| Bassa | 36 | 🆕 | Imc | [Machine Learning Engineer](https://www.arbeitnow.co.uk/jobs/companies/imc/machine-learning-engineer-london-122053) | London | 2026-12-03 |
| Bassa | 35 | 🆕 | Mistral AI | [Senior Applied AI Engineer](https://www.arbeitnow.fr/jobs/companies/mistralai/senior-applied-ai-engineer-paris-183391) | Paris | 2026-12-03 |
| Bassa | 35 | 🆕 | Checkout.com | [Engineering Manager](https://www.arbeitnow.fr/jobs/companies/checkoutcom/engineering-manager-paris-376450) | Paris | 2026-12-03 |
| Bassa | 35 |  | Jobgether | [Head of AI Filmmaking & Creative Production – naoo Originals](https://jobs.lever.co/jobgether/7379cd8f-e3c0-4641-9929-be3c3d9681b1) | South Africa | 2026-12-01 |
| Bassa | 35 |  | Jobgether | [Game Designer, AI Expert Remote (Chicago)](https://jobs.lever.co/jobgether/c583f41d-7b1d-4a2e-8073-0b1471815a8b) | Chicago | 2026-11-30 |
| Bassa | 34 | 🆕 | Junior Data Scientist - Downstream Demand Forecast - Value Chain ... | [AI Engineer (f/m/d)](https://www.arbeitnow.fr/jobs/companies/junior-data-scientist-downstream-demand-forecast-value-chain/ai-engineer-paris-paris-265663) | Paris, Paris | 2026-12-03 |
| Bassa | 34 | 🆕 | Decathlontechnology | [AI Engineer (f/m/d)](https://www.arbeitnow.fr/jobs/companies/decathlontechnology/ai-engineer-paris-paris-188814) | Paris, Paris | 2026-12-03 |
| Bassa | 34 |  | Jobgether | [AI & Cybersecurity Conformity Assessment Specialist – Machinery Safety](https://jobs.lever.co/jobgether/c49c23fe-9dcb-4bf7-9be5-e32212acfe0e) | Spain | 2026-12-02 |
| Bassa | 34 |  | Airbus | [Geospatial Commercial & Bid Manager](https://ag.wd3.myworkdayjobs.com/Airbus/job/Barcelona/Geospatial-Commercial---Bid-Manager_JR10350385) | Barcelona | Posted 30+ Days Ago |
| Bassa | 33 | 🆕 | Decathlontechnology | [Engineering Manager SAP - Supply Material Planning (f/m/d)](https://www.arbeitnow.fr/jobs/companies/decathlontechnology/engineering-manager-sap-supply-material-planning-lille-upline-nord-497573) | Lille, Upline, Nord | 2026-12-03 |
| Bassa | 33 | 🆕 | Zeal Network | [Team Lead Security (f/m/d)](https://www.arbeitnow.com/jobs/companies/zeal-network/team-lead-security-hamburg-263165) | Hamburg | 2026-12-03 |
| Bassa | 33 |  | Jobgether | [Senior AI Fullstack Developer (Python focused)](https://jobs.lever.co/jobgether/74a0b214-f940-405e-8433-5cb77d343bab) | Poland | 2026-11-30 |
| Bassa | 33 |  | Jobgether | [Engineering Program Manager](https://jobs.lever.co/jobgether/eb037f1e-ca50-47e2-90d8-d06a3991de08) | Poland | 2026-11-30 |
| Bassa | 33 |  | Jobgether | [Project Manager](https://jobs.lever.co/jobgether/1428ad2b-e95c-4777-8378-8005141e3483) | Hungary / Denmark / Luxembourg / Finland / Sweden / Croatia / Estonia… | 2026-11-30 |
| Bassa | 33 |  | Airbus | [Senior Artificial Intelligence/Machine Learning Engineer (d/f/m)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Ulm-Area/Senior-Artificial-Intelligence-Machine-Learning-Engineer--d-f-m-_JR10443053-1) | Ulm Area | 2026-11-25 |
| Bassa | 32 |  | Jobgether | [Forward Deployed Engineer / On-Device ML / Speech AI Startup / Androi…](https://jobs.lever.co/jobgether/8eb99804-c0d2-4c76-8fde-d0669192a1b7) | Italy | 2026-12-01 |
| Bassa | 32 |  | Thales | [Tech Lead IA F/H](https://thales.wd3.myworkdayjobs.com/Careers/job/Vlizy-Villacoublay/Tech-Lead-IA-F-H_R0344884-1) | Vélizy-Villacoublay | 2026-11-19 |
| Bassa | 32 |  | Wayve | [Release Manager - AI Models](https://jobs.ashbyhq.com/wayve/c8056c08-472a-4d64-8d69-a6520083bf80) | London, United Kingdom | 2026-10-21 |
| Bassa | 32 |  | RTX | [Principal Data Scientist & Machine Learning Researcher](https://globalhr.wd5.myworkdayjobs.com/REC_RTX_Ext_Gateway/job/Gloucester-South-Gloucestershire/Principal-Data-Scientist---Machine-Learning-Researcher_01804570) | 3 Locations | Posted 30+ Days Ago |
| Bassa | 31 | 🆕 | Radiant | [Lead ML Product Engineer](https://www.arbeitnow.co.uk/jobs/companies/radiant/remote-lead-ml-product-engineer-250899) | United Kingdom - Remote * | 2026-12-03 |
| Bassa | 31 |  | Jobgether | [Senior Fullstack .NET Engineer (AI-Driven Development)](https://jobs.lever.co/jobgether/f1090a82-63ad-4ffa-b262-2114672801a3) | Spain | 2026-11-30 |
| Bassa | 31 |  | Airbus | [Thèse CIFRE : Réduction de dimension non linéaire et Machine Learning…](https://ag.wd3.myworkdayjobs.com/Airbus/job/Paris-Area/Thse-CIFRE---Rduction-de-dimension-non-linaire-et-Machine-Learning-pour-la-simulation-numrique--H-F-_JR10459513-1) | Paris Area | 2026-11-27 |
| Bassa | 30 | 🆕 | Mistral AI | [Technical Program Manager, Data Center Delivery](https://www.arbeitnow.fr/jobs/companies/mistralai/technical-program-manager-data-center-delivery-paris-227932) | Paris | 2026-12-03 |
| Bassa | 30 |  | Jobgether | [Senior AI Infrastructure Systems Engineer (R&D / GPU / AI)](https://jobs.lever.co/jobgether/52fa1e95-3f3c-42a9-a669-dd45bc7708b2) | France / Portugal / Netherlands / Switzerland | 2026-12-01 |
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
