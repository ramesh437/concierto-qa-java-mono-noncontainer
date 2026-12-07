# concierto-qa-java-mono-noncontainer

Golden QA app for **MOD-8032 / M-Container-Mono Scenario S1**:

- Single-module Spring Boot (Maven) monolith
- No Dockerfile, Compose, Kubernetes, Helm, or devcontainer files
- No `.github/workflows` (avoids MOD-8050 Category 2 false positive)

Expected COMPASS tech stack: `containerization.isContainerized: false`.

Based on [spring-guides/gs-spring-boot `complete`](https://github.com/spring-guides/gs-spring-boot/tree/main/complete).