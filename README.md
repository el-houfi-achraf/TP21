# TP 21 : Architecture Micro-services avec WebClient

![alt text](image.png)

## 📋 Description

Ce TP illustre la mise en place d'une architecture microservices avec :
- **Eureka Server** : Service de découverte (port 8761)
- **Service-Client** : Microservice de gestion des clients (port 8081)
- **Service-Car** : Microservice de gestion des voitures avec WebClient (port 8082)

## 🏗️ Architecture

```
                    ┌─────────────────────┐
                    │   Eureka Server     │
                    │     (8761)          │
                    └─────────┬───────────┘
                              │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
            ▼                 ▼                 ▼
   ┌────────────────┐  ┌────────────────┐
   │ SERVICE-CLIENT │  │  SERVICE-CAR   │
   │    (8081)      │  │    (8082)      │
   │                │  │                │
   │ MySQL:         │  │ MySQL:         │
   │ clientservicedb│  │ carservicedb   │
   └────────────────┘  └────────────────┘
            ▲                 │
            │                 │
            └─────────────────┘
              WebClient Call
         (via nom Eureka)
```

## 🔧 Prérequis

- **Java 17+**
- **Maven**
- **MySQL** (port 3306, utilisateur: root)
- **Postman** ou **curl**

## 🚀 Démarrage

### Ordre de lancement (important !)

1. **Eureka Server** (d'abord)
2. **Service-Client** (ensuite)
3. **Service-Car** (enfin)

### Commandes de lancement

```bash
# Terminal 1 - Eureka Server
cd eureka-server
mvn spring-boot:run

# Terminal 2 - Service Client
cd service-client
mvn spring-boot:run

# Terminal 3 - Service Car
cd service-car
mvn spring-boot:run
```

## ✅ Validations

### 1. Dashboard Eureka
Ouvrir : http://localhost:8761

Résultat attendu : "Instances currently registered" affiche :
- `SERVICE-CLIENT`
- `SERVICE-CAR`

### 2. Créer un client

```bash
POST http://localhost:8081/api/clients
Content-Type: application/json

{
  "nom": "Salma",
  "age": 22
}
```

Vérifier :
```bash
GET http://localhost:8081/api/clients
```

### 3. Tester WebClient (endpoint de test)

```bash
GET http://localhost:8082/api/test/client/1
```

Résultat attendu : JSON du client récupéré via WebClient.

### 4. Créer une voiture

```bash
POST http://localhost:8082/api/cars
Content-Type: application/json

{
  "marque": "Toyota",
  "modele": "Yaris",
  "clientId": 1
}
```

### 5. Lire les voitures enrichies

```bash
GET http://localhost:8082/api/cars
```

Résultat attendu :
```json
[
  {
    "id": 1,
    "marque": "Toyota",
    "modele": "Yaris",
    "clientId": 1,
    "client": {
      "id": 1,
      "nom": "Salma",
      "age": 22.0
    }
  }
]
```

### 6. Voitures par client

```bash
GET http://localhost:8082/api/cars/byClient/1
```

## 🔍 Points clés du code

### WebClient avec @LoadBalanced

```java
@Configuration
public class WebClientConfig {
    @Bean
    @LoadBalanced
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}
```

**Pourquoi @LoadBalanced ?**
- Permet d'utiliser le nom du service Eureka dans l'URL
- Sans cette annotation : erreur "No instances available for SERVICE-CLIENT"

### Appel HTTP via nom Eureka

```java
builder.build()
    .get()
    .uri("http://SERVICE-CLIENT/api/clients/" + id)
    .retrieve()
    .bodyToMono(Client.class)
    .block();
```

### Pattern d'enrichissement

Le service-car :
1. Lit ses données locales (table `car`)
2. Pour chaque voiture, appelle service-client via WebClient
3. Retourne les données agrégées (car + client)

## ⚠️ Dépannage

### "No instances available for SERVICE-CLIENT"
- Vérifier que `@LoadBalanced` est sur le `WebClient.Builder`
- Vérifier la dépendance `spring-cloud-starter-loadbalancer`
- Vérifier que service-client est enregistré dans Eureka

### Erreur MySQL au démarrage
- Vérifier que MySQL est démarré
- Vérifier username/password dans `application.yml`
- Vérifier les droits de création de base

### 404 sur endpoints
- Vérifier `@RequestMapping` dans le controller
- Vérifier le port (8081 vs 8082)

## 📁 Structure du projet

```
TP21/
├── eureka-server/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/eurekaserver/
│       │   └── EurekaServerApplication.java
│       └── resources/
│           └── application.yml
├── service-client/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/client/
│       │   ├── ServiceClientApplication.java
│       │   ├── entities/Client.java
│       │   ├── repositories/ClientRepository.java
│       │   └── web/ClientController.java
│       └── resources/
│           └── application.yml
└── service-car/
    ├── pom.xml
    └── src/main/
        ├── java/com/example/car/
        │   ├── ServiceCarApplication.java
        │   ├── config/WebClientConfig.java
        │   ├── entities/
        │   │   ├── Car.java
        │   │   └── Client.java (DTO)
        │   ├── repositories/CarRepository.java
        │   ├── services/ClientApi.java
        │   └── web/
        │       ├── CarController.java
        │       └── TestController.java
        └── resources/
            └── application.yml
```

## 📚 Concepts appris

1. **Eureka Server** : Serveur de découverte de services
2. **Eureka Client** : Enregistrement automatique des microservices
3. **WebClient** : Client HTTP réactif de Spring WebFlux
4. **@LoadBalanced** : Résolution des noms de services via Eureka
5. **Pattern d'enrichissement** : Agrégation de données inter-services
6. **@Transient** : Champs non persistés pour l'enrichissement JSON
