# Avenir Télécom — Salesforce

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

---

## 🇫🇷 Français

Exemples de code Salesforce (Apex, trigger, Lightning Web Component, formulaire Web-to-Lead) réalisés pour le projet **Avenir Télécom**, un projet de formation du titre RNCP niveau 6 « Développeur Concepteur Logiciel » (OpenClassrooms).

> **À savoir.** Le livrable principal du projet est la préparation de la livraison : 20 user stories chiffrées, cahier de tests et référentiel Apex. Ce dépôt en illustre quelques user stories par du code. Ce n'est pas une application complète, et il n'a pas été déployé en production.

📖 [Lire l'étude de cas](https://aicha-imene-dahoumane-portfolio.vercel.app/fr/projects/avenir-telecom-lightning-app)

### Contenu

| Besoin | Fichiers | Ce que fait le code |
|---|---|---|
| Nommage des opportunités | `OpportunityTrigger` | À la création, nomme l'opportunité « Compte-date ». Les comptes sont lus en une seule requête, hors boucle. Sans compte, elle devient « Unassigned Account ». |
| Notification d'un lead | `LeadNotificationHelper` | Méthode appelable depuis un Flow, qui prévient par e-mail le propriétaire du lead. |
| Synthèse d'une opportunité | `OpportunityPDFHelper`, LWC `opportunityPDF` | Un bouton affiche la synthèse de l'opportunité dans la page. |
| Vérification du SIREN | `AccountVerificationService` | Maquette de la vérification. |
| Export des opportunités | `OpportunityExporter` | Construit un CSV et l'écrit dans les logs. |
| Purge des données | `DataPurgeScheduler` | Tâche planifiée qui supprime les comptes non modifiés depuis plus de trois ans. |
| Demande de contact | `Form/` | Formulaire HTML Web-to-Lead. |

```
force-app/main/default/
├── classes/     # Apex et tests Apex
├── lwc/         # Composant opportunityPDF
└── triggers/    # OpportunityTrigger
Form/            # Formulaire Web-to-Lead (HTML, CSS)
config/          # Définition de scratch org
scripts/         # Exemples Apex anonyme et SOQL
```

### Limites connues

- **SIREN** : le contrôle porte seulement sur les deux premiers chiffres ; aucun service externe n'est appelé.
- **PDF** : la synthèse est un texte affiché à l'écran, pas encore un fichier PDF.
- **Export SFTP** : l'envoi est simulé.
- **Purge** : la suppression est directe, sans journal d'audit. À ne pas planifier dans une org contenant de vraies données.
- **Notifications** : un e-mail est envoyé par lead, dans une boucle ; à regrouper pour de gros volumes.
- **Tests Apex** : `OpportunityPDFHelperTest` appelle une méthode renommée depuis et ne compile pas en l'état ; `LeadNotificationHelperTest` vérifie seulement l'absence d'erreur.
- **Outillage JavaScript** : le test du composant est encore le modèle généré, et la configuration ESLint est à migrer vers le format d'ESLint 9.

### Explorer le projet

Prérequis : [Node.js](https://nodejs.org/), [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) et une org de développement **vide**.

```bash
# 1. Récupérer le code
git clone https://github.com/Aiyeesha/Avenir-TELECOM.git
cd Avenir-TELECOM

# 2. Installer les outils (l'option contourne un conflit de versions d'ESLint)
npm install --legacy-peer-deps

# 3. Lancer le test du composant Lightning
npm test

# 4. Se connecter à l'org de développement
sf org login web --alias avenir-dev

# 5. Vérifier une partie du code dans l'org, sans rien y enregistrer
sf project deploy start --source-dir force-app/main/default/triggers --target-org avenir-dev --dry-run
```

Pour utiliser le formulaire, remplacez dans `Form/form.html` l'identifiant d'org (`oid`), le champ personnalisé de l'offre et l'adresse de retour (`retURL`) par les vôtres.

### Autrice

**Aïcha Imène DAHOUMANE** — [Portfolio](https://aicha-imene-dahoumane-portfolio.vercel.app/fr) · [GitHub](https://github.com/Aiyeesha)

---

## 🇬🇧 English

Salesforce code samples (Apex, trigger, Lightning Web Component, Web-to-Lead form) written for **Avenir Télécom**, a training project for the French RNCP level 6 qualification in software design and development (OpenClassrooms).

> **Please note.** The project's main deliverable is the preparation of the delivery: 20 estimated user stories, a test plan and an Apex reference guide. This repository illustrates a few of those stories with code. It is not a complete application and has not been deployed to production.

📖 [Read the case study](https://aicha-imene-dahoumane-portfolio.vercel.app/en/projects/avenir-telecom-lightning-app)

### Contents

| Need | Files | What the code does |
|---|---|---|
| Opportunity naming | `OpportunityTrigger` | On creation, names the opportunity "Account-date". Accounts are read in a single query, outside the loop. Without an account, it becomes "Unassigned Account". |
| Lead notification | `LeadNotificationHelper` | Method callable from a Flow that emails the lead's owner. |
| Opportunity summary | `OpportunityPDFHelper`, `opportunityPDF` LWC | A button shows the opportunity's summary on the page. |
| SIREN check (French company number) | `AccountVerificationService` | Mock-up of the check. |
| Opportunity export | `OpportunityExporter` | Builds a CSV and writes it to the logs. |
| Data purge | `DataPurgeScheduler` | Scheduled job that deletes accounts not modified for over three years. |
| Contact request | `Form/` | Web-to-Lead HTML form. |

```
force-app/main/default/
├── classes/     # Apex and Apex tests
├── lwc/         # opportunityPDF component
└── triggers/    # OpportunityTrigger
Form/            # Web-to-Lead form (HTML, CSS)
config/          # Scratch org definition
scripts/         # Anonymous Apex and SOQL samples
```

### Known limitations

- **SIREN**: only the first two digits are checked; no external service is called.
- **PDF**: the summary is text shown on screen, not a PDF file yet.
- **SFTP export**: the upload is simulated.
- **Purge**: records are deleted directly, with no audit log. Do not schedule it in an org that holds real data.
- **Notifications**: one email is sent per lead, inside a loop; they should be grouped for large volumes.
- **Apex tests**: `OpportunityPDFHelperTest` calls a method that has since been renamed and does not compile as is; `LeadNotificationHelperTest` only checks that no error occurs.
- **JavaScript tooling**: the component's test is still the generated template, and the ESLint configuration needs migrating to the ESLint 9 format.

### Explore the project

You need [Node.js](https://nodejs.org/), the [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) and an **empty** development org.

```bash
# 1. Get the code
git clone https://github.com/Aiyeesha/Avenir-TELECOM.git
cd Avenir-TELECOM

# 2. Install the tools (the option works around an ESLint version conflict)
npm install --legacy-peer-deps

# 3. Run the Lightning component's test
npm test

# 4. Log in to the development org
sf org login web --alias avenir-dev

# 5. Check part of the code against the org, without saving anything there
sf project deploy start --source-dir force-app/main/default/triggers --target-org avenir-dev --dry-run
```

To use the form, replace the org ID (`oid`), the custom offer field and the return address (`retURL`) in `Form/form.html` with your own.

### Author

**Aïcha Imène DAHOUMANE** — [Portfolio](https://aicha-imene-dahoumane-portfolio.vercel.app/en) · [GitHub](https://github.com/Aiyeesha)
