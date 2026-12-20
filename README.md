# StageConnect – Plateforme de Recrutement, Stages et Opportunités

Projet ERP & Automatisation IA réalisé avec **Odoo 19** et **n8n** dans le cadre du cours *Gestion de la technologie de l'information* (ISG Sousse – 3ème LIG).

StageConnect met en relation les étudiants avec les entreprises partenaires qui proposent des stages. Les candidatures sont analysées automatiquement par un agent IA (Gemini) qui donne un score de compatibilité, classe la candidature et prévient le candidat par e-mail. Un assistant IA (chatbot) répond aux visiteurs du site, et les conventions de stage sont gérées directement dans Odoo.

## Équipe

**Chef d'équipe :** Mahjoub Selma

| Membre | Groupe |
|---|---|
| Mahjoub Selma | G4 |
| Houij Maram | G4 |
| Jaballah Meriem | G4 |
| Boukadida Mohamed Sedki | G1 |
| Hmida Safa | G4 |
| Kacem Hanin | G4 |
| Issaoui Nour | G4 |

## Technologies

- Odoo 19 (image Docker `odoo:19.0`)
- PostgreSQL 16 (image Docker `postgres:16`)
- n8n (image Docker `n8nio/n8n`)
- Mailpit, serveur e-mail de test (image Docker `axllent/mailpit`)
- Google Gemini (API d'IA, appelée depuis n8n)
- Docker & Docker Compose
- VS Code, Git et GitHub

## Structure du dépôt

```
.
├── config/
│   └── odoo.conf          # configuration d'Odoo
├── custom_addons/         # les 4 modules Odoo personnalisés
│   ├── stage_entreprise/
│   ├── stage_convention/
│   ├── stage_matching/
│   └── stage_portail/
├── workflows/             # workflows n8n exportés (.json)
│   ├── WF1_matching_IA_gemini.json
│   └── WF2_chatbot_gemini.json
├── docker-compose.yml     # lancement d'Odoo, PostgreSQL, n8n et Mailpit
├── .gitignore
└── README.md
```

## Modules Odoo

**Modules natifs utilisés :** Recrutement, Site Web, CRM, Employés, Contacts, Discussion.

**Modules personnalisés** (dans `custom_addons/`) :

| Module | Rôle |
|---|---|
| **StageConnect - Entreprises partenaires** (`stage_entreprise`) | Fiche des entreprises partenaires (secteur, ville, contact, responsable des stages, capacité d'accueil), liée au CRM et à leurs offres de stage. |
| **StageConnect - Conventions de stage** (`stage_convention`) | Création et suivi des conventions de stage (étudiant, entreprise, dates, état). |
| **StageConnect - Matching IA des candidatures** (`stage_matching`) | Envoie le CV à n8n, reçoit le score IA, classe la candidature (Très compatible / À étudier / Non retenu), change l'étape et envoie l'e-mail au candidat. |
| **StageConnect - Portail web des stages** (`stage_portail`) | Pages publiques `/stages` et `/entreprises`, candidature en ligne, espace entreprise (`/mon-espace`) et bulle « Assistant » (chatbot). |

## Workflows n8n

1. **WF1 – Matching IA (Gemini)** : Odoo envoie la candidature, Gemini analyse le CV et donne un score. Selon le score (70 et plus : très compatible, 40 à 69 : à étudier, moins de 40 : non retenu), un e-mail de refus est rédigé si besoin, puis le résultat est renvoyé à Odoo.
2. **WF2 – Chatbot (Gemini)** : répond aux visiteurs du site (offres, état d'une candidature, conventions, partenariats) et passe la main à un humain si nécessaire.

Les workflows sont exportés au format `.json` dans le dossier `workflows/`.

## Installation et lancement

1. Installer **Docker Desktop** et **Git**.
2. Ouvrir un terminal, puis taper dans l'ordre :
   ```bash
   git clone https://github.com/salmamhj424-lgtm/stageconnect.git
   cd stageconnect
   git checkout main
   git pull
   ```
3. Ouvrir Docker Desktop, puis lancer les services :
   ```bash
   docker compose up -d
   ```
4. Ouvrir dans le navigateur :
   - Odoo : http://localhost:8069
   - n8n : http://localhost:5678
   - Mailpit (e-mails reçus) : http://localhost:8025
5. Arrêter les services :
   ```bash
   docker compose stop
   ```

## Configuration

1. **Base Odoo** : sur http://localhost:8069/web/database/manager, créer la base `stageconnect` (langue Français, sans données de démonstration).
2. **Modules** : Applications > « Mettre à jour la liste des applications », puis installer dans l'ordre : Entreprises partenaires, Conventions de stage, Matching IA des candidatures, Portail web des stages.
3. **Serveur e-mail de test** : activer le mode développeur (Paramètres, tout en bas), puis Paramètres > Technique > Serveurs de courrier sortant > Nouveau. Hôte `mailpit`, port `1025`, chiffrement « Aucun ».
4. **Clé Gemini** : créer sa clé sur https://aistudio.google.com/apikey. Dans n8n : Credentials > Create credential > « Google Gemini(PaLM) Api », coller la clé.
5. **Workflows** : dans n8n, importer les 2 fichiers du dossier `workflows/`, choisir son credential dans chaque nœud « Gemini », puis cliquer sur **Publish**.
6. **Relier Odoo à n8n** : dans Odoo, Matching IA > Configuration > Paramètres :
   - Workflow n8n : `http://n8n:5678/webhook/stage-matching`
   - Adresse d'Odoo pour n8n : `http://odoo:8069`
   - cliquer sur « Générer un nouveau jeton », puis Enregistrer.
7. **Tester** : sur http://localhost:8069/stages, poser une question à l'Assistant, puis postuler à une offre avec un CV PDF. Le score IA apparaît sur la candidature dans Odoo en moins d'une minute.

> **Sécurité :** aucune clé API ni aucun mot de passe réel ne doit être mis dans ce dépôt. Chaque membre utilise sa propre clé Gemini, enregistrée seulement dans son n8n.

## Organisation du travail

- Une branche par tâche (`feature/...`).
- Chaque membre envoie son travail par **Pull Request**.
- Le chef d'équipe relit et fusionne les Pull Requests dans `main`.
## Conception : BPMN WF1 (Matching IA des CV)

![BPMN WF1 - Matching IA](BPMN_WF1_Matching_IA.png)
