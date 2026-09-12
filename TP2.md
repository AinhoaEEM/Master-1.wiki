Objectif du TP : 

Implémenter un tableau dynamique générique (DynTab<E>), elle se comporte comme un tableau de taille fixe en interne (Object[]) mais qui vue de l'extérieur, peut s'agrandir automatiquement quand on y ajoute des éléments


Notions vues:

* size() => nombre d'éléments réellement stockés (s)

* capacity() => taille du tableau interne alloué (tab.length)



* Champs et constructeur de DynTab<E>

`E [] tab;`
`int s;`

`public DynTab () {`

    `tab = (E[]) new Object[1];`
    `s = 0;`
`}`

size = s ; // les elements dans le tableau  et capacity = tab.length la capacité du tableau

* Vérifie si la capacité actuelle suffit pour accueillir incr

`protected void checkCapacity(int incr) {`

    `if (this.capacity() >= incr + this.size()) return;`
    `tab = (E[]) new Object[this.capacity() * 2];`
    `this.checkCapacity(incr);`
`}`

*add(int index, E element)  Insertion à une position donné

`public void add(int index, E element) {`

    `E previous [] = tab;`
    `if (index < 0 || index > this.size()) throw new IndexOutOfBoundsException();`
    `this.checkCapacity(1);`
    `for (int i = this.size()-1; i >= index; i--) {`
        `tab[i+1] = previous[i];`
    `}`
    `tab[index] = element;`
    `for (int i = index - 1; i >= 0; i--)`
        `tab[i] = previous[i];`
    `s++;`
`}`

=> On garde une référence previous vers l'ancien tableau avant tout changement

=> le premier for copie par la fin, il décale vers la droite(i+1) tous les éléments jusqu'à index, en lisant depuis previous et en écrivant dans tab.

=>Le second for recopie les éléments avant index, qui n'ont pas bougé de position


* add(E e) réutilise add(index, element) en insérant à la position size()(juste après le dernier élément)

`public boolean add(E e) {`

    `this.add(this.size(), e);`
    `return true;`
`}`


*clear(): réinitialise complétement le tableau; capacité =1, taille = 0

`public void clear() {`

    `tab = (E[]) new Object[1];`
    `s = 0;`
`}`

*contains(Object o) : Délégué à indexOf

`public boolean contains(Object o) {`

    `return this.indexOf(o) > -1;`
`}`

* get(int index)

`public E get(int index) {`

    `if (index >= this.size())`
        `throw new IndexOutOfBoundsException();`
    `return tab[index];`
`}`

* IndexOf

`public int indexOf(Object o) {`

    `for (int pos = 0; pos < size(); pos++) {`
        `E item = tab[pos];`
        `if (item.equals(o))`
            `return pos;`
    `}`
    `return -1;`
`}`

* isEmpty()

`public boolean isEmpty() {`

    `return this.size() == 0;`
`}`

* remove(int index) : suppression par position

`public E remove(int index) {`

    `if (index < 0 || index >= this.size()) throw new IndexOutOfBoundsException();`
    `E element = tab[index];`
    `for (int i = index; i < this.size() -1; i++)`
        `tab[i] = tab[i+1];`
    `s--;`
    `return element;`
`}`

 > Vérifie la borne (ici les deux côtés sont bien testés, contrairement à get).

>  Sauvegarde l'élément à retourner.

>   Décale vers la gauche tous les éléments après index, en écrasant progressivement.

>   Décrémente s (mais ne redimensionne jamais tab — conforme à la consigne « aucune allocation n'est mise en œuvre quand on enlève un élément »). La dernière case (l'ancien dernier élément dupliqué) reste dans tab mais n'est plus visible car size() a diminué — exactement le schéma du sujet (A B C D → remove(B) → taille 4, capacité 8 inchangée).

>  Retourne l'élément supprimé (conforme à List.remove(int)).

