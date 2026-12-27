# Hibernate Cache Lab — Cache de second niveau & Optimisation N+1

Projet TP JEE/JPA avec Hibernate 5, EhCache 3 et H2 Database illustrant :
- L'activation et la configuration du cache de second niveau avec **EhCache** (`JCacheRegionFactory`).
- L'identification et la suppression du problème de requêtes **N+1** via `JOIN FETCH` et les **Entity Graphs** (`@NamedEntityGraph`).
- La mesure des performances avant et après optimisation.

## Prérequis
- Java JDK 8 ou supérieur
- Maven

## Structure du projet
- `pom.xml` : Dépendances JPA, Hibernate Core, Hibernate EhCache, EhCache 3 et H2.
- `src/main/java/com/example/model/Auteur.java` & `Livre.java` : Entités JPA avec relation bidirectionnelle `@OneToMany` / `@ManyToOne`, `@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)` et `@NamedEntityGraph`.
- `src/main/resources/META-INF/persistence.xml` : Configuration de l'unité de persistence `hibernate-cache-pu`.
- `src/main/resources/ehcache.xml` : Configuration des régions de cache EhCache.
- `src/main/java/com/example/service/DataInitService.java` : Initialisation des données de test (10 auteurs, 5 livres chacun).
- `src/main/java/com/example/service/PerformanceTestService.java` : Tests de performance (sans cache, `JOIN FETCH`, `EntityGraph`, cache de second niveau).
- `src/main/java/com/example/App.java` : Classe principale d'exécution.

## Exécution
```bash
mvn clean compile exec:java -Dexec.mainClass="com.example.App"
```
