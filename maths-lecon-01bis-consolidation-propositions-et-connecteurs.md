# Séance 1 bis — Consolidation

**Module 1 — Logique · Chapitre 1** · Durée conseillée : 1 h 15

## Objectifs

1. Distinguer « proposition fausse » et « énoncé qui n'est pas une proposition ».
2. Nier correctement une comparaison (<, >, =).
3. Construire une table de vérité de façon fiable (méthode colonne par colonne).
4. Traduire une phrase en formule logique avec les bonnes parenthèses.

---

## 1. Les 4 règles à maîtriser

### Règle 1 — « Faux » n'est pas « pas une proposition »
- Un ordre, une question ou un énoncé avec variable libre (« y² = 16 ») n'est **pas une proposition** : il n'a pas de valeur de vérité.
- « Faux » est une valeur de vérité, réservée aux propositions. « 2 > 7 » est **une proposition fausse**.

### Règle 2 — Négation des comparaisons

| Proposition | Sa négation |
|---|---|
| a < b | a ≥ b |
| a > b | a ≤ b |
| a = b | a ≠ b |
| a ≤ b | a > b |

Test de contrôle : une proposition et sa négation doivent toujours avoir des valeurs de vérité **opposées**, pour **toutes** les valeurs possibles. Teste avec le cas limite (a = b).

### Règle 3 — Méthode de la table de vérité
1. Écris les lignes dans l'ordre standard :
   - 2 variables : VV, VF, FV, FF
   - 3 variables : VVV, VVF, VFV, VFF, FVV, FVF, FFV, FFF
2. Une colonne par sous-expression.
3. Chaque colonne n'utilise **que** les colonnes déjà calculées à sa gauche.
4. Relis chaque ligne une seconde fois avant de conclure.

### Règle 4 — Traduire une phrase en formule
1. Repère les mots « et », « ou », « non » et attribue une lettre à chaque proposition simple.
2. Repère **ce qui est groupé** dans la phrase : « A et (B ou C) » n'est pas « (A et B) ou C ».
3. Vérifie avec un cas concret.

---

## 2. Guide pas à pas : traduire une phrase en formule (exemple résolu)

**Phrase :** « Le client reçoit une réduction s'il est étudiant **et** (a une carte de fidélité **ou** un code promo). »

**Étape 1 — Découper en propositions simples** (sans « et », « ou », « non »), une lettre chacune :
- s : « le client est étudiant »
- c : « le client a une carte de fidélité »
- k : « le client a un code promo »

**Étape 2 — Repérer les connecteurs et les groupes.** Le « ou » relie c et k : ils forment **un groupe**, noté (c ∨ k). Le « et » relie s et ce groupe.

**Étape 3 — Écrire la formule une seule fois, sans aucune valeur :** s ∧ (c ∨ k)

**Étape 4 — Évaluer pour un cas précis** (c'est seulement ici qu'on met des V/F) :
- Cas A : s = V, c = F, k = V. On calcule d'abord la parenthèse : c ∨ k = F ∨ V = V. Puis s ∧ V = V ∧ V = **V**.
- Cas B : s = F, c = V, k = V. c ∨ k = V. Puis F ∧ V = **F**.

**Pourquoi les parenthèses comptent.** Pour s = F, c = F, k = V :
- s ∧ (c ∨ k) = F ∧ V = **F** (conforme à la phrase : pas étudiant, pas de réduction) ;
- (s ∧ c) ∨ k = F ∨ V = **V** (faux par rapport à la phrase).

**À retenir :** les lettres (s, c, k) représentent des **énoncés** qui restent les mêmes. Les valeurs V/F changent d'un client à l'autre.

---

## 3. Exercices de consolidation

*Aucune correction avant tes réponses. Indice possible sur demande.*

**C1.** Reprends l'Ex. 1 : « Ouvre la fenêtre. », « 2 > 7 », « Le Togo est situé en Afrique de l'Ouest. », « y² = 16 ». Pour chacun, écris : proposition ou non ? Si oui, V ou F ? **Justifie.**

**C2.** Écris la négation de : « 3 < 1 », « x ≥ 5 », « a = b ». Puis prouve, avec a = b = 3, que « a > b » **n'est pas** la négation de « a < b ».

**C3.** Refais la table de vérité de ¬p ∨ q avec **trois colonnes** : p, q, ¬p, puis ¬p ∨ q. Chaque ligne du résultat doit être calculée à partir de la colonne ¬p **et** de la colonne q.

**C4.** Refais la table de (p ∧ q) ∨ r dans l'ordre standard à 3 variables (8 lignes) avec les colonnes : p, q, r, p ∧ q, résultat. Indique les lignes où l'expression est fausse.

**C5.** *(même structure que l'exemple résolu de la section 2)* « L'utilisateur doit être connecté **et** (avoir un abonnement actif **ou** être administrateur). »
a) Pose p, q, r puis écris la formule.
b) Évalue-la pour (connecté = V, abonné = F, admin = V), puis pour (connecté = F, abonné = V, admin = V).

**C6.** Traduis en formule, en posant d'abord tes lettres :
a) « L'accès est autorisé si l'utilisateur est majeur et n'est pas banni. »
b) « L'alerte se déclenche si la température est trop haute ou si la pression est trop basse, sauf si la maintenance est active. »

**C7 (code).** Sans exécuter, donne la valeur de chaque expression, puis vérifie dans Python :
```python
x, y = 4, 10
print(x > 3 and y < 5)
print(x > 3 or y < 5)
print(not (x == 4) or y == 10)
```

**C8 (in English, 2 sentences).** Explain why "Close the door!" is not a statement in logic.
*Vocabulary:* declarative sentence, imperative sentence (command), truth value, to be true or false.

**C9 (mémoire).** Écris de mémoire les tables de ¬, ∧ et ∨.

---

## 4. Critère de validation du chapitre 1

Tu peux passer à la séance 2 lorsque tu réussis, sans aide :
- le classement de 5 énoncés (proposition ou non, avec justification) ;
- la table d'une expression à 3 variables, sans erreur ;
- la traduction d'une phrase avec parenthèses.

## Séance 2 (prévue)
Implication p ⇒ q, réciproque, contraposée, équivalence ⇔.
