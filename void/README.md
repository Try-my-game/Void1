# THE VOID — Lost Together
One Docker service: Spring Boot serves the game UI at `/` and WebSockets at `/ws`.

Run locally: `mvn spring-boot:run` then open http://localhost:8080 (use 3+ tabs, same room code).

Deploy: push to GitHub, then on Render choose New > Blueprint (uses render.yaml), or New > Web Service > Docker.
Use a paid plan for 24/7. Microphone/voice needs HTTPS (Render provides it). Add a TURN server for reliable voice on mobile/school networks.
