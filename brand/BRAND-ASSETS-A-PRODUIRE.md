# Assets de marque AnimGest a produire - documentation (animgest-docs)

Sentinelle : NSE-PUB_CC13_IDENT-DOCS-HEAD_20261227 (TR D2)

Etat : les assets PRODUIT AnimGest (favicon carre + banniere OG) N'EXISTENT PAS encore
(ni au depot, ni dans C:\No-Sages-Editor-Docs\Logo qui ne tient que l'editeur NSE + _ludo).
Tant qu'ils ne sont pas deposes ici, les blocs ci-dessous restent NON cables (0 lien mort).

## Assets produit AnimGest attendus (a deposer dans /brand/)

| Fichier                | Format      | Taille      | Usage                          |
|------------------------|-------------|-------------|--------------------------------|
| animgest-icon.svg      | SVG carre   | vectoriel   | favicon principal              |
| favicon-16.png         | PNG         | 16x16       | favicon navigateur             |
| favicon-32.png         | PNG         | 32x32       | favicon navigateur             |
| favicon-48.png         | PNG         | 48x48       | favicon navigateur             |
| favicon-180.png        | PNG         | 180x180     | apple-touch-icon               |
| favicon-512.png        | PNG         | 512x512     | PWA / grandes tailles          |
| og-animgest.png        | PNG         | 1200x630    | image Open Graph / Twitter     |

Variante cyan #06B6D4 (identite produit). NE PAS detourner le favicon/banniere EDITEUR NSE.

## Bloc favicon a cabler dans le <head> (une fois les PNG deposes)

    <link rel="icon" type="image/svg+xml" href="/brand/animgest-icon.svg">
    <link rel="icon" type="image/png" sizes="32x32" href="/brand/favicon-32.png">
    <link rel="icon" type="image/png" sizes="16x16" href="/brand/favicon-16.png">
    <link rel="apple-touch-icon" sizes="180x180" href="/brand/favicon-180.png">

## Bloc OG / Twitter image a cabler (domaine docs confirme : animgest-docs.no-sages-editor.com)

Les pages aide ont deja og:title / og:url / twitter:* mais PAS og:image. A ajouter :

    <meta property="og:image" content="https://animgest-docs.no-sages-editor.com/brand/og-animgest.png">
    <meta name="twitter:image" content="https://animgest-docs.no-sages-editor.com/brand/og-animgest.png">

## Deux points de cablage (dont un HORS ZONE R4)

1. Pages racine hand-authored (en zone) : cabler favicon + og:image directement, une fois les assets la.
2. Pages aide (190, generees) : la tete vient du TEMPLATE du generateur
   = C:\AnimGest_Logiciel\scripts\generate-aide.mjs (depot PRODUIT, HORS zone R4 de CC-13).
   -> le cablage favicon/OG du template + "npm run aide:generate" sont a faire cote produit/fondateur.

Chemins root-absolus /brand/ (resolvent a toute profondeur).
