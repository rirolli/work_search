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
_Aggiornato il 01/01/2027 08:12 (ora di Roma) · 133 offerte in linea con il profilo su 9069 scaricate · **4 alta**, 49 media, 80 bassa · **40 nuove**_

Filtri e ordinamento: [`docs/index.html`](docs/index.html) · Excel: [`docs/offerte.xlsx`](docs/offerte.xlsx)

| Priorità | Score | | Azienda | Ruolo | Sede | Pubblicata |
|---|---:|---|---|---|---|---|
| Alta | 111 |  | LiveEO | [Senior ML Engineer (f/m/x) - Computer Vision and Vision-Language Mode…](https://liveeo-gmbh.jobs.personio.com/job/2934735) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-14 |
| Alta | 96 |  | ESA | [Earth Observation Applications Specialist (2 Posts)](https://jobs.esa.int/job/Frascati-Earth-Observation-Applications-Specialist-%282-Posts%29/1467152833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2026-12-17 |
| Alta | 83 |  | ESA | [EO Atmospheric Scientist](https://jobs.esa.int/job/Frascati-EO-Atmospheric-Scientist/1462958633/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Frascati, IT | 2027-01-01 |
| Alta | 77 |  | LiveEO | [Senior Geospatial Data Engineer - Government Solutions (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2927770) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-09 |
| Media | 73 |  | ICEYE | [Harness Manufacturing Team Lead](https://jobs.ashbyhq.com/iceye/7b6576da-319d-4819-8aff-945974181b3b) | Espoo | 2026-12-08 |
| Media | 73 |  | ICEYE | [Engineering Team Lead, Flood Observation](https://jobs.ashbyhq.com/iceye/2b6f4ed5-daee-4c4e-aa8f-1a441b600c45) | Espoo | 2026-11-23 |
| Media | 73 |  | ICEYE | [Mission Management Team Lead](https://jobs.ashbyhq.com/iceye/bcb9940b-58cd-4c23-8671-7b67f011d07d) | Espoo | 2026-11-11 |
| Media | 72 | 🆕 | Kpler | [Machine Learning Engineering Manager (Power)](https://www.arbeitnow.co.uk/jobs/companies/kpler/machine-learning-engineering-manager-power-united-kingdom-491990) | United Kingdom | 2026-12-31 |
| Media | 70 |  | Leaf Space | [Project Manager – ESA/EU/ASI Space Projects](https://leafspace.teamtailor.com/jobs/8638002-project-manager-esa-eu-asi-space-projects) | Lomazzo, Italy | 2026-10-29 |
| Media | 69 |  | LiveEO | [Engineering Manager for Government Solutions (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2921469) | LiveEO GmbH Berlin Office (Hybrid) | 2026-12-04 |
| Media | 68 |  | ESA | [ERS-EO Lead Space Segment Engineer](https://jobs.esa.int/job/Noordwijk-ERS-EO-Lead-Space-Segment-Engineer/1467811833/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-12-18 |
| Media | 68 |  | Wayve | [Sensor Calibration Engineering Manager](https://jobs.ashbyhq.com/wayve/235cf33e-48ae-45f2-b0a8-7580912d329a) | Sunnyvale, California USA / London, United Kingdom | 2026-12-09 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist (H/F)](https://jobs.lever.co/safran-ai/f272d7d4-d63f-4d13-947f-b572fd974d80) | Paris | 2026-11-13 |
| Media | 68 |  | Wayve | [Principal Machine Learning Engineer GAIA](https://jobs.ashbyhq.com/wayve/e781b706-4494-472d-8831-74140ad1a10e) | London, United Kingdom | 2026-10-06 |
| Media | 68 |  | Safran.AI | [Senior Deep Learning Scientist - IMINT (H/F)](https://jobs.lever.co/safran-ai/5875c7a8-54f8-4e6f-bc6e-1e3a5a3e8ae8) | Paris | 2026-09-14 |
| Media | 67 |  | ICEYE | [Production Team Lead](https://jobs.ashbyhq.com/iceye/0eb95e83-1fa9-4055-bfc9-93a70d680c91) | Warsaw | 2026-12-03 |
| Media | 67 |  | Wayve | [Senior Machine Learning Engineer, ADAS](https://jobs.ashbyhq.com/wayve/e43c1c44-787e-471b-89fb-ff986c3ab588) | London, United Kingdom | 2026-10-16 |
| Media | 67 |  | ICEYE | [AIT Engineering Team Lead](https://jobs.ashbyhq.com/iceye/551ed47a-6af8-48ef-8275-4273e635b909) | Warsaw | 2026-09-21 |
| Media | 66 |  | ESA | [ERS-EO IOD/IOV Project Manager](https://jobs.esa.int/job/Noordwijk-ERS-EO-IODIOV-Project-Manager/1467627933/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-12-18 |
| Media | 65 | 🆕 | Spectral | [Team Lead Software Engineering](https://www.arbeitnow.nl/jobs/companies/spectral/team-lead-software-engineering-amsterdam-178025) | Amsterdam | 2026-12-31 |
| Media | 65 |  | Eutelsat OneWeb | [Data Engineering Manager](https://careers.eutelsat.com/job/London-Data-Engineering-Manager-E18RU/1378948957/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | London, GB, E18RU | 2026-12-30 |
| Media | 65 |  | ICEYE | [Staff Image Processing Engineer](https://jobs.ashbyhq.com/iceye/5613d6f6-24be-4ebf-9b0e-a2284fd21650) | Warsaw | 2026-11-24 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Peripheral Services](https://jobs.lever.co/loftorbital/e2428032-ee1a-4e34-a331-914aea52a93f) | Toulouse, Occitanie | 2026-09-22 |
| Media | 64 |  | Loft Orbital | [Onboard Software Engineer - Hyperdrive](https://jobs.lever.co/loftorbital/9182f41f-2d8c-48ff-b914-49a408426e9e) | Toulouse, Occitanie | 2026-09-22 |
| Media | 62 | 🆕 | Loftorbital | [Onboard Software Engineer - Peripheral Services](https://www.arbeitnow.fr/jobs/companies/loftorbital/onboard-software-engineer-peripheral-services-toulouse-occitanie-226814) | Toulouse, Occitanie | 2027-01-01 |
| Media | 62 | 🆕 | Loftorbital | [Onboard Software Engineer - Hyperdrive](https://www.arbeitnow.fr/jobs/companies/loftorbital/onboard-software-engineer-hyperdrive-toulouse-occitanie-122186) | Toulouse, Occitanie | 2027-01-01 |
| Media | 62 | 🆕 | smartlyio | [Senior Machine Learning Engineer, AI Platform](https://www.arbeitnow.com/jobs/companies/smartlyio/senior-machine-learning-engineer-ai-platform-berlin-berlin-50419) | Berlin, Berlin | 2026-12-31 |
| Media | 62 |  | Safran.AI | [Senior Deep Learning Scientist - Rennes (H/F)](https://jobs.lever.co/safran-ai/11db1ee3-8de9-407a-b658-09a0c87b1fcc) | Rennes | 2026-12-24 |
| Media | 62 |  | Airbus | [Synthetic Aperture Radar (SAR) Performance Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Synthetic-Aperture-Radar--SAR--Performance-Engineer_JR10448575-1) | Getafe Area | Posted 30+ Days Ago |
| Media | 61 |  | ICEYE | [Senior MLOps Engineer, ISR](https://jobs.ashbyhq.com/iceye/89154c8e-6501-4012-b71b-8c6711588ffb) | Berlin | 2026-10-05 |
| Media | 60 |  | ESA | [EO Future Missions Optical Payload and Performance Engineer](https://jobs.esa.int/job/Noordwijk-EO-Future-Missions-Optical-Payload-and-Performance-Engineer/1447511933/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Noordwijk, NL | 2026-12-23 |
| Media | 59 |  | Scandit | [Senior Backend Engineer (Python) - Computer Vision Platform](https://www.scandit.com/careers/job-description/?gh_jid=8437374) | Zurich / Tampere | 2026-12-02 |
| Media | 59 |  | Planet | [Senior Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8306456) | Berlin, Germany | 2026-10-27 |
| Media | 58 |  | LiveEO | [Senior Project Manager (f/m/x)](https://liveeo-gmbh.jobs.personio.com/job/2873911) | LiveEO GmbH Berlin (Onsite) | 2026-11-03 |
| Media | 57 |  | Helsing | [Staff AI Research Engineer -  3D Computer Vision](https://helsing.ai/jobs/5028718101?gh_jid=5028718101) | Munich - Berlin - London - Paris | 2026-11-06 |
| Media | 57 |  | Wayve | [Senior Machine Learning Engineer, AV Core](https://jobs.ashbyhq.com/wayve/c65879b5-065c-4c29-87ae-3b74f4be2f98) | London, United Kingdom | 2026-10-02 |
| Media | 56 |  | Wayve | [Engineering Manager, Runtime Platform, Robot Software](https://jobs.ashbyhq.com/wayve/34758430-ea52-4ebd-a850-0ea518a41385) | London, United Kingdom | 2026-12-06 |
| Media | 56 |  | Wayve | [Principal Research Scientist – Multimodal Reasoning & Embodied AI](https://jobs.ashbyhq.com/wayve/a4bd512b-36de-4a28-96b4-80e6b056ee4b) | Sunnyvale, California USA / London, United Kingdom | 2026-11-10 |
| Media | 55 | 🆕 | Prima | [Software / Machine Learning Engineer](https://www.arbeitnow.co.uk/jobs/companies/prima/software-machine-learning-engineer-london-496860) | London | 2026-12-31 |
| Media | 55 |  | Planet | [Program Manager, Germany D&I](https://job-boards.greenhouse.io/planetlabs/jobs/8497191) | Germany, Remote | 2026-12-18 |
| Media | 55 |  | Wayve | [Engineering Manager, Experiment Platform, Robot Software](https://jobs.ashbyhq.com/wayve/438bc870-6abc-42a2-be78-1bc746a56a90) | London, United Kingdom | 2026-10-19 |
| Media | 55 |  | ICEYE | [Program Manager - Germany](https://jobs.ashbyhq.com/iceye/4470b416-a308-41a3-a967-293389b62beb) | Berlin / Munich | 2026-10-06 |
| Media | 54 | 🆕 | Doctolib | [Principal Machine Learning Engineer - Applied AI & LLMs (x/f/m)](https://www.arbeitnow.com/jobs/companies/doctolib/principal-machine-learning-engineer-applied-ai-llms-berlin-254638) | Berlin | 2026-12-31 |
| Media | 54 | 🆕 | Vestiairecollective | [Senior Engineering Manager](https://www.arbeitnow.com/jobs/companies/vestiairecollective/senior-engineering-manager-berlin-473777) | Berlin | 2026-12-31 |
| Media | 54 |  | Wayve | [Engineering Manager, Data Enrichment](https://jobs.ashbyhq.com/wayve/f0c54810-4391-4965-93ca-2000a24199b6) | London, United Kingdom | 2026-10-14 |
| Media | 53 |  | Thales | [Ingénieur Computer Vision et Deep Learning](https://thales.wd3.myworkdayjobs.com/Careers/job/Elancourt/Ingnieur-Computer-Vision-et-Deep-Learning_R0350795-1) | Elancourt | 2026-12-09 |
| Media | 52 |  | Wayve | [Engineering Manager, Model Development Platform](https://jobs.ashbyhq.com/wayve/729822bd-d787-4010-bd4d-f662fdfed8eb) | London, United Kingdom / Herzliya, Israel | 2026-12-23 |
| Media | 52 |  | ICEYE | [Lead, AI Hardware Design Skunkworks](https://jobs.ashbyhq.com/iceye/7270373f-9e9c-4608-b492-39afa380fb48) | Valencia | 2026-11-11 |
| Media | 52 |  | Wayve | [Tech Lead - Remote Assist, Robotaxi](https://jobs.ashbyhq.com/wayve/bdf6686e-52e9-45b6-9cf3-3de9645a9b04) | London, United Kingdom | 2026-10-04 |
| Media | 51 |  | Thales | [Bid & Project Manager of Earth Observation programs H/F](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Project-Manager-H-F_R0335745) | Toulouse | 2026-12-03 |
| Media | 51 | 🆕 | Planet | [Senior Director of Engineering - Civil Government and Commercial](https://job-boards.greenhouse.io/planetlabs/jobs/8324235) | Haarlem, Netherlands / Berlin, Germany / Ljubljana, Slovenia | 2026-10-27 |
| Media | 50 | 🆕 | Jobgether | [Senior Data Scientist](https://jobs.lever.co/jobgether/9c28d83e-9182-44eb-b103-3d110d261053) | Poland / Romania | 2026-12-31 |
| Media | 50 |  | Wayve | [Engineering Manager - Compute and Data Platform](https://jobs.ashbyhq.com/wayve/6ac4d9d0-f0e2-47a1-b0ef-712c9bde1d4d) | London, United Kingdom | 2026-11-04 |
| Bassa | 49 |  | Tomtom | [Senior AI Engineer](https://www.arbeitnow.nl/jobs/companies/tomtom/senior-ai-engineer-amsterdam-the-netherlands-447060) | Amsterdam, The Netherlands | 2026-12-30 |
| Bassa | 49 |  | ICEYE | [AI Solutions Engineer](https://jobs.ashbyhq.com/iceye/9dc49b37-2a22-4e94-9af3-d4312f366cd8) | Espoo | 2026-12-16 |
| Bassa | 49 |  | ICEYE | [Forward Deployed AI Engineer, Finland](https://jobs.ashbyhq.com/iceye/b6afce4f-317c-4154-82c6-dcd5fa9895ae) | Espoo | 2026-10-19 |
| Bassa | 49 |  | Wayve | [Principal Machine Learning Engineer, Driving Product](https://jobs.ashbyhq.com/wayve/9e02479e-88c0-4e01-bb43-993d9ad5d5c7) | London, United Kingdom | 2026-10-15 |
| Bassa | 48 | 🆕 | Upfront | [Stagiair MSc Computer Vision](https://www.arbeitnow.nl/jobs/companies/upfront/stagiair-msc-computer-vision-rotterdam-341872) | Rotterdam, Zuid-Holland, Nederland | 2026-12-30 |
| Bassa | 47 |  | Jobgether | [Process Mining Manager / Team Lead Process Transformation (m/w/d)](https://jobs.lever.co/jobgether/7c122d50-a439-49a8-9d6b-71c333ff1446) | Germany | 2026-12-29 |
| Bassa | 46 | 🆕 | Doctolib | [Senior Machine Learning Engineer - Applied AI & LLMs (x/f/m)](https://www.arbeitnow.fr/jobs/companies/doctolib/senior-machine-learning-engineer-applied-ai-llms-levallois-perret-133050) | Paris | 2026-12-31 |
| Bassa | 46 | 🆕 | Agilerobotsse | [(Senior) Team Lead – Software Architecture (m/f/d)](https://www.arbeitnow.com/jobs/companies/agilerobotsse/senior-team-lead-software-architecture-munich-bavaria-89351) | Munich, Bavaria | 2026-12-31 |
| Bassa | 45 | 🆕 | Tomtom | [Senior Applied Scientist](https://www.arbeitnow.nl/jobs/companies/tomtom/senior-applied-scientist-amsterdam-the-netherlands-109643) | Amsterdam, The Netherlands | 2026-12-30 |
| Bassa | 45 |  | ICEYE | [Technical Project Manager, Security](https://jobs.ashbyhq.com/iceye/42662511-06c0-4022-92aa-8a24b3e167e8) | Espoo | 2026-12-18 |
| Bassa | 45 |  | Planet | [Technical Program Manager, Solutions](https://job-boards.greenhouse.io/planetlabs/jobs/8396499) | Ljubljana, Slovenia | 2026-11-24 |
| Bassa | 45 |  | Wayve | [Machine Learning Engineer, Synthetic Data](https://jobs.ashbyhq.com/wayve/b52585d5-ed8a-4ec8-90f5-2cd06b766e73) | London, United Kingdom | 2026-10-28 |
| Bassa | 45 |  | Wayve | [Tech Lead - Autonomy Performance, Robotaxi](https://jobs.ashbyhq.com/wayve/e457992b-17a7-44eb-8e08-0482a5632386) | London, United Kingdom | 2026-10-09 |
| Bassa | 45 |  | Thales | [Digital Ground Architect for Earth Observation](https://thales.wd3.myworkdayjobs.com/Careers/job/Toulouse/Digital-Ground-Architect-for-Earth-Observation_R0322925-1) | Toulouse | Posted 30+ Days Ago |
| Bassa | 44 |  | Jobgether | [Senior AI Solution Architect & Builder (F-M-D)](https://jobs.lever.co/jobgether/a3673b2e-3eba-4dfb-90fd-35624d9d4e21) | France | 2026-12-28 |
| Bassa | 44 |  | QinetiQ | [Naimuri - Technical Lead Defence](https://careers.qinetiq.com/job/Manchester-Naimuri-Technical-Lead-Defence-Engl/1452198533/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Manchester, England, United Kingdom | 2026-12-25 |
| Bassa | 44 |  | Helsing | [AI Research Engineer - Space](https://helsing.ai/jobs/5082081101?gh_jid=5082081101) | Barcelona; Munich - Berlin - London - Paris | 2026-12-22 |
| Bassa | 44 |  | Wayve | [Senior Technical Program Manager - AV Engineering](https://jobs.ashbyhq.com/wayve/da57d5dc-f228-4fa3-87b1-08685205f28f) | London, United Kingdom | 2026-12-17 |
| Bassa | 44 |  | Wayve | [Senior / Staff Technical Program Manager](https://jobs.ashbyhq.com/wayve/b05bb793-6686-4b18-a057-5d91a9fe1fcb) | Sunnyvale, California USA / London, United Kingdom | 2026-12-17 |
| Bassa | 44 |  | Airbus | [On-Board Computer Modelling & Simulation Lead Engineer (f/m)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Toulouse---Palays/On-Board-Computer-Modelling---Simulation-Lead-Engineer--f-m-_JR10455031) | Toulouse - Palays | 2026-12-17 |
| Bassa | 43 |  | Wayve | [Lead Technical Program Manager, Data](https://jobs.ashbyhq.com/wayve/192550ad-e0f6-42d1-a704-414671527a05) | Sunnyvale, California USA / London, United Kingdom | 2026-10-02 |
| Bassa | 42 | 🆕 | prolific | [DevEx Engineering Manager](https://www.arbeitnow.co.uk/jobs/companies/prolific/remote-devex-engineering-manager-406714) | Remote | 2026-12-31 |
| Bassa | 42 | 🆕 | Makersite GmbH | [Senior Data Scientist - Research EU/UK (m/f/x)](https://www.arbeitnow.com/jobs/companies/makersite-gmbh/remote-senior-data-scientist-research-eu-uk-berlin-474828) | Remote job | 2026-12-31 |
| Bassa | 42 | 🆕 | Loftorbital | [ML Runtime Engineer](https://www.arbeitnow.fr/jobs/companies/loftorbital/ml-runtime-engineer-toulouse-occitanie-244247) | Toulouse, Occitanie | 2026-12-30 |
| Bassa | 42 |  | Jobgether | [Data Scientist](https://jobs.lever.co/jobgether/a4521654-7582-4ca2-b582-754e1f5e72bb) | UK | 2026-12-30 |
| Bassa | 42 |  | Wayve | [Staff Machine Learning Engineer - Ops](https://jobs.ashbyhq.com/wayve/929b2cb4-a3da-4038-ab3c-62cf6f220adb) | London, United Kingdom | 2026-10-02 |
| Bassa | 42 |  | osapiens | [ML Platform Engineer (m/f/x)](https://careers.osapiens.com/en/postings/ae3d4be4-9f06-4a82-aa9f-f64a42700b07) | Munich | non indicata |
| Bassa | 40 | 🆕 | Poesis | [Head of AI](https://www.arbeitnow.ch/jobs/companies/poesis/head-of-ai-zurich-88234) | Zurich | 2026-12-30 |
| Bassa | 40 |  | QinetiQ | [Digital Engineering Technical Lead](https://careers.qinetiq.com/job/Bristol-Digital-Engineering-Technical-Lead-Engl/1432836733/?feedId=null&utm_source=J2WRSS&utm_medium=rss&utm_campaign=J2W_RSS) | Bristol, England, United Kingdom | 2026-12-28 |
| Bassa | 40 |  | Airbus | [Airbus UpNext - Sensor Calibration & Computer Vision Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Toulouse---Marius-Terc-18/Airbus-UpNext---Sensor-Calibration---Computer-Vision-Engineer_JR10467300) | Toulouse - Marius Tercé 18 | 2026-12-18 |
| Bassa | 39 | 🆕 | Jobgether | [Machine Learning Product Manager-Steering (f/m/x)](https://jobs.lever.co/jobgether/0575c46d-1245-4c05-a840-cac350cb2820) | Switzerland / Germany / Netherlands | 2026-12-31 |
| Bassa | 39 | 🆕 | Pigment | [Engineering Manager - Backend](https://www.arbeitnow.fr/jobs/companies/pigment/engineering-manager-backend-france-223065) | France | 2026-12-31 |
| Bassa | 38 | 🆕 | Jobgether | [Senior Applied AI Scientist](https://jobs.lever.co/jobgether/27c50813-0a06-4350-bec2-b76fcce5cae3) | Germany | 2026-12-31 |
| Bassa | 38 | 🆕 | Jobgether | [IA Engineer](https://jobs.lever.co/jobgether/34a87372-7863-41f9-8b85-88f14cc257a4) | Spain | 2026-12-31 |
| Bassa | 38 | 🆕 | Ami | [AMI Scientist - Geometry and 3D Vision](https://www.arbeitnow.fr/jobs/companies/ami/ami-scientist-geometry-and-3d-vision-paris-234037) | Paris | 2026-12-31 |
| Bassa | 38 | 🆕 | Optics11 | [Senior AI/ML Engineer](https://www.arbeitnow.nl/jobs/companies/optics11/senior-ai-ml-engineer-amsterdam-114628) | Amsterdam, Noord-Holland, Netherlands | 2026-12-31 |
| Bassa | 38 |  | Thales | [Artificial Intelligence Space Engineer](https://thales.wd3.myworkdayjobs.com/Careers/job/Roma/Artificial-Intelligence-Space-Engineer_R0210027) | Roma | Posted 30+ Days Ago |
| Bassa | 38 |  | Astroscale | [Computer Vision Engineer (M/F)](https://astroscale.bamboohr.com/careers/739) | France, Toulouse | non indicata |
| Bassa | 37 | 🆕 | Jobgether | [Senior Project Manager - Healthcare](https://jobs.lever.co/jobgether/c9ad3144-c995-42ab-afc2-22454097fc74) | Florida | 2026-12-31 |
| Bassa | 37 | 🆕 | Jobgether | [Senior Project Manager - OP02373](https://jobs.lever.co/jobgether/e00f4cd6-397c-433c-bb6e-3c88547b18c8) | Argentina | 2026-12-31 |
| Bassa | 37 |  | Jobgether | [Senior Project Manager](https://jobs.lever.co/jobgether/4b9fb8c1-a8fe-4b5b-a699-fb34906f2c04) | Louisiana | 2026-12-30 |
| Bassa | 37 |  | Airbus | [SAR Systems Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Portsmouth/Systems-Engineer_JR10433681) | Portsmouth | 2026-12-09 |
| Bassa | 37 |  | Safran.AI | [AI Engineer (H/F)](https://jobs.lever.co/safran-ai/866e50ff-b50d-4f57-9725-ce42f3008f05) | Paris | 2026-11-19 |
| Bassa | 37 |  | Wayve | [Staff Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/000a7973-cec6-401c-818a-06781f1f6644) | London, United Kingdom | 2026-10-14 |
| Bassa | 37 |  | Wayve | [Software Engineer, AI Libraries](https://jobs.ashbyhq.com/wayve/82f389e1-b856-4157-ab24-f83f467329e5) | London, United Kingdom | 2026-10-05 |
| Bassa | 37 |  | Wayve | [Staff Validation Systems Engineer, AI Validation](https://jobs.ashbyhq.com/wayve/eef6a32a-f223-4072-8db0-6bf1ca03f3c7) | London, United Kingdom | 2026-10-03 |
| Bassa | 36 | 🆕 | Janestreet | [Machine Learning Researcher](https://www.arbeitnow.co.uk/jobs/companies/janestreet/machine-learning-researcher-london-404012) | London | 2026-12-31 |
| Bassa | 36 | 🆕 | Prima | [Senior Machine Learning Engineer](https://www.arbeitnow.co.uk/jobs/companies/prima/senior-machine-learning-engineer-london-118028) | London | 2026-12-31 |
| Bassa | 36 |  | Airbus | [VIE - AI Research Engineer – Satellite Payload Data Processing (d/f/m)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Immenstaad-am-Bodensee/VIE---AI-Research-Engineer---Satellite-Payload-Data-Processing--d-f-m-_JR10463611) | Immenstaad am Bodensee | 2026-12-31 |
| Bassa | 36 | 🆕 | Datadog | [Senior AI Research Engineer - LLM Training & Inference Infrastructure](https://www.arbeitnow.fr/jobs/companies/datadog/senior-ai-research-engineer-llm-training-inference-infrastructure-paris-112880) | Paris | 2026-12-30 |
| Bassa | 35 | 🆕 | Lifen | [Head of AI - NLP Healthtech](https://www.arbeitnow.fr/jobs/companies/lifen/head-of-ai-nlp-healthtech-paris-63315) | Paris | 2027-01-01 |
| Bassa | 35 | 🆕 | Jobgether | [Arquitecto/a de IA – Arquitectura, Plataforma y Gobierno Técnico](https://jobs.lever.co/jobgether/f6912824-62ca-4877-b3ee-15cd616d026a) | Spain | 2026-12-31 |
| Bassa | 35 |  | Jobgether | [Principal Platform Engineer (Java / TypeScript Microservices, AI-Buil…](https://jobs.lever.co/jobgether/f408e965-2cd9-41a2-a485-ca4f9964b62a) | Poland | 2026-12-28 |
| Bassa | 35 |  | Isar Aerospace | [Senior Program Manager, Avionics (m/f/d)](https://job-boards.eu.greenhouse.io/isaraerospace/jobs/5060251101) | Parsdorf, Bavaria, Germany | 2026-12-07 |
| Bassa | 34 | 🆕 | Doctolib | [Senior IA Inference Engineer (x/f/m)](https://www.arbeitnow.fr/jobs/companies/doctolib/senior-ia-inference-engineer-levallois-perret-384250) | Paris | 2026-12-31 |
| Bassa | 34 | 🆕 | Jobgether | [Senior AI Solutions Analyst](https://jobs.lever.co/jobgether/57b57eb6-adb3-49dd-a04b-f99f303b5030) | Pennsylvania | 2026-12-31 |
| Bassa | 34 | 🆕 | Excelya | [Data Scientist - Graph Machine Learning H/F](https://www.arbeitnow.fr/jobs/companies/excelya/data-scientist-graph-machine-learning-h-f-saclay-201815) | Saclay, France | 2026-12-30 |
| Bassa | 34 |  | Airbus | [Onboard Safety Critical Software Engineer](https://ag.wd3.myworkdayjobs.com/Airbus/job/Getafe-Area/Onboard-Safety-Critical-Software-Engineer_JR10465132-1) | Getafe Area | 2026-12-16 |
| Bassa | 34 |  | Airbus | [Geospatial Commercial & Bid Manager](https://ag.wd3.myworkdayjobs.com/Airbus/job/Barcelona/Geospatial-Commercial---Bid-Manager_JR10350385) | Barcelona | Posted 30+ Days Ago |
| Bassa | 33 | 🆕 | Janestreet | [Machine Learning Research Engineer](https://www.arbeitnow.co.uk/jobs/companies/janestreet/machine-learning-research-engineer-london-163466) | London | 2026-12-31 |
| Bassa | 33 | 🆕 | Jobgether | [Certification Program Manager](https://jobs.lever.co/jobgether/63f6952d-c42f-4afe-9311-2a96a89385cb) | Netherlands / Germany / Switzerland | 2026-12-31 |
| Bassa | 33 |  | Jobgether | [Project Manager](https://jobs.lever.co/jobgether/7bc005f5-49b6-453c-9553-7a4fed3d11f4) | Bulgaria | 2026-12-29 |
| Bassa | 33 |  | Jobgether | [Team Lead, Coach Assistants](https://jobs.lever.co/jobgether/29d54776-8b6a-4853-b5e2-4f58de3a6778) | Denmark | 2026-12-29 |
| Bassa | 33 |  | Airbus | [Senior Machine Learning Engineer (d/m/w)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Stuttgart-Area/Senior-Machine-Learning-Engineer--d-m-w-_JR10459155) | Stuttgart Area | 2026-12-24 |
| Bassa | 33 |  | GE Aerospace | [Technology Manager — Artificial Intelligence and Computer Vision - GE…](https://geaerospace.wd5.myworkdayjobs.com/GE_ExternalSite/job/Niskayuna/Technology-Manager---Artificial-Intelligence-and-Computer-Vision---GE-Aerospace-Research_R5043829-2) | Niskayuna | 2026-12-24 |
| Bassa | 33 |  | Airbus | [Software Developer for Computer Vision projects (d/m/f)](https://ag.wd3.myworkdayjobs.com/Airbus/job/Manching/Software-Developer-for-Computer-Vision-projects--d-m-f-_JR10464528) | Manching | 2026-12-22 |
| Bassa | 32 | 🆕 | Zable | [Data Scientist - UK Cards](https://www.arbeitnow.co.uk/jobs/companies/zable/data-scientist-uk-cards-london-448576) | London | 2026-12-31 |
| Bassa | 32 | 🆕 | Jobgether | [SOC Technical Lead](https://jobs.lever.co/jobgether/ad947715-a53a-4648-950c-80e9439fd4d8) | Tennessee | 2026-12-31 |
| Bassa | 32 | 🆕 | Prima | [Machine Learning Engineer](https://www.arbeitnow.co.uk/jobs/companies/prima/machine-learning-engineer-london-105737) | London | 2026-12-31 |
| Bassa | 32 |  | Rolls-Royce | [Research Engineer - Physical AI and Computer Vision](https://rollsroyce.wd3.myworkdayjobs.com/professional/job/Derby/Research-Engineer---Physical-AI-and-Computer-Vision_JR6163731-1) | Derby | 2026-12-16 |
| Bassa | 32 |  | Boeing | [Software Engineer, Machine Learning (ML), (Associate, Experienced, or…](https://boeing.wd1.myworkdayjobs.com/EXTERNAL_CAREERS/job/USA---Berkeley-MO/Software-Engineer--Machine-Learning--ML----Associate--Experienced--or-Senior-_JR2026529341-1) | 2 Locations | 2026-12-12 |
| Bassa | 32 |  | Northrop Grumman | [Principal Data Scientist - Machine Learning](https://ngc.wd1.myworkdayjobs.com/Northrop_Grumman_External_Site/job/United-States-California-San-Diego/Principal-Data-Scientist---Machine-Learning_R10258252-1) | 2 Locations | 2026-12-03 |
| Bassa | 32 |  | Thales | [Tech Lead IA F/H](https://thales.wd3.myworkdayjobs.com/Careers/job/Vlizy-Villacoublay/Tech-Lead-IA-F-H_R0344884-1) | Vélizy-Villacoublay | Posted 30+ Days Ago |
| Bassa | 32 |  | RTX | [Principal Data Scientist & Machine Learning Researcher](https://globalhr.wd5.myworkdayjobs.com/REC_RTX_Ext_Gateway/job/Gloucester-South-Gloucestershire/Principal-Data-Scientist---Machine-Learning-Researcher_01804570) | 3 Locations | Posted 30+ Days Ago |
| Bassa | 31 |  | P1 Security | [Project Manager (Contractor, part-time) - French-speaking](https://www.arbeitnow.fr/jobs/companies/p1-security/project-manager-contractor-part-time-french-speaking-paris-497824) | Paris | 2026-12-30 |
| Bassa | 31 |  | Jobgether | [AI Adoption Lead](https://jobs.lever.co/jobgether/e22e5ad5-e9e1-45b9-a15c-c4df0d426c0d) | Germany | 2026-12-28 |
| Bassa | 30 | 🆕 | Neuralconcept | [Forward Deployed AI Engineer - France](https://www.arbeitnow.fr/jobs/companies/neuralconcept/forward-deployed-ai-engineer-france-paris-459823) | Paris | 2026-12-30 |
| Bassa | 30 |  | Jobgether | [Senior Data Engineer (m/w/d) - Palantir Foundry & AI](https://jobs.lever.co/jobgether/308c011f-91d6-4c33-84e6-9b14fccd8069) | Germany | 2026-12-29 |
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
