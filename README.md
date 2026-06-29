# java-port-env

Bölüm 4 — port tespiti (.env).

Spring Boot, kaynakta port YOK. `.env` → `SERVER_PORT=8083` (commit edilmiş fixture). Dockerfile YOK.

Beklenen: komuta [ENV-INJECT] adımıyla `.env`'i okuyup enjekte eder; Spring relaxed-binding `SERVER_PORT` → `server.port` eşler → uygulama 8083'te dinler ve port kaynağı=ENV olarak çıkarılır. Endpoint: `java-port-env (port from .env SERVER_PORT, actual=8083)`.
