# Dakar Découverte

Interface statique de l'application **Dakar Découverte** réalisée avec **HTML5** et **Tailwind CSS**, permettant de découvrir des lieux culturels, naturels, de loisirs et de restauration dans la région de Dakar.

## Lancer l'application

1. **Se placer dans le dossier du projet** :
   Ouvrez le dossier racine `dakar_decouverte`.

2. **Installer les dépendances** :
   ```bash
   npm install
   ```

3. **Compiler le CSS avec Tailwind CLI** :
   ```bash
   npx @tailwindcss/cli -i ./input.css -o ./output.css --watch
   ```

4. **Ouvrir l'application dans le navigateur** :
   Ouvrez `index.html` (puis naviguez vers `lieux.html`, `detail.html` ou `proposer.html`) dans votre navigateur web.

---

## Captures d'écran des pages réalisées

### Page d'accueil (`index.html`)
Présentation de l'application, accès vers la liste des lieux et le formulaire de proposition, et mise en avant de lieux.

![Capture de la page d'accueil](captures/accueil1.png)
![Capture de la page d'accueil](captures/accueil2.png)
![Capture de la page d'accueil](captures/accueil3.png)

### Page liste des lieux (`lieux.html`)
Affichage des lieux sous forme de cartes avec accès à la fiche détaillée.

![Capture de la page liste des lieux](captures/lieux1.png)
![Capture de la page liste des lieux](captures/lieux2.png)
![Capture de la page liste des lieux](captures/lieux3.png)

### Page des details d'un lieu (`detail.html`)
Fiche détaillée d’un lieu, chaque lieu possède une fiche accessible depuis la liste.

![Capture de la page des details](captures/detail1.png)
![Capture de la page des details](captures/detail2.png)

### Page de proposer un lieu (`proposer.html`)
Formulaire responsive permettant aux utilisateurs de proposer un nouveau lieu à Dakar.

![Capture de la page de proposition d'un lieu](captures/proposer.png)
![Capture de la page de proposition d'un lieu](captures/proposer2.png)