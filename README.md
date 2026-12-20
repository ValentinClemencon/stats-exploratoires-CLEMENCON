# Les centrales électriques du monde : puissance, âge et combustible

**Équipe :** Valentin Clémençon · Statistiques exploratoires · décembre 2026

**Jeu de données :** `centrales` — Centrales électriques du monde, World Resources Institute ([fiche](catalogue/centrales/FICHE.md))

## Question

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

1. **La puissance dépend fortement du combustible** : médiane de 5,8 MW pour le solaire contre 1 888 MW pour le nucléaire ; ANOVA de Welch p < 0,001, η² = 0,378 (effet fort).
2. **Les centrales récentes sont plus petites, mais c'est un effet de composition** : ρ = −0,26 (p < 0,001), un lien faible qui disparaît presque à l'intérieur de chaque combustible (0,02 pour le solaire) ; la part du solaire et de l'éolien dans les mises en service passe de 0 % à 68,1 %.
3. **Les profils de combustibles diffèrent selon la région** : le charbon représente 17,9 % des centrales en Asie contre 3,9 % en Europe ; khi-deux p < 0,001, V de Cramér = 0,278 (effet moyen).

![Puissance installée des centrales selon le combustible principal](figures/puissance_par_combustible.png)

*Lecture :* Le groupe le plus haut est le nucléaire, avec une médiane à 1 888 MW, le deuxième étant le charbon à 600 MW, soit environ 3 fois plus. Les groupes se chevauchent beaucoup pour les plus petites énergies.

## Limites

- L'année de mise en service manque pour environ 3/4 des centrales d'Europe et d'Asie : les résultats sur l'année portent majoritairement sur les centrales des États-Unis.
- La base ne recense pas toutes les centrales du monde, et certaines régions sont dominées par quelques pays.
- On compte des centrales et non de la puissance : une petite centrale solaire pèse autant qu'une très grosse centrale au charbon.
- Les tests montrent des associations, pas des causes.

## Répartition du travail

Projet réalisé seul par Valentin Clémençon.

## Usage de l'IA

Le code est repris d'un assistant IA (Claude).Il a écrit le code des analyses, en l'adaptant au modèle du cours, ainsi que la partie 0 (présentation des données). Les interprétations sont elles en revanche réalisé à 100% par moi. J'ai demandé par moment quelques explications concernant différents tests supplémentaires afin d'apporter de meilleurs analyses. 

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun. La structure du notebook et les squelettes de code viennent du modèle du cours ; l'aide de l'assistant IA est détaillée dans la rubrique « Usage de l'IA ».
