# 📚 Projet Gestion des Salles

Ce projet est un exemple complet d'application Java utilisant **Maven**, **Hibernate/JPA**, et **H2** pour la gestion des utilisateurs et des salles avec opérations CRUD.

---

## 🛠 Technologies utilisées

- Java 8+
- Maven
- Hibernate (implémentation JPA)
- H2 Database
- Hibernate Validator
- SLF4J (logs)
- JUnit 4 (tests unitaires)
- IDE : IntelliJ IDEA ou VSCode

---

## 🎯 Objectifs du projet

1. Créer un projet Maven avec configuration Hibernate et H2.
2. Créer les entités **Utilisateur** et **Salle** avec validations.
3. Générer automatiquement le schéma de base de données via `hibernate.hbm2ddl.auto`.
4. Implémenter les opérations CRUD pour chaque entité.
5. Tester les opérations CRUD via une classe principale `App.java` et des tests unitaires.

---

## 📁 Structure du projet

gestion-salles/
├─ src/
│ ├─ main/java/com/example/model
│ │ ├─ Utilisateur.java
│ │ └─ Salle.java
│ ├─ main/java/com/example/service
│ │ ├─ CrudService.java
│ │ ├─ AbstractCrudService.java
│ │ ├─ UtilisateurService.java
│ │ └─ SalleService.java
│ ├─ main/java/com/example
│ │ └─ App.java
│ └─ resources/META-INF/persistence.xml
├─ src/test/java/com/example/service
│ ├─ UtilisateurServiceTest.java
│ └─ SalleServiceTest.java
└─pom.xml

---

## ⚙️ Installation et exécution

1. Cloner le projet :

```bash
git clone https://github.com/votre-utilisateur/gestion-salles.git
cd gestion-salles
mvn clean compile exec:java -Dexec.mainClass="com.example.App"
mvn test
 ```

## 📝 Fonctionnalités

### 1️⃣ Gestion des Utilisateurs

- Création, lecture, mise à jour et suppression d'utilisateurs.
- Recherche par ID et par email.
- Validations des champs : nom, prénom, email, date de naissance, téléphone.

**Screenshot attendu :**
![Console run](screenshots/create1.jpg)

![Console run](screenshots/insert11.jpg)

![Console run](screenshots/select22.jpg)

![Console run](screenshots/delete33.jpg)



Montre les logs console de la création, lecture, mise à jour et suppression d’utilisateurs depuis App.java
### 2️⃣ Gestion des Salles

- CRUD complet pour les salles.
- Recherche par disponibilité et capacité minimum.
- Validations des champs : nom, capacité, description, étage, disponibilité.

**Screenshot attendu :**
![Console run](screenshots/create2.jpg)
![Console run](screenshots/insert.jpg)
![Console run](screenshots/select1.jpg)
![Console run](screenshots/select2.jpg)
![Console run](screenshots/select3.jpg)
![Console run](screenshots/delete1.jpg)
![Console run](screenshots/delete2.jpg)
![Console run](screenshots/delete3.jpg)


*Montre les logs console de la création, lecture, mise à jour et suppression de salles depuis `App.java`.*

---

### 3️⃣ Tests unitaires

- Tests JUnit pour les services `UtilisateurService` et `SalleService`.
- Vérification de toutes les opérations CRUD.
- Tests spécifiques : recherche par email, disponibilité et capacité minimum.

**Screenshots attendus :**

![Console run](screenshots/utilisateur_test1.jpg)
![Console run](screenshots/utilisateur_test2.jpg)
![Console run](screenshots/utilisateur_test3.jpg)


Montre la réussite des tests unitaires pour `UtilisateurServiceTest`.

### 4 Tests unitaires

- Tests JUnit pour les services  `SalleService`.
- Vérification de toutes les opérations CRUD.
- Tests spécifiques : recherche par email, disponibilité et capacité minimum.

**Screenshots attendus :**

![Console run](screenshots/salle_test1.jpg)
![Console run](screenshots/salle_test2.jpg)
![Console run](screenshots/salle_test3.jpg)
screenshots/salle_test.png
*Montre la réussite des tests unitaires pour `SalleServiceTest`.*
 
