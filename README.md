# Ça part en sauce 🍟

Jeu de cartes de mauvais goût à jouer en ligne entre amis, de 3 à 12 joueurs. Pour adultes.

Tout tient dans `index.html` : pas de serveur, pas de compte, pas d'installation.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt **public** sur GitHub, par exemple `ca-part-en-sauce`.
2. **Add file > Upload files** : envoie `index.html` et `README.md`, puis **Commit changes**.
3. **Settings > Pages** : source **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après une ou deux minutes, le jeu est sur `https://TON-PSEUDO.github.io/ca-part-en-sauce/`.

## Jouer

1. Un joueur choisit **Ouvrir une salle privée** et obtient un code de 5 lettres tiré au hasard.
2. Il partage le lien ou le code.
3. À partir de 3 joueurs, il lance la partie.

Pas assez de monde ? L'hôte peut toucher **Ajouter un bot** dans la salle. Un bot se retire depuis **Menu > Sortir**.

**L'hôte doit garder le jeu affiché** : c'est son appareil qui fait tourner la partie. S'il recharge la page, la partie reprend où elle en était.

## Ajouter des cartes

- **Pour une soirée** : champ « Vos cartes maison » dans la salle, une carte par ligne. Avec `____` c'est une question, sans c'est une réponse.
- **Pour de bon** : dans `index.html`, cherche `LES CARTES`.

`{joueur}` est remplacé par le pseudo d'un joueur au hasard.

## Comment ça marche

Les appareils échangent par deux relais MQTT publics et gratuits (EMQX et HiveMQ), sans garantie de service. Chaque message passe par les deux : un seul suffit. Les messages sont chiffrés avec une clé tirée du code de la salle, ce qui suffit pour un jeu mais pas pour des données sensibles.

Pour utiliser ton propre relais (Mosquitto sur un NAS, par exemple), ajoute `?relais=wss://ton-serveur/mqtt` à l'adresse. Le lien d'invitation le conserve. L'adresse doit être en `wss://`.

Polices : Shrikhand et Bricolage Grotesque, licence OFL.
