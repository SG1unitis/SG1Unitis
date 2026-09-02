# # Thomas Humbert — Analyste cybersécurité | SOC / Blue Team / Detection Engineering

Profil junior en cybersécurité, orienté analyse SOC, détection Windows/Active Directory, réponse à incident et analyse de risque cyber.

## Positionnement

- Analyse SOC / Blue Team
- Detection Engineering
- Sécurité Windows / Active Directory
- Investigation et réponse à incident
- Analyse de logs Windows, Sysmon et SIEM
- Cartographie MITRE ATT&CK
- Analyse de risque cyber et gouvernance SSI

## Projets principaux

---

### Splunk Builder — SIEM / Supervision / Detection Engineering

Laboratoire Splunk conçu pour mettre en place une chaîne complète de collecte, supervision et détection : ingestion de journaux Windows/Sysmon via Universal Forwarder, configuration des flux, création de recherches SPL, normalisation CIM, supervision de la plateforme et diagnostic des incidents de collecte.

Technologies et notions travaillées : Splunk Enterprise, Universal Forwarder, SPL, CIM, tstats, Sysmon, Windows Event Logs, Monitoring Console, btool, MITRE ATT&CK, troubleshooting, MCO, documentation technique.

Repository : [Splunk Builder](https://github.com/SG1unitis/Splunk_Lab)

---

### Lab AD/SOC — Détection Windows & MITRE ATT&CK

Laboratoire Active Directory conçu pour simuler des comportements adverses, collecter la télémétrie Windows avec Sysmon/WEF, centraliser les événements dans Wazuh, créer des règles de détection personnalisées et produire des analyses SOC mappées sur MITRE ATT&CK.

**Technologies et notions travaillées :** Active Directory, Sysmon, WEF, Wazuh, règles de détection, Atomic Red Team, MITRE ATT&CK, rapport d’incident.

Repository : [Lab-AD-SOC](https://github.com/SG1unitis/Lab-AD-SOC)

---

### Sigma Detection Rules — Windows / Sysmon / MITRE ATT&CK

Pack de règles Sigma rédigées à partir d’exercices de détection Windows et du CTF SigHunt de TryHackMe.

Le projet vise à démontrer une démarche de Detection Engineering : extraction de comportements suspects, rédaction de règles Sigma propres, distinction entre indicateurs CTF et détections comportementales réutilisables, réduction des faux positifs et mapping MITRE ATT&CK.

**Technologies et notions travaillées** : Sigma, Sysmon, Windows Event Logs, MITRE ATT&CK, LOLBins, persistance, privilege escalation, exfiltration, détection comportementale, documentation des faux positifs.

Repository : [Sigma-Rules](https://github.com/SG1unitis/Sigma-Rules) 

---

### SecuBot — Add-in Outlook d’analyse d’URL suspectes

Outil défensif conçu pour analyser des liens suspects dans un contexte phishing. Le projet repose sur un add-in Outlook, un backend Flask et des sources d’enrichissement externes pour aider à qualifier une URL.

**Technologies et notions travaillées :** analyse d’URL, phishing, enrichissement d’indicateurs, API, Flask, outillage défensif.

Repository : [SecuBot](https://github.com/SG1unitis/SecuBot)

---

### SIFIC — Simple File Integrity Checker

Outil Python en ligne de commande permettant de créer une baseline de hachage et de détecter les fichiers modifiés, ajoutés ou supprimés.

**Technologies et notions travaillées :** Python, intégrité fichier, hachage, CLI, JSON, tests automatisés.

Repository : [Simple File Integrity Checker](https://github.com/SG1unitis/Simple_File_Integrity_Checker)

---

### Simulateur FAIR Monte-Carlo — Risque cyber

Application Streamlit permettant de simuler une exposition au risque cyber à partir d’une logique Monte-Carlo inspirée de la méthode FAIR.

**Technologies et notions travaillées :** analyse quantitative du risque cyber, simulation Monte-Carlo, Streamlit, visualisation, aide à la décision.

Repository : [Simulation de Monte-Carlo](https://github.com/SG1unitis/Simulation-de-Monte-Carlo)

## Feuille de route technique

Priorité actuelle : renforcer le socle Blue Team / Detection Engineering.

1. Finaliser un lab Detection Engineering Windows/AD complet
2. Construire un pack de règles Sigma + SPL + KQL
3. Monter un lab d’investigation M365 / Sentinel
4. Rédiger un guide opérationnel sur Splunk
5. Développer un mini-SOAR Python d’enrichissement d’alertes
6. Ajouter un workflow DFIR avec Velociraptor et rapport d’incident
7. Savoir administrer Splunk

## Stack et outils travaillés

- **SIEM / logs :** Wazuh, Splunk, ELK, Sysmon, WEF
- **Détection :** Sigma, SPL, MITRE ATT&CK, Atomic Red Team
- **Windows / AD :** Active Directory, GPO, AppLocker, LAPS
- **Python :** scripts défensifs, automatisation, analyse d’indicateurs
- **Risque cyber :** FAIR, Monte-Carlo, gouvernance SSI

## Liens

- Medium : [Writes-up CTF](https://medium.com/@THF_FR) 
