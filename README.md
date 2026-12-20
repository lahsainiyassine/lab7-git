# Lab 7 Git : Analyse de qualité du code avec SonarQube dans une chaîne CI/CD

Dépôt : `https://github.com/lahsainiyassine/lab7-git`

Configuration SonarQube Docker (`sonarqube-lab/docker-compose.yml`), projet Maven Java 17 + JUnit 5 (`mon-app-qualite`) avec `sonar-project.properties` et workflow GitHub Actions (`.github/workflows/sonarqube.yml`).

## Commandes principales

```bash
docker compose -f sonarqube-lab/docker-compose.yml up -d
cd mon-app-qualite && .\mvnw.cmd clean test
```

## Captures d'écran d'exécution

### 1. Build Maven, tests JUnit 5 et exécution `com.example.App`
![Build Maven, tests JUnit 5 et exécution `com.example.App`](screenshots/01-maven-compile-et-tests.png)

### 2. `sonar-project.properties` et `.github/workflows/sonarqube.yml`
![`sonar-project.properties` et `.github/workflows/sonarqube.yml`](screenshots/02-sonar-properties-et-workflow.png)

### 3. Stack Docker Compose SonarQube validée (`sonarqube:community`)
![Stack Docker Compose SonarQube validée (`sonarqube:community`)](screenshots/03-sonarqube-docker-compose.png)
