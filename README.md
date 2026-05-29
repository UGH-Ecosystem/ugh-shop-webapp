# UGH Portal & Store Webapp 🎮🛒
Bienvenue sur le dépôt de **ugh-shop-webapp**, l'application web officielle et le portail d'entrée de l'écosystème **Ultimate Gaming Hub (UGH)**.
Cette plateforme fusionne en une seule interface moderne le **site vitrine de la marque** (vente des Box de salon Standard, Pro, Elite) et le **Store Unifié** (un agrégateur de catalogues de jeux PC sans bloatware).
## 💡 Le Concept : Une seule plateforme, deux piliers
Pour éviter de multiplier les sites et les comptes, l'application regroupe :
 1. **La Vitrine Hardware :** Présentation physique, comparaison technique et commande des consoles de salon UGH propulsées par l'OS *Nexus Core*.
 2. **L'Agrégateur de Jeux (The Unified Store) :** Un moteur de recherche unique qui interroge simultanément **Steam, Epic Games, GOG et Humble Bundle** pour comparer les prix, centraliser les fiches de jeux et rediriger l'utilisateur vers la meilleure offre.
## 🎨 Parcours Utilisateur & Écrans de l'Interface (UI/UX)
L'interface est conçue selon une philosophie de légèreté absolue : design sombre ("dark mode" par défaut), contrastes marqués pour une lisibilité optimale sur TV ou mobile, et transitions fluides.
### 1. L'Écran d'Accueil (Le Portail)
Cet écran sert de carrefour d'orientation dès l'arrivée sur le site.
 * **Le Hero Banner :** Une mise en avant visuelle de la philosophie UGH ("Le jeu PC, la simplicité de la console") avec un appel à l'action principal : *Entrer dans le Store*.
 * **La Section "Hardware Quick View" :** Une présentation rapide en trois colonnes des configurations de Box (Standard, Pro, Elite) avec leurs performances estimées (ex: "Jeu en 1080p fluide", "4K Ready", etc.).
 * **La Barre de Recherche Globale :** Directement accessible en haut de l'écran, elle permet d'effectuer une recherche de jeu sans même avoir à entrer manuellement dans l'onglet "Store".
### 2. Le Store Unifié (Moteur de Recherche & Résultats)
Cet écran est le cœur applicatif de la plateforme.
 * **Le volet des filtres (à gauche) :** Permet de filtrer par prix, par genre, mais surtout de cocher/décocher les plateformes sources (ex: chercher uniquement sur Steam et Epic Games).
 * **La grille de résultats (au centre) :** Les jeux s'affichent sous forme de cartes épurées. Chaque carte comporte :
   * L'illustration officielle du jeu.
   * Une ligne comparative affichant les logos des stores partenaires avec leur prix respectif à côté (ex: [Steam: 19.99€] | [Epic: 14.99€ (Solde)]).
   * Un badge de couleur mettant en valeur la **Meilleure Offre Actuelle**.
### 3. La Fiche Produit Unifiée (Détail du Jeu)
Lorsqu'un utilisateur clique sur un jeu dans la grille, il accède à une page de synthèse qui rassemble les données de tous les stores.
 * **Section Médias :** Capture d'écran, bande-annonce et description générale récupérées dynamiquement.
 * **Le Tableau Comparatif :** Un tableau clair classant les plateformes de la moins chère à la plus chère avec des boutons d'action directe : *Acheter sur [Nom du Store]*.
 * **Configuration Requise :** Un encadré technique indiquant les composants minimums et recommandés, avec un indicateur visuel dynamique indiquant si le jeu tourne sur la **Box Standard**, la **Box Pro** ou s'il nécessite la **Box Elite**.
### 4. Le Comparateur de Consoles (Achat Hardware)
Un écran dédié à l'acquisition du matériel physique.
 * **Le Tableau des Spécifications :** Comparaison technique transparente (Processeur, Carte graphique, Stockage NVMe, Capacités de streaming local).
 * **Le Configurateur de Panier :** Permet de choisir sa Box, de lui associer des accessoires (manettes, câbles) et de cocher l'option *Abonnement de Mobilité* (Remote Play longue distance).
### 5. L'Espace Client (Dashboard)
Une fois connecté, l'utilisateur gère l'ensemble de son écosystème depuis cet écran.
 * **Suivi matériel :** Statut de livraison de sa Box UGH et historique des factures.
 * **Comptes Liés :** Un panneau de configuration pour lier ses comptes Steam, Epic ou GOG afin d'importer ses listes de souhaits (Wishlists) directement dans le Store UGH.
 * **Abonnements :** Activation, suspension ou modification de son abonnement aux services de cloud local.
## 🛠️ Stack Technique

| Technologie | Rôle |
| :--- | :--- |
| **Next.js (React)** | Framework principal pour le rendu hybride (SSR pour le SEO de la vitrine, CSR pour la recherche interactive) |
| **Tailwind CSS** | Gestion du design responsive, moderne et adapté au mode TV / Big Picture |
| **TypeScript** | Typage strict pour fiabiliser la manipulation des données d'API tiers (Steam, Epic, etc.) |
| **Redis / PostgreSQL** | Mise en cache des résultats de recherche pour contourner les limites de requêtes des API externes |

## 📦 Installation et Lancement local
### Prérequis
 * Node.js (version 18 ou supérieure)
 * Votre gestionnaire de paquets favori (npm, yarn ou pnpm)
### 1. Cloner le dépôt
```bash
git clone [https://github.com/votre-compte/ugh-shop-webapp.git](https://github.com/votre-compte/ugh-shop-webapp.git)
cd ugh-shop-webapp
```
### 2. Installer les dépendances
```bash
npm install
```
### 3. Configuration des variables d'environnement
Créez un fichier .env.local à la racine du projet et complétez les valeurs :
```env
# URL du Backend Nexus Core
NEXT_PUBLIC_API_URL=http://localhost:5000
# Clés d'APIs des stores tiers (Exemples)
STEAM_API_KEY=votre_cle_steam
EPIC_CLIENT_ID=votre_client_epic
```
### 4. Lancer le serveur de développement
```bash
npm run dev
```
Rendez-vous sur http://localhost:3000 depuis votre navigateur.
## 🗺️ Feuille de Route (Roadmap)
 * [x] Maquettage des écrans clés (Accueil, Grille du Store, Comparateur Hardware).
 * [ ] **Phase 1 :** Développement de l'interface d'agrégation de prix (Steam & Epic) et de la recherche globale.
 * [ ] **Phase 2 :** Intégration du panier d'achat et de la passerelle de paiement Stripe pour les Box physiques.
 * [ ] **Phase 3 :** Liaison d'API pour la synchronisation des Wishlists d'un utilisateur.
 * [ ] **Optionnel (Basse priorité) :** *Smart Updates* (Module de notifications concernant les mises à jour majeures du système ou des pilotes).
 * *Note : Les fonctionnalités liées à la synchronisation des sauvegardes de jeux (Cloud Save Sync) sont exclues du périmètre.*
## 🔒 Sécurité et Confidentialité
Pour protéger notre code et garantir la sécurité des utilisateurs :
 * Toutes les requêtes vers les APIs de Steam, GOG ou d'Epic passent par notre serveur intermédiaire. **Aucune clé API n'est exposée côté client.**
 * Le code source est minifié et offusqué lors des builds de production.
