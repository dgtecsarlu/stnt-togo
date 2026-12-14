# Paiements en ligne — PayGate Global (Mixx By Yas · Flooz)

Ce module encaisse les **frais d'adhésion**, les **cotisations** et les **dons** du STNT
par **Mixx By Yas** (Togocom) et **Flooz** (Moov Africa), via l'agrégateur **PayGate Global**
et une page de paiement hébergée (aucune donnée de paiement ne transite par le site).

> **V1 = mobile money togolais uniquement** (Mixx By Yas / Flooz). **Pas de carte bancaire.**
> Le paiement par **carte** (diaspora, Visa / Mastercard) est prévu en **V2** via **CinetPay**
> (voir `CAHIER-DES-CHARGES.md`). Historique : CinetPay avait été envisagé pour la V1 mais
> demandait des vérifications trop longues avant l'AG ; le bureau a retenu PayGate.

---

> ## ✅ STATUT : la V1 est en place sous PayGate Global
>
> Les 3 fonctions (`paiement-init`, `paiement-notify`, `paiement-statut`) sont **écrites pour
> PayGate et déployées** :
> - `paiement-init` construit l'URL de la page PayGate (`https://paygateglobal.com/v1/page`) ;
> - `paiement-statut` (appelé au retour du client) **vérifie activement** l'état réel via
>   `https://paygateglobal.com/api/v2/status` (source de vérité) et confirme le paiement ;
> - `paiement-notify` est le **filet de sécurité** (callback PayGate, déployé **sans JWT**).
>
> **Ce qu'il reste à faire par le bureau pour activer :**
> 1. Créer le compte marchand sur **https://paygateglobal.com** (pièces KYC ci-dessous).
> 2. Récupérer le **`auth_token`** (clé API) dans le tableau de bord.
> 3. Poser le secret : `supabase secrets set PAYGATE_AUTH_TOKEN=xxxx`
> 4. Dans le tableau de bord PayGate, renseigner l'**URL de notification** =
>    `https://puiamiqbomunmfzlqcro.supabase.co/functions/v1/paiement-notify`
>    (filet de sécurité ; la confirmation principale se fait déjà au retour du client).
> 5. Rien à redéployer ensuite : les paiements passent de « non configuré » à actifs.
>
> Codes de statut PayGate : **0 = payé**, 2 = en cours, 4 = expiré, 6 = annulé.

---

## Architecture

```
Navigateur (formulaire)
   │  1. POST paiement-init  (montant + infos payeur)
   ▼
Edge Function paiement-init ──► API PayGate ──► renvoie l'URL de la page de paiement
   │  2. enregistre la transaction (table paiements, statut "en_attente")
   ▼
Redirection vers la page de paiement PayGate (Mixx By Yas / Flooz)
   │
   ├─ 3a. PayGate → POST paiement-notify (serveur à serveur) → on revérifie via /api/v2/status
   │        puis on met à jour : paiement "paye", membre "a_jour", don inséré…
   │
   └─ 3b. Client redirigé vers paiement-retour.html?ref=… → interroge paiement-statut
            (qui revérifie lui aussi l'état réel via /api/v2/status)
```

Trois fonctions :
- **`paiement-init`** : crée la transaction et renvoie l'URL de paiement PayGate.
- **`paiement-notify`** : webhook PayGate (confirme réellement le paiement). **À déployer sans JWT.**
- **`paiement-statut`** : la page de retour interroge l'état pour afficher succès / échec.

---

## Étape 1 — Ouvrir le compte marchand PayGate (à faire par le bureau)

1. Crée un compte marchand sur **https://paygateglobal.com**.
2. Renseigne l'organisation : **STNT — Syndicat des Travailleurs du Numérique du Togo**.
3. Pièces KYC habituelles pour une organisation togolaise :
   - Récépissé / enregistrement du syndicat (statuts, déclaration au ministère du Travail)
   - Pièce d'identité du représentant légal (le SG)
   - Coordonnées de règlement (compte Mixx By Yas / Flooz **professionnel** ou compte bancaire pour les reversements)
4. Une fois le compte **validé**, récupère dans le tableau de bord le **`auth_token`** (clé API du compte).
5. Vérifie que les canaux **Mixx By Yas** et **Flooz** sont actifs.

> Tant que le compte n'est pas validé, on travaille avec les identifiants de **test** fournis dans le tableau de bord PayGate.

---

## Étape 2 — Base de données

