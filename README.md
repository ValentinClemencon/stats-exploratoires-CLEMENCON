<!--
MODE D'EMPLOI DU MODÈLE : supprimez ce bloc quand votre README est rempli.

1. Sur la page GitHub du modèle, cliquez sur « Use this template » puis « Create a new repository ».
   Nom : stats-exploratoires-nom1-nom2 (vos deux noms de famille ; un seul si vous êtes seul).
   Visibilité : Public. Une seule personne de l'équipe crée le dépôt.
2. En équipe : Settings > Collaborators > Add people, et invitez votre binôme. Chacun fait des commits.
3. Envoyez le lien du dépôt par le formulaire du cours, avec vos noms, votre jeu et vos questions.
4. Récupérez le dépôt sur votre ordinateur (git clone, GitHub Desktop, ou « Code > Download ZIP »),
   installez les bibliothèques (pip install -r requirements.txt) et ouvrez notebooks/analyse.ipynb.
   Sur Google Colab : ouvrez le notebook depuis GitHub, puis exécutez dans une première cellule
   !git clone <lien de votre dépôt> et %cd <nom du dépôt>/notebooks ; supprimez cette cellule à la fin.
5. Un commit à la fin de chaque partie. Remplissez ce README à la fin du jour 2.
   Les figures à montrer ici s'enregistrent dans figures/ avec sauver_figure(fig, "nom") dans le notebook.
-->

# Les centrales électriques du monde : puissance, âge et combustible

**Équipe :** Valentin Clémençon · Statistiques exploratoires · 16 et 17 décembre 2026

**Jeu de données :** `centrales` — Centrales électriques du monde, World Resources Institute ([fiche](catalogue/centrales/FICHE.md))

## Question

*À compléter : en une ou deux phrases, ce que tu as voulu savoir.*

Questions de départ :

1. La puissance installée (MW) d’une centrale dépend-elle de son combustible principal ?
2. La puissance installée (MW) d’une centrale diminue-t-elle avec son année de mise en service ?
3. La répartition des combustibles diffère-t-elle entre l’Europe, les Amériques et l’Asie ?

## Jeu de données

*Global Power Plant Database* du World Resources Institute (2021), sous licence CC BY 4.0. Une ligne = une centrale électrique. Le fichier en compte 34 936 ; après la préparation, il en reste 34 799 (2 centrales de l’Antarctique, sans région, et 135 installations de stockage, hors champ, ont été retirées). L’année de mise en service n’est connue que pour 17 342 centrales.

## Reproduire l'analyse

```bash
git clone https://github.com/ValentinClemencon/stats-exploratoires-CLEMENCON.git
cd stats-exploratoires-CLEMENCON
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

*3 résultats, chacun avec son chiffre. Une figure, suivie d'une phrase de lecture.*

1. 
2. 
3. 

![Puissance installée des centrales selon le combustible principal](figures/puissance_par_combustible.png)

*Lecture de la figure.*

## Limites

- 
- 

## Répartition du travail

Projet réalisé seul par Valentin Clémençon.

## Usage de l'IA

*Outils utilisés (ChatGPT, Claude, Copilot…), ce que vous leur avez demandé, pour quelle partie, et ce que vous avez gardé ou modifié. Si vous n'en avez pas utilisé, écrivez-le.*

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : *lien, et partie du notebook concernée*
