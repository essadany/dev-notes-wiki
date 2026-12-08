# Mémo : Java, Maven, Spring Boot et Docker

## 1. Les briques Java

```
JDK  (développer)
 ├── javac, jar, outils...
 └── JRE  (exécuter)
      ├── bibliothèques Java (String, List, etc.)
      └── JVM  (le moteur)
```

| Terme | Rôle |
|---|---|
| **JVM** | Le moteur qui exécute le bytecode (`.class`) sur n'importe quel OS |
| **JRE** | JVM + bibliothèques standard : de quoi **exécuter** |
| **JDK** | JRE + outils de développement (`javac`, `jar`) : de quoi **développer** |
| **OpenJDK** | Implémentation open source de référence de Java (code source) |
| **Eclipse Temurin** | Distribution binaire d'OpenJDK (Adoptium), prête à installer. Équivalents : Corretto, Zulu, Oracle |
| **Maven** | Outil de build : dépendances, compilation, tests, emballage. Pilote le JDK |
| **Tomcat** | Serveur web qui reçoit le HTTP et appelle le code Java. Embarqué dans Spring Boot |

**Java = spécification, OpenJDK = implémentation, Temurin = une façon de l'obtenir.**

## 2. `javac` vs `java`

```
Hello.java  ──javac──►  Hello.class  ──java (JVM)──►  s'exécute
 (code écrit)           (bytecode)
```

- `javac` : **compile** (JDK uniquement).
- `java` : **exécute** (JRE et JDK).
- On l'appelle rarement à la main : Maven et l'IDE le font.

## 3. Maven

### Cycle de vie

```
validate → compile → test → package → verify → install → deploy
```

Chaque commande exécute **toutes les phases précédentes**.

| Phase | Ce qui se passe |
|---|---|
| `compile` | `javac` produit les `.class` |
| `test` | Lance les tests unitaires (JUnit) |
| `package` | Emballe en `.jar` ou `.war` dans `target/` |
| `install` | Copie l'artefact dans `~/.m2` (local) |
| `deploy` | Publie sur un dépôt distant (Nexus, Maven Central) |

**Maven ne lance jamais l'application** : il la construit. C'est `java -jar app.jar` qui l'exécute.

### Qui génère quoi ?

- `javac` → produit les `.class`.
- Maven + un plugin → produit le `.jar` / `.war`.
- `java` → exécute, ne génère rien.

| | Java EE classique | Spring Boot |
|---|---|---|
| `packaging` | `war` | `jar` |
| Plugin | `maven-war-plugin` | `spring-boot-maven-plugin` |
| Résultat | Archive sans serveur | Fat jar avec Tomcat embarqué |

## 4. `.jar` vs `.war`

| | `.jar` Spring Boot | `.war` |
|---|---|---|
| Contient | Code + dépendances + Tomcat embarqué | Code + dépendances (sans serveur) |
| Serveur | Fourni par l'app | Tomcat installé à part |
| Lancement | `java -jar app.jar` | Déposé dans `webapps/` de Tomcat |
| Usage | Standard actuel (conteneurs) | Legacy / serveurs d'applications |

Structure d'un `.war` :

```
monapp.war
├── WEB-INF/
│   ├── web.xml
│   ├── classes/    (tes .class)
│   └── lib/        (dépendances)
└── index.html      (fichiers statiques)
```

**Retenir : jar = l'app embarque son serveur, war = le serveur existe à part.**

### Jar classique vs fat jar

| | Jar classique (thin) | Fat jar Spring Boot |
|---|---|---|
| Contenu | Ton code seul | Code + dépendances + Tomcat (`BOOT-INF/lib/`) |
| Dépendances | Décrites dans le `.pom` | Déjà dedans |
| Autonome ? | Non | Oui |
| Usage | Bibliothèques | Applications |

## 5. Artefact, `target/` et `~/.m2`

- **Artefact** = le fichier (jar, war, pom...) **+ ses coordonnées** (`groupId`, `artifactId`, `version`).
- Le `.pom` rangé à côté du jar est une **copie du `pom.xml`** : il sert à retrouver les dépendances transitives d'une bibliothèque.

