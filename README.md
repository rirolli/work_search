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
_Aggiornato il 24/12/2026 20:05 (ora di Roma) · 186 offerte in linea con il profilo su 11622 scaricate · **3 alta**, 53 media, 130 bassa · **60 nuove**_

Filtri e ordinamento: [`docs/index.html`](docs/index.html) · Excel: [`docs/offerte.xlsx`](docs/offerte.xlsx)

| Priorità | Score | | Azienda | Ruolo | Sede | Pubblicata |
|---|---:|---|---|---|---|---|
| Alta | 106 |  | LiveEO | [Senior ML Engineer (f/m/x) - Computer Vision and Vision-Language Mode…](https://liveeo-gmbh.jobs.personio.com/job/2934735) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-14 |
| Alta | 96 |  | ESA | [Earth Observation Applications Specialist (2 Posts)](https://jobs.esa.int/job/Frascati-Earth-Observation-Applications-Specialist-%282-Posts%29/1467152833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-12-17 |
| Alta | 78 |  | ESA | [EO Atmospheric Scientist](https://jobs.esa.int/job/Frascati-EO-Atmospheric-Scientist/1462958633/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-12-03 |
| Media | 73 |  | ESA | [ERS-EO Lead Space Segment Engineer](https://jobs.esa.int/job/Noordwijk-ERS-EO-Lead-Space-Segment-Engineer/1467811833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-12-18 |
| Media | 73 |  | ICEYE | [Harness Manufacturing Team Lead](https://jobs.ashbyhq.com/iceye/7b6576da-319d-4819-8aff-945974181b3b) | Espoo | 2026-12-08 |
| Media | 73 |  | ICEYE | [Engineering Team Lead, Flood Observation](https://jobs.ashbyhq.com/iceye/2b6f4ed5-daee-4c4e-aa8f-1a441b600c45) | Espoo | 2026-11-23 |
| Media | 73 |  | ICEYE | [Mission Management Team Lead](https://jobs.ashbyhq.com/iceye/bcb9940b-58cd-4c23-8671-7b67f011d07d) | Espoo | 2026-11-11 |
| Media | 72 |  | LiveEO | [Senior Geospatial Data Engineer - Government Solutions (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2927770) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-09 |
| Media | 71 |  | ESA | [ERS-EO IOD/IOV Project Manager](https://jobs.esa.int/job/Noordwijk-ERS-EO-IODIOV-Project-Manager/1467627933/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-12-18 |
| Media | 70 | 🆕 | Robin Radar | [Deep Learning Engineer (Radar Computer Vision)](https://www.arbeitnow.nl/jobs/companies/robin-radar/deep-learning-engineer-radar-computer-vision-the-hague-425048) | Delft | 2026-12-23 |
| Media | 70 |  | Jobgether | [Senior/Lead Machine Learning Engineer - Remote (Europe)](https://jobs.lever.co/jobgether/5826f6ae-ffc7-4bb9-acf6-d6816de11786) | France / Luxembourg | 2026-12-23 |
| Media | 70 |  | Leaf Space | [Project Manager – ESA/EU/ASI Space Projects](https://leafspace.teamtailor.com/jobs/8638002-project-manager-esa-eu-asi-space-projects) | Lomazzo, Italy | 2026-10-29 |
| Media | 69 |  | ICEYE | [Engineering Manager - Platform Engineering](https://jobs.ashbyhq.com/iceye/c880a66c-e686-4623-ac28-72926d73f06d) | Espoo | 2026-12-08 |
| Media | 68 |  | Wayve | [Sensor Calibration Engineering Manager](https://jobs.ashbyhq.com/wayve/235cf33e-48ae-45f2-b0a8-7580912d329a) | Sunnyvale, California USA / London, United Kingdom | 2026-12-09 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist (H/F)](https://jobs.lever.co/safran-ai/f272d7d4-d63f-4d13-947f-b572fd974d80) | Paris | 2026-11-13 |
| Media | 68 |  | Wayve | [Principal Machine Learning Engineer GAIA](https://jobs.ashbyhq.com/wayve/e781b706-4494-472d-8831-74140ad1a10e) | London, United Kingdom | 2026-10-06 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist - IMINT (H/F)](https://jobs.lever.co/safran-ai/5875c7a8-54f8-4e6f-bc6e-1e3a5a3e8ae8) | Paris | 2026-09-14 |
| Media | 67 | 🆕 | Safran.AI | [Senior Deep Learning Scientist - Rennes (H/F)](https://jobs.lever.co/safran-ai/11db1ee3-8de9-407a-b658-09a0c87b1fcc) | Rennes | 2026-12-24 |
| Media | 67 |  | ICEYE | [Production Team Lead](https://jobs.ashbyhq.com/iceye/0eb95e83-1fa9-4055-bfc9-93a70d680c91) | Warsaw | 2026-12-03 |
| Media | 67 |  | Wayve | [Senior Machine Learning Engineer, ADAS](https://jobs.ashbyhq.com/wayve/e43c1c44-787e-471b-89fb-ff986c3ab588) | London, United Kingdom | 2026-10-16 |
| Media | 67 |  | ICEYE | [AIT Engineering Team Lead](https://jobs.ashbyhq.com/iceye/551ed47a-6af8-48ef-8275-4273e635b909) | Warsaw | 2026-09-21 |
| Media | 65 |  | ESA | [EO Future Missions Optical Payload and Performance Engineer](https://jobs.esa.int/job/Noordwijk-EO-Future-Missions-Optical-Payload-and-Performance-Engineer/1447511933/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-12-23 |
| Media | 65 |  | ICEYE | [Staff Image Processing Engineer](https://jobs.ashbyhq.com/iceye/5613d6f6-24be-4ebf-9b0e-a2284fd21650) | Warsaw | 2026-11-24 |
| Media | 64 |  | LiveEO | [Engineering Manager for Government Solutions (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2921469) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-04 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Peripheral Services](https://jobs.lever.co/loftorbital/e2428032-ee1a-4e34-a331-914aea52a93f) | Toulouse, Occitanie | 2026-09-22 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Hyperdrive](https://jobs.lever.co/loftorbital/9182f41f-2d8c-48ff-b914-49a408426e9e) | Toulouse, Occitanie | 2026-09-22 |
| Media | 62 |  | Airbus | [Synthetic Aperture Radar (SAR) Performance Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Synthetic-Aperture-Radar--SAR--Performance-Engineer_JR10448575-1) | Getafe Area | Posted 30+ Days Ago |
| Media | 61 |  | ICEYE | [Senior MLOps Engineer, ISR](https://jobs.ashbyhq.com/iceye/89154c8e-6501-4012-b71b-8c6711588ffb) | Berlin | 2026-10-05 |
| Media | 60 |  | Planet | [Program Manager, Germany D&I](https://job-boards.greenhouse.io/planetlabs/jobs/8497191) | Germany, Remote | 2026-12-18 |
| Media | 60 |  | Eutelsat OneWeb | [Data Engineering Manager](https://careers.eutelsat.com/job/London-Data-Engineering-Manager-E18RU/1378948957/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | London, GB, E18RU | 2026-12-01 |
| Media | 59 |  | Jobgether | [Senior Workday HRIS Analyst / Team Lead (m/f/d)](https://jobs.lever.co/jobgether/2f48d300-d0ad-4dc5-8d47-c8fd5ac25d37) | Portugal | 2026-12-23 |
| Media | 59 | 🆕 | Scandit | [Senior Backend Engineer (Python) - Computer Vision Platform](https://www.scandit.com/careers/job-description/?gh_jid=8437374) | Zurich / Tampere | 2026-12-02 |
| Media | 59 |  | Planet | [Senior Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8306456) | Berlin, Germany | 2026-10-27 |
| Media | 58 |  | Jobgether | [Machine Learning Engineer (m/f/d)](https://jobs.lever.co/jobgether/334f31d8-a27d-49f2-9db5-503624a919b2) | Germany | 2026-12-18 |
| Media | 58 |  | LiveEO | [Senior Project Manager (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2873911) | LiveEO GmbH Berlin (Onsite) | 2026-11-03 |
| Media | 57 | 🆕 | Jobgether | [Data Scientist, Senior (full remote from EU or BR)](https://jobs.lever.co/jobgether/85e6e3b0-04a3-46bb-aabc-b0d17feac39a) | Hungary / Romania | 2026-12-24 |
| Media | 57 | 🆕 | Wayve | [Engineering Manager, Model Development Platform](https://jobs.ashbyhq.com/wayve/729822bd-d787-4010-bd4d-f662fdfed8eb) | London, United Kingdom / Herzliya, Israel | 2026-12-23 |
| Media | 57 |  | Jobgether | [Senior ML Scientist](https://jobs.lever.co/jobgether/4fce1354-5e55-4c6e-8a5b-146cad3792f2) | Maryland | 2026-12-22 |
| Media | 57 |  | Jobgether | [CRM Team Lead](https://jobs.lever.co/jobgether/0d63a84c-8227-4ebc-9d38-1aad90026480) | Ireland / Portugal / Italy / Netherlands | 2026-12-21 |
| Media | 57 |  | Helsing | [Staff AI Research Engineer -  3D Computer Vision](https://helsing.ai/jobs/5028718101?gh_jid=5028718101) | Munich - Berlin - London - Paris | 2026-11-06 |
| Media | 57 |  | Wayve | [Senior Machine Learning Engineer, AV Core](https://jobs.ashbyhq.com/wayve/c65879b5-065c-4c29-87ae-3b74f4be2f98) | London, United Kingdom | 2026-10-02 |
| Media | 56 |  | Wayve | [Engineering Manager, Runtime Platform, Robot Software](https://jobs.ashbyhq.com/wayve/34758430-ea52-4ebd-a850-0ea518a41385) | London, United Kingdom | 2026-12-06 |
| Media | 56 |  | Wayve | [Principal Research Scientist – Multimodal Reasoning & Embodied AI](https://jobs.ashbyhq.com/wayve/a4bd512b-36de-4a28-96b4-80e6b056ee4b) | Sunnyvale, California USA / London, United Kingdom | 2026-11-10 |
| Media | 55 |  | Wayve | [Engineering Manager, Experiment Platform, Robot Software](https://jobs.ashbyhq.com/wayve/438bc870-6abc-42a2-be78-1bc746a56a90) | London, United Kingdom | 2026-10-19 |
| Media | 55 |  | ICEYE | [Program Manager - Germany](https://jobs.ashbyhq.com/iceye/4470b416-a308-41a3-a967-293389b62beb) | Berlin / Munich | 2026-10-06 |
| Media | 54 |  | Wayve | [Engineering Manager, Data Enrichment](https://jobs.ashbyhq.com/wayve/f0c54810-4391-4965-93ca-2000a24199b6) | London, United Kingdom | 2026-10-14 |
| Media | 53 |  | Thales | [Ingénieur Computer Vision et Deep Learning](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Computer-Vision-et-Deep-Learning_R0350795-1) | Elancourt | 2026-12-08 |
| Media | 52 |  | ICEYE | [Lead, AI Hardware Design Skunkworks](https://jobs.ashbyhq.com/iceye/7270373f-9e9c-4608-b492-39afa380fb48) | Valencia | 2026-11-11 |
| Media | 52 |  | Wayve | [Tech Lead - Remote Assist, Robotaxi](https://jobs.ashbyhq.com/wayve/bdf6686e-52e9-45b6-9cf3-3de9645a9b04) | London, United Kingdom | 2026-10-04 |
| Media | 51 | 🆕 | Hypofriend GmbH | [Senior Ruby Backend Engineer – Path to Backend Team Lead (m/w/d)](https://www.arbeitnow.com/jobs/companies/hypofriend-gmbh/senior-ruby-backend-engineer-path-to-backend-team-lead-berlin-168645) | Berlin | 2026-12-24 |
| Media | 51 |  | Jobgether | [Senior Azure API Developer - Technical Lead](https://jobs.lever.co/jobgether/74cd981a-513b-431b-ad41-c18d7e0d047a) | Atlanta | 2026-12-22 |
| Media | 51 |  | Thales | [Bid & Project Manager of Earth Observation programs H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Project-Manager-H-F_R0335745) | Toulouse | 2026-12-02 |
| Media | 51 | 🆕 | Planet | [Senior Director of Engineering - Civil Government and Commercial](https://job-boards.greenhouse.io/planetlabs/jobs/8318600) | Berlin, Germany / Haarlem, Netherlands / Ljubljana, Slovenia | 2026-10-27 |
| Media | 50 | 🆕 | Jobgether | [Senior Machine Learning Engineer, Pricing & Customization](https://jobs.lever.co/jobgether/4fef87be-eba8-4754-bb89-5d2e1c9ca65d) | Portugal | 2026-12-23 |
| Media | 50 |  | ICEYE | [Technical Project Manager, Security](https://jobs.ashbyhq.com/iceye/42662511-06c0-4022-92aa-8a24b3e167e8) | Espoo | 2026-12-18 |
| Media | 50 |  | Wayve | [Engineering Manager - Compute and Data Platform](https://jobs.ashbyhq.com/wayve/6ac4d9d0-f0e2-47a1-b0ef-712c9bde1d4d) | London, United Kingdom | 2026-11-04 |
| Bassa | 49 |  | Helsing | [AI Research Engineer - Space](https://helsing.ai/jobs/5082081101?gh_jid=5082081101) | Barcelona; Munich - Berlin - London - Paris | 2026-12-22 |
| Bassa | 49 |  | Jobgether | [Data Scientist](https://jobs.lever.co/jobgether/b40ff8d6-63a6-4a40-a811-fd9c01255113) | France | 2026-12-21 |
| Bassa | 49 |  | Wayve | [Senior Technical Program Manager - AV Engineering](https://jobs.ashbyhq.com/wayve/da57d5dc-f228-4fa3-87b1-08685205f28f) | London, United Kingdom | 2026-12-17 |
| Bassa | 49 |  | ICEYE | [AI Solutions Engineer](https://jobs.ashbyhq.com/iceye/9dc49b37-2a22-4e94-9af3-d4312f366cd8) | Espoo | 2026-12-16 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Finland](https://jobs.ashbyhq.com/iceye/b6afce4f-317c-4154-82c6-dcd5fa9895ae) | Espoo | 2026-10-19 |
| Bassa | 49 |  | Wayve | [Principal Machine Learning Engineer, Driving Product](https://jobs.ashbyhq.com/wayve/9e02479e-88c0-4e01-bb43-993d9ad5d5c7) | London, United Kingdom | 2026-10-15 |
| Bassa | 48 | 🆕 | Jobgether | [Principal Network Engineer - AI Infrastructure](https://jobs.lever.co/jobgether/cb59f985-b0b1-4337-82d6-8260d50c0c81) | Florida | 2026-12-23 |
| Bassa | 47 | 🆕 | Mistral AI | [Senior Applied Scientist, EMEA](https://www.arbeitnow.fr/jobs/companies/mistralai/senior-applied-scientist-emea-paris-100318) | Paris | 2026-12-24 |
| Bassa | 47 | 🆕 | Jobgether | [Engineering Manager (Seller Risk)](https://jobs.lever.co/jobgether/52359162-161b-4765-ba52-485287d7312b) | Portugal | 2026-12-24 |
| Bassa | 47 | 🆕 | Batch Robotics GmbH | [(Senior) Robotics Vision & Perception Engineer (m/f/d)](https://www.arbeitnow.com/jobs/companies/batch-robotics-gmbh/senior-robotics-vision-perception-engineer-munich-11767) | Munich | 2026-12-23 |
| Bassa | 47 | 🆕 | Feedbackfruits | [Engineering Manager](https://www.arbeitnow.nl/jobs/companies/feedbackfruits/engineering-manager-amsterdam-145043) | Amsterdam | 2026-12-23 |
| Bassa | 47 |  | Jobgether | [Provider Enrollment Team Lead](https://jobs.lever.co/jobgether/617cfa12-acf4-4336-bd1e-5562235ef102) | Nevada | 2026-12-22 |
| Bassa | 46 | 🆕 | Batch Robotics GmbH | [(Senior) Machine Learning Engineer, Robot Learning (m/f/d)](https://www.arbeitnow.com/jobs/companies/batch-robotics-gmbh/senior-machine-learning-engineer-robot-learning-munich-109307) | Munich | 2026-12-23 |
| Bassa | 46 | 🆕 | Omegga | [Senior Data Scientist](https://www.arbeitnow.com/jobs/companies/omegga/senior-data-scientist-munich-459451) | Munich | 2026-12-23 |
| Bassa | 46 | 🆕 | Jobgether | [Technical Lead fullstack (Java/Angular) + IA](https://jobs.lever.co/jobgether/9ae8c85a-8fdd-422b-ad0b-20a7d5e5c9b4) | Spain | 2026-12-23 |
| Bassa | 46 | 🆕 | Jobgether | [AI Security Manager / Senior Manager / Generative AI & Cybersecurity](https://jobs.lever.co/jobgether/986b677a-0acf-4187-b5d9-d199926c6caa) | Spain | 2026-12-23 |
| Bassa | 46 |  | Jobgether | [Senior Applied AI Engineer](https://jobs.lever.co/jobgether/64c34d1f-3cd6-4461-bc9a-4fa50543b13d) | UK | 2026-12-18 |
| Bassa | 46 |  | Jobgether | [Senior Data Scientist / ML Engineer](https://jobs.lever.co/jobgether/63cf3593-88d3-4c91-b909-42a6f2197b91) | Ireland / Netherlands | 2026-12-18 |
| Bassa | 46 |  | Jobgether | [AI Researcher](https://jobs.lever.co/jobgether/0154e078-353f-483e-970c-cc18ec412c27) | Switzerland / Spain | 2026-12-18 |
| Bassa | 46 |  | Jobgether | [3D Computer Vision Engineer](https://jobs.lever.co/jobgether/567630e7-8ed5-47b7-be2c-c39ea8b7659b) | Bulgaria / Norway | 2026-12-17 |
| Bassa | 46 |  | Jobgether | [Engineering Manager - Cloud & Infrastructure](https://jobs.lever.co/jobgether/150572a0-01dd-4dbb-88b6-0d99bc453b31) | Ireland | 2026-12-17 |
| Bassa | 45 | 🆕 | Mistral AI | [Applied Scientist - Tabular Data](https://www.arbeitnow.fr/jobs/companies/mistralai/applied-scientist-tabular-data-paris-214645) | Paris | 2026-12-24 |
| Bassa | 45 | 🆕 | Plentific | [Engineering Manager](https://www.arbeitnow.co.uk/jobs/companies/plentific/engineering-manager-london-415869) | London Office | 2026-12-24 |
| Bassa | 45 |  | Jobgether | [Search & ML Data Scientist](https://jobs.lever.co/jobgether/98fa994d-0d70-426c-8f68-f063be36f286) | Germany / UK | 2026-12-21 |
| Bassa | 45 |  | Jobgether | [Staff Machine Learning Engineer - AI Models, Grafana AI/ML](https://jobs.lever.co/jobgether/6dfcac38-8a55-4813-bf54-99eebb20dd5e) | Spain / Ireland | 2026-12-17 |
| Bassa | 45 |  | Planet | [Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8396499) | Ljubljana, Slovenia | 2026-11-24 |
| Bassa | 45 |  | Wayve | [Machine Learning Engineer, Synthetic Data](https://jobs.ashbyhq.com/wayve/b52585d5-ed8a-4ec8-90f5-2cd06b766e73) | London, United Kingdom | 2026-10-28 |
| Bassa | 45 |  | Wayve | [Tech Lead - Autonomy Performance, Robotaxi](https://jobs.ashbyhq.com/wayve/e457992b-17a7-44eb-8e08-0482a5632386) | London, United Kingdom | 2026-10-09 |
| Bassa | 45 |  | Thales | [Digital Ground Architect for Earth Observation](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Digital-Ground-Architect-for-Earth-Observation_R0322925-1) | Toulouse | Posted 30+ Days Ago |
| Bassa | 44 | 🆕 | Resonance | [Senior Applied AI Engineer](https://www.arbeitnow.com/jobs/companies/resonance/senior-applied-ai-engineer-berlin-79583) | Berlin / London | 2026-12-24 |
| Bassa | 44 | 🆕 | Malt | [Senior Engineering Manager - Compliance](https://www.arbeitnow.co.uk/jobs/companies/malt/senior-engineering-manager-compliance-london-270629) | London | 2026-12-24 |
| Bassa | 44 |  | Wayve | [Senior / Staff Technical Program Manager](https://jobs.ashbyhq.com/wayve/b05bb793-6686-4b18-a057-5d91a9fe1fcb) | Sunnyvale, California USA / London, United Kingdom | 2026-12-17 |
| Bassa | 44 |  | Airbus | [On-Board Computer Modelling & Simulation Lead Engineer (f/m)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Toulouse---Palays/On-Board-Computer-Modelling---Simulation-Lead-Engineer--f-m-_JR10455031) | Toulouse - Palays | 2026-12-16 |
| Bassa | 44 |  | QinetiQ | [Naimuri - Technical Lead Defence](https://careers.qinetiq.com/job/Manchester-Naimuri-Technical-Lead-Defence-Engl/1452198533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-11-26 |
| Bassa | 43 | 🆕 | Jobgether | [Engineering Team Lead](https://jobs.lever.co/jobgether/b8057a6b-527f-4f79-a3a4-584c317318f6) | Ireland / Spain | 2026-12-24 |
| Bassa | 43 | 🆕 | Insify | [Engineering Manager](https://www.arbeitnow.nl/jobs/companies/insify/engineering-manager-amsterdam-416314) | Amsterdam | 2026-12-24 |
| Bassa | 43 | 🆕 | Jobgether | [Media Buyer Team Lead (FB) / Partner Company](https://jobs.lever.co/jobgether/038975be-57a0-4801-bc52-8652ea3aae70) | Ireland / Switzerland | 2026-12-24 |
| Bassa | 43 | 🆕 | Hargreaves Lansdown | [Senior Engineering Manager](https://www.arbeitnow.co.uk/jobs/companies/hargreaves-lansdown/senior-engineering-manager-bristol-26445) | Bristol | 2026-12-24 |
| Bassa | 43 | 🆕 | Vinteden | [Engineering Manager, Buyer](https://www.arbeitnow.nl/jobs/companies/vinteden/engineering-manager-buyer-amsterdam-120872) | Amsterdam | 2026-12-23 |
| Bassa | 43 |  | Jobgether | [Team Lead Software Engineering](https://jobs.lever.co/jobgether/3973f6c4-1d39-4656-8caf-d60d7a87f2f2) | Germany | 2026-12-23 |
| Bassa | 43 |  | Jobgether | [Editorial team lead](https://jobs.lever.co/jobgether/85f5fff5-d455-4dda-9d46-f4c597ba8be6) | UK | 2026-12-22 |
| Bassa | 43 |  | Jobgether | [Engineering Manager - Frontend - Pro](https://jobs.lever.co/jobgether/e4003c00-4e86-4fc0-982b-605436a27aa7) | Chile | 2026-12-21 |
| Bassa | 43 |  | Jobgether | [.Net Tech Lead](https://jobs.lever.co/jobgether/9987e81b-0d7c-4641-b63e-3e482bcbebf5) | Romania | 2026-12-21 |
| Bassa | 43 |  | Jobgether | [Site Team Lead- GCC](https://jobs.lever.co/jobgether/2d0b5541-043b-4efd-ba73-b82008be4c7e) | Estonia / Sweden | 2026-12-21 |
| Bassa | 43 |  | Wayve | [Lead Technical Program Manager, Data](https://jobs.ashbyhq.com/wayve/192550ad-e0f6-42d1-a704-414671527a05) | Sunnyvale, California USA / London, United Kingdom | 2026-10-02 |
| Bassa | 42 | 🆕 | Differential.bio | [Machine Learning Data Scientist](https://www.arbeitnow.com/jobs/companies/differentialbio/machine-learning-data-scientist-munich-409553) | Munich | 2026-12-24 |
| Bassa | 42 |  | Jobgether | [Staff Machine Learning Engineer, Pricing and Customization](https://jobs.lever.co/jobgether/0f970778-6e28-4d2e-8381-5b9e375b8c29) | Spain | 2026-12-18 |
| Bassa | 42 |  | Jobgether | [Machine Learning Engineer for AI Engines](https://jobs.lever.co/jobgether/9cfad83a-b326-4613-8dcc-339f2629c068) | Germany / France | 2026-12-18 |
| Bassa | 42 |  | Jobgether | [EPC Project Engineering Manager](https://jobs.lever.co/jobgether/3197e043-7735-4960-b7cf-aadd871f0bf9) | UK | 2026-12-17 |
| Bassa | 42 |  | Wayve | [Staff Machine Learning Engineer - Ops](https://jobs.ashbyhq.com/wayve/929b2cb4-a3da-4038-ab3c-62cf6f220adb) | London, United Kingdom | 2026-10-02 |
| Bassa | 41 | 🆕 | Jobgether | [Senior Transmission Project Manager / Owner's Engineer](https://jobs.lever.co/jobgether/6734b204-e48c-49c9-b6d0-e669f1ee6335) | Arizona | 2026-12-24 |
| Bassa | 40 | 🆕 | Alphasense | [Engineering Manager, QE](https://www.arbeitnow.co.uk/jobs/companies/alphasense/engineering-manager-qe-london-greater-london-337839) | London, Greater London | 2026-12-24 |
| Bassa | 40 | 🆕 | Artefactlinkedin | [Lead AI Architect (Manager)](https://www.arbeitnow.ch/jobs/companies/artefactlinkedin/lead-ai-architect-manager-lausanne-vaud-zurich-74926) | Lausanne, Vaud; Zürich | 2026-12-24 |
| Bassa | 40 | 🆕 | Getyourguide | [Senior ML Ops Engineer](https://www.arbeitnow.com/jobs/companies/getyourguide/senior-ml-ops-engineer-berlin-88403) | Berlin | 2026-12-24 |
| Bassa | 40 |  | QinetiQ | [Senior Project Manager](https://careers.qinetiq.com/job/Lincoln-Senior-Project-Manager-Engl/1468599433/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Lincoln, England, United Kingdom | 2026-12-22 |
| Bassa | 40 |  | Airbus | [Airbus UpNext - Sensor Calibration & Computer Vision Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Toulouse---Marius-Terc-18/Airbus-UpNext---Sensor-Calibration---Computer-Vision-Engineer_JR10467300) | Toulouse - Marius Tercé 18 | 2026-12-17 |
| Bassa | 39 | 🆕 | Mistral AI | [Applied Scientist, EMEA](https://www.arbeitnow.fr/jobs/companies/mistralai/applied-scientist-emea-paris-403682) | Paris | 2026-12-24 |
| Bassa | 39 | 🆕 | Mistral AI | [Applied Scientist - Optimisation](https://www.arbeitnow.fr/jobs/companies/mistralai/applied-scientist-optimisation-paris-216629) | Paris | 2026-12-24 |
| Bassa | 39 | 🆕 | Mistral AI | [Applied Scientist - Formal Methods](https://www.arbeitnow.fr/jobs/companies/mistralai/applied-scientist-formal-methods-paris-249651) | Paris | 2026-12-24 |
| Bassa | 39 | 🆕 | Jobgether | [Senior QA Automation Engineer (AI/ML) (All Genders)](https://jobs.lever.co/jobgether/fa15b0e9-a149-4d81-903c-c98e1e209f8f) | Germany | 2026-12-24 |
| Bassa | 39 | 🆕 | gitlab | [Engineering Manager, Trigger and Catalogue](https://www.arbeitnow.co.uk/jobs/companies/gitlab/remote-engineering-manager-trigger-and-catalogue-284809) | Remote | 2026-12-24 |
| Bassa | 39 | 🆕 | Imnoo AG | [Machine Learning / Computer Graphics Engineer (remote part/full time)…](https://www.arbeitnow.ch/jobs/companies/imnoo-ag/machine-learning-computer-graphics-engineer-remote-part-full-time-junior-mid-senior-zurich-425299) | Remote job | 2026-12-23 |
| Bassa | 39 |  | Jobgether | [Head of Engineering - Games](https://jobs.lever.co/jobgether/eaa87eaf-1536-47c1-aaa2-7f642e058f94) | UK | 2026-12-23 |
| Bassa | 39 |  | Jobgether | [NixOS Infrastructure Engineer – Hospital AI, Cloud & On-Site GPUs](https://jobs.lever.co/jobgether/2d51b860-4775-4cfd-a681-166830c59f02) | Spain | 2026-12-21 |
| Bassa | 39 |  | Jobgether | [Senior Software Engineer – Reporting & IA (F/H)](https://jobs.lever.co/jobgether/819f4a2e-abe7-49dd-8baf-3d8a0d52c37f) | France | 2026-12-18 |
| Bassa | 39 |  | Planet | [Program Manager, German Civil Government](https://job-boards.greenhouse.io/planetlabs/jobs/8226128) | Berlin, Germany | 2026-09-30 |
| Bassa | 38 | 🆕 | Jobgether | [Principal AI Security Consultant](https://jobs.lever.co/jobgether/8faffeff-8609-4622-96c4-825eaaf391eb) | Germany | 2026-12-24 |
| Bassa | 38 | 🆕 | Bit | [Traineeship Maart 2027: Ai & Innovation (Dutch Speaking)](https://www.arbeitnow.nl/jobs/companies/bit/traineeship-maart-2027-ai-innovation-dutch-speaking-amsterdam-438188) | Amsterdam, Noord-Holland, Netherlands | 2026-12-23 |
| Bassa | 38 | 🆕 | Jobgether | [Director of Engineering](https://jobs.lever.co/jobgether/35ed3c19-c0c9-4d6a-9a87-406f2f3cb714) | Pennsylvania | 2026-12-23 |
| Bassa | 38 | 🆕 | Jobgether | [Senior Agentic AI Reliability Engineer](https://jobs.lever.co/jobgether/ac12222c-aead-4c2c-8637-18a776582fed) | Poland | 2026-12-23 |
| Bassa | 38 | 🆕 | Jobgether | [Senior AI Engineer](https://jobs.lever.co/jobgether/343c0e64-bb93-4cff-a46f-4a0f5bd4c76e) | Italy / Germany | 2026-12-23 |
| Bassa | 38 | 🆕 | Jobgether | [Senior Data Scientist](https://jobs.lever.co/jobgether/5cd0e5a8-3200-499b-bb2a-7a4c5711a73b) | UK / Spain | 2026-12-23 |
| Bassa | 38 | 🆕 | Airbus | [Senior Machine Learning Engineer (d/m/w)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Stuttgart-Area/Senior-Machine-Learning-Engineer--d-m-w-_JR10459155) | Stuttgart Area | 2026-12-23 |
| Bassa | 38 | 🆕 | GE Aerospace | [Technology Manager — Artificial Intelligence and Computer Vision - GE…](https://geaerospace.wd5.myworkdayjobs.com/GE_ExternalSite/job/Niskayuna/Technology-Manager---Artificial-Intelligence-and-Computer-Vision---GE-Aerospace-Research_R5043829-2) | Niskayuna | 2026-12-23 |
| Bassa | 38 |  | Jobgether | [Senior Data Scientist - Commodity Intelligence m/f/d](https://jobs.lever.co/jobgether/205cfee7-5897-40e1-be3d-3c3fd18d7bbc) | UK / Germany | 2026-12-22 |
| Bassa | 38 |  | Jobgether | [Data Scientist (Cheminformatics)](https://jobs.lever.co/jobgether/cc0291ed-00d0-45a5-a8a8-acdc2bbeb019) | Switzerland | 2026-12-21 |
| Bassa | 38 |  | Airbus | [Software Developer for Computer Vision projects (d/m/f)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Manching/Software-Developer-for-Computer-Vision-projects--d-m-f-_JR10464528) | Manching | 2026-12-21 |
| Bassa | 38 |  | Thales | [Artificial Intelligence Space Engineer](https://thales.wd3.myworkdayjobs.com/Careers/job/Roma/Artificial-Intelligence-Space-Engineer_R0210027) | Roma | Posted 30+ Days Ago |
| Bassa | 38 |  | Astroscale | [Computer Vision Engineer (M/F)](https://astroscale.bamboohr.com/careers/739) | France, Toulouse | non indicata |
| Bassa | 37 | 🆕 | Jobgether | [Senior Integrated Project Manager](https://jobs.lever.co/jobgether/d81a249c-53ba-4733-91e3-a766efecb820) | South Africa | 2026-12-24 |
| Bassa | 37 | 🆕 | Mistral AI | [Applied Scientist - Cybersecurity](https://www.arbeitnow.fr/jobs/companies/mistralai/applied-scientist-cybersecurity-paris-48819) | Paris | 2026-12-24 |
| Bassa | 37 |  | Jobgether | [Transcend Senior Project Manager](https://jobs.lever.co/jobgether/7d02a161-ab73-4fde-b422-43d89cf4925f) | Ireland | 2026-12-23 |
| Bassa | 37 |  | Jobgether | [Senior IT Project Manager - Commercial Transformation & eCommerce](https://jobs.lever.co/jobgether/6e26dee8-10b5-491d-a996-31a23600eabd) | Portugal / Spain / Hungary | 2026-12-22 |
| Bassa | 37 |  | Jobgether | [Senior Program Manager](https://jobs.lever.co/jobgether/8b3219fc-d625-45ca-912a-fd55d3bb420d) | Portugal | 2026-12-18 |
| Bassa | 37 |  | Jobgether | [Senior Project Manager - EPCI](https://jobs.lever.co/jobgether/37eb05a3-069a-4bd8-939e-5ed98ba376d1) | Netherlands | 2026-12-17 |
| Bassa | 37 |  | Airbus | [SAR Systems Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Portsmouth/Systems-Engineer_JR10433681) | Portsmouth | 2026-12-08 |
| Bassa | 37 |  | Safran.AI | [AI Engineer (H/F)](https://jobs.lever.co/safran-ai/866e50ff-b50d-4f57-9725-ce42f3008f05) | Paris | 2026-11-19 |
| Bassa | 37 |  | Wayve | [Staff Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/000a7973-cec6-401c-818a-06781f1f6644) | London, United Kingdom | 2026-10-14 |
| Bassa | 37 |  | Wayve | [Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/82f389e1-b856-4157-ab24-f83f467329e5) | London, United Kingdom | 2026-10-05 |
| Bassa | 37 |  | Wayve | [Staff Validation Systems Engineer, AI Validation](https://jobs.ashbyhq.com/wayve/eef6a32a-f223-4072-8db0-6bf1ca03f3c7) | London, United Kingdom | 2026-10-03 |
| Bassa | 36 |  | Jobgether | [Applied AI Engineer](https://jobs.lever.co/jobgether/c1a7b149-6135-46da-857c-6ae328413999) | Ireland | 2026-12-18 |
| Bassa | 35 | 🆕 | Jobgether | [AI Runtime Engineer](https://jobs.lever.co/jobgether/392487b3-4a12-499b-8705-001e388397f1) | Norway | 2026-12-23 |
| Bassa | 35 | 🆕 | Jobgether | [MANAGER, AI Engineering](https://jobs.lever.co/jobgether/7c803661-0752-442b-9e84-89875adb60f2) | Italy | 2026-12-23 |
| Bassa | 35 |  | Jobgether | [Machine Learning Engineer](https://jobs.lever.co/jobgether/38801817-eb15-41c4-85c6-915d5a6eaa72) | Atlanta | 2026-12-22 |
| Bassa | 35 |  | Isar Aerospace | [Senior Program Manager, Avionics (m/f/d)](https://job-boards.eu.greenhouse.io/isaraerospace/jobs/5060251101) | Parsdorf, Bavaria, Germany | 2026-12-07 |
| Bassa | 34 | 🆕 | Manygroup | [Data Engineering Lead / Manager](https://www.arbeitnow.co.uk/jobs/companies/manygroup/data-engineering-lead-manager-london-168293) | London | 2026-12-24 |
| Bassa | 34 | 🆕 | Jobgether | [AI Engineer](https://jobs.lever.co/jobgether/38237c38-9ac2-4407-b3e3-efdb669ee0f3) | South Carolina | 2026-12-24 |
| Bassa | 34 | 🆕 | Isar Aerospace | [Senior Application Portfolio Manager, AI & Data Transformation (f/m/d)](https://job-boards.eu.greenhouse.io/isaraerospace/jobs/5087844101) | Parsdorf, Bavaria, Germany | 2026-12-23 |
| Bassa | 34 |  | Jobgether | [Accelerator Mentor (Independent Contractor) - AI & Healthcare (US, Ca…](https://jobs.lever.co/jobgether/ca07efab-30ae-47a0-b21d-ecff603748e7) | Sweden / Portugal | 2026-12-23 |
| Bassa | 34 |  | Jobgether | [Senior Software Engineer, AI](https://jobs.lever.co/jobgether/5508932e-1a65-41c1-be06-c5714fb7e811) | France | 2026-12-17 |
| Bassa | 34 |  | Airbus | [Onboard Safety Critical Software Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Onboard-Safety-Critical-Software-Engineer_JR10465132-1) | Getafe Area | 2026-12-15 |
| Bassa | 34 |  | Airbus | [Geospatial Commercial & Bid Manager](https://ag.wd3.myworkdayjobs.com/Airbus/job/Barcelona/Geospatial-Commercial---Bid-Manager_JR10350385) | Barcelona | Posted 30+ Days Ago |
| Bassa | 33 | 🆕 | Resonance | [Senior AI Transformation Lead](https://www.arbeitnow.com/jobs/companies/resonance/senior-ai-transformation-lead-berlin-410310) | Berlin / London | 2026-12-24 |
| Bassa | 33 | 🆕 | Isar Aerospace | [AI Solutions Engineer, Business Automation (f/m/d)](https://job-boards.eu.greenhouse.io/isaraerospace/jobs/5087893101) | Parsdorf, Bavaria, Germany | 2026-12-23 |
| Bassa | 33 |  | Jobgether | [Project Manager](https://jobs.lever.co/jobgether/dae2a8d7-ed52-4d72-a052-431f9dd9ce52) | Maryland | 2026-12-22 |
| Bassa | 32 | 🆕 | Artefactlinkedin | [Senior AI Architect](https://www.arbeitnow.ch/jobs/companies/artefactlinkedin/senior-ai-architect-lausanne-vaud-zurich-243231) | Lausanne, Vaud; Zürich | 2026-12-24 |
| Bassa | 32 | 🆕 | SFEIR | [Forward Deployed Engineer – Agentic AI](https://www.arbeitnow.fr/jobs/companies/sfeir/forward-deployed-engineer-agentic-ai-paris-306700) | Paris | 2026-12-24 |
| Bassa | 32 |  | Jobgether | [OT System Engineering Lead](https://jobs.lever.co/jobgether/406d3557-6f00-40f2-9e47-f5e2007bda4e) | Spain | 2026-12-21 |
| Bassa | 32 |  | Jobgether | [Senior SAP Logistics Project Manager in Pharma](https://jobs.lever.co/jobgether/0bb5a4e2-b20d-4ade-9950-dc04e308d413) | Spain | 2026-12-17 |
| Bassa | 32 |  | Rolls-Royce | [Research Engineer - Physical AI and Computer Vision](https://rollsroyce.wd3.myworkdayjobs.com/professional/job/Derby/Research-Engineer---Physical-AI-and-Computer-Vision_JR6163731-1) | Derby | 2026-12-15 |
| Bassa | 32 |  | Boeing | [Software Engineer, Machine Learning (ML), (Associate, Experienced, or…](https://boeing.wd1.myworkdayjobs.com/EXTERNAL_CAREERS/job/USA---Berkeley-MO/Software-Engineer--Machine-Learning--ML----Associate--Experienced--or-Senior-_JR2026529341-1) | 2 Locations | 2026-12-11 |
| Bassa | 32 |  | Boeing | [AI Technical Lead](https://boeing.wd1.myworkdayjobs.com/EXTERNAL_CAREERS/job/CAN---Richmond-Canada/AI-Technical-Lead_JR2026529768-1) | 2 Locations | 2026-12-04 |
| Bassa | 32 |  | Northrop Grumman | [Principal Data Scientist - Machine Learning](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-California-San-Diego/Principal-Data-Scientist---Machine-Learning_R10258252-1) | 2 Locations | 2026-12-02 |
| Bassa | 32 |  | Thales | [Tech Lead IA F/H](https://thales.wd3.myworkdayjobs.com/Careers/job/Vlizy-Villacoublay/Tech-Lead-IA-F-H_R0344884-1) | Vélizy-Villacoublay | Posted 30+ Days Ago |
| Bassa | 32 |  | RTX | [Principal Data Scientist & Machine Learning Researcher](https://globalhr.wd5.myworkdayjobs.com/REC_RTX_Ext_Gateway/job/Gloucester-South-Gloucestershire/Principal-Data-Scientist---Machine-Learning-Researcher_01804570) | 3 Locations | Posted 30+ Days Ago |
| Bassa | 31 | 🆕 | Mistral AI | [Research Engineer, Forge](https://www.arbeitnow.fr/jobs/companies/mistralai/research-engineer-forge-paris-12458) | Paris | 2026-12-24 |
| Bassa | 31 | 🆕 | Mistral AI | [AI Deployment Strategist, Science - EMEA](https://www.arbeitnow.fr/jobs/companies/mistralai/ai-deployment-strategist-science-emea-paris-244165) | Paris | 2026-12-24 |
| Bassa | 31 | 🆕 | Decathlontechnology | [Senior Manager Data & AI - People domaine](https://www.arbeitnow.fr/jobs/companies/decathlontechnology/senior-manager-data-ai-people-domaine-paris-paris-407618) | Paris, Paris | 2026-12-23 |
| Bassa | 31 | 🆕 | Jobgether | [AI Learning Transformation Lead](https://jobs.lever.co/jobgether/3dc34082-d03e-463a-95b0-bfc4ca5340e5) | Atlanta | 2026-12-23 |
| Bassa | 31 |  | Jobgether | [Senior (Staff) Forward Deployed Engineer (m/w/d) – AI-native Software…](https://jobs.lever.co/jobgether/2a41741f-09a9-4ad4-aea4-c22277687b20) | Germany | 2026-12-23 |
| Bassa | 31 |  | Jobgether | [Senior Expert IT Process Consulting (SuccessFactors, SmartRecruiters …](https://jobs.lever.co/jobgether/63843da7-1bf0-48e1-9981-7a7391229ea4) | Romania | 2026-12-22 |
| Bassa | 31 |  | Jobgether | [Director of Data Science](https://jobs.lever.co/jobgether/ac7747a1-32b0-4fdc-93f3-9b0bc2d38346) | South Africa / Switzerland | 2026-12-21 |
| Bassa | 31 |  | Jobgether | [Senior Product Manager, AI](https://jobs.lever.co/jobgether/74ce566e-a17b-4843-9eb8-db7b1f0be5eb) | UK | 2026-12-21 |
| Bassa | 31 |  | Jobgether | [Engineering Lead - Accountancy](https://jobs.lever.co/jobgether/2724a3fa-38d8-48fe-a1ff-436e998c0c4f) | Romania | 2026-12-18 |
| Bassa | 30 |  | Jobgether | [Cloud AI Engineer](https://jobs.lever.co/jobgether/67602539-a274-4b33-ab69-e34704ed3d54) | Ireland | 2026-12-23 |
| Bassa | 30 |  | Jobgether | [(MES) Senior AI Engineer - AI Tools for L3 Support](https://jobs.lever.co/jobgether/67b27b33-4fbe-41aa-af1c-690ba69b13a2) | Poland | 2026-12-22 |
| Bassa | 30 |  | Jobgether | [Senior AI / Agent Engineer / NDA](https://jobs.lever.co/jobgether/85112751-2819-417b-9dee-8fa13059de69) | Netherlands | 2026-12-18 |
| Bassa | 30 |  | Jobgether | [Associate Director Data Scientist - Signal Processing](https://jobs.lever.co/jobgether/f7b603ad-2f51-495f-a268-10e02f49971f) | UK | 2026-12-18 |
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
