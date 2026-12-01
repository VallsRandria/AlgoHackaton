# Hackathon Sac à dos 0–1 — ISPM M1 Algorithmique avancée

**Groupe :** (noms des membres)
**Graines utilisées :** 101, 202, 303
**Budget :** 300 tentatives par graine

## Partie 1 — Question 1 : calculs à la main (instance `cours_3`, K = 6, V = 10)

| Objet | A (0) | B (1) | C (2) |
|---|---|---|---|
| Poids | 4 | 3 | 3 |
| Valeur | 7 | 5 | 5 |

| Décision x | Ensemble | Poids | Valeur | Poids ≤ 6 ? | Valeur ≥ 10 ? | Verdict |
|---|---|---|---|---|---|---|
| (1, 1, 0) | {A, B} | 7 | 12 | Non | Oui | Rejeté (trop lourd) |
| (1, 0, 0) | {A} | 4 | 7 | Oui | Non | Rejeté (valeur insuffisante) |
| (0, 1, 1) | {B, C} | 6 | 10 | Oui | Oui | Accepté |

### Prédiction de la probabilité de succès (tirage uniforme)

- On tire A en premier (probabilité 1/3) : poids 4, plus aucun objet ne tient, donc échec.
- On tire B en premier (probabilité 1/3) : seul C reste admissible, on le prend, donc succès.
- On tire C en premier (probabilité 1/3) : seul B reste admissible, on le prend, donc succès.

**P(succès) = 1/3 × 0 + 1/3 × 1 + 1/3 × 1 = 2/3 ≈ 0,667**

## Transparence sur l'usage de l'IA

- **Outil :** Claude (Anthropic)
- **Usage :** aide à la compréhension de l'énoncé et vérification des calculs de la question 1
- **Principales invites :** (à compléter)
- **Ce qui a été repris, modifié ou rejeté :** (à compléter)
