# Surveillance des journaux Windows et simulation SOC avec Splunk

## Présentation du projet
Ce projet présente une simulation de Centre Opérationnel de Sécurité (SOC) axée sur la surveillance des événements de sécurité Windows, la détection des échecs d'authentification et la corrélation chronologique des événements à l'aide de Splunk Enterprise hébergé sur Ubuntu Server.

## Architecture
- **Poste client Windows (`WIN-ENDPOINT-01`)** : génère les journaux `WinEventLog:Security` et les transmet via Splunk Universal Forwarder.
- **Ubuntu Server** : héberge **Splunk Enterprise** (`<IP_SERVEUR_SPLUNK>:9997`) pour centraliser, indexer et analyser les journaux de sécurité.
- **VMware** : couche de virtualisation hébergeant le poste Windows et le serveur SIEM Ubuntu Server.

## Technologies utilisées
- Windows (10/11)
- Ubuntu Server
- Splunk Enterprise
- Splunk Universal Forwarder
- Journaux d'événements Windows (Windows Event Logs)
- SPL (Search Processing Language)
- VMware

## Scénario d'investigation SOC
Une simulation d'authentification contrôlée a été réalisée sur un poste Windows :
- **4 échecs d'authentification** (`EventCode 4625`).
- **1 connexion interactive réussie** (`EventCode 4624`) suivie d'une **attribution de privilèges spéciaux** (`EventCode 4672`) sur le compte cible, accompagnées de sessions système internes (`AUTORITE NT`) dans la chronologie environnante.

## Requêtes de détection SPL
- `spl-queries/failed_authentication.spl` : extrait les échecs `4625` à partir des champs Windows localisés en français.
- `spl-queries/authentication_correlation.spl` : corrèle chronologiquement les événements `4625`, `4624` et `4672`.
- `spl-queries/brute_force_detection.spl` : détecte 3 échecs ou plus sur une fenêtre de 2 minutes.

## Documentation et preuves
- `documentation/` : rapport technique complet (version anonymisée).
- `screenshots/` : captures d'écran des recherches Splunk, des événements bruts et de la corrélation (version anonymisée).

## Périmètre et limites
- Simulation d'authentification locale uniquement ; la détection de scan de ports réseau est hors périmètre de ce dépôt.
- Les détails internes d'administration système, de stockage ou de durcissement d'Ubuntu Server ne sont pas documentés ici.

## Avertissement
Ce projet a été réalisé dans un environnement de laboratoire isolé et autorisé, à des fins pédagogiques et de formation en cybersécurité.
