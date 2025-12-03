# Comprendre `printf()` en C 🖨️

Bon, vous avez eu affaire à votre première manual review du printf() en début de semaine.

Vous vous êtes super bien débrouillés. Mais j'ai remarqué deux trois petits points qui vous ont fait défaut à quasiment tous, moi le premier.
C'est lors des questions techniques : vous n'arriviez pas à vulgariser du code et à faire des analogies de termes techniques.
Et c'est ce qui est demandé à tout développeur. Expliquer votre code et définir certains termes clés.
Et le fameux exemple mystère qui vous a poussés à la réflexion, surtout quand les arguments n'étaient pas dans le bon ordre.

## L'exemple mystère à expliquer

### Cas 1 : Arguments en trop à la fin
```c
_printf("hello %s\n", "world", 1, 2, 3, 4);
// Affiche : hello world
```

**Question :** Pourquoi cela affiche "hello world" et pas les nombres 1, 2, 3, 4 ?

### Cas 2 : Arguments en trop au milieu
```c
_printf("hello %s\n", 1, 2, "world", 3, 4);
// Affiche : hello world (aussi !)
```

**Question :** Pourquoi cela affiche "hello world" alors que "world" est en 3ème position ?

Ce guide répond à ces questions en expliquant les 3 concepts clés :
1. **Les structures** (boîtes à outils) 
2. **Les tableaux de structures** (armoires)   
3. **Les pointeurs de fonction** (télécommandes)

---

## Table des matières

