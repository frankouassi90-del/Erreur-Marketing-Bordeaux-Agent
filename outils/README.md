# Outils de suivi

## `registre-reservations.csv`
Registre des réservations tracées d'un client (preuve de valeur pour le rapport mensuel Starter, sans garantie). À ouvrir dans un tableur, une ligne par réservation arrivée par un canal traçable.

- **Aucun nom, téléphone ni e-mail de client final** : le registre sert au comptage, pas au fichier client. Les coordonnées restent dans l'outil du commerce.
- `canal_tracable` : une seule valeur parmi la liste de l'en-tête (convention UTM `utm_source=<canal>&utm_campaign=emb_<client>_<AAAAMM>`).
- `statut` : « comptée » seulement si les 5 critères de l'art. 2 sont remplis ; sinon « exclue » avec le motif.
- Point hebdomadaire : l'Analyste compte les lignes « comptée » et projette J30.
- À J30 + 10 jours : export définitif joint au bilan (art. 6).

## `modeles/`
- `diagnostic.md` : diagnostic gratuit (version DM et version une page), 30 min de production.
- `audit.md` : Audit 129 € HT (partie client 5 pages, partie interne : budget temps, script de restitution, rentabilité).
Modèles de l'Analyste, à copier dans `livrables/<client>/A_VALIDER/` puis remplir (champs `{{ }}`, [À COMPLÉTER] si l'information manque).

- `rapport-mensuel-starter.md` : rapport mensuel d'un abonné Starter (CGV art. 8.3).
