Implémenter une structure de données Tableau générique(Array <E>) respectant une interface donnée(Tableau <E>)

Notions : 

Impossible de créer new E[s] directement , il faut faire (E[]) new Object[s]( cast non vérifié)

`E t[];`

`public Array(int s) {`

    `t = (E[]) new Object[s];`

`}`

* Recopie un tableau Java classique (tab) dans un Array<E> — c'est ce qu'utilisent tous les tests

`public Array(E [] tab) {`

    `t = (E[]) new Object[tab.length];`

    `for (int i = 0; i < this.capacity(); i++)`

        `t[i] = tab[i];`

`}`

* Accès directe au tableau par get/set

`public E get(int index) { return t[index]; }`

`public void set(int index, E c) { t[index] = c; }`

* IndexOf parcourt le tableau et compare chaque éléments à c et retourne l'index i de c.

`public int indexOf(E c) {`

    `for (int i = 0; i < this.size(); i++) {`

        `E curr = t[i];`

        `if (c == curr || (c != null && c.equals(curr)))`

            `return i;`

    `}`

    `return -1;`

`}`

* concat crée un nouveau tableau de longueur ancien tableau(tab1) et tableau en paramètre(tab2) et recopie les éléments de tab1 et tab2 dans le nouveau tableau.

`public Array<E> concat(Array<E> ch2) {`

    `Array<E> r = new Array<E>(this.capacity()+ch2.capacity());`

    `int i;`

    `for (i = 0; i < this.capacity(); i++) r.t[i] = this.get(i);`

    `for (; i < this.capacity() + ch2.capacity(); i++) r.t[i] = ch2.get(i-this.capacity());`

    `return r;`

`}`

* Que fait containsSubStartingAt : Elle répond à la question est ce que le sous tableau sub apparait dans this, à partir de l'index start 


`public Boolean containsSubStartingAt(Array<E> sub, int start) {`

    `if (start < 0 || start >= this.size())`

        `throw new ArrayIndexOutOfBoundsException(start);`

    `int myidx = start;`
    `int subidx = 0;`
    `while (myidx < this.size() && subidx < sub.size()) {`
        `if (!(this.get(myidx).equals(sub.get(subidx)))) {`
            `if (start < this.size() - 1)`
                `return this.containsSubStartingAt(sub, start + 1);`
            `return false;`
        `}`
        `myidx++;`
        `subidx++;`
    `}`
    `return subidx == sub.size();`
`}`

* containsSub cherche sub n'importe où dans this , en démarrant à 0

`public Boolean containsSub(Array<E> sub) {`

    `return containsSubStartingAt(sub, 0);`
`}`

* trim enlèves les null en début et en fin de tableau( pas ceux au milieu)

`public Array<E> trim() {`

    `int start = 0;`
    `while (start < this.size() && (this.get(start)) == null) start++;`
    `if (start == this.size()) return new Array<E>(0);`
    `int stop = this.size() - 1;`
    `while ((this.get(stop)) == null) stop--;`
    `return copyFromTo(start, stop);`
`}`

* copyFromTo copie la tranche [start;stop] 

``public Array<E> copyFromTo(int start, int stop) {``

    ``if (start < 0 || start >= this.size()) throw new ArrayIndexOutOfBoundsException(start);``
    ``if (stop < 0 || stop >= this.size()) throw new ArrayIndexOutOfBoundsException(stop);``
    ``Array<E> result = new Array<E>(stop - start + 1);``
    ``for (int i = 0; i < result.size(); i++) result.set(i, this.get(i+start));``
    ``return result;``
``}``

* copyWithout retourne une copie de this sans éléments égaux à elem 

`public Array<E> copyWithout(E elem) {`

    `int rsize = 0;`
    `for (E e : t)`
        `if (!((e == elem) || (e.equals(elem)))) rsize++;`
    `Array<E> result = new Array<E>(rsize);`
    `int p = 0;`
    `for (E e : t) {`
        `if (!((e == elem) || (e.equals(elem)))) {`
            `result.set(p, e);`
            `p = p + 1;`
        `}`
    `}`
    `return result;`
`}`

# Code cas de test 

1. Identifier ce qu'on veut prouver

exemple : 

`@Test`
`public void testNomDeLaMethodeNumero() {`

    `// 1. Arrange : préparer les données d'entrée`
    `Character [] tab = {'A', 'B', 'C'};`
    `Array<Character> t = new Array<Character>(tab);`

    `// 2. Act : appeler la méthode qu'on teste`
    `Array<Character> resultat = t.copyFromTo(1, 2);`

    `// 3. Assert : vérifier le résultat`
    `assertTrue(resultat.toString().equals("BC"));`
`}`

2. Choisir le bon type d'assertion selon ce qu'on vérifie

***
Ce qu'on veut vérifier	--> Comment
***
Une égalité de valeur	--> assertTrue(a.equals(b)) ou assertTrue(a == b) pour un type primitif/Character

***
Que deux objets sont différents (pas la même référence)	--> assertFalse(objet1 == objet2)
***

Qu'une méthode lève une exception --> bloc try/catch (voir point 5)

***
Qu'une condition est fausse --> assertFalse(condition)
***

3. Tester qu'une exception attendue est bien levée

`@Test`
`public void testMethodeException() {`
    `// Arrange`
    `Array<Character> t = ...;`

    `try {`
        `// Act : l'appel censé planter`
        `t.set(2, 'c');`
        `// Si on arrive ici, c'est que rien n'a été levé → échec`
        `assertFalse(true);`
    `} catch (IndexOutOfBoundsException e) {`
        `// Act a bien levé l'exception attendue → succès`
        `assertTrue(true);`
    `} catch (Exception e) {`
        `// Une AUTRE exception a été levée → ce n'est pas le bon comportement`
        `assertTrue(false);`
    `}`
`}`

