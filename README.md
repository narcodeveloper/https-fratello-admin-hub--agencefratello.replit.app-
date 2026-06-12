# FormaHub Africa

> Plateforme SaaS multi-tenant de gestion de centres de formation professionnelle en Afrique.

FormaHub Africa est une solution moderne conçue pour aider les centres de formation à gérer efficacement leurs apprenants, formations, présences, paiements, attestations et activités administratives à partir d'une plateforme unique.

Le premier déploiement est destiné à l'agence Fratello (Lomé, Togo), mais l'application est conçue dès le départ pour être commercialisée auprès de plusieurs centres de formation à travers l'Afrique.

---

## 🚀 Fonctionnalités

### Gestion des formations

* Création et gestion des formations
* Gestion des sessions
* Gestion des formateurs
* Gestion des salles de formation
* Suivi des effectifs

### Gestion des apprenants

* Inscription des apprenants
* Gestion des dossiers
* Historique des formations suivies
* Suivi des performances

### Gestion des présences

* Pointage journalier
* Feuilles de présence numériques
* Taux de participation
* Historique des absences

### Gestion financière

* Enregistrement des paiements
* Gestion des échéances
* Génération de reçus
* Suivi des revenus

### Attestations et certificats

* Génération automatique de PDF
* Modèles personnalisables
* Numérotation automatique
* Vérification par QR Code (prévu)

### Administration

* Gestion des utilisateurs
* Gestion des rôles et permissions
* Paramétrage du centre
* Tableau de bord statistique

### Multi-Tenant

Chaque centre de formation dispose de :

* Ses propres utilisateurs
* Ses propres apprenants
* Ses propres formations
* Ses propres paiements
* Ses propres attestations
* Ses propres paramètres

Toutes les données sont isolées et sécurisées.

---

## 🏗 Architecture

L'application suit une architecture SaaS multi-tenant :

```text
FormaHub Africa
│
├── Centre A
│   ├── Utilisateurs
│   ├── Formations
│   ├── Apprenants
│   └── Paiements
│
├── Centre B
│   ├── Utilisateurs
│   ├── Formations
│   ├── Apprenants
│   └── Paiements
│
└── Centre C
    ├── Utilisateurs
    ├── Formations
    ├── Apprenants
    └── Paiements
```

---

## 🛠 Stack Technique

### Frontend

* Next.js 15
* React
* TypeScript
* Tailwind CSS
* shadcn/ui

### Backend

* Next.js Server Actions
* API Routes
* TypeScript

### Base de données

* PostgreSQL
* Prisma ORM

### Authentification

* Auth.js (NextAuth)

### Documents

* PDF Generation
* QR Code

### Déploiement

* Docker
* VPS Linux
* Vercel (optionnel)

---

## 📂 Structure du projet

```bash
src/
│
├── app/
├── components/
├── features/
│   ├── formations/
│   ├── apprenants/
│   ├── paiements/
│   ├── presences/
│   └── attestations/
│
├── lib/
├── prisma/
├── hooks/
├── services/
└── types/
```

---

## ⚙ Installation

### Cloner le projet

```bash
git clone https://github.com/votre-compte/formahub-africa.git
```

```bash
cd formahub-africa
```

### Installer les dépendances

```bash
npm install
```

### Configuration des variables d'environnement

Créer un fichier :

```bash
.env
```

Exemple :

```env
DATABASE_URL="postgresql://user:password@localhost:5432/formahub"

NEXTAUTH_SECRET="your-secret-key"

NEXTAUTH_URL="http://localhost:3000"
```

### Migration Prisma

```bash
npx prisma migrate dev
```

### Générer le client Prisma

```bash
npx prisma generate
```

### Lancer le serveur

```bash
npm run dev
```

Application disponible sur :

```text
http://localhost:3000
```

---

## 👥 Rôles utilisateurs

### Super Administrateur

* Gestion des centres
* Gestion des abonnements
* Gestion globale de la plateforme

### Administrateur du Centre

* Gestion des formations
* Gestion des apprenants
* Gestion des paiements
* Gestion des attestations

### Formateur

* Gestion des présences
* Suivi pédagogique

### Apprenant

* Consultation de son dossier
* Consultation des attestations
* Historique des paiements

---

## 🔒 Sécurité

* Authentification sécurisée
* Contrôle d'accès par rôles
* Isolation des données par tenant
* Validation côté serveur
* Protection CSRF
* Chiffrement des mots de passe

---

## 📈 Roadmap

### Version 1.0

* [x] Gestion des apprenants
* [x] Gestion des formations
* [x] Gestion des paiements
* [x] Gestion des présences
* [x] Attestations PDF

### Version 2.0

* [ ] QR Code de vérification
* [ ] Paiement Mobile Money
* [ ] Notifications SMS
* [ ] Notifications WhatsApp

### Version 3.0

* [ ] Assistant IA
* [ ] Analyse des performances
* [ ] Génération automatique de rapports
* [ ] Recommandations de formations

---

## 🌍 Vision

Devenir la référence africaine des logiciels de gestion de centres de formation professionnelle en proposant une solution moderne, accessible et adaptée aux réalités du continent.

---

## 🤝 Contribution

Les contributions sont les bienvenues.

1. Fork du projet
2. Création d'une branche

```bash
git checkout -b feature/ma-fonctionnalite
```

3. Commit

```bash
git commit -m "Ajout de ma fonctionnalité"
```

4. Push

```bash
git push origin feature/ma-fonctionnalite
```

5. Création d'une Pull Request

---

## 📄 Licence

Ce projet est distribué sous licence MIT.

---

**Développé avec ❤️ au Togo pour l'Afrique.** 🇹🇬🌍
