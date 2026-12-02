DialloBank - Application Bancaire Full Stack
Présentation

DialloBank est une application bancaire Full Stack développée dans le cadre d'un projet académique et d'un stage en Génie Informatique.

L'application permet :

Authentification sécurisée des utilisateurs
Gestion des comptes bancaires
Réalisation de transactions
Gestion des virements
Gestion des prêts
Tableau de bord administrateur
Gestion des utilisateurs
Architecture sécurisée basée sur JWT et Clerk
Architecture du projet

Le projet est séparé en deux dépôts :

Frontend
Plain Text
diallo_banque_Front

Technologies :

React
TypeScript
Vite
TailwindCSS
Clerk Authentication
Axios
React Router
Backend
Plain Text
diallo_bank_back

Technologies :

Java 17
Spring Boot 3
Spring Data JPA
MySQL
JWT
Maven
Prérequis

Avant de démarrer le projet, installer :

Backend
Java JDK 17
Maven 3.9+
MySQL Server 8+

Vérification :

Shell
java -version
Shell
mvn -version
Shell
mysql --version
Frontend
Node.js 18+
npm

Vérification :

Shell
node -v
Shell
npm -v
Installation du projet
1. Cloner les dépôts
Frontend
Shell
git clone https://github.com/kadiatou-eng/diallo_banque_Front.git
Backend
Shell
git clone https://github.com/kadiatou-eng/diallo_bank_back.git
Configuration de la base de données

Créer une base MySQL :

SQL
CREATE DATABASE diallo_banque;

La configuration se trouve dans :

Plain Text
src/main/resources/application.properties
.properties
spring.datasource.url=jdbc:mysql://localhost:3306/diallo_banque
spring.datasource.username=root
spring.datasource.password=Root@2026Banque
 
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
 
server.port=8080
 
jwt.secret=MaCleSecreteSuperSecurisee123

Modifier les informations de connexion selon votre environnement MySQL.

Configuration de Clerk

Créer un compte sur :

Plain Text
https://dashboard.clerk.com

Créer un projet Clerk puis récupérer la clé :

Plain Text
Publishable Key

Dans le dossier frontend créer un fichier :

Plain Text
.env

Contenu :

Plain Text
env n’est pas entièrement prise en charge. La coloration syntaxique est basée sur Plain Text.
VITE_CLERK_PUBLISHABLE_KEY=pk_test_votre_cle
Installation des dépendances
Frontend
Shell
cd diallo_banque_Front
 
npm install
Backend
Shell
cd diallo_bank_back
 
mvn clean install
Lancement de l'application
Étape 1 : Démarrer MySQL

Vérifier que le service MySQL est actif.

Étape 2 : Lancer le Backend
Shell
cd diallo_bank_back
 
mvn spring-boot:run

Démarrage attendu :

Plain Text
Tomcat started on port 8080
Started HelloWorldApplication

API disponible sur :

Plain Text
http://localhost:8080
 
Étape 3 : Lancer le Frontend

Dans un nouveau terminal :

Shell
cd diallo_banque_Front
 
npm run dev

Résultat attendu :

Plain Text
Local : http://localhost:5173
 

Application disponible sur :

Plain Text
http://localhost:5173
Résolution des problèmes courants
Erreur Clerk
Plain Text
Missing publishableKey

Solution :

Vérifier le fichier :

Plain Text
.env

et s'assurer qu'il contient :

Plain Text
env n’est pas entièrement prise en charge. La coloration syntaxique est basée sur Plain Text.
VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxxxx

Redémarrer ensuite Vite :

Shell
npm run dev
Erreur de connexion MySQL

Vérifier :

Shell
mysql -u root -p

et confirmer l'existence de la base :

SQL
SHOW DATABASES;
Port 8080 déjà utilisé

Identifier le processus :

Shell
netstat -ano | findstr 8080

Puis arrêter le processus concerné ou modifier :

.properties
server.port=8081
Captures d'écran

Le projet comprend :

Authentification
Dashboard utilisateur
Gestion des comptes
Transactions
Virements
Gestion des prêts
Dashboard administrateur
Auteur

Kadiatou Diallo

Étudiante ingénieure en Génie Informatique
 École Polytechnique d'Agadir

GitHub :

Plain Text
https://github.com/kadiatou-eng
Licence

Projet académique et pédagogique réalisé à des fins d'apprentissage et de démonstration technique.