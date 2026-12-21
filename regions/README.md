# Régions

Catalogue des `RegionConfig` (schemaVersion 1) : une région = devise, wrappers d épargne locaux, grilles de frais de banques/brokers, catalogues ETF référencés et statut (`beta` / `stable`).

- Une région absente de ce dossier tombe dans la région générique « Autre » (`XX`) côté app.
- Passage en `stable` : >= 3 grilles de frais, >= 5 ETF avec pédagogie remplie, textes relus dans les 4 langues, fiscalité locale documentée avec prudence.
- Production : 15 régions couvrent les langues de la fiche Play (FR, US, JP, KR, GB, NL, IT, PT, BR, SE, DK, NO, DE, ES + région générique « Autre »), toutes en statut stable.
- Tous les tarifs sont indicatifs : vérifier la grille officielle de chaque établissement avant diffusion.
