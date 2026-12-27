# # Thomas Humbert 
### Systèmes d’information | Cybersécurité | Automatisation | Défense

Bienvenue sur mon portfolio GitHub.

Je développe ici des projets techniques autour des systèmes d’information, de l’administration Windows/Linux, de la supervision, de la cybersécurité et de l’automatisation.

Mon objectif est de construire une compréhension concrète et transversale des environnements SI : architecture, exploitation, supervision, sécurité, données et automatisation.

---

## Domaines de travail

### Systèmes & infrastructure
- Windows Server / Active Directory
- Linux
- Virtualisation avec VirtualBox
- Réseaux TCP/IP, DNS, routage et flux
- pfSense
- Administration et diagnostic

### Supervision & observabilité
- Splunk Enterprise
- Universal Forwarder
- Windows Event Logs
- Sysmon
- PowerShell
- Wazuh
- Tableaux de bord et indicateurs
- Diagnostic des chaînes de collecte

### Automatisation & développement
- Python
- PowerShell
- API REST
- Traitement et structuration de données
- Automatisation de tâches techniques

### Cybersécurité
- Gestion des vulnérabilités
- SIEM
- EDR
- Sécurité Windows
- Détection
- MITRE ATT&CK
- Gestion et analyse des risques

---

## Projets principaux

---

### Splunk Builder — SIEM / Supervision / Detection Engineering

Laboratoire Splunk conçu pour mettre en place une chaîne complète de collecte, supervision et détection : ingestion de journaux Windows/Sysmon via Universal Forwarder, configuration des flux, création de recherches SPL, normalisation CIM, supervision de la plateforme et diagnostic des incidents de collecte.

Technologies et notions travaillées : Splunk Enterprise, Universal Forwarder, SPL, CIM, tstats, Sysmon, Windows Event Logs, Monitoring Console, btool, MITRE ATT&CK, troubleshooting, MCO, documentation technique.

Repository : [Splunk Builder](https://github.com/SG1unitis/Splunk)

---

### Lab AD/SOC — Détection Windows & MITRE ATT&CK

Environnement virtualisé permettant de travailler sur l’administration systèmes, les réseaux et la sécurité.

**Architecture :**
- Windows Server / Active Directory ;
- Windows 10 ;
- Linux ;
- pfSense ;
- Wazuh ;
- Sysmon ;
- réseau interne virtualisé.

**Travaux réalisés :**
- configuration réseau ;
- administration Active Directory ;
- gestion des flux ;
- collecte et centralisation de télémétrie ;
- supervision ;
- diagnostic et résolution d’incidents de configuration.

Repository : [Lab-AD-SOC](https://github.com/SG1unitis/Administration-Securite)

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

Repository : [SecuBot](https://github.com/SG1unitis/Secu_Bot)

---

### SIFIC — Simple File Integrity Checker

Outil Python en ligne de commande permettant de créer une baseline de hachage et de détecter les fichiers modifiés, ajoutés ou supprimés.

**Technologies et notions travaillées :** Python, intégrité fichier, hachage, CLI, JSON, tests automatisés.

Repository : [Simple File Integrity Checker](https://github.com/SG1unitis/Simple_File_Integrity_Checker)

---

### Simulateur FAIR Monte-Carlo — Risque cyber

Outil Python développé pour quantifier un risque cyber et mesurer l’impact potentiel de différentes mesures de sécurité.

- modélisation FAIR ;
- simulation Monte-Carlo ;
- 100 000 scénarios ;
- estimation de pertes financières ;
- comparaison de scénarios d’investissement ;
- génération d’indicateurs d’aide à la décision.

Repository : [Simulation de Monte-Carlo](https://github.com/SG1unitis/Simulation-de-Monte-Carlo)

---

# Technologies

**Systèmes**
`Windows Server` `Active Directory` `Linux`

**Infrastructure & réseau**
`VirtualBox` `pfSense` `TCP/IP` `DNS`

**Supervision**
`Splunk` `Wazuh` `Sysmon`

**Automatisation**
`Python` `PowerShell` `REST API`

**Cybersécurité**
`SIEM` `EDR` `MITRE ATT&CK` `Sigma`

---


## Liens

- Medium : [Writes-up CTF](https://medium.com/@THF_FR) 
