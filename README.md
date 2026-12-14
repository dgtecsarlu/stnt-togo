# Site STNT — Syndicat des Travailleurs du Numérique du Togo

Plateforme web institutionnelle et syndicale du **STNT** : site vitrine **+ back-office réel**
(adhésions, paiements, vote des AG, AG en direct, bibliothèque et galerie).
Socle statique (HTML / CSS / JS, sans framework) **branché sur un backend Supabase**
(PostgreSQL + RLS + Edge Functions).

- **Site en ligne** : https://stnt-togo.org
- **Dépôt** : `dgtecsarlu/stnt-togo`
- **Document de référence** : [`CAHIER-DES-CHARGES.md`](CAHIER-DES-CHARGES.md) (architecture + feuille de route)

> ⚠️ Ce README décrit l'état **réel** de la plateforme. Le détail technique de chaque brique
> (paiements, vote, bibliothèque, visio) se trouve dans les fichiers dédiés listés plus bas.

---

## Pages du site

| Page | Rôle |
|------|------|
| `index.html` | Accueil : hero, mission, mot du SG, bureau national, adhésion, cartographie, donateurs, contact |
| `formations.html` | Académie syndicale du numérique (3 parcours) |
| `galerie.html` | Galerie des activités (photos / vidéos) |
| `bibliotheque.html` | Bibliothèque documentaire privée (accès par code) |
| `live.html` | Assemblée Générale **en direct** (Jitsi embarqué) |
| `vote.html` | Vote des résolutions d'AG (espace membre) |
| `vote-bureau.html` | Console de gestion des scrutins (bureau) |
| `paiement-retour.html` | Page de retour après paiement |
| `diffusion.html` | Diffusion en direct (flux HLS, grande échelle) |
| `mentions-legales.html` · `confidentialite.html` · `loi-2019-014.html` | Pages légales |
| `admin/` | Console d'administration Swagger (pilotage des Edge Functions) |

---

## Architecture

| Brique | Choix |
|--------|-------|
| Frontend | Site statique **HTML / CSS / JS** (sans build), thème sombre bleu |
| Backend / Base / Auth / Storage | **Supabase** (PostgreSQL + RLS) + **Edge Functions** (Deno / TypeScript) |
| Authentification membres | **Supabase Auth** (email + mot de passe) |
| Paiement | **PayGate Global** — mobile money (Mixx By Yas & Flooz) |
| AG en direct | **Jitsi** embarqué (`live.html`) ; diffusion HLS prévue pour la grande échelle |
| Vote des AG | Scrutins à bulletin secret, quorum et majorité (Edge Functions) |
| Cartographie | **Leaflet.js** (densité par région, anonymisée) |
| Bibliothèque | Bucket **privé** Supabase + lien signé temporaire (code d'accès) |
| Déploiement | **Netlify** (`netlify.toml`, déploiement continu sur `git push`) ; image **Docker/nginx** fournie pour l'auto-hébergement |

---

## Ce qui est connecté (backend réel)

- **Adhésion** : nouvel adhérent (avec paiement des frais) et ancien membre (mise à jour **sans repayer**).
- **Validation par le Secrétaire Général** : chaque inscription est `en_attente` jusqu'à validation.
- **Paiements** : adhésion, cotisation et dons via PayGate (journal complet en base, RLS verrouillée).
- **Vote des AG** : scrutins créés/ouverts/clos par le bureau, **bulletin secret**, une voix par membre.
- **AG en direct** : salle Jitsi embarquée dans le site.
- **Bibliothèque** privée (code d'accès) et **galerie** publique.

## Ce qui reste en maquette / à renseigner (front)

- **Bureau national & délégués régionaux** : noms en `[Nom à renseigner]` (`js/main.js`, `index.html`).
- **Réseaux sociaux** : liens en `href="#"` dans le pied de page de `index.html` (à remplacer par les vraies URLs).
- **Pages légales** : structure en place, champs `[À compléter]` à renseigner par le bureau
  (siège, récépissé, hébergeur, dates, autorité de protection des données).
- **Formulaire de contact** : non relié à une boîte mail.
- **Cartographie** : densités par région **anonymisées** (illustratives).

---

## Mise en service (à faire par le bureau)

1. **Paiements PayGate** — passer des clés *sandbox* aux clés *live*, redéployer les fonctions,
   et renseigner l'**URL de notification** dans le tableau de bord PayGate. Voir [`supabase/PAIEMENTS.md`](supabase/PAIEMENTS.md).
2. **Vote / AG** — provider Email actif + Edge Functions déployées + code bureau. Voir [`supabase/VOTE-AG.md`](supabase/VOTE-AG.md).
3. **AG en direct** — fixer la salle et la date dans `js/jitsi-config.js` avant chaque AG.
   Pour la grande échelle (500+), auto-héberger Jitsi + HLS. Voir [`INFRA-VISIO-AG.md`](INFRA-VISIO-AG.md).
4. **Liste électorale** — importer le fichier des membres (emails). Outil : [`scripts/export-membres.py`](scripts/export-membres.py).

---

## Configuration (fichiers front)

| Fichier | Contenu |
|---------|---------|
| `js/supabase-config.js` | URL + clé publique Supabase (la clé anon est **publique** ; sécurité assurée par RLS) |
| `js/paiement-config.js` | Montants officiels (adhésion, cotisation, dons suggérés) |
| `js/jitsi-config.js` | Serveur, salle, date de l'AG en direct |
| `js/diffusion-config.js` | URL du flux HLS (diffusion grande échelle) |

Personnalisation rapide : **noms du bureau** → `js/main.js` · **couleurs** → `:root` de `css/styles.css`
· **textes** → directement dans le HTML · **coordonnées** → section `#contact` et pied de page.

---

## Documentation technique

- [`CAHIER-DES-CHARGES.md`](CAHIER-DES-CHARGES.md) — architecture livrée (V1) + feuille de route (V2)
- [`INFRA-VISIO-AG.md`](INFRA-VISIO-AG.md) — infra visio souveraine (Jitsi auto-hébergé + HLS)
- [`supabase/README.md`](supabase/README.md) — base, schémas et Edge Functions
- [`supabase/PAIEMENTS.md`](supabase/PAIEMENTS.md) — mise en service des paiements
- [`supabase/VOTE-AG.md`](supabase/VOTE-AG.md) — déploiement du vote des AG
- [`supabase/BIBLIOTHEQUE-GALERIE.md`](supabase/BIBLIOTHEQUE-GALERIE.md) — bibliothèque et galerie

---

## Sécurité et conformité

- **Row Level Security (RLS)** sur toutes les tables sensibles ; accès via Edge Functions (clé service côté serveur).
- **Secrets serveur uniquement** (jeton PayGate, codes d'accès) : jamais dans le dépôt ni le navigateur.
- **Secret du vote** garanti par la séparation émargement / bulletin.
- **HTTPS** partout.
- **Loi n° 2019-014** : consentement explicite, cartographie anonymisée, validation humaine (SG) des inscriptions.

---

Webmaster : **Ing. BODJONA Bataka Pignanti** · Développeur FullStack · Master Télécom & Master IASIG · webmaster@stnt-togo.org
