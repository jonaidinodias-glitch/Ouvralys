# Ouvralys — Assistant IA travaux & dépannage (`ouvralys`)

> *L'excellence artisanale, à toute heure.* — Fait par Saïd

Plateforme IA pour les urgences et travaux (plomberie, électricité, chauffage, serrurerie, vitrerie, rénovation) : **100 % gratuite pour les particuliers**, payante pour les artisans (clics, leads qualifiés, abonnement + enchères sur les urgences).

Site 100 % statique (HTML + Tailwind CSS via CDN + JavaScript), prêt pour **GitHub Pages**, installable comme une application (**PWA**) sur iPhone et Android.

---

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet : diagnostic IA, formulaire de rappel, Espace Pros, FAQ |
| `manifest.json` | Configuration de l'application installable |
| `sw.js` | Service worker : cache hors ligne et installation PWA |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icônes de l'application (obligatoires pour l'installation) |
| `mentions-legales.html`, `confidentialite.html` | Pages légales (compléter les champs surlignés en jaune : adresse, SIRET, e-mail, date) |
| `README.md` | Ce guide |

---

## Grille tarifaire pros (interne — NON affichée sur le site)

Le site n'affiche pas les prix pros : le pro demande ses tarifs via le formulaire (offre d'appel : **3 leads offerts**), puis vous le rappelez pour lui proposer un prix adapté à sa zone.

| Formule | Fourchette de négociation |
|---|---|
| Clic | 0,50 € – 3 € |
| Lead qualifié | 15 € – 80 € (dépannage ≈ 15–35 €, rénovation ≈ 40–80 €) |
| Abonnement + enchères urgences | 79 € – 399 €/mois |

---

## 1. Formspree (configuré)

Les deux formulaires du site envoient vers **https://formspree.io/f/mkjbnqky** (compte Formspree de Saïd). Les demandes arrivent par e-mail ; le sujet indique s'il s'agit d'un particulier ou d'un artisan. Plan gratuit : 50 envois par mois.

### Pour changer d'adresse plus tard

L'adresse `https://formspree.io` seule ne reçoit rien : chaque formulaire a besoin de **son identifiant**.

1. Créez un compte gratuit sur https://formspree.io
2. **New Form** → « Ouvralys — Demandes d'intervention ».
3. Copiez l'adresse fournie, du type `https://formspree.io/f/abcdwxyz`.
4. Créez un second formulaire « Ouvralys — Artisans partenaires ».
5. Dans `index.html`, remplacez les **2 occurrences** de `https://formspree.io/f/VOTRE_ID_FORMSPREE` :
   - formulaire `id="leadForm"` → « Demandes d'intervention »
   - formulaire `id="proForm"` → « Artisans partenaires »

Tant que l'identifiant n'est pas remplacé, le site affiche un avertissement au lieu d'envoyer.

Chaque demande contient le champ `diagnostic_ia` (métier, prestation, niveau d'urgence 1 à 5, danger détecté, fourchette de prix, localisation) : c'est ce qui justifie le prix du lead pour l'artisan.

> Astuce urgences : dans Formspree, activez les notifications e-mail instantanées et transférez-les vers le téléphone d'astreinte.

---

## 2. Mettre en ligne sur GitHub Pages

1. Sur https://github.com, cliquez sur **+** → **New repository**.
2. Nom : `ouvralys` · Visibilité : **Public** · **Create repository**.
3. Cliquez sur **uploading an existing file** et déposez **tous les fichiers** (y compris les 3 icônes PNG).
4. **Commit changes**.
5. **Settings** → **Pages** → Branch `main`, dossier `/ (root)` → **Save**.
6. Après 1 à 2 minutes : `https://VOTRE-PSEUDO.github.io/ouvralys/`

---

## 3. Installer l'application

- **Android (Chrome)** : bouton **📲 Installer** (ou menu ⋮ → « Installer l'application »).
- **iPhone (Safari obligatoire)** : **Partager** → **Sur l'écran d'accueil**. Une bulle d'aide s'affiche automatiquement.

---

## 4. Mettre à jour le site

1. Modifiez les fichiers sur GitHub (✏️ → **Commit changes**).
2. Dans `sw.js`, augmentez la version : `ouvralys-v1.0.0` → `ouvralys-v1.0.1`.

---

## 5. Personnaliser le diagnostic

Tout se trouve dans l'objet `KB` du script de `index.html` :

- `kw` : mots-clés qui identifient le métier ;
- `cases` : prestations avec fourchette de prix (`min` / `max`, ou `m2min` / `m2max` pour la rénovation) et durée ;
- `safety` : gestes de sécurité affichés au particulier.

Listes complémentaires : `URGENT_KW` (urgence), `DANGER_KW` (danger → niveau 5 et affichage du 112), `OFFHOURS_KW` (majoration nuit / week-end).

Les prix fournis sont **indicatifs (démonstration)** : ajustez-les à votre marché.

Numéros de sécurité affichés : 112 (urgences), 18 (pompiers), 15 (SAMU), 17 (police), Urgence Sécurité Gaz 0 800 47 33 33, dépannage Enedis 09 726 750 + n° de département.

---

## 6. Points à vérifier avant le lancement commercial

Ce ne sont pas des conseils juridiques : faites valider par un juriste ou un avocat.

- **Mentions légales et confidentialité** : pages fournies, à compléter (adresse, SIRET, e-mail, date). **CGV artisans** : à rédiger avant la première facturation.
- **RGPD** : consentement en place ; registre des traitements et durée de conservation à définir.
- **Transparence des plateformes** (Code de la consommation, art. L111-7) : signaler les positions payantes (enchères urgences). La mention « Sponsorisé » est déjà affichée.
- **Vérification des artisans** : SIRET, assurance décennale / RC pro avant activation (le site l'annonce, il faut donc le faire réellement).
- **Dépannage** : rappel au particulier qu'un devis écrit est obligatoire au-delà de 150 € TTC (déjà affiché dans la FAQ).

---

## 7. Évolutions possibles

- Vraie IA (API) via une fonction serverless, sans exposer de clé dans le code.
- Envoi de la photo du problème avec la demande.
- Dispatch automatique des urgences par SMS aux artisans abonnés de la zone (enchères).

---

Fait par Saïd
