# Carnet Courses

Carnet de bord pour coursier sur la Côte d'Azur (Alpes-Maritimes, Var, Monaco) :
noter ses courses, suivre ses factures et voir ses chiffres.

**Adresse de l'appli : https://bdboff.github.io/suivi-de-course-muse-/**

## Ce que fait l'appli

- **Jour** : courses du jour, compteurs (jour / semaine / mois), ajout rapide des trajets habituels.
- **Mois** : liste groupée par semaine puis par jour, recherche par client ou ville, courses « À valider » surlignées, récap à copier et export CSV (Excel).
- **Bilan** : chiffres clés de l'année, graphique par mois, classements par semaine, trajet et client.
- **Suivi** : facturation mois par mois (nombre de courses de la direction, facture, URSSAF, net calculé, statut), comparaison avec le nombre de courses de l'appli et totaux annuels.
- **Réglages** : import depuis l'appli Notes, renommage d'un client partout, transfert entre appareils par code texte (sans compte), export complet, effacement des données.

## Technique

- Un seul fichier `index.html` (HTML + CSS + JavaScript, sans framework, sans serveur).
- Données enregistrées sur le téléphone (`localStorage`), utilisable sans connexion.
- 317 communes embarquées (Alpes-Maritimes, Var et Monaco), avec code postal, triées par population.
- Mode clair / sombre automatique, pensé d'abord pour iPhone (barre d'onglets en bas, fenêtre de saisie qui monte du bas).

## Installer sur iPhone

1. Ouvre l'adresse ci-dessus dans **Safari**.
2. Appuie sur **Partager** (le carré avec une flèche vers le haut, en bas de l'écran).
3. Appuie sur **« Sur l'écran d'accueil »**, puis sur **Ajouter**.
4. L'icône « Courses » apparaît sur l'écran d'accueil et s'ouvre en plein écran.

## Publication (GitHub Pages)

Le dépôt contient `.github/workflows/deploy.yml` : chaque push sur `main`
publie automatiquement le site. Dans GitHub, une seule fois :
Réglages du dépôt → Pages → « Build and deployment » → Source : **GitHub Actions**.
