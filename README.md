# UGH Shop Webapp 🛒🎮

Bienvenue sur le dépôt officiel de **ugh-shop-webapp**, l'application web et plateforme marchande de l'écosystème **Ultimate Gaming Hub (UGH)**. 

Cette application permet aux utilisateurs de découvrir l'univers UGH, de comparer et d'acheter les différentes configurations physiques (Standard, Pro, Elite), et de gérer leur abonnement aux services de mobilité et d'accès distant.

---

## 🚀 Fonctionnalités Principales

- **Vitrine Hardware & Tiers :** Présentation comparative et achat des trois déclinaisons de box (Standard, Pro, Elite) selon leur puissance brute.
- **Espace Client & Abonnements :** Gestion des souscriptions pour l'accès aux services premium (Mobilité, Remote Play).
- **Interface Épurée & Performante :** Conçue pour être fluide, rapide et sans "bloatware", à l'image de l'écosystème *Nexus Core*.

---

## 🛠️ Stack Technique (À adapter selon tes choix)

- **Front-end :** [Ex: React.js / Next.js / Vue.js] avec TypeScript
- **Styling :** [Ex: Tailwind CSS / Styled Components]
- **Gestion d'état :** [Ex: Redux Toolkit / Zustand]
- **Intégration API :** REST / GraphQL (liaison avec les services Nexus Core et de facturation)

---

## 📦 Installation et Démarrage Local

### Prérequis

Assurez-vous d'avoir installé [Node.js](https://nodejs.org/) (version LTS recommandée) et un gestionnaire de paquets (`npm` ou `yarn`).

### 1. Cloner le projet

```bash
git clone [https://github.com/votre-compte/ugh-shop-webapp.git](https://github.com/votre-compte/ugh-shop-webapp.git)
cd ugh-shop-webapp

```
### 2. Installer les dépendances
```bash
npm install
# ou
yarn install

```
### 3. Configurer les variables d'environnement
Créez un fichier .env.local à la racine du projet et ajoutez-y les variables nécessaires (clés API de test, URL du backend, etc.) :
```env
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=votre_cle_stripe_test

```
### 4. Lancer le serveur de développement
```bash
npm run dev
# ou
yarn dev

```
Ouvrez http://localhost:3000 dans votre navigateur pour voir le résultat.
## 🗺️ Feuille de Route (Roadmap)
### Phase 1 : Essentiels & Catalogue (En cours)
 * [ ] Structure globale et navigation de l'application.
 * [ ] Page d'accueil et présentation des Box UGH (Standard, Pro, Elite).
 * [ ] Tunnel d'achat et intégration du système de paiement sécurisé.
### Phase 2 : Espace Client & Services (À venir)
 * [ ] Authentification sécurisée des utilisateurs.
 * [ ] Dashboard client (Suivi de commande, gestion du compte).
 * [ ] Module de souscription à l'abonnement de mobilité (Remote Play / Cloud Gaming local).
### Phase 3 : Optimisations & Évolutions futures
 * [ ] **Mises à jour intelligentes (Smart Updates) :** *[Basse priorité / Optionnel]* Hub de gestion des builds et des versions système à intégrer ultérieurement.
 * *Note : Les fonctionnalités de synchronisation des sauvegardes cloud (Cloud Save Sync) sont explicitement exclues du périmètre.*
## 🤝 Contribution
 1. Ouvrez une *Issue* pour discuter du changement que vous souhaitez apporter.
 2. Créez une branche pour votre fonctionnalité (git checkout -b feature/AmazingFeature).
 3. Commitez vos modifications (git commit -m 'Add some AmazingFeature').
 4. Poussez votre branche (git push origin feature/AmazingFeature).
 5. Ouvrez une *Pull Request*.
## 📄 Licence
Ce projet est la propriété exclusive de l'équipe **Ultimate Gaming Hub**. Tous droits réservés.
```

### 💡 Conseils pour personnaliser ce fichier :
- **Stack Technique :** Remplace les exemples par les technologies exactes que tu as choisies (par exemple Next.js si tu veux du SSR pour le SEO de la boutique, ou React simple).
- **Variables d'environnement :** Ajoute les vrais préfixes correspondant à ton framework (`VITE_`, `NEXT_PUBLIC_`, etc.).
- **Roadmap :** J'ai bien intégré le fait que les **Smart Updates** sont une option lointaine et que le **Cloud Save Sync** ne fait pas partie du projet, pour que ton document reflète fidèlement ta stratégie actuelle.

```
