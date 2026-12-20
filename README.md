# calculatrice-ci

Projet Maven support de l'Activité 2 (DevOps D-CLIC, semaine 2) : intégration continue avec Jenkins.

- `mvn clean package` : compile, exécute les tests JUnit 5 et produit `target/calculatrice-ci-1.0.0-SNAPSHOT.jar`.
- Le job Jenkins récupère la branche `main`, lance Maven, publie les rapports de tests et archive le jar.
