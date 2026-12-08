RIAMO CLEAN - SITE (riamoclean.pages.dev)

1) METTRE EN LIGNE (Cloudflare Pages)
   Cloudflare > Workers & Pages > ton projet riamoclean > Créer un déploiement > Importer des fichiers
   Envoie ce zip (ou le dossier décompressé). Le site est mis à jour en 1 minute.

2) À REMPLACER AVANT DE PUBLIER
   - Amazon : dans index.html, remplace REMPLACER-21 par ton identifiant Amazon Partenaires (ex: riamo-21).
     Garde la phrase "En tant que Partenaire Amazon..." (obligatoire).
   - Bot : le lien Telegram est https://t.me/RiamoMontageBot. Mets le lien du bot public si tu en crées un.
   - RIAMOBOT : le lien https://t.me/Riamotiktokbot est déjà réglé.
   - Si tu rends le bot public, retire la phrase "phase de test" dans index.html.

3) AUTRES AFFILIATIONS
   Dans index.html, repère le commentaire "AUTRES PARTENAIRES", copie une carte et mets ton lien
   (garde rel="sponsored nofollow noopener").

4) GOOGLE ADSENSE (optionnel, plus tard)
   - Il faut du contenu et les pages Confidentialité/À propos (déjà là), puis la validation de Google.
   - En Europe, il faut un bandeau de consentement cookies certifié (CMP) avant d'afficher des pubs.
   - Le fichier _headers bloque les scripts externes : il faudra l'assouplir pour AdSense.

5) GOOGLE SEARCH CONSOLE (indexation)
   - Ajoute la propriété https://riamoclean.pages.dev (c'est un NOUVEAU site, séparé de riamo.netlify.app).
   - Sitemaps > ajoute sitemap.xml
   - Inspection de l'URL > Demander une indexation pour la page d'accueil.
   - Compte quelques jours à quelques semaines.

6) DIAGNOSTIC RAPIDE (à vérifier après mise en ligne)
   - https://riamoclean.pages.dev/sitemap.xml et /robots.txt s'ouvrent bien
   - Test mobile : search.google.com/test/mobile-friendly
   - Vitesse : pagespeed.web.dev
   - En-têtes de sécurité : securityheaders.com
   - Pas d'erreur dans Search Console > Indexation des pages

7) À PERSONNALISER
   - LOGOS : remplace logo-riamoclean.png et logo-riamobot.png par tes vrais logos (carrés, 512x512), même nom de fichier.
   - Page À propos : ajoute ton histoire en 2-3 phrases.
   - Image de partage (og:image) : ajoute un PNG 1200x630 et la ligne meta correspondante.
