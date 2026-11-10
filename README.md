# optiquali.fr : nouveau site

Ce dossier contient **tout le nouveau optiquali.fr** :

- **l'actualité de l'optique**, publiée par le robot (environ 6 articles par jour) dans 7 rubriques inspirées de la presse professionnelle : Profession, Marché & enseignes, Verres & lentilles, Lunettes & montures, Santé & innovations, Audition, Événements ;
- **les 27 pages de l'ancien site WordPress**, reprises **mot pour mot**, **à la même adresse**, dans le nouveau design (dossier `content/guides/`) ;
- les pages exigées par AdSense : Qui sommes-nous, Charte éditoriale, Contact, Mentions légales, Confidentialité et cookies, Conditions d'utilisation (`content/pages/`) ;
- ton fichier `ads.txt` et ton compte AdSense (le même que libelille.fr).

Les textes WordPress d'origine sont aussi archivés dans `archives-wordpress/` (non publiés).
Le dossier `brouillons/` contient des versions réécrites et mises à jour de 5 guides (règles 2026), non publiées.

## Adresses (URL)

- **Anciennes pages** : adresse inchangée (`/acouphene.php`, `/type-monture-lunettes-vue`…), servies directement, sans redirection.
- **Articles d'actualité** : `/actualite/mots-importants-du-titre` (70 caractères max, sans date, sans mots vides, sans barre finale).
- **Pages du site** : `/actualite`, `/le-fil`, `/conseils`, `/conseils/vue-au-quotidien`, `/rubrique/profession`, `/a-propos`…
- Une adresse avec `/` final ou `.html` redirige (301) vers sa version propre : jamais de page en double.

## France d'abord, international en complément

La rubrique **International** (Vision Monday, presse britannique et américaine via Bing) ne publie **que si l'actualité
française n'a pas suffi** à remplir le créneau, avec 2 articles par jour au maximum. Les articles sont écrits en français,
et un sujet déjà traité en français n'est jamais repris depuis une source étrangère.

## Newsletter « La semaine de l'optique »

- Formulaire d'inscription sur le site (Brevo, liste n° 3, double confirmation par e-mail).
- Envoi automatique **chaque lundi à 7 h** (GitHub → Actions → **Newsletter**), avec les meilleurs articles des 7 derniers jours.
- Essai : Actions → Newsletter → Run workflow → mode `test` + ton adresse.
- Secret nécessaire : `BREVO_API_KEY` (clé à droits limités : e-mails transactionnels, campagnes, lecture des contacts).

## Réglages

Tout se règle dans `config.yaml` : nombre d'articles par jour, horaires, rubriques, sources.

## Mise en ligne

1. **Sauvegarde** : copie du dossier du site par FTP (déjà faite le 10/11/2026).
2. **GitHub** → Settings → Secrets and variables → Actions :

| Nom | Valeur |
|---|---|
| `GROQ_API_KEY`, `GEMINI_API_KEY` | les mêmes clés que pour libelille |
| `PIXABAY_API_KEY` | facultatif : sans elle, les photos viennent de Wikimedia Commons |
| `FTP_SERVER`, `FTP_USER`, `FTP_PASSWORD` | ceux de l'hébergement OVH d'optiquali |
| `FTP_DOSSIER` | le dossier du site sur le FTP, suivi de `/` (obligatoire : sans lui, rien n'est envoyé) |

3. **Premier envoi** : Actions → Publication automatique → Run workflow, avec **`0`** (site seulement, sans article).
4. Puis **`3`** pour publier les premiers articles. Ensuite, le robot tourne seul chaque heure de 6 h à 20 h.

## Après la mise en ligne

- **Google Search Console** → Sitemaps : `https://www.optiquali.fr/sitemap.xml` et `https://www.optiquali.fr/news-sitemap.xml`.
- **AdSense** → Confidentialité et messages : activer le message de consentement européen (RGPD).
- Redemander la validation AdSense après 3 à 4 semaines de publication régulière.

## Ancien WordPress

Les fichiers de WordPress restent sur l'hébergement mais ne sont plus utilisés. Le `.htaccess` ferme l'accès à l'administration (`wp-admin`, `wp-login.php`, `xmlrpc.php`). Les images de `wp-content/uploads` utilisées par les anciennes pages sont aussi copiées dans le projet.
**Ne supprime pas la base de données chez OVH** : elle contient aussi d'autres sites.
