# Séance 2 — L'implication, la réciproque et la contraposée

**Module 1 — Logique et raisonnement · Chapitre 2** · Durée : 2 h

## Objectifs pédagogiques

À la fin de la séance, tu sais :
1. définir l'implication p ⇒ q et construire sa table de vérité ;
2. expliquer pourquoi p ⇒ q est vraie quand p est fausse ;
3. écrire la **réciproque** et la **contraposée** d'une implication ;
4. savoir laquelle est équivalente à l'implication de départ ;
5. réfuter une implication avec un **contre-exemple** ;
6. relier l'implication à une condition de code ou à une contrainte SQL.

## Planning de la séance

| Durée | Activité | Section |
|---|---|---|
| 10 min | Révision de la séance précédente | 0 |
| 30 min | Cours | 1 |
| 25 min | Exemples corrigés | 2 |
| 35 min | Exercices guidés | 3 |
| 15 min | Exercices d'autonomie | 4 |
| 5 min | Bilan et devoirs | 5 |

---

## 0. Révision (10 min)

*Règle de travail : écris **chaque ¬ sur une ligne à part** avant de calculer la suite.*

**R1.** Donne la valeur de ¬(4 > 9) ∧ (2 = 2). Détaille les étapes.

**R2.** Sans exécuter, que vaut `not 5 > 3 or 1 == 1` en Python ? Détaille.

**R3.** Construis la table de vérité de ¬p ∧ q (colonnes : p, q, ¬p, résultat).

---

## 1. Cours (30 min)

### 1.1 L'idée : une promesse

Une promesse : « **Si** tu réussis l'examen, **alors** je t'offre un livre. »

Quand la promesse est-elle **brisée** ?
- Tu réussis et je t'offre le livre : promesse tenue.
- Tu réussis et je ne t'offre rien : **promesse brisée**.
- Tu échoues et je t'offre quand même le livre : je n'ai rien promis dans ce cas, donc **pas brisée**.
- Tu échoues et je ne t'offre rien : **pas brisée**.

L'implication est **fausse uniquement** si la promesse est brisée.

### 1.2 Définition

Soient p et q deux propositions. L'**implication** p ⇒ q (« si p alors q ») est fausse **uniquement lorsque p est vraie et q est fausse**.

| p | q | p ⇒ q |
|---|---|---|
| V | V | V |
| V | F | F |
| F | V | V |
| F | F | V |

- p est l'**hypothèse** et q la **conclusion**.
- Quand p est fausse, l'implication est **toujours vraie** (« vraie par vacuité ») : on n'a rien promis dans ce cas.

> Tu as déjà construit la table de ¬p ∨ q (exercice C3, séance 1 bis). Compare avec la table ci-dessus.

### 1.3 Condition suffisante, condition nécessaire

Si p ⇒ q est vraie :
- p est une condition **suffisante** pour q (il suffit que p soit vraie pour que q le soit) ;
- q est une condition **nécessaire** pour p (si q est fausse, p ne peut pas être vraie).

### 1.4 Réciproque et contraposée

À partir de p ⇒ q :

| Nom | Forme |
|---|---|
| **Réciproque** | q ⇒ p |
| **Contraposée** | ¬q ⇒ ¬p |

Exemple : « Si x > 2 alors x² > 4 » (vraie).
- Réciproque : « Si x² > 4 alors x > 2 » (**fausse** : x = −3 est un contre-exemple).
- Contraposée : « Si x² ≤ 4 alors x ≤ 2 » (vraie).

**Résultat important :** une implication et sa **contraposée** ont toujours la même valeur de vérité. Une implication et sa **réciproque** peuvent avoir des valeurs différentes. Tu vérifieras le premier point avec une table de vérité (exercice 3).

### 1.5 Contre-exemple

Pour montrer qu'une implication « pour tout x, si p(x) alors q(x) » est **fausse**, il suffit d'exhiber **un seul** cas où p est vraie et q fausse : un **contre-exemple**.

### 1.6 Lien avec l'informatique

- Python n'a pas d'opérateur d'implication : on écrit `(not p) or q`.
- SQL : la règle « si l'utilisateur est mineur alors il a un tuteur » devient une contrainte :
```sql
CHECK (age >= 18 OR tuteur_id IS NOT NULL)
```
  C'est ¬p ∨ q, avec p : « age < 18 » (donc ¬p : « age >= 18 »).
- Priorité en Python : les comparaisons (`<`, `==`) passent **avant** `not`, qui passe avant `and`, puis `or`. Ainsi `not b < 5` signifie `not (b < 5)`.

---

## 2. Exemples corrigés (25 min)

### Exemple 1 — Valeurs de vérité