| | `target/` | `~/.m2/repository` |
|---|---|---|
| Rôle | Dossier de travail du projet | Dépôt local partagé entre projets |
| Créé par | `mvn package` | `mvn install` (et téléchargements de dépendances) |
| Durée de vie | Supprimé par `mvn clean` | Persistant |

Pour une **application** (pas une bibliothèque), `install` et `deploy` ne servent pas : `package` suffit.

## 6. Dockerfile Spring Boot commenté

```dockerfile
# syntax=docker/dockerfile:1
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml ./
RUN --mount=type=cache,target=/root/.m2 mvn -B dependency:go-offline
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B package -DskipTests \
 && cp target/*.jar app.jar

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -g 1001 -S appgroup && adduser -S -u 1001 -G appgroup appuser
COPY --from=build --chown=appuser:appgroup /app/app.jar app.jar
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

### Étape 1 : build (JDK + Maven)

| Ligne | Rôle |
|---|---|
| `FROM maven:...-temurin-21 AS build` | Image avec Maven + JDK 21 |
| `COPY pom.xml ./` puis `dependency:go-offline` | Télécharge les dépendances **avant** de copier le code : couche mise en cache tant que le `pom.xml` ne change pas |
| `--mount=type=cache,target=/root/.m2` | Garde `~/.m2` entre les builds |
| `COPY src ./src` | Copie le code seulement (pas `.git`, `target/`) |
| `mvn package -DskipTests` | Compile et emballe (tests sautés : à lancer en CI) |
| `cp target/*.jar app.jar` | Nom fixe pour l'étape 2 |

### Étape 2 : exécution (JRE seul)

| Ligne | Rôle |
|---|---|
| `FROM eclipse-temurin:21-jre-alpine` | Image minimale : Java sans compilateur |
| `addgroup` / `adduser` | Utilisateur non-root (sécurité) |
| `COPY --from=build` | Récupère **uniquement** le jar |
| `USER appuser` | Le reste tourne en non-root |
| `EXPOSE 8080` | Documentation du port (n'ouvre rien) |
| `HEALTHCHECK` | Teste `/actuator/health` (nécessite `spring-boot-starter-actuator`) |
| `ENTRYPOINT` | Commande de lancement. `MaxRAMPercentage=75` : la JVM utilise 75 % de la mémoire du conteneur |

### `.dockerignore` minimal

```
.git
target
*.md
.idea
.vscode
```

### Pourquoi deux étapes ?

- **Build** : il faut compiler → **JDK** + Maven.
- **Exécution** : il suffit de lancer → **JRE**, image plus petite et plus sûre.

## 7. Java EE vs Spring Boot

**Java EE** (rebaptisé **Jakarta EE** depuis son passage à la fondation Eclipse) est un ensemble de **spécifications** : des contrats qui décrivent comment faire du web, de la persistance, de l'injection de dépendances, etc. Ces spécifications sont implémentées par un **serveur d'applications** (WildFly, GlassFish, WebLogic...).

**Spring Boot** est un **framework** qui s'appuie sur Spring : il fournit sa propre injection de dépendances, son propre framework web, et configure tout automatiquement. Il n'a pas besoin d'un serveur d'applications.

| | Java EE / Jakarta EE | Spring Boot |
|---|---|---|
| Nature | Spécifications (standard) | Framework (Spring) |
| Serveur | Externe (Tomcat, WildFly...) | Embarqué dans le jar |
| Livrable | `.war` déployé sur le serveur | Fat `.jar` : `java -jar` |
| Injection de dépendances | CDI / EJB (`@Inject`, `@EJB`) | Spring IoC (`@Autowired`, injection par constructeur) |
| Web / API REST | Servlets, JAX-RS, JSF | Spring MVC (`@RestController`) |
| Persistance | JPA via `EntityManager` et `persistence.xml` | JPA via Spring Data JPA (`JpaRepository`) |
| Transactions | JTA / EJB gérées par le conteneur | `@Transactional` de Spring |
| Configuration | XML (`web.xml`, `persistence.xml`) | `application.properties` / `.yml` + auto-configuration |
| Démarrage | Installer et configurer le serveur | Ajouter des *starters* dans le `pom.xml` |

Remarques :

- **Tomcat n'est pas un serveur Java EE complet** : c'est un conteneur de servlets (Servlet, JSP, WebSocket). Les serveurs complets sont WildFly, GlassFish, WebLogic...
- **Spring Boot réutilise des spécifications Jakarta** en dessous : l'API Servlet (via Tomcat), JPA, Bean Validation (`@NotNull`, `@Valid`)... Les deux mondes ne sont donc pas opposés.
- **`javax.*` vs `jakarta.*`** : Java EE utilisait les packages `javax.*`. Depuis Jakarta EE 9, ils sont devenus `jakarta.*`. Spring Boot 2 utilise `javax.*`, Spring Boot 3 utilise `jakarta.*` (d'où des imports comme `jakarta.persistence.Entity`).

## 8. JPA vs Hibernate

| | JPA | Hibernate |
|---|---|---|
| Nature | **Spécification** (interfaces et annotations) | **Implémentation** de JPA (le vrai code) |
| Contient | `@Entity`, `@Id`, `@OneToMany`, `EntityManager`, JPQL | Le moteur ORM : génère le SQL, gère le cache, les sessions |
| Package | `jakarta.persistence.*` | `org.hibernate.*` |
| Exécutable seul ? | Non | Oui (et il fournit aussi des fonctionnalités en plus de JPA) |

C'est le même schéma que **Java / OpenJDK** : JPA est le contrat, Hibernate est une façon de le réaliser. D'autres implémentations existent (EclipseLink, OpenJPA), mais Hibernate est de loin la plus utilisée.

L'**ORM** (Object-Relational Mapping) fait le lien entre tes objets Java et les tables SQL : tu manipules une classe `User`, il génère les `INSERT` / `SELECT`.

### Dans Java EE

- **JPA** est une spécification officielle du standard.
- Le serveur d'applications fournit une implémentation (souvent Hibernate : WildFly l'embarque, GlassFish utilise EclipseLink).
- Tu configures via `persistence.xml` et tu utilises l'`EntityManager`.

### Dans Spring Boot : les deux sont utilisés, plus un troisième

Avec `spring-boot-starter-data-jpa`, tu obtiens ensemble :

```
Ton code (@Entity, UserRepository)
        │
Spring Data JPA        ← génère les repositories (findByEmail, save...)
        │
JPA (API standard)     ← annotations et EntityManager
        │
Hibernate              ← implémentation par défaut, fait le vrai travail
        │
JDBC + driver PostgreSQL
        │
Base de données
```

- **JPA** : tu écris tes entités avec ses annotations (`jakarta.persistence.Entity`).
- **Hibernate** : il est ajouté automatiquement par le starter, tu n'as rien à déclarer. Tu le vois dans les logs et dans les propriétés `spring.jpa.hibernate.ddl-auto`, `spring.jpa.show-sql`.
- **Spring Data JPA** : une couche **supplémentaire** de Spring (qui n'existe pas dans Java EE). Elle te permet d'écrire une simple interface `extends JpaRepository<User, Long>` et génère l'implémentation, là où Java EE te ferait manipuler l'`EntityManager` à la main.

**À retenir** : on code contre **JPA** (portable), **Hibernate** exécute, **Spring Data JPA** simplifie. Pour changer d'implémentation, il suffirait en théorie de remplacer Hibernate sans toucher aux entités, tant qu'on n'utilise pas ses annotations spécifiques (`org.hibernate.annotations.*`).

## 9. À connaître en entretien (junior)

- JDK vs JRE vs JVM, `javac` vs `java`, bytecode.
- Rôle de Maven et du `pom.xml`.
- Tomcat embarqué dans Spring Boot, `java -jar` suffit.
- `.jar` vs `.war`.
- Java EE (spécifications + serveur d'applications) vs Spring Boot (framework + serveur embarqué).
- JPA = spécification, Hibernate = implémentation, Spring Data JPA = couche de simplification au-dessus.
- Savoir expliquer : « mon app Spring Boot est buildée par Maven en fat jar, avec Tomcat embarqué, puis exécutée dans un conteneur avec un JRE. »

Optimisations Dockerfile avancées (cache mounts, layered jars) et internes de la JVM (JIT, GC) : pas attendus d'un junior.
