# JenkinsPipeLine — TP Java + Jenkins

Projet Maven minimal utilisé pour démontrer un pipeline Jenkins déclaratif. Le pipeline récupère le dépôt, compile et teste le projet, puis exécute le JAR.

## Prérequis

- Java 11 ou supérieur
- Maven 3.6 ou supérieur
- Jenkins avec le plugin Pipeline et Maven disponible sur l’agent

## Exécution locale

```bash
mvn clean test package
java -jar target/jenkins-pipeline-1.0.0.jar
```

Résultat attendu : `Bonjour ! Le pipeline Jenkins Java fonctionne.`

## Jenkins

Créer un job **Pipeline**, sélectionner **Pipeline script from SCM**, choisir Git et indiquer l’URL du dépôt. Le script à utiliser est `Jenkinsfile`. L’agent Jenkins doit disposer de Java et Maven. Le pipeline contient les étapes Checkout, Build et Run, puis archive le JAR.

## Captures d’exécution

Après un build réussi, ajouter ici les captures réelles de la console Jenkins (stages Checkout/Build/Run et message final). Elles ne sont pas incluses avant l’exécution du pipeline.

<!-- Exemple après ajout : ![Pipeline Jenkins réussi](docs/pipeline-success.png) -->

## Rapport bref

Ce TP met en place l’intégration continue d’une application Java avec Jenkins. Le `Jenkinsfile` décrit les étapes de récupération du code, de compilation et de tests Maven, puis de lancement de l’application empaquetée. L’archivage du JAR permet de retrouver l’artefact produit dans le build. Le résultat attendu confirme que le cycle complet s’est exécuté correctement.

## Dépôt demandé

Nom suggéré : `TPPipeLine-NomPrenom` (remplacer par le nom et prénom de l’étudiant). Après publication, ajouter le lien du dépôt à la remise Google Classroom.
