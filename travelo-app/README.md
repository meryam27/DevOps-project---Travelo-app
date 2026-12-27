# Travelo - Application de réservation de vols

Travelo est une application web complète de recherche et de réservation de vols. Elle permet à un utilisateur de choisir un trajet aller simple ou aller-retour, de renseigner les informations du passager, de consulter les vols disponibles, de sélectionner une place et d'obtenir une confirmation avec un billet visuel.

Le projet est organisé en trois couches principales :

1. une interface React pour l'expérience utilisateur ;
2. une API REST Spring Boot pour les règles métier et les opérations de réservation ;
3. une base de données MySQL persistée via Spring Data JPA/Hibernate.

Le dépôt contient actuellement uniquement le frontend, le backend et les configurations Nginx. Aucun fichier Docker Compose ni Dockerfile n'est présent dans l'arborescence actuelle.

## Fonctionnalités

- Recherche d'un vol aller simple.
- Recherche d'un itinéraire aller-retour.
- Recherche par ville ou aéroport de départ.
- Recherche par ville ou aéroport d'arrivée.
- Sélection d'une date de départ et, pour les trajets aller-retour, d'une date de retour.
- Saisie des informations du passager : prénom, nom, genre, âge, nationalité et passeport.
- Affichage des vols avec compagnie, horaires, aéroport, durée calculée et prix.
- Affichage de la grille de places disponible pour un vol.
- Détection des places déjà occupées.
- Réservation d'un siège côté contrôleur : vérification puis changement de statut.
- Enregistrement du passager, du vol et de la réservation en base.
- Affichage d'une page de confirmation et d'un billet contenant les informations du voyage.
- Interface responsive développée avec React et CSS.

## Architecture globale

```text
Navigateur
   |
   | HTTP
   v
Nginx / React (port 3000)
   |
   | Requêtes REST
   v
Spring Boot API (port 8080)
   |
   | JDBC/JPA
   v
MySQL (port 3306)
```

### Frontend

Le frontend est une application React 18 créée autour de Create React App.

- Point d'entrée : `travelo_frontend/src/index.js`
- Routage : `travelo_frontend/src/App.jsx`
- Pages :
  - `/` : formulaire de recherche et informations du passager ;
  - `/Flights` : résultats de vols, sélection de place et confirmation.
- Communication HTTP : API `fetch` native.
- Navigation et transfert d'état : React Router.
- Présentation : CSS et ressources graphiques locales dans `src/assets`.
- Serveur web de production : Nginx sur le port 3000.

L'application transmet les données de recherche via une requête vers l'API, puis stocke temporairement les vols trouvés dans l'état de navigation de React. La page des vols reçoit ainsi les résultats aller-retour ou aller simple et les informations du passager.

### Backend

Le backend est une API REST Spring Boot 3.4 construite avec Maven et Java 23.

L'organisation suit une architecture en couches :

```text
controller -> service -> repository -> database
      \-> model / entity
```

- `controller` : expose les endpoints HTTP et construit les réponses.
- `service` : encapsule la logique de recherche des vols.
- `repository` : réalise les accès aux données via Spring Data JPA.
- `model` : représente les entités persistées.
- `dto` : transporte les données nécessaires à la réservation.
- `config` : configure notamment les règles CORS.

### Base de données

Spring Data JPA/Hibernate génère ou met à jour le schéma MySQL selon `spring.jpa.hibernate.ddl-auto=update`.

Entités principales :

| Entité | Table | Responsabilité |
|---|---|---|
| `Flight` | `flight` | Informations sur les vols |
| `Seat` | `seats` | État des places d'un vol |
| `Passenger` | `passenger` | Informations du passager |
| `Reservation` | `reservation` | Association entre un passager, un vol et une place |

Relations principales :

- `Seat` possède une relation `OneToOne` avec `Flight`.
- `Reservation` possède une relation `ManyToOne` avec `Passenger`.
- `Reservation` possède une relation `ManyToOne` avec `Flight`.

La grille de places contient les colonnes `a1` à `d9`, soit 36 places représentées séparément sous forme de chaînes indiquant leur état (`empty` ou `taken`).

## Structure détaillée du projet

