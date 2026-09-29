## 1. Package et imports

`package monprojet;`

`import java_cup.runtime.*;`

`import java.util.*;`


import java_cup.runtime.* est obligatoire (il fournit Symbol, Scanner...).

## 2. Blocs de code Java

***

**Bloc    Rôle**

***

parser code {: ... :}     Code ajouté dans la classe du parser (méthodes, champs, redéfinition des erreurs)

***

action code {: ... :}    Code ajouté dans la classe des actions (méthodes/variables utilisables dans les {: :} des règles)

***

init with {: ... :}     Exécuté avant le parsing (initialiser une table de symboles)

***

scan with {: return lexer.next_token(); :}       Indique comment obtenir le prochain token (utile si le lexer n'est pas passé au constructeur)

***


`parser code {:`
  `public void syntax_error(Symbol s) {`

    `System.err.println("Erreur ligne " + (s.left+1));`

  `}`

`:};`

`action code {:`

  `HashMap<String,Integer> vars = new HashMap<>();`

`:};`


## 3. Déclarations des symboles

`terminal PLUS, MOINS;          // sans valeur`

`terminal Integer NUM;          // avec valeur (type Java)`

`terminal String ID;`

`non terminal Integer expr;     // non-terminal typé`

`non terminal prog, stmt;       // non typé (pas de RESULT)`

* Terminal = token renvoyé par le lexer.

*Non-terminal = partie gauche d'une règle.

* Le type d'un terminal doit correspondre à la valeur passée dans new Symbol(sym.NUM, valeur).

## 4. Priorités et associativité

`precedence left PLUS, MOINS;    // priorité basse`

`precedence left FOIS, DIV;      // plus haute`

`precedence right PUISS;`

`precedence nonassoc EQ, LT;     // a < b < c interdit`

`precedence right UMOINS;        // symbole fictif`

* Les lignes du bas sont les plus prioritaires.
* Elles servent à résoudre les conflits shift/reduce.

## 5. Axiome

start with prog;

Sans lui, la première règle est utilisée.

## 6. Productions

Forme générale :

A ::= B C {: action :} | D {: action :} ;

Étiquettes et RESULT :

`expr ::= expr:a PLUS expr:b {: RESULT = a + b; :};`

* a, b : valeurs des symboles.
* RESULT : valeur de la partie gauche (son type = celui du non-terminal).
* Positions automatiques : aleft, aright (numéros de ligne/colonne, si le lexer les fournit).

Règle vide (optionnel) :

`opt_else ::= ELSE stmt | /* vide */ ;`

Listes (récursion gauche, recommandée en LALR) :

`liste ::= liste item | item ;`

`liste ::= liste COMMA item | item ;   // séparée par des virgules`

Priorité locale avec %prec (moins unaire) :

`expr ::= MOINS expr:e {: RESULT = -e; :} %prec UMOINS;`

Construire un AST au lieu d'évaluer :

`non terminal Expr expr;`

`expr ::= expr:a PLUS expr:b {: RESULT = new Add(a, b); :};`

Contrôle sémantique dans une action :

`expr ::= ID:i {:`

   `if (!vars.containsKey(i))`

      `parser.report_error("Variable inconnue: " + i, null);`

   `RESULT = vars.get(i);`

`:};`

## 7. Gestion des erreurs

Le terminal spécial error permet la reprise sur erreur :

`stmt ::= expr SEMI`

       `| error SEMI {: System.err.println("Instruction invalide"); :};`

Méthodes à redéfinir dans parser code :

* report_error(String msg, Object info)
* syntax_error(Symbol s)
* report_fatal_error(String msg, Object info)
* unrecovered_syntax_error(Symbol s)

## 8. Conflits

* shift/reduce : ambiguïté, la règle par défaut est shift. À corriger avec precedence.
* reduce/reduce : deux règles possibles, il faut réécrire la grammaire.
* Option -expect N : tolère N conflits (à éviter).
* Cas classique : le dangling else, résolu par precedence nonassoc ELSE et %prec.

## 9. Ligne de commande

`java -jar java-cup.jar -parser Parser -symbols Sym -destdir src/ fichier.cup`

* -parser X : nom de la classe parser
* -symbols X : nom de la classe des constantes de tokens
* -interface : génère les symboles sous forme d'interface
* -destdir d : dossier de sortie
* -expect N : nombre de conflits tolérés
* -dump : affiche états et tables (débogage des conflits)
* -progress : affiche la progression
* -locations / -nopositions : active / désactive left/right


## 10. Utilisation avec JFlex

Dans le fichier .flex :

`%cup`

`%line`

`%column`

`%%`

`[0-9]+  { return new Symbol(sym.NUM, yyline, yycolumn,`

                            `Integer.parseInt(yytext())); }`

`"+"     { return new Symbol(sym.PLUS, yyline, yycolumn); }`

`<<EOF>> { return new Symbol(sym.EOF); }`

Dans le main :

`Lexer l = new Lexer(new FileReader("input.txt"));`

`Parser p = new Parser(l);`

`Object r = p.parse();        // ou p.debug_parse() pour tracer`

## 11. Exemple complet (calculatrice)

`import java_cup.runtime.*;`


`terminal PLUS, FOIS, LPAREN, RPAREN;`

`terminal Integer NUM;`

`non terminal Integer expr;`

`precedence left PLUS;`

`precedence left FOIS;`

`start with expr;`

`expr ::= expr:a PLUS expr:b   {: RESULT = a + b; :}`

       `| expr:a FOIS expr:b   {: RESULT = a * b; :}`

       `| LPAREN expr:e RPAREN {: RESULT = e; :}`

       `| NUM:n                {: RESULT = n; :}`

       `;`

## 12. Cas d'usage typiques

Évaluateur / calculatrice : les actions calculent directement.

Compilateur / interpréteur : construction d'un AST, puis analyse sémantique.

Analyse de fichiers de configuration ou de données (JSON, CSV, DSL maison).

Vérification de syntaxe : pas de RESULT, on accepte ou on rejette.

Traduction source à source : RESULT est une String concaténée.