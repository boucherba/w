# ⚡ WattPilot — Gestion et estimation de la consommation électrique

**WattPilot** est une application web en français qui permet d'estimer la consommation électrique et le coût d'utilisation des appareils d'une installation personnelle : ordinateur, écrans, réfrigérateur, micro-ondes, éclairage, appareils connectés et autres équipements.

L'objectif est de comprendre ce qui consomme le plus, d'anticiper ses dépenses d'électricité et de comparer différents usages. L'application fonctionne entièrement dans le navigateur, sans compte utilisateur, serveur ou dépendance externe.

## Table des matières

- [Fonctionnalités](#fonctionnalités)
- [Vue 1 — Tableau de bord](#vue-1--tableau-de-bord)
- [Vue 2 — Mes appareils](#vue-2--mes-appareils)
- [Méthode de calcul](#méthode-de-calcul)
- [Sauvegarde et confidentialité](#sauvegarde-et-confidentialité)
- [Installation locale](#installation-locale)
- [Déploiement sur GitHub Pages](#déploiement-sur-github-pages)
- [Structure du projet](#structure-du-projet)
- [Limites et bonnes pratiques](#limites-et-bonnes-pratiques)

## Fonctionnalités

| Fonctionnalité | Description |
| --- | --- |
| Tableau de bord global | Consommation cumulée de tous les appareils inclus dans les calculs. |
| Estimations temporelles | Résultats par heure moyenne, jour, mois de 30 jours et année de 365 jours. |
| Coût de l'électricité | Estimation du coût en euros à partir d'un tarif personnalisable en €/kWh. |
| Gestion des appareils | Ajout, modification, suppression et activation/désactivation des articles. |
| Temps d'utilisation | Durée quotidienne en heures et minutes, avec fréquence hebdomadaire. |
| Puissance en veille | Prise en compte de la consommation pendant les périodes d'inactivité. |
| Quantité | Gestion de plusieurs appareils identiques sur une seule ligne. |
| Visualisations | Classement des principaux consommateurs et répartition de la consommation par catégorie. |
| Recherche et tri | Recherche par nom, catégorie ou note et tri par coût, nom ou puissance. |
| Sauvegarde locale | Conservation du tarif et de l'inventaire dans le navigateur. |
| Export JSON | Sauvegarde complète et réutilisable des données de l'application. |
| Import JSON | Restauration ou transfert d'une sauvegarde WattPilot. |
| Export CSV | Export des appareils et des estimations pour exploitation dans un tableur. |
| Interface responsive | Thème sombre et adaptation aux écrans d'ordinateur et de smartphone. |

## Vue 1 — Tableau de bord

La vue **Ma consommation** affiche les indicateurs globaux de l'installation.

### Indicateurs énergétiques et financiers

| Période | Signification |
| --- | --- |
| Par heure | Consommation moyenne par heure, répartie sur les 24 heures d'une journée moyenne. |
| Par jour | Consommation quotidienne moyenne, tenant compte des jours d'utilisation par semaine. |
| Par mois | Projection sur 30 jours. |
| Par an | Projection sur 365 jours. |

Chaque indicateur comprend la consommation en **kWh** et le coût estimé en **euros**. Les totaux sont recalculés automatiquement à chaque modification du prix du kWh ou de l'inventaire.

### Tarif de l'électricité

Le champ **Prix de l'électricité** permet de saisir son propre tarif en €/kWh.

La valeur initiale de **0,20 €/kWh** est un exemple : elle ne correspond pas nécessairement au contrat de l'utilisateur. Il est conseillé de la remplacer par le prix variable du kWh indiqué sur sa facture.

### Analyse des consommations

- Classement des dix appareils les plus énergivores, avec leur consommation et leur coût.
- Sélection de la période d'analyse : jour, mois ou année.
- Graphique circulaire de répartition de l'énergie par catégorie, avec pourcentages.
- Nombre d'articles inclus par rapport au nombre total d'articles enregistrés.
- Puissance moyenne de l'installation sur une journée, exprimée en watts.
- Coût mensuel estimé de la consommation en veille.

## Vue 2 — Mes appareils

Cette vue constitue l'inventaire des équipements électriques.

### Ajouter ou modifier un appareil

Pour ajouter un article, ouvrir **Mes appareils**, cliquer sur **Ajouter un appareil**, puis compléter les champs suivants :

| Champ | Unité / format | Utilisation |
| --- | --- | --- |
| Nom de l'article | Texte | Marque, modèle ou nom libre de l'appareil. |
| Catégorie | Liste | Regroupement des appareils par type. |
| Puissance en utilisation | W | Puissance électrique réellement absorbée pendant l'utilisation. |
| Puissance en veille | W | Puissance absorbée en dehors des périodes d'utilisation. |
| Durée par jour d'utilisation | Heures et minutes | Temps d'utilisation lors d'un jour où l'appareil est utilisé. |
| Jours d'utilisation / semaine | 0 à 7 jours | Fréquence hebdomadaire d'utilisation. |
| Quantité | Nombre entier | Nombre d'appareils identiques. |
| Note (facultative) | Texte | Précisions sur le programme, la mesure ou la source de la puissance. |

Les catégories disponibles sont : **Informatique**, **Électroménager**, **Éclairage**, **Multimédia**, **Climatisation & air**, **Chauffage** et **Autres**.

Le formulaire affiche un aperçu du coût mensuel avant l'enregistrement. Le temps d'utilisation ne peut pas dépasser 24 heures par jour.

### Gérer l'inventaire

- **Modifier** : changer les informations et les habitudes d'utilisation d'un appareil.
- **Inclure / exclure** : retirer temporairement un appareil des estimations sans le supprimer.
- **Supprimer** : retirer définitivement un article après confirmation.
- **Rechercher** : filtrer les appareils par nom, catégorie ou note.
- **Filtrer** : afficher une catégorie particulière.
- **Trier** : ordonner par coût mensuel décroissant, nom alphabétique ou puissance décroissante.
- **Comparer** : consulter la consommation et le coût mensuels de chaque appareil dans le tableau.

Le tableau affiche la puissance, la veille lorsqu'elle est renseignée, la durée d'utilisation, la fréquence, la quantité, les kWh mensuels, le coût mensuel et l'état d'inclusion.

### Exemples préremplis

L'application contient des appareils de démonstration modifiables pour faciliter sa première utilisation.

| Article | Puissance active indicative | Veille | Durée par jour | Fréquence | Inclus au départ |
| --- | ---: | ---: | ---: | ---: | --- |
| PC gaming | 300 W | 0 W | 4 h | 7/7 | Oui |
| MSI MAG 27C6X | 30 W | 0,5 W | 6 h | 7/7 | Oui |
| EVICIV tactile 15,6 pouces | 10 W | 0 W | 6 h | 7/7 | Oui |
| Samsung MG23K3513AK/EF | 1 250 W | 0 W | 10 min | 7/7 | Non |
| Mini-réfrigérateur vitré | 35 W en moyenne | 0 W | 24 h | 7/7 | Non |

> **Important :** ces puissances et durées sont des hypothèses de démonstration, pas des mesures vérifiées ni des caractéristiques garanties par les fabricants. Remplacez-les par vos valeurs réelles. Les deux derniers appareils sont désactivés par défaut pour éviter de les compter avant utilisation.

## Méthode de calcul

### Différence entre W et kWh

- **W (watt)** : puissance électrique instantanée.
- **kW (kilowatt)** : 1 000 W.
- **kWh (kilowattheure)** : énergie consommée pendant une durée donnée.

Par exemple, un appareil de 1 000 W utilisé pendant une heure consomme 1 kWh.

### Durée moyenne quotidienne

```text
Durée moyenne active (h/jour)
  = (heures + minutes / 60) × jours d'utilisation / 7
```

La fréquence hebdomadaire permet de modéliser un appareil utilisé seulement certains jours de la semaine.

### Consommation d'un appareil

```text
Énergie active (kWh/jour)
  = puissance active (W) × durée moyenne active (h) / 1 000

Énergie en veille (kWh/jour)
  = puissance en veille (W) × (24 − durée moyenne active) / 1 000

Énergie totale (kWh/jour)
  = (énergie active + énergie en veille) × quantité
```

La veille est supposée permanente pendant les périodes où l'appareil n'est pas utilisé, y compris les jours sans utilisation. Si l'appareil est éteint sans consommation ou débranché pendant ces périodes, saisir 0 W en veille.

### Estimations globales

Seuls les appareils inclus participent aux totaux.

```text
Consommation globale / jour = somme des consommations quotidiennes

Consommation horaire moyenne = consommation globale / jour ÷ 24
Consommation mensuelle       = consommation globale / jour × 30
Consommation annuelle        = consommation globale / jour × 365

Coût de l'électricité (€)    = consommation (kWh) × tarif (€/kWh)
Puissance moyenne (W)        = consommation globale / jour × 1 000 ÷ 24
```

### Exemple : micro-ondes

Hypothèse d'un micro-ondes absorbant 1 250 W, utilisé 10 minutes par jour, 7 jours sur 7, sans veille, avec un tarif de 0,20 €/kWh.

| Période | Énergie estimée | Coût estimé |
| --- | ---: | ---: |
| 10 minutes de fonctionnement | 0,2083 kWh | 0,0417 € |
| Heure moyenne sur 24 h | 0,0087 kWh | 0,0017 € |
| Jour | 0,2083 kWh | 0,0417 € |
| Mois de 30 jours | 6,25 kWh | 1,25 € |
| Année de 365 jours | 76,04 kWh | 15,21 € |

L'**heure moyenne** n'est donc pas l'énergie consommée pendant une heure de fonctionnement continu. Dans cet exemple, une heure de fonctionnement continu à 1 250 W consommerait 1,25 kWh.

## Sauvegarde et confidentialité

### Stockage local

L'application utilise le mécanisme `localStorage` du navigateur pour sauvegarder le tarif et la liste des appareils lors des modifications.

- Aucun compte utilisateur n'est nécessaire.
- Aucun serveur applicatif ni base de données distante n'est utilisé.
- Les données saisies ne sont pas envoyées par l'application à un service externe.
- Aucune synchronisation automatique entre navigateurs, appareils ou adresses du site n'est prévue.
- La suppression des données de navigation peut effacer l'inventaire enregistré. En navigation privée, la conservation peut être temporaire.

### Export JSON

Le bouton **Exporter JSON** télécharge une sauvegarde nommée `wattpilot-sauvegarde.json`, comprenant la version du format, le tarif et l'ensemble des articles, y compris les articles désactivés.

### Import JSON

Le bouton **Importer** permet de restaurer un fichier JSON créé par WattPilot. Le format est vérifié avant l'import. Un message de confirmation prévient que l'inventaire et le tarif actuels seront remplacés.

Il est recommandé d'exporter une sauvegarde avant toute restauration importante.

### Export CSV

Le bouton **Exporter CSV** crée le fichier `wattpilot-appareils.csv`, compatible avec les logiciels de tableur tels que Microsoft Excel, LibreOffice Calc et Google Sheets.

Le fichier comprend notamment :

- le nom et la catégorie ;
- la puissance active et la veille ;
- la durée, la fréquence et la quantité ;
- l'état d'inclusion ;
- les kWh par jour et par mois ;
- le coût mensuel et les notes.

Le séparateur CSV est le point-virgule. Les appareils exclus sont exportés avec des estimations nulles. Le CSV est destiné à l'analyse ; seul le JSON permet de restaurer l'inventaire dans WattPilot.

## Installation locale

1. Télécharger ou cloner les fichiers du projet.
2. Ouvrir `index.html` dans un navigateur moderne.
3. Vérifier le tarif d'électricité, puis personnaliser l'inventaire.

Aucune installation de Node.js, de paquet npm ou de serveur n'est nécessaire. Le stockage local en ouvrant directement un fichier peut dépendre du navigateur.

Pour une utilisation locale via HTTP, il est également possible, si Python 3 est installé, de démarrer un petit serveur depuis le dossier du projet :

```bash
python -m http.server 8000
```

Puis ouvrir :

```text
http://localhost:8000
```

## Déploiement sur GitHub Pages

WattPilot est une application statique, conçue pour être hébergée sur GitHub Pages.

1. Créer un dépôt GitHub nommé `wattpilot` (ou utiliser un dépôt existant prévu pour cette application).
2. Ajouter à la racine du dépôt les fichiers `index.html`, `README.md` et `.nojekyll`.
3. Valider les fichiers sur la branche `main`.
4. Ouvrir **Settings → Pages** dans les paramètres du dépôt GitHub.
5. Dans **Build and deployment**, sélectionner **Deploy from a branch**.
6. Choisir la branche **main**, puis le dossier **/ (root)**.
7. Cliquer sur **Save**, attendre le déploiement et ouvrir l'adresse affichée dans les paramètres Pages.

L'adresse est généralement de la forme :

```text
https://VOTRE-PSEUDO.github.io/wattpilot/
```

> GitHub Pages peut rendre le site accessible publiquement. Ne publiez pas de sauvegardes JSON ou CSV contenant vos informations personnelles dans le dépôt. L'inventaire saisi par chaque utilisateur reste dans son propre navigateur.

Documentation officielle : [Configurer une source de publication GitHub Pages](https://docs.github.com/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Structure du projet

```text
wattpilot/
├── index.html       # Interface, styles CSS et logique JavaScript
├── README.md        # Documentation du projet
└── .nojekyll        # Désactivation du traitement Jekyll
```

### Technologies

- **HTML5** : structure et formulaires.
- **CSS3** : thème sombre, mise en page responsive et graphiques.
- **JavaScript natif** : calculs, gestion de l'inventaire, export et import.
- **localStorage** : sauvegarde côté navigateur.
- **GitHub Pages** : hébergement statique possible.

Aucun framework, service payant ou clé API n'est nécessaire au fonctionnement de l'application.

## Limites et bonnes pratiques

- Les résultats sont des **estimations**, et non un relevé de compteur électrique.
- La puissance absorbée varie selon le mode de fonctionnement, la charge de travail et les cycles des appareils.
- Pour un réfrigérateur, la consommation moyenne sur 24 h peut être plus utile que la puissance instantanée du compresseur. Si une consommation annuelle fiable est disponible en kWh/an, sa moyenne en watts peut être calculée en divisant cette valeur par 365 × 24, puis en multipliant par 1 000.
- Pour un micro-ondes, utiliser la puissance électrique absorbée et non uniquement la puissance de chauffe annoncée.
- Pour un PC gaming, la puissance maximale de l'alimentation ne correspond pas nécessairement à la consommation réelle.
- Utiliser un wattmètre adapté à l'appareil pour obtenir des mesures plus précises.
- Le calcul financier ne couvre pas l'abonnement, les autres frais fixes, les différences heures pleines/creuses ou les variations saisonnières de tarif.
- Les projections sur 30 et 365 jours supposent des habitudes stables.
- Le tableau de bord n'indique pas la puissance de pointe nécessaire pour dimensionner un circuit électrique ou une multiprise.

**WattPilot — Comprendre sa consommation, appareil par appareil.**
