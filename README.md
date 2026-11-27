# Suivi des dépôts catalogues fournisseurs (WYZ)

Page unique (`index.html`) pour suivre le dépôt des fichiers fournisseurs des marques « Sent by WYZ ».
L'état (dates de dépôt, auteur) est stocké dans `state.json`, mis à jour directement par la page via l'API GitHub.

## Mise en route

1. **Créer le dépôt** GitHub en privé, puis y ajouter `index.html`, `state.json` et ce README (branche `main`).
2. **Créer un token** : GitHub › Settings › Developer settings › Personal access tokens › *Fine-grained tokens*.
   - Repository access : *Only select repositories* → ce dépôt uniquement.
   - Permissions › Repository › **Contents : Read and write**.
   - Un token par personne (Fabien, le responsable catalogue WYZ). Pour le responsable WYZ, l'ajouter comme collaborateur du dépôt.
3. **Ouvrir la page** (voir « Hébergement »), cliquer sur **⚙ Paramètres** et renseigner :
   - votre nom, `propriétaire/dépôt`, `state.json`, `main`, le token.
4. Le voyant en haut à droite passe au vert : « Synchronisé GitHub ».

## Hébergement

- **GitHub Pages** : Settings › Pages › Deploy from branch `main` / root.
  Attention : sur un dépôt privé, Pages demande un plan payant (Pro/Team) et le site reste accessible à toute personne ayant l'URL (sauf Enterprise Cloud). Les données ne sont que des noms de marques et des dates ; le token n'est jamais dans la page.
- **Alternative** : partager simplement `index.html` (Drive, intranet) ; la synchronisation passe par `state.json` dans le dépôt privé.

## Fonctionnement

- Seuils d'alerte : orange à 30 jours, rouge à 60 jours sans dépôt (modifiables dans les paramètres).
- Deux personnes qui cliquent en même temps : la page recharge `state.json` et rejoue la modification.
- Sauvegarde : *Paramètres › Exporter JSON*. Export CSV disponible dans la page.
- Liste des marques : tirée de `Required_brand_list.xlsx` (décision « Sent by WYZ… », hors Radar « Remove », Davanti dédoublonné). Pour la mettre à jour, modifier la constante `BRANDS` en haut du script de `index.html`.

## Évolution prévue

Dépôt du fichier lui-même : impossible en SFTP direct depuis un navigateur ; passer par un relais (fonction serverless) ou des URL signées S3 (comme la maquette `input/`).
