# Grammaire LL(k) avec k>1

Exemple de grammaire non LL(1)

> S -> abT | baTa | e
> T-> SaaS | b
factorisée et non récursive à gauche 

**S'il y a plus d'une actions dans une case dans la table d'analyse, la grammaire n'est pas LL(1)**

LL(k) ,k  le nombre de lettre qu'on regarde lorsqu'on analyse le mot 

Les ensembles Premiers2(X)

* Si X->…-> _w_ _a_ (où _a_ est un mot quelconque) avec w composé de deux symboles terminaux => alors on met w dans Premiers2(X)

* Si X->…-> _w_ avec _w_ composé de 0 ou 1 ou 2 symboles terminaux => alors on met _w_ dans Premiers2(X)
<img width="300" height="100" alt="image" src="https://github.com/user-attachments/assets/95ec66a9-d9f6-42a8-9b4c-9cdf3ce6a0d7" />

Les ensembles Suivants2(X)

* Si S->…-> _a_ X => alors on met $ dans Suivants2(X)

* Si S->…-> _a_ X a, avec a composé d’1 seul symbole terminal => alors on met a$ dans Suivants2(X)

* Si S->…-> _a_ X w _B_ avec w composé de deux symboles terminaux => alors on met_ w_ dans Suivants2(X)