```text
travelo-app/
├── README.md
├── .env                         # Variables MySQL utilisées comme configuration locale
├── package.json                 # Dépendance React Router au niveau du dossier racine
├── package-lock.json            # Verrouillage npm du paquetage racine
├── nginx.conf                   # Proxy Nginx séparant frontend et backend
├── HalfMap2.png                 # Ressource graphique à la racine
├── travelo_frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/              # Images, polices et illustrations
│   │   ├── components/
│   │   │   ├── Flight.jsx       # Carte d'un vol
│   │   │   ├── FlightList.jsx   # Liste des vols
│   │   │   ├── Seats.jsx        # Grille des places
│   │   │   ├── Seat.jsx         # Place individuelle
│   │   │   ├── PassengerINFO.jsx# Formulaire du passager
│   │   │   ├── Ticket.jsx       # Billet de confirmation
│   │   │   └── Navbar/Footer/Dates
│   │   ├── pages/
│   │   │   ├── BookingPage.jsx  # Recherche et saisie du passager
│   │   │   └── Flights.jsx      # Résultats et réservation
│   │   ├── App.jsx              # Routes principales
│   │   └── index.js             # Bootstrap React
│   ├── package.json
│   └── nginx.conf               # Nginx servant le build React
└── travelo_backend/
    ├── pom.xml
    ├── mvnw / mvnw.cmd
    └── src/
        ├── main/
        │   ├── java/
        │   │   ├── controller/  # Endpoints REST
        │   │   ├── service/     # Recherche des vols
        │   │   ├── repository/  # Accès JPA
        │   │   ├── model/       # Entités MySQL
        │   │   ├── config/      # CORS
        │   │   └── dto/         # Payload de réservation
        │   └── resources/
        │       └── application.properties
        └── test/
            └── java/
                └── TraveloBackendApplicationTests.java
```

## API REST

### Vérification de l'API

`GET /api/hello`

Réponse :

```text
Hello, World!
```

### Recherche de vols

`GET /api/flights/search`

Paramètres obligatoires :

| Paramètre | Type | Description |
|---|---|---|
| `from` | String | Ville ou aéroport de départ |
| `to` | String | Ville ou aéroport d'arrivée |
| `departureDate` | `yyyy-MM-dd` | Date de départ |
| `returnDate` | `yyyy-MM-dd` | Date de retour optionnelle |

Exemple aller simple :

```text
GET /api/flights/search?from=Casablanca&to=Paris&departureDate=2026-06-15
```

Exemple aller-retour :

```text
GET /api/flights/search?from=Casablanca&to=Paris&departureDate=2026-06-15&returnDate=2026-06-22
```

Lorsque `returnDate` est fourni, la réponse contient deux listes :

```json
{
  "oneWayFlights": [],
  "returnFlights": []
}
```

### Places d'un vol

`GET /api/seats/{flightId}`

Exemple :

```text
GET /api/seats/1
```

Réponse :

```json
{
  "a1": "empty",
  "b1": "taken",
  "c1": "empty",
  "d1": "empty"
}
```

Les 36 places sont renvoyées avec leur identifiant et leur état.

### Réservation

`POST /api/reservations/reserve`

Corps JSON attendu :

```json
{
  "flightId": 1,
  "seatName": "a1",
  "passenger": {
    "firstName": "Nom",
    "familyName": "Prénom",
    "gender": "M",
    "age": 30,
    "passport": "AB123456"
  }
}
```

Réponses possibles :

- `200 OK` : place réservée.
- `409 Conflict` : place déjà prise.
- `400 Bad Request` : nom de place invalide.

Le backend vérifie également l'existence de la place et du vol lors de la réservation.

## Flux utilisateur

1. L'utilisateur ouvre la page `/`.
2. Il choisit aller simple ou aller-retour.
3. Il saisit les villes, les dates et les données du passager.
4. Le bouton de recherche devient actif lorsque les champs requis sont remplis.
5. Le frontend appelle `GET /api/flights/search`.
6. Les résultats sont transmis à la page `/Flights`.
7. L'utilisateur choisit un vol avec `Book Flight`.
8. Le frontend charge `GET /api/seats/{flightId}`.
9. L'utilisateur sélectionne une place disponible.
10. Le frontend envoie `POST /api/reservations/reserve`.
11. Le backend crée le passager, marque la place comme prise et sauvegarde la réservation.
12. La page affiche la confirmation et génère le billet visuel.

## Nginx et noms de domaine

Le fichier `nginx.conf` à la racine définit deux domaines virtuels :

- `frontend.travelo.local` vers `travelo-frontend:3000`.
- `backend.travelo.local` vers `travelo-backend:8080`.

Le frontend appelle néanmoins actuellement le domaine `http://backend.exam.local`.

Il faut donc aligner les noms de domaine entre le proxy Nginx, les appels React et la configuration CORS du backend.

Dans `WebConfig.java`, les origines autorisées sont également limitées à `http://frontend.exam.local`.

## Prérequis

