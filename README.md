# 📚 Bibliothèque universitaire

Application web de gestion de bibliothèque : consulter un catalogue de livres, suivre leur
disponibilité, enregistrer les emprunts et les retours, et ajouter de nouveaux ouvrages.

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES_modules-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Licence](https://img.shields.io/badge/licence-MIT-green?style=flat-square)

🔗 **Démo en ligne** : <!-- TODO : coller le lien GitHub Pages / Netlify ici -->
💻 **Stack** : React 19, Vite 8, JavaScript (ES modules), CSS

<!-- TODO : ajouter une capture d'écran
![Capture d'écran de l'application](docs/capture.png)
-->

## ✨ Fonctionnalités

- Afficher le nombre total de livres du catalogue
- Afficher le nombre de livres actuellement disponibles
- Distinguer visuellement les livres disponibles des livres empruntés
- Emprunter un livre et le remettre en rayon
- Ajouter un livre avec son titre et son auteur
- Interface responsive : ordinateur et mobile

## 🚀 Lancer le projet

Prérequis : Node.js et npm.

```bash
npm install
npm run dev
```

L'application est disponible par défaut sur http://localhost:5173

### Scripts disponibles

| Commande | Effet |
| --- | --- |
| `npm run dev` | Serveur de développement |
| `npm run build` | Build de production dans `dist/` |
| `npm run preview` | Prévisualisation du build |
| `npm run lint` | Vérification ESLint |

Vérification complète avant de pousser du code :

```bash
npm run lint
npm run build
```

## 🗂 Structure du projet

```
src/
├── components/
│   └── BookCard.jsx   # Carte présentant un livre
├── App.jsx            # Catalogue, formulaires et état de l'application
├── App.css            # Styles principaux
├── index.css          # Styles globaux
└── main.jsx           # Point d'entrée React
```

## 🧠 Choix techniques

- **État local avec `useState`** : le périmètre (un seul écran, catalogue en mémoire) ne justifie
  ni Redux ni Context. L'état reste centralisé dans `App.jsx` et descend en props.
- **Composant `BookCard` isolé** : la présentation d'un livre est séparée de la logique d'emprunt,
  ce qui rend la carte réutilisable et testable.
- **Vite** : démarrage instantané et build optimisé, sans configuration.
- **Pas de backend volontairement** : le projet porte sur l'interface et la gestion d'état.

## ⚠️ Limites connues

Les données initiales sont définies dans `src/App.jsx` et les modifications ne sont pas persistées :
elles sont perdues au rechargement de la page. Une évolution naturelle serait un `localStorage`
puis une API REST.

## 📄 Licence

MIT — voir [LICENSE](LICENSE).
