# Règles de rédaction – « 15 minutes »

- Chaque article de `articles.json` a : slug, title, category, date, summary, body (liste de paragraphes), sources [{name,url?}], **author**, **motif**.
- **author** : alterner « Jean-François Rossel » et « Mauricio Montero ».
- **motif** (illustration dessinée dans `illus.py`) : crowd (manifestation), tram, chart (chiffres/économie), parliament (politique/institutions), car, halloween, press (médias), communes, museum (culture/expos), village (vie locale/commune), mountain (montagne/sports d'hiver), velo (vélo, vélostation), festival (festivals, concerts, scène), river (rivières, crues, renaturation), sante (santé, soins, primes), neige (déneigement, routes en hiver), step (épuration des eaux, déchets). Ajouter un motif dans `illus.py` si aucun ne convient.
- Textes entièrement réécrits, jamais copiés ; faits vérifiables uniquement, aucun détail inventé ; sources citées.
- Diego peut coller des « dossiers de presse » (préparés avec un autre outil) : s'en servir comme matière première, rédiger l'article de A à Z, ne reprendre que les faits confirmés.
- Build : `python3 build.py && touch docs/.nojekyll`, puis commit, `git pull --rebase`, push sur main.
- **Photos** : déposer le fichier dans `photos/` (à la racine du dépôt, pas dans docs/), puis ajouter à l'article `"image": "nom.jpg"` et `"image_credit": "Illustration générée par IA"` (ou « Photo : Prénom Nom »). Sans champ `image`, l'illustration dessinée (`motif`) est utilisée.

## Style (décision de Diego)
- Articles percutants, vivants, qui donnent envie de lire : titres forts, accroche dès la première phrase, rythme, verbes d'action.
- Les faits restent exacts : jamais de chiffre, citation, événement ou détail inventé ou exagéré. Le style peut être dramatique, pas les faits.
- Si Diego colle un dossier de presse, s'en servir comme matière première (ne pas exiger un format particulier).

## Qualité (plan AdSense, 23 nov. 2026)
- Google a refusé le site pour « contenu à faible valeur informative » : qualité avant quantité.
- 1 article par passage (2 maximum si vraiment importants), **500 à 800 mots**, au moins **3 sources** dont une primaire.
- Structure : faits essentiels, contexte/historique, chiffres expliqués, « ce que ça change » pour les habitants, prochaines étapes, positions des acteurs.
- **Signatures : toujours alterner « Jean-François Rossel » et « Mauricio Montero »** (décision de Diego). Jamais « Diego Carvalho », pas de « La rédaction ».
- Champ `hidden: true` : article masqué (noindex, hors accueil/sitemap/« À lire aussi », sans pub). Appliqué aux anciens articles de moins de 250 mots (sauf reportages originaux). Ne pas toucher.
- Pubs : Adsterra retiré ; seule la pub maison La Forêt reste (AD_CUSTOM["inline"]). Pages ajoutées : charte éditoriale, à-propos réécrit.
