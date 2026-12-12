# Feuille de route : du diagnostic au premier abonné Starter

*Version du 2026-12-03 (offre A). « IA » = l'équipe d'agents ; « Toi » = décision ou action humaine.*

## Phase 0. Pouvoir vendre (cette semaine)
| Action | Qui | Statut |
|---|---|---|
| Immatriculer la micro-entreprise (SIRET) | Toi | **À faire, bloquant** |
| Relecture juridique des CGV v2 + 2 annexes + bon de commande (8 questions) | Toi + juriste/CCI | À faire |
| Remplir les champs `{{...}}` des CGV (identité, TVA) | Toi, puis IA régénère le .docx | À faire |
| Réparer le connecteur Stripe, choisir Yousign | Toi | À faire |
| Publier la landing page (mentions légales à rétablir après immatriculation) | Toi | À faire |
| Importer le reste de la base EMB dans `sources/emb/` | Toi | À faire |

## Phase 1. Obtenir des diagnostics (semaines 1 à 3)
| Action | Qui | Statut |
|---|---|---|
| Kit de vente et fiches d'appel réécrits pour l'offre A | IA | Fait (2026-12-03), à tester |
| Vérifier Baud et Millet sur Google Maps puis appeler (diagnostic offert) | Toi | À faire |
| Appeler les 5 autres restaurants des fiches d'appel | Toi | À faire |
| DM Instagram déclenché par le mot-clé DIAGNOSTIC (goulot identifié) | IA rédige, toi envoies | Fait (dans le kit), à tester |
| Produire chaque diagnostic sous 48 h après la demande | IA (Chercheur) + relecture par toi | |

## Phase 2. Vendre l'Audit puis le Starter (semaines 3 à 8)
| Action | Qui | Statut |
|---|---|---|
| Audit 129 € HT : production et restitution | IA (Chercheur, Stratège) + toi en rendez-vous | |
| Proposition Starter à la restitution | IA (Stratège) + toi | |
| Signature : bon de commande + Annexe 1 (et Annexe 2 si signé sur place) | Toi + client | |
| Mise en place des liens tracés (`outils/tracage/`) | IA (Développeur) + validation | Outil prêt |
| Rapport mensuel (`outils/modeles/rapport-mensuel-starter.md`) | IA (Analyste) + envoi par toi | Modèle prêt |

## Phase 3. Industrialiser (à partir de 3 abonnés)
- Mesurer les heures réelles par client et corriger `strategie/offre-et-prix.md`.
- Automatiser : rappel de validation hebdomadaire, programmation des publications validées, export mensuel, alerte avis négatif (scénarios désactivés jusqu'à ton feu vert).
- Demander l'accès à l'API Google Business Profile.

## Indicateurs à suivre dès maintenant
Contacts (appels, DM, visites) ; diagnostics demandés / contacts ; Audits vendus / diagnostics ; Starter / Audits ; heures par client par mois ; churn mensuel. Point de départ (base EMB au 03/12) : environ 8 DM, 0 diagnostic.