| Implication | p | q | p ⇒ q |
|---|---|---|---|
| « Si 4 est pair, alors 4 est divisible par 2 » | V | V | V |
| « Si 5 > 3, alors 2 > 7 » | V | F | **F** |
| « Si 1 > 2, alors le Togo est en Afrique » | F | V | V |
| « Si 2 + 2 = 5, alors 3 est pair » | F | F | V |

### Exemple 2 — Réciproque et contraposée

Implication : « Si un nombre est divisible par 4, alors il est pair » (vraie).
- Réciproque : « Si un nombre est pair, alors il est divisible par 4 » : **fausse** (contre-exemple : 6).
- Contraposée : « Si un nombre n'est pas pair, alors il n'est pas divisible par 4 » : **vraie**.

### Exemple 3 — Contre-exemple

« Si n est premier, alors n est impair » est fausse : n = 2 est premier (p vraie) et pair (q fausse).

### Exemple 4 — Une règle dans une base de données

Règle : « Si l'utilisateur est mineur, alors il a un tuteur ». Pour un utilisateur de 15 ans sans tuteur : p est vraie (mineur), q est fausse (pas de tuteur), donc la règle est **violée**, et le `CHECK` refuse la ligne. Pour un utilisateur de 30 ans sans tuteur : p est fausse, donc la règle est vraie (aucune violation).

---

## 3. Exercices guidés (35 min)

*À résoudre toi-même. Pas de corrections avant tes réponses. Tu peux demander un indice.*

**Ex. 1.** Donne la valeur de vérité de chaque implication (indique p et q) :
a) « Si 3 < 5, alors 5 < 3 »
b) « Si 6 est impair, alors 7 est pair »
c) « Si 2 + 3 = 5, alors 5 est impair »
d) « Si 10 > 20, alors 1 = 1 »

**Ex. 2.** Pour chaque implication, écris la réciproque et la contraposée, puis donne la valeur de vérité de **chacune des trois** :
a) « Si un nombre est divisible par 6, alors il est divisible par 3. »
b) « Si x > 5, alors x > 0. »

**Ex. 3.** Construis, dans les **mêmes lignes**, les tables de vérité de p ⇒ q, de q ⇒ p et de ¬q ⇒ ¬p (colonnes : p, q, ¬p, ¬q, p ⇒ q, q ⇒ p, ¬q ⇒ ¬p). Que constates-tu ?

**Ex. 4.** Montre avec un contre-exemple que cette implication est fausse : « Si x² = 9, alors x = 3 ».

**Ex. 5.** « Si l'utilisateur est mineur, alors il doit avoir un tuteur. »
a) Pose p et q et écris l'implication.
b) Écris sa contraposée en français.
c) Écris la formule équivalente avec seulement ¬ et ∨.

---

## 4. Exercices d'autonomie (15 min)

**Niveau 1.** Écris la réciproque et la contraposée de : « Si un étudiant a plus de 10 de moyenne, alors il est admis. »

**Niveau 2.** Construis la table de (p ⇒ q) ∧ (q ⇒ p). Dans quels cas est-elle vraie ?

**Niveau 3.** Un moteur de règles applique : « Si le paiement est validé **et** le stock est disponible, alors la commande est expédiée. » Pour chacune des deux situations, dis si la règle est **violée** :
- Situation A : paiement validé = V, stock disponible = F, commande expédiée = V.
- Situation B : paiement validé = V, stock disponible = V, commande expédiée = F.

Pose d'abord tes lettres, écris la formule, puis évalue.

---

## 5. Bilan et devoirs (5 min)

### À retenir
- p ⇒ q est fausse uniquement si p est vraie et q fausse.
- Si p est fausse, l'implication est vraie.
- Contraposée : ¬q ⇒ ¬p (même valeur de vérité que p ⇒ q). Réciproque : q ⇒ p (peut différer).
- Un contre-exemple suffit pour réfuter « pour tout… ».

### Devoirs avant la séance 3
1. Termine les exercices non faits.
2. Écris de mémoire la table de p ⇒ q et la définition de la contraposée.
3. Choisis une règle de ton projet SchoolNet (ex. « si un élève est inscrit, alors il a une classe ») : écris l'implication avec p et q, sa réciproque et sa contraposée.

### Séance 3 (prévue)
Équivalence ⇔, lois de De Morgan, tautologies.

---

## English corner

| Français | English |
|---|---|
| implication | implication |
| hypothèse, conclusion | hypothesis, conclusion |
| réciproque | converse |
| contraposée | contrapositive |
| contre-exemple | counterexample |
| condition nécessaire / suffisante | necessary / sufficient condition |

**Phrases**
- « If p, then q. » / « p implies q. »
- « p is a sufficient condition for q. »
- « The converse of an implication is not always true. »
- « To disprove the statement, it is enough to give a counterexample. »

**Your turn (in English, 3 sentences)** : *Write the converse and the contrapositive of "If it rains, the ground is wet." Which one always has the same truth value as the original statement?*
