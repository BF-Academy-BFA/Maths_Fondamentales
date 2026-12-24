# Séance 1 — Propositions et premiers connecteurs

**Module 1 — Logique et raisonnement · Chapitre 1** · Durée : 2 h

## Objectifs pédagogiques

À la fin de la séance, tu sais :
1. dire si un énoncé est une proposition, et pourquoi ;
2. utiliser les valeurs de vérité (V/F) ;
3. définir et utiliser la négation ¬, la conjonction ∧ et la disjonction ∨ ;
4. construire une table de vérité complète pour une expression à 1, 2 ou 3 variables ;
5. relier ces notions aux conditions en Python et en SQL.

## Planning de la séance

| Durée | Activité | Section |
|---|---|---|
| 10 min | Échauffement (remplace la révision : c'est la 1re séance) | 0 |
| 30 min | Cours | 1 |
| 25 min | Exemples corrigés | 2 |
| 35 min | Exercices guidés | 3 |
| 15 min | Exercices d'autonomie | 4 |
| 5 min | Bilan et devoirs | 5 |

---

## 0. Échauffement (10 min)

Réponds en une phrase chacune, sans chercher à être parfait :

1. Le nombre 7 est-il pair ? Pourquoi ?
2. Que veut dire, pour toi, « une phrase est vraie » ?
3. Dans la phrase « Je prends du thé **ou** du café », peut-on prendre les deux ? Et dans « fromage **ou** dessert » au restaurant ?

---

## 1. Cours (30 min)

### 1.1 Proposition et valeur de vérité

**Définition.** Une *proposition* (statement) est un énoncé mathématique qui est soit **vrai**, soit **faux**, mais jamais les deux, ni aucun des deux.

On note V (vrai) ou F (faux) sa *valeur de vérité* (truth value). En informatique : `True` / `False`, ou 1 / 0.

| Énoncé | Proposition ? | Valeur |
|---|---|---|
| « 2 + 3 = 5 » | oui | V |
| « 7 est un nombre pair » | oui | F |
| « Lomé est la capitale du Togo » | oui | V |
| « Quelle heure est-il ? » | non (question) | — |
| « Ferme la porte ! » | non (ordre) | — |
| « x + 1 = 4 » | non, tant que x n'est pas fixé (c'est un *prédicat*, étudié avec les quantificateurs) | — |

**Convention.** Les propositions sont désignées par des lettres minuscules : p, q, r…

> Idée clé : une proposition est un énoncé **dont on peut décider la vérité**. Que la réponse soit connue ou non ne change rien.

### 1.2 Négation ¬p (not p)

¬p est vraie quand p est fausse, et fausse quand p est vraie.

| p | ¬p |
|---|---|
| V | F |
| F | V |

Exemple : p : « 5 est impair » (V) ⟹ ¬p : « 5 n'est pas impair » (F).

### 1.3 Conjonction p ∧ q (p and q)

p ∧ q est vraie **uniquement si p et q sont toutes les deux vraies**.

| p | q | p ∧ q |
|---|---|---|
| V | V | V |
| V | F | F |
| F | V | F |
| F | F | F |

### 1.4 Disjonction p ∨ q (p or q)

p ∨ q est vraie **si au moins une des deux** est vraie. C'est un « ou » **inclusif** (les deux peuvent être vraies).

| p | q | p ∨ q |
|---|---|---|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | F |

> Attention au langage courant : « fromage ou dessert » est souvent un « ou » **exclusif**. En mathématiques, ∨ est toujours inclusif.

### 1.5 Construire une table de vérité

Méthode :
1. Liste les variables (p, q, …) et écris **toutes** les combinaisons V/F.
2. Calcule les sous-expressions, de l'intérieur vers l'extérieur, colonne par colonne.
3. La dernière colonne est le résultat.

Nombre de lignes : avec **n** variables, il y a **2ⁿ** lignes (chaque variable a 2 valeurs, indépendamment).

Priorité des opérations : ¬ d'abord, puis ∧, puis ∨. Dans le doute, **utilise des parenthèses**.

### 1.6 Lien avec l'informatique

| Logique | Python | SQL | JavaScript |
|---|---|---|---|
| ¬p | `not p` | `NOT p` | `!p` |
| p ∧ q | `p and q` | `p AND q` | `p && q` |
| p ∨ q | `p or q` | `p OR q` | `p \|\| q` |

Exemple SQL : `WHERE age >= 18 AND pays = 'Togo'` renvoie les lignes pour lesquelles **les deux** conditions sont vraies.

---

## 2. Exemples corrigés (25 min)

