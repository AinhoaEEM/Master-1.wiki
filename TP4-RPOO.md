`import java.util.*;`

`import AssocTable.Assoc;`

`public class OpenedHashDict<K, V> implements Map<K, V> {`

	`protected LinkedList<Couple<K, V>>[] table;`

	`protected final static int DEFAULT_CAPACITY = 100;`

	`@SuppressWarnings("hiding")`
	`public class Couple<K, V> implements Map.Entry<K, V> {`
		`private K key;`
		`private V value;`

		`public Couple(K k, V v) {`
			`key = k;`
			`value = v;`
		`}`

		`@Override`
		`public K getKey() {`
			`return key;`
		`}`

		`@Override`
		`public V getValue() {`
			`return value;`
		`}`

		`@SuppressWarnings("unchecked")`
		`@Override`
		`public Object setValue(Object value) {`
			`V oldValue = this.value;`
			`this.value = (V) value;`
			`return oldValue;`
		`}`

		`public String toString() {`
			`return "([" + key + "][" + value + "])";`
		`}`

	`}`

	`@SuppressWarnings("unchecked")`
	`public OpenedHashDict(int s) {`
		`table = new LinkedList[s];`
	`}`

	`/* Constructeur */`
	`public OpenedHashDict() {`
		`this(DEFAULT_CAPACITY);`
	`}`
         
        /*
        * Méthode permettant de parcourir le tableau de hashage pour vérifier si le couple de clé k existe
        * Si il n'existe pas on retourne null, sinon on retourne le couple 
        */

	`protected Couple<K, V> coupleFromKey(Object k) {`
		`int position = k.hashCode() % DEFAULT_CAPACITY;` // Calcul de la position de la clé k
		`List <Couple<K,V>> l = table[position];` // on initialise la liste l à la position "position"
		`if(l!= null) {` // Si la case d'indice position est null,return null, sinon je recherche le couple <K,V> de clé k
			`Iterator<Couple<K,V>> itor = l.iterator();`
			`while ( itor.hasNext()) {`
				`Couple<K,V> a = itor.next();`
				`if(a.getKey().equals(k)) return a;`
			`}`
		`}`
		`return null;`
	`}`


         /*
         * Méthode put permettant l'ajout d'une valeur v à une clé k si la clé k n'a pas de valeur, sinon elle 
         * remplace l'ancienne valeur v par la nouvelle valeur v en paramètre 
	`public V put(K k, V v) {`
		`Couple<K,V> a = coupleFromKey(k);` // recherche du couple garce à k, si présente on retourne le couple <K,V> sibon on retourne null
		`if(a!=null) { `
			`V old=(V) a.setValue(v);`
			`return old;`
		`} `
		`int position = k.hashCode() % DEFAULT_CAPACITY;	`
		`LinkedList<Couple<K,V>> l = table[position];`
		`if (l==null) {`
			`l = new LinkedList<Couple<K,V>>();`
			`table[position]= l;`
		`}`
		`l.add(new Couple<K,V>(k,v));`
		`return null;`
	`}`

	`public V get(Object k) {`
		`Couple<K,V> a = coupleFromKey(k);`
		`if(a!= null) {`
			`return a.getValue();`
		`}`
		`return null;`
	`}`

	`public V remove(Object k) {`
		`Couple<K,V> a = coupleFromKey(k);`
		`if(a!=null) { `
			`int position = k.hashCode() % DEFAULT_CAPACITY;`
			`table[position].remove(a);`
			`return a.getValue();`
		`}`
		`return null;`
	`}`

	`public boolean containsKey(Object k) {`
		`return coupleFromKey(k) != null;`
	`}`

	`public boolean containsValue(Object v) {`
		`for( int i = 0; i < DEFAULT_CAPACITY; i++) {`
			`if(table[i]!=null) {`
				`for(Couple<K,V> a : table[i]) {`
					`if( a.getValue().equals(v)) return true;`
					
				`}`
			`}`
		`}`
		`return false;`
	`}`

	`public int size() {`
		`int cpt=0;`
		`for(int i =0; i<table.length;i++) {`
			`if(table[i]!=null) cpt += table[i].size();`
		`}`
		`return cpt;`
	`}`

	`public boolean isEmpty() {`
		`return size()==0;`
	`}`

	`public void clear() {`
		`for (int n = 0; n < table.length; n++)`
			`table[n] = null;`
	`}`

	`@SuppressWarnings({ "rawtypes", "unchecked" })`
	`public void putAll(Map t) {`
		`Set<Couple<K, V>> s = t.entrySet();`
		`for (Iterator<Couple<K, V>> i = s.iterator(); i.hasNext();) {`
			`Couple<K, V> c = i.next();`
			`put((K) c.getKey(), (V) c.getValue());`
		`}`
	`}`

	`@SuppressWarnings({ "unchecked", "rawtypes" })`
	`public Set<K> keySet() {`
		`Set<K> keysCache = new HashSet();`
		`for (int n = 0; n < table.length; n++)`
			`if (table[n] != null)`
				`for (Iterator<Couple<K, V>> i = table[n].iterator(); i.hasNext();)`
					`keysCache.add((i.next()).getKey());`
		`return keysCache;`
	`}`

	`@SuppressWarnings({ "unchecked", "rawtypes" })`
	`public Collection<V> values() {`
		`Collection<V> valuesCache = new ArrayList();`
		`for (int n = 0; n < table.length; n++)`
			`if (table[n] != null)`
				`for (Iterator<Couple<K, V>> i = table[n].iterator(); i.hasNext();)`
					`valuesCache.add(i.next().getValue());`
		`return valuesCache;`
	`}`

	`@SuppressWarnings({ "unchecked", "rawtypes" })`
	`public Set<Map.Entry<K, V>> entrySet() {`
		`Set<Map.Entry<K, V>> entriesCache = new HashSet();`
		`for (int n = 0; n < table.length; n++)`
			`if (table[n] != null)`
				`for (Iterator<Couple<K, V>> i = table[n].iterator(); i.hasNext();)`
					`entriesCache.add(i.next());`
		`return entriesCache;`
	`}`

	`public String toString() {`
		`StringBuffer strBuf = new StringBuffer();`
		`for (int n = 0; n < table.length; n++)`
			`if (table[n] != null)`
				`strBuf.append("(" + n + "): " + table[n] + "\n");`
		`return strBuf.toString();`
	`}`

`}`
