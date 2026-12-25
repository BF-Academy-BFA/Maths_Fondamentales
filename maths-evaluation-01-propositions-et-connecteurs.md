# Évaluation 1 — Propositions et connecteurs (¬, ∧, ∨)

**Module 1 — Logique · Chapitre 1** · Durée : 45 min · Barème : 20 points · Validation : **16/20**

## Règles

- **Sans aide** : pas de cours, pas de fiche, pas de Python, pas d'IA pendant que tu travailles.
- Justifie chaque réponse en une phrase minimum.
- Utilise l'ordre standard des lignes dans les tables de vérité et une colonne par sous-expression.
- Envoie tout en un seul message à la fin.

---

**Q1 (3 pts) — De mémoire.** Écris les tables de vérité de ¬p, p ∧ q et p ∨ q.

**Q2 (3 pts) — Classement.** Pour chaque énoncé, dis s'il s'agit d'une proposition. Si oui, donne sa valeur de vérité. Justifie.
a) « 17 est un nombre premier. »
b) « Combien de côtés a un triangle ? »
c) « x > 0 »
d) « √2 est un nombre entier. »
e) « Merci de patienter. »

**Q3 (3 pts) — Négations.** Écris la négation de chaque proposition, puis donne la valeur de vérité de la proposition de départ **et** celle de sa négation :
a) « 5 > 2 »
b) « 4 ≤ 4 »
c) « 6 = 7 »

**Q4 (4 pts) — Table de vérité.** Construis la table de (p ∨ ¬q) ∧ r avec les colonnes : p, q, r, ¬q, p ∨ ¬q, résultat. Indique les lignes où l'expression est vraie.

**Q5 (3 pts) — Traduction.**
« Un utilisateur peut modifier un fichier s'il en est le propriétaire, **ou** (s'il est éditeur **et** que le fichier n'est pas verrouillé). »
a) Pose tes lettres et écris la formule.
b) Évalue-la pour : propriétaire = F, éditeur = V, verrouillé = F.

**Q6 (2 pts) — Python.** Sans exécuter, donne la valeur affichée :
```python
a, b, c = 3, 8, 3
print(a == c and not b < 5)
print(not (a < b) or b == c)
print((a > 5 or b > 5) and c == a)
```

**Q7 (2 pts) — In English (2 or 3 sentences).**
Explain the difference between the "or" used in everyday language (for example "cheese or dessert") and the "or" (∨) used in logic.
*Vocabulary:* inclusive, exclusive, both, at least one.

---

## Après l'évaluation

Je corrige, j'explique chaque erreur, et je note sur 20. Si tu obtiens 16/20 ou plus, le chapitre 1 est validé et on passe à la leçon 2 (implication, réciproque, contraposée).