### Exemple 1 — Proposition ou non ?

a) « 12 est divisible par 4 » : proposition, vraie (12 = 4 × 3).
b) « Combien font 3 × 4 ? » : question, donc pas une proposition.
c) « 2 + 2 = 5 » : proposition, fausse (une proposition fausse reste une proposition).
d) « n est un nombre premier » : dépend de n, donc pas une proposition tant que n n'est pas fixé.

### Exemple 2 — Table de vérité de p ∧ ¬q

| p | q | ¬q | p ∧ ¬q |
|---|---|---|---|
| V | V | F | F |
| V | F | V | V |
| F | V | F | F |
| F | F | V | F |

Raisonnement : on calcule d'abord ¬q (sous-expression), puis on applique ∧ entre p et ¬q. L'expression n'est vraie que dans le cas p = V et q = F.

### Exemple 3 — Évaluer une expression

Avec p = V et q = F, évaluons (p ∨ q) ∧ ¬p :
- p ∨ q = V ∨ F = V
- ¬p = F
- V ∧ F = **F**

### Exemple 4 — En Python

```python
a, b = 5, 2
print((a > 3) and not (b == 2))
```
- `a > 3` → True
- `b == 2` → True, donc `not (b == 2)` → False
- True and False → **False**

---

## 3. Exercices guidés (35 min)

*À résoudre toi-même. Pas de corrections avant tes réponses. Tu peux demander un indice.*

**Ex. 1.** Parmi les énoncés suivants, lesquels sont des propositions ? Donne la valeur de vérité de ceux qui le sont.
a) « 9 est un carré parfait. »
b) « Ouvre la fenêtre. »
c) « 2 > 7 »
d) « Le Togo est situé en Afrique de l'Ouest. »
e) « y² = 16 »

**Ex. 2.** Écris la négation, en français, de chacune de ces propositions et donne sa valeur de vérité :
a) « 10 est divisible par 5. »
b) « 3 < 1 »

**Ex. 3.** Construis la table de vérité de ¬p ∨ q.

**Ex. 4.** Avec p = F, q = V, r = V, évalue (p ∨ q) ∧ ¬r, puis ¬(p ∧ q) ∨ r. Détaille les étapes.

**Ex. 5 (code).** Sans exécuter, donne la valeur de chaque expression Python, puis vérifie ensuite :
```python
x, y = 4, 10
print(x > 3 and y < 5)
print(x > 3 or y < 5)
print(not (x == 4) or y == 10)
```

---

## 4. Exercices d'autonomie (15 min)

**Niveau 1 — Application directe.** Table de vérité de (p ∨ q) ∧ ¬p.

**Niveau 2 — Raisonnement intermédiaire.** Table de vérité de (p ∧ q) ∨ r (3 variables, 8 lignes). À quelles lignes l'expression est-elle fausse ?

**Niveau 3 — Problème.** Une page web ne doit afficher un bouton que si l'utilisateur est connecté (`connecte`) **et** (a un abonnement actif (`abonne`) **ou** est administrateur (`admin`)). Écris la condition logique avec p, q, r, puis ses valeurs pour (connecte = V, abonne = F, admin = V).

---

## 5. Bilan et devoirs (5 min)

### Ce que tu dois retenir
- Une proposition est soit vraie, soit fausse, jamais les deux.
- ¬ inverse la valeur ; ∧ exige que les deux soient vraies ; ∨ exige qu'au moins une soit vraie (inclusif).
- Une table de vérité à n variables a 2ⁿ lignes.

### Devoirs avant la séance 2
1. Refais proprement les exercices non terminés.
2. Apprends par cœur les 3 tables de vérité (¬, ∧, ∨) : tu dois pouvoir les écrire sans aide.
3. Écris 3 conditions de ton projet SchoolNet ou d'une requête SQL, avec leur écriture logique p, q…

### Séance 2 (prévue)
Implication p ⇒ q, réciproque, contraposée, équivalence ⇔ et début des tautologies.

---

## English corner

**Vocabulary**
| Français | English |
|---|---|
| proposition | statement / proposition |
| valeur de vérité | truth value |
| table de vérité | truth table |
| négation, conjonction, disjonction | negation, conjunction, disjunction |
| inclusif / exclusif | inclusive / exclusive |

**Phrases**
- « p and q is true only if both p and q are true. »
- « p or q is false only when both are false. »
- « Let p be the statement "7 is even". »
- « The negation of p is true when p is false. »

**Your turn (in English, 2 sentences)** : *Explain why "Close the door!" is not a statement in logic.*
