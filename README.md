# Lab 7 Git : Analyse de qualité du code avec SonarQube dans une chaîne CI/CD

Dépôt : `https://github.com/lahsainiyassine/lab7-git`

Configuration SonarQube Docker (`sonarqube-lab/docker-compose.yml`), projet Maven Java 17 + JUnit 5 (`mon-app-qualite`) avec `sonar-project.properties` et workflow GitHub Actions (`.github/workflows/sonarqube.yml`).

## Commandes principales

```bash
docker compose -f sonarqube-lab/docker-compose.yml up -d
cd mon-app-qualite && .\mvnw.cmd clean test
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="03-sonarqube-docker-compose" src="https://github.com/user-attachments/assets/e016d456-5143-4fcb-9d02-580264bd2498" />
<img width="983" height="399" alt="02-sonar-properties-et-workflow" src="https://github.com/user-attachments/assets/4366a21c-d4ad-4176-8823-41edd2c0151f" />
<img width="983" height="399" alt="01-maven-compile-et-tests" src="https://github.com/user-attachments/assets/eaf0fbff-0b0a-4f31-8c0a-6162c102683b" />
