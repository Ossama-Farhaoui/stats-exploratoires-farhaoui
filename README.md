# Émissions de CO₂ et richesse des pays, 1990-2024

**Équipe :** Ossama Farhaoui (projet réalisé seul) · Statistiques exploratoires · 16-17 décembre 2026

**Jeu de données :** Émissions de CO₂ et énergie par pays, 1990-2024 ([fiche](catalogue/co2_energie/FICHE.md))

## Question

Les pays émettent-ils du CO₂ par habitant en fonction de leur région et de leur richesse ? Mes questions de départ, pour l’année 2022 : (1) le CO₂ par habitant diffère-t-il selon la région du monde ? (2) les pays au PIB par habitant plus élevé émettent-ils plus de CO₂ par habitant ? (3) les pays « moins avancés » selon l’ONU ont-ils plus souvent une électricité majoritairement renouvelable ? En complément : l’évolution du CO₂ par habitant de chaque région depuis 1990.

## Jeu de données

Données d’Our World in Data (Global Carbon Budget, Maddison Project, Ember, Energy Institute), sous licence CC BY 4.0. Une ligne = un pays une année : 7 805 lignes (223 pays et territoires × 35 années). Après la préparation, **6 825 lignes, soit 195 pays** : l’Antarctique et 27 territoires de moins de 100 000 habitants ont été retirés (99,99 % de la population mondiale est conservée), et 4 émissions nulles impossibles (Timor oriental, 1994-1997) sont devenues des valeurs manquantes. Les descriptions, croisements et tests portent sur l’année 2022, avec une ligne par pays.

## Reproduire l’analyse

```bash
git clone https://github.com/Ossama-Farhaoui/stats-exploratoires-farhaoui.git
cd stats-exploratoires-farhaoui
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Les figures du README sont recréées dans `figures/`.

## Résultats clés

1. **La richesse va avec les émissions.** Le lien entre PIB par habitant et CO₂ par habitant est très fort (ρ de Spearman = 0,90 ; p < 0,001 ; 163 pays). Le quart des pays les plus pauvres émet 0,32 t par habitant (médiane), le quart le plus riche 7,48 t, soit 23 fois plus ; un PIB par habitant 10 fois plus élevé va avec environ 11 fois plus de CO₂ par habitant.
2. **L’Afrique émet beaucoup moins que les autres régions, et cet écart est largement associé à la richesse.** CO₂ par habitant médian : 0,48 t en Afrique contre 5,65 t en Europe (11,7 fois moins). L’écart entre régions est significatif et fort (ANOVA sur le log : F = 35,6 ; p < 0,001 ; η² = 0,43). Mais à PIB par habitant comparable, l’écart entre l’Afrique et l’Europe tombe à 1,6 fois.
3. **Pas de lien démontré entre pays moins avancés et électricité renouvelable.** 40,9 % des pays moins avancés produisent leur électricité à 50 % ou plus par des renouvelables, contre 29,7 % des autres pays, mais cet écart de 11 points n’est pas significatif (khi-deux : p = 0,23 ; V de Cramér = 0,10) : un écart aussi grand apparaîtrait souvent si les deux variables n’étaient pas liées. Depuis 1990, enfin, le CO₂ par habitant médian a baissé de 39 % en Europe (8,25 → 5,03 t) et a doublé en Afrique (0,23 → 0,51 t).

![CO₂ par habitant selon le PIB par habitant en 2022](figures/pib_co2_par_habitant.png)

*Lecture :* chaque point est un pays en 2022, sur des échelles logarithmiques. Le nuage forme une bande droite et montante : plus un pays est riche, plus il émet de CO₂ par habitant. Les pays africains (en bleu) sont presque tous en bas à gauche. Au-dessus de la bande se trouvent des producteurs d’énergie fossile, en dessous des pays riches à l’électricité hydraulique ou nucléaire, comme la Suisse.

## Limites

- **Champ :** les territoires de moins de 100 000 habitants sont retirés, et 32 pays n’ont pas de PIB en 2022 (îles, territoires d’outre-mer, pays en conflit) : la question 2 porte sur 163 pays. Chaque pays compte pour un, quelle que soit sa population : ce sont des résultats sur des pays, pas sur des habitants.
- **Causalité :** ce sont des associations observées, pas des causes. La richesse est une variable confondante du lien entre région et émissions, et d’autres variables absentes du fichier jouent : ressources fossiles, climat, potentiel hydroélectrique.
- **Mesure :** les émissions sont territoriales (les biens importés ne sont pas comptés chez le pays qui les consomme) et estimées à partir de statistiques nationales de qualité inégale.
- **Ce qu’un test ne dit pas :** le fichier couvre presque tous les pays, ce n’est pas un échantillon aléatoire ; les tests portent sur une seule année. Ne pas rejeter H₀ (question 3) ne prouve pas l’absence de lien : avec 44 pays moins avancés, le test manque de puissance.

## Répartition du travail

Projet réalisé seul, avec l’aide de l’IA décrite ci-dessous. Mon travail : choix du jeu de données, compréhension et validation de chaque partie, réponses aux questions d’oral, décisions sur les corrections (Games-Howell, Océanie, police, formulations) et relecture.

## Usage de l’IA

J’ai utilisé Claude (Anthropic) et Claude Code dans VS Code comme assistants pour :

- Comprendre les notions statistiques abordées dans le cours.
- Identifier et corriger les erreurs dans le code Python.
- Vérifier les calculs et la cohérence des résultats statistiques.
- Comprendre les graphiques et les résultats des tests statistiques.
- Améliorer la qualité du code et vérifier le bon fonctionnement du notebook.

L’IA a également proposé un brouillon initial de l’analyse. Les interprétations finales et les conclusions ont été retravaillées et rédigées personnellement à partir de ma compréhension des résultats.

## Sources

- Données : Our World in Data. *CO₂ and Greenhouse Gas Emissions dataset* et *Energy dataset*. https://github.com/owid/co2-data ; https://github.com/owid/energy-data. Licence CC BY 4.0.
- Code repris : le modèle de notebook du cours (fonctions `sauver_figure` et `noter`, squelettes des parties 2 à 5) et les méthodes des séances 1 et 2 du module (Q-Q plot, test par permutation, ANOVA, khi-deux, V de Cramér).