Dans **Supabase → SQL Editor → New query**, exécute dans l'ordre :
1. [`paiements.sql`](paiements.sql) : table `paiements`, harmonisation des libellés (`tmoney`→`mixx`, `moov`→`flooz`), lien dons↔paiements.
2. [`validation-anciens.sql`](validation-anciens.sql) : ajoute `statut_validation` (validation par le SG) et le suivi de mise à jour des anciens membres.

---

## Étape 3 — Secrets et déploiement des fonctions

Le binaire CLI est déjà installé sur le poste (`~/supabase-cli/supabase.exe`).
Il faut un **Personal Access Token** Supabase (le précédent a été révoqué) : Supabase → *Account → Access Tokens*.

```bash
# Depuis le dossier stnt-togo/
export SUPABASE_ACCESS_TOKEN=ton-nouveau-PAT
SB=~/supabase-cli/supabase.exe

# Lier le projet
$SB link --project-ref puiamiqbomunmfzlqcro

# Poser la clé PayGate (jamais dans le dépôt Git)
$SB secrets set PAYGATE_AUTH_TOKEN=ton_auth_token

# Déployer les fonctions (le webhook SANS vérification de JWT)
$SB functions deploy paiement-init    --use-api
$SB functions deploy paiement-statut  --use-api
$SB functions deploy paiement-notify  --use-api --no-verify-jwt
$SB functions deploy adhesion-ancien  --use-api
```

> `adhesion-ancien` gère la mise à jour des anciens membres **sans paiement** (elle n'utilise pas PayGate).

> `--use-api` = déploiement sans Docker (Docker absent du poste), comme pour `bibliotheque`.
> `--no-verify-jwt` sur `paiement-notify` est **obligatoire** : PayGate appelle ce webhook sans token Supabase.

`SUPABASE_URL` et `SUPABASE_SERVICE_ROLE_KEY` sont injectés automatiquement par Supabase dans les fonctions, ne pas les poser à la main.

---

## Étape 4 — Montants officiels

Les montants sont définis dans [`js/paiement-config.js`](../js/paiement-config.js) (valeurs votées par le bureau) :

```js
window.STNT_TARIFS = {
  adhesion: 2000,             // frais d'adhésion
  cotisation: 12000,          // cotisation annuelle (1 000 FCFA/mois x 12)
  cotisation_mensuelle: 1000, // pour information / affichage
  dons_suggeres: [1000, 5000, 10000, 25000]
};
```

Les montants sont des **entiers en FCFA (XOF)**.

---

## Étape 5 — Tester

1. **Mode test** : avec les identifiants de test PayGate, aucun argent réel n'est débité (voir la doc PayGate).
2. Fais une adhésion de test sur le site → tu dois être redirigé vers la page PayGate → après paiement, retour sur `paiement-retour.html` avec **« Paiement confirmé »**.
3. Vérifie dans Supabase → Table `paiements` : ligne `statut = paye`, `canal` renseigné. Pour une adhésion, le `membre` passe à `statut_cotisation = a_jour`. Pour un don, une ligne apparaît dans `caisse_dons`.
4. **Passage en production** : utilise le `auth_token` **live** du compte validé (`secrets set`) ; aucun redéploiement n'est nécessaire.

---

## Validation des inscriptions par le SG

Toute inscription (nouvel adhérent **après paiement**, ou ancien membre **sans paiement**) est créée avec
`statut_validation = 'en_attente'`. Le membre voit le message « Inscription enregistrée avec succès, soumise à la validation du Secrétaire Général ».

En attendant un tableau de bord SG dédié, la validation se fait en **back-office** :
**Supabase → Table Editor → `membres`** → filtrer `statut_validation = en_attente` → passer à `validee` (ou `rejetee`) et renseigner `valide_le`.

- **Nouvel adhérent** : a payé les frais (Mixx By Yas / Flooz). `type_adhesion = nouveau`.
- **Ancien membre** : met à jour sa fiche, **sans payer**. `type_adhesion = ancien`. Upsert par email (mise à jour si déjà présent).

## Sécurité

- La clé **`PAYGATE_AUTH_TOKEN`** reste côté serveur (secret Supabase), **jamais** dans le dépôt Git ni dans le navigateur.
- Le webhook ne fait **jamais confiance** au contenu reçu : il revérifie chaque paiement via l'API `/api/v2/status` de PayGate avant de valider.
- Le webhook est **idempotent** (un paiement déjà traité n'est pas rejoué).
- Aucune donnée de paiement sensible ne touche le site : tout se passe sur la page hébergée PayGate.