Pour exécuter le projet localement :

- Node.js 18 ou une version compatible avec React Scripts 5.
- npm.
- Java 23.
- Maven 3.9+ ou l'utilisation des wrappers Maven fournis.
- MySQL 8 ou compatible.
- Nginx si les domaines virtuels sont utilisés.
- Docker et Docker Compose uniquement si les conteneurs sont ajoutés au projet.

## Installation et lancement

### 1. Base de données MySQL

Créer une base nommée `travelo_db`, puis créer un utilisateur ayant les droits nécessaires.

Exemple conceptuel :

```sql
CREATE DATABASE travelo_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Ne pas conserver de mot de passe dans le code source ou dans `.env` pour un déploiement réel. Utiliser des variables d'environnement ou un gestionnaire de secrets.

### 2. Configuration du backend

Le fichier `travelo_backend/src/main/resources/application.properties` contient la configuration JPA et la connexion JDBC.

Pour une base locale, remplacer l'hôte Docker `travelo-database` par `localhost` ou l'adresse réelle du serveur MySQL :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/travelo_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=VOTRE_UTILISATEUR
spring.datasource.password=VOTRE_MOT_DE_PASSE
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Démarrer le backend :

```powershell
cd "travelo_backend"
.\mvnw.cmd spring-boot:run
```

Ou avec Maven installé :

```powershell
cd "travelo_backend"
mvn spring-boot:run
```

Le backend écoute normalement sur `http://localhost:8080`.

### 3. Configuration du frontend

Depuis la racine du dossier frontend :

```powershell
cd "travelo_frontend"
npm install
npm start
```

Le serveur de développement ouvre généralement `http://localhost:3000`.

Pour produire les fichiers statiques :

```powershell
npm run build
```

Le dossier `build/` peut être servi par Nginx avec le fichier `travelo_frontend/nginx.conf`.

## Tests

Le backend contient un test de chargement du contexte Spring :

```text
TraveloBackendApplicationTests.contextLoads()
```

Exécuter les tests Maven :

```powershell
cd "travelo_backend"
.\mvnw.cmd test
```

Le frontend utilise Jest et React Testing Library via les scripts Create React App :

```powershell
cd "travelo_frontend"
npm test
```

## Déploiement avec Nginx

Deux niveaux de configuration Nginx sont présents :

- `travelo_frontend/nginx.conf` sert le build React sur le port 3000 et redirige les routes inconnues vers `index.html`.
- `nginx.conf` à la racine redirige les noms de domaine vers les services frontend et backend.

Pour un déploiement multi-conteneurs, les noms d'hôtes devront correspondre aux noms des services Docker, par exemple `travelo-frontend`, `travelo-backend` et `travelo-database`.

## Sécurité et recommandations

Les points suivants doivent être corrigés avant une mise en production :

- Retirer les identifiants et mots de passe présents dans `application.properties` et `.env`.
- Utiliser des variables d'environnement ou un gestionnaire de secrets.
- Ajouter un mécanisme d'authentification et d'autorisation.
- Valider les données côté backend : âge, passeport, dates et identifiants.
- Éviter les champs sensibles inutiles ou renforcer leur traitement.
- Ajouter une gestion centralisée des erreurs au lieu d'exposer des exceptions.
- Ajouter des transactions autour de la réservation pour éviter les réservations concurrentes.
- Remplacer l'accès réflexif aux attributs de sièges par une méthode ou une relation plus sûre.
- Vérifier de manière atomique qu'une place n'est pas prise par deux utilisateurs en même temps.
- Ajouter des contraintes d'unicité et des contrôles de cohérence en base.
- Uniformiser les noms de domaines utilisés par React, CORS et Nginx.
- Ajouter HTTPS, des en-têtes de sécurité et une politique CORS limitée aux domaines autorisés.
- Ne pas utiliser `ddl-auto=update` sur une base de production sans stratégie de migration.

## Évolutions possibles

- Ajout d'un module d'authentification utilisateur.
- Gestion des réservations aller simple et aller-retour dans une même transaction.
- Affichage des billets enregistrés dans le compte utilisateur.
- Ajout d'une annulation ou d'une modification de réservation.
- Recherche par filtres avancés : compagnie, prix, horaires et durée.
- Pagination des résultats.
- Internationalisation.
- Passage à une configuration Docker Compose complète.
- Ajout d'une chaîne CI/CD avec tests, compilation et analyse de qualité.
- Remplacement des QR codes statiques par de vrais billets encodés dynamiquement.
- Ajout d'une logique métier pour empêcher les doubles réservations sous forte concurrence.
