# Décisions en attente de validation

*État au 2026-12-03, après le passage à l'option A (Diagnostic gratuit, Audit 129 € HT, Starter 179 € HT/mois, sans garantie). Coche `[x]` ou corrige la recommandation. Ordre : ce qui bloque le plus en premier.*

## A. Bloquant avant toute vente

| # | Décision | Recommandation | Source |
|---|---|---|---|
| A1 | Immatriculation (micro-entreprise, SIRET) | **À faire en premier** : rien ne se facture ni ne se signe avant | `sources/emb/README.md` (pas de SIRET au 24/11) |
| A2 | Statut TVA : franchise en base ou non | Franchise en base (mention art. 293 B du CGI), à confirmer à l'immatriculation. Prix affichés HT partout (décidé le 2026-12-12) | `strategie/offre-et-prix.md` |
| A3 | Descriptif exact de l'Audit et du Starter | Reprendre ceux de `offre-et-prix.md` de la base EMB (non importé) | idem |
| A4 | Engagement Starter | 3 mois puis mensuel, préavis 30 jours (repris de l'ancienne offre, à reconfirmer) | `docs/cgv.md` art. 5 |
| A5 | Kit de vente et fiches d'appel (réécrits pour l'offre A) | Valider, puis tester sur 5 appels | `livrables/_interne/A_VALIDER/2026-12-03_*` |
| A7 | Modèle d'Audit (`outils/modeles/audit.md`) | Valider les seuils des feux (note 4,5, 80 % de réponses, 20 photos, publication de moins de 30 jours, 500 m) puis ajuster après 3 Audits ; lien de réservation suivi inclus dans le Starter : oui ; point gratuit de 10 min à J+30 : oui ; déduire 129 € du Starter : non pour l'instant ; restitution en visio par défaut : oui |
| A8 | Diagnostic Baud et Millet | Relevé Google Maps avant envoi ; remise en main propre du PDF lors d'une visite entre 15 h et 17 h |
| A6 | Taux plancher et objectif | 30 €/h ; 3 000 € nets/mois, soit environ 24 abonnés Starter | `strategie/offre-et-prix.md` |

## B. Bloquant avant la première signature

| # | Décision | Recommandation |
|---|---|---|
| B1 | Relecture juridique des CGV v2, des 2 annexes et du bon de commande | CCI Bordeaux Gironde ou avocat |
| B2 | Questions au juriste | (1) Rétractation de 14 jours pour un commerce de 5 salariés ou moins démarché sur place ; (2) clause du tribunal de commerce selon ton statut ; (3) calendrier de la facturation électronique ; (4) cession de droits sur des contenus produits en partie par IA ; (5) engagement de 3 mois face à des TPE fragiles ; (6) interdiction de paiement pendant 7 jours après une signature sur place face au prélèvement d'avance du Starter ; (7) demander les accès du client pendant le délai de rétractation ; (8) mention des visuels de synthèse IA à ajouter à l'art. 12.3 |
| B3 | Remplir les champs `{{...}}` des CGV | Identité, statut, TVA, délai d'envoi du diagnostic |
| B4 | Encaissement | Réparer le connecteur Stripe (prélèvement SEPA) |
| B5 | Signature électronique | Yousign (environ 9 € HT/mois, non vérifié) |

## C. Prospects

| # | Décision | Recommandation |
|---|---|---|
| C1 | Baud et Millet (prospect n°1) | Vérifier 5 min sur Google Maps, puis appeler pour proposer le diagnostic offert |
| C2 | Vivants, Le Cinq, Bécassine, Bistro du Musée, La Rémoulade | Même démarche, dans l'ordre des fiches d'appel |
| C3 | Salon L'Essentiel | Diagnostic offert, ou abandon : adresse contradictoire, données à confirmer |
| C4 | Chaque message de prospection | Relire le constat chiffré et sa source avant envoi |
| C5 | Liste de 38 salons à 5 km (base EMB, `donnees/`) | L'importer pour la croiser avec la liste des 20 restaurants |
| C6 | NOZA Pizza Lab, PLANQUÉ, Pizzeria Lagrange, BK's Smash, Resto Grill St Michel (relevés le 12/12) | Relever 2 concurrents chacun, puis visite sur place avec le diagnostic imprimé (`livrables/_interne/A_VALIDER/2026-12-12_redacteur_fiches-terrain-5-prospects.md`) |

## D. Confort (non bloquant)

| # | Décision | Recommandation |
|---|---|---|
| D1 | Accès réseau élargi | FAIT le 2026-11-20 (environnement « erreur-marketing-bordeaux-agent ») ; vaut pour la session principale seulement |
| D2 | Outil de publication | Postiz (skill installé) ou Metricool |
| D3 | E-mail et SMS | Brevo via Make |
| D4 | Accès à l'API Google Business Profile | Demander dès le premier abonné |
| D5 | Importer le reste de la base EMB | `offre-et-prix.md`, `prospection-et-prospects.md`, `admin-juridique.md` et `donnees/` dans `sources/emb/` |

## Journal
| Date | Décision | Choix |
|---|---|---|
| 2026-11-18 | A1 à A10 (ancienne offre) | Validées : pilote garanti 590 €, Essentiel 199 € |
| 2026-12-03 | Option A | Remplace l'offre du 18/11 : Diagnostic gratuit, Audit 129 € HT, Starter 179 € HT/mois, sans garantie. Ancienne offre archivée dans `archives/offre-garantie/` |
| 2026-12-12 | Affichage des prix | HT partout ; mention art. 293 B tant que franchise en base |