1. [Qu'est-ce que printf() ?](#quest-ce-que-printf)
2. [Les 3 concepts clés](#les-3-concepts-clés)
3. [Pourquoi "hello world" et pas les nombres ?](#pourquoi-hello-world-et-pas-les-nombres)

---

## Qu'est-ce que `printf()` ?

**Définition :** "print formatted" = fonction qui affiche du texte formaté à l'écran.

**Exemple simple :**
```c
#include <stdio.h>  // Boîte à outils contenant printf()

int main() {
    printf("Bonjour\n");  // Affiche : Bonjour
    return 0;
}
```

### Afficher des variables

```c
int age = 25;
printf("J'ai %d ans\n", age);  // Affiche : J'ai 25 ans
```

**Comment ça marche ?**
- `%d` = emplacement réservé (un trou dans la phrase)
- `age` = valeur qui remplit ce trou

### Plusieurs variables

```c
printf("Je m'appelle %s, j'ai %d ans\n", "Virginie", 25);
// Affiche : Je m'appelle Virginie, j'ai 25 ans
```

---

## Les 3 concepts clés

### 1. Structures - La boîte à outils 

**Analogie :** Une fiche d'identité qui regroupe nom, prénom, âge ensemble.

```c
struct Personne {
    char nom[50];
    int age;
    float taille;
};

struct Personne etudiant = {"Fabien", 20, 1.85};
printf("%s a %d ans\n", etudiant.nom, etudiant.age);
```

**Le point (`.`)** = ouvrir la boîte et prendre un élément.

**Utilité :** Organiser les données liées ensemble au lieu de les éparpiller.

### 2. Tableaux de structures - L'armoire 

**Analogie :** Une classe = plusieurs fiches d'étudiants identiques.

```c
struct Etudiant classe[3] = {
    {"Lucas", 15.5},
    {"Allix", 14.0},
    {"Lorenzo", 16.5}
};

// Afficher tous les étudiants
for (int i = 0; i < 3; i++) {
    printf("%s : %.2f\n", classe[i].nom, classe[i].moyenne);
}
```

### 3. Pointeurs de fonction - La télécommande 

**Analogie :** Un bouton qui peut activer différents appareils selon la programmation.

```c
int addition(int a, int b) { return a + b; }
int multiplication(int a, int b) { return a * b; }

int main() {
    int (*operation)(int, int);  // Télécommande
    
    operation = addition;
    printf("5 + 3 = %d\n", operation(5, 3));  // 8
    
    operation = multiplication;
    printf("5 * 3 = %d\n", operation(5, 3));  // 15
}
```

**Utilité :** Changer de fonction à exécuter sans réécrire le code.

---

## Pourquoi "hello world" et pas les nombres ?

### Cas 1 : Arguments en trop à la fin

Reprenons le premier exemple :

```c
_printf("hello %s\n", "world", 1, 2, 3, 4);
// Affiche : hello world
```

#### Explication étape par étape

**1. printf() lit la chaîne de format caractère par caractère**

```
"hello %s\n"
 ↓
h → affiche 'h'
e → affiche 'e'
l → affiche 'l'
l → affiche 'l'
o → affiche 'o'
  → affiche ' '
%s → STOP ! C'est un spécificateur !
```

**2. printf() trouve UN SEUL spécificateur : `%s`**

`%s` signifie : "ici, insère une chaîne de caractères"

**3. printf() prend LE PREMIER argument après la chaîne de format**

```c
_printf("hello %s\n", "world", 1, 2, 3, 4);
                      ↑
                  Premier argument = "world"
```

**4. printf() remplace `%s` par "world"**

```
"hello %s\n" + "world" = "hello world\n"
```

**5. Et les nombres 1, 2, 3, 4 ?**

**ILS SONT IGNORÉS** ! 

**Pourquoi ?**
- Il n'y a qu'UN SEUL `%s` dans la chaîne de format
- printf() n'a besoin que d'UN argument
- Les arguments supplémentaires (1, 2, 3, 4) sont passés sur la pile d'appel mais **jamais utilisés**

### Cas 2 : Arguments en trop au milieu

Maintenant le cas intéressant :

```c
_printf("hello %s\n", 1, 2, "world", 3, 4);
// Affiche : hello world
```

**Pourquoi "world" est utilisé alors qu'il est en 3ème position ?**

#### Ce que vous pourriez penser:

"printf() cherche le bon type et saute les entiers pour prendre la chaîne"

#### Ce qui se passe VRAIMENT 

**printf() ne fait AUCUNE vérification de type !**

Voici ce qui se passe en mémoire : (Voila la raison pour laquelle Fabien insistait sur le fait de bien comprendre le fonctionnement d'une mémoire RAM)

```
Arguments empilés :     [format] [1] [2] ["world"] [3] [4]
                          ↓
printf() lit :        "hello %s"
                            ↓
                      Trouve %s (attend une chaîne)
                            ↓
                      Prend le 1er argument : 1
                            ↓
                      Interprète 1 comme une ADRESSE
                            ↓
                      Va lire la mémoire à l'adresse 1
                            ↓
                      ERREUR ! (Segmentation fault probable)
```

#### L'explication technique

En C, `printf()` utilise `va_arg()` pour récupérer les arguments. Ce mécanisme :
- Ne connaît PAS le type réel des arguments
- Lit simplement les octets sur la pile
- Interprète ces octets selon le spécificateur

```c
// Ce que fait printf() en interne (simplifié)
va_list args;
va_start(args, format);

// Pour %s, va_arg essaie de lire un pointeur
char *str = va_arg(args, char*);  
// Lit les PREMIERS octets disponibles comme un pointeur
// Peu importe que ce soit vraiment un pointeur ou pas !

printf("%s", str);  // Utilise cette "adresse"
va_end(args);
```


### Visualisation complète

```
Cas 1 : Arguments en trop à la fin
_printf("hello %s\n", "world", 1, 2, 3, 4)
                       ↑
Arguments sur la pile : ["world"] [1] [2] [3] [4]
                          ✓       ✗   ✗   ✗   ✗
                        utilisé       ignorés

Résultat : hello world (Bingo vous aviez le point)


Cas 2 : Arguments en trop au début (DANGEREUX)
_printf("hello %s\n", 1, 2, "world", 3, 4)
                      ↑  ↑    ↑
Arguments sur la pile : [1] [2] ["world"] [3] [4]
                        ✗✗✗✗✗ 
                     printf essaie de lire
                     [1] et [2] comme une adresse

Résultat : hello world (Certes l'ordre des arguments est bizarre mais vous auriez eu aussi le point)
Ne pas oublier que votre version du PrintF ne gerait pas certains cas de crash ou de comportement bizarres.
```

### Pour afficher correctement

```c
// Si vous voulez afficher plusieurs valeurs :
_printf("hello %s %d %d %d %d\n", "world", 1, 2, 3, 4);
//              ↑    ↑  ↑  ↑  ↑
//              5 spécificateurs = 5 arguments utilisés
// Affiche : hello world 1 2 3 4 
```

### Règle d'or

**Le nombre d'arguments utilisés = le nombre de spécificateurs dans la chaîne de format**

**ET chaque argument doit être du bon type et dans le bon ordre !**

```c
printf("Test");                    // 0 spécificateur → 0 argument
printf("Age: %d", 25);             // 1 spécificateur → 1 argument (int)
printf("%s a %d ans", "Paul", 20); // 2 spécificateurs → 2 arguments (char*, int)
```
---

## Conclusion

### Ce que vous avez appris 

1. **Structures** = boîtes à outils qui regroupent des données liées
2. **Tableaux de structures** = armoires contenant plusieurs boîtes identiques
3. **Pointeurs de fonction** = télécommandes pour appeler différentes fonctions
4. **printf()** compte les `%` dans la chaîne de format et utilise seulement le nombre d'arguments correspondant
5. **Arguments en trop sont ignorés** → c'est pourquoi `_printf("hello %s\n", "world", 1, 2, 3, 4)` affiche seulement "hello world"
