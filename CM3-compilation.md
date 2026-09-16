# Grammaire LL(k) avec k>1

Exemple de grammaire non LL(1)

> S -> abT | baTa | e
> T-> SaaS | b
factorisée et non récursive à gauche 

**S'il y a plus d'une actions dans une case dans la table d'analyse, la grammaire n'est pas LL(1)**

LL(k) ,k  le nombre de lettre qu'on regarde lorsqu'on analyse le mot 

Les ensembles Premiers2(X)

* Si X->…-> w a (où a est un mot quelconque) avec w composé de deux symboles terminaux => alors on met w dans Premiers2(X)

* Si X->…-> w avec w composé de 0 ou 1 ou 2 symboles terminaux => alo