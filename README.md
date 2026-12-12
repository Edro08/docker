# 🚀 Proyecto Docker para Entornos Locales

Este repositorio centraliza **stacks de Docker Compose** para levantar rápidamente servicios comunes de desarrollo.
La meta es que no tengas que instalar nada manualmente, solo levantar contenedores y empezar a trabajar.

---

## ✔ Requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado y en ejecución.
- Conocimientos básicos de Docker (opcional, pero recomendable).

---

## ⚡ Uso Rápido
1. **Clona el repositorio**
    ```bash
    git clone https://github.com/Edro08/docker.git
    ```
 2. **Importante:** Levanta primero el stack `database` ya que es la base para los demás servicios.
 
     ```bash
    cd database
    ```
    ```bash
    docker compose up -d
    ```
 3. Entra a la carpeta del servicio que quieras usar (por ejemplo keycloak u ollama).
 4. Configura variables de entorno
    - Si existe un `.env` ajusta las variables según necesites.
 5. Levanta el stack
    ```bash
    docker compose up -d
    ```
 6. Detén el stack
    ```bash
    docker compose down
    ```
 7. Ver logs en tiempo real
    ```bash
    docker compose logs -f
    ```

---

## 🐳 Stacks Disponibles

### 🔹 Database
Stack de bases de datos para desarrollo local.
- **Incluye:**
  - MySQL 8
  - PostgreSQL 16
- **Puertos expuestos:**
  - MySQL → `localhost:3306`
  - PostgreSQL → `localhost:5432`
- **Persistencia:** Los datos se almacenan en volúmenes de Docker y no se pierden al reiniciar contenedores.
- **Configuración:** Usuarios, contraseñas y nombres de base definidos en el archivo `.env`.

### 🔹 Valkey
Stack de caché y almacenamiento en memoria clave-valor (fork open source 100% compatible con Redis), acompañado de interfaz web.
- **Nota:** Requiere la red `net-dev` (creada con el stack `database`).
- **Incluye:**
  - Contenedor `valkey` (`valkey/valkey:8-alpine`) con persistencia AOF habilitada
  - Contenedor `redisinsight` (`redis/redisinsight:latest`) preconfigurado para conectarse a `valkey`
- **Puertos expuestos:**
  - Valkey → `localhost:6379` (y accesible internamente en `valkey:6379` desde otros contenedores en `net-dev`)
  - RedisInsight WebUI → `localhost:5540`
- **Persistencia:** Los datos de Valkey se guardan en el volumen `valkey-data` y la configuración de la UI en `redisinsight-data`.
- **Configuración:** Puerto y contraseña definidos en `.env`.

### 🔹 Ollama
Stack para ejecutar modelos de lenguaje (LLM) localmente con aceleración por GPU NVIDIA.
- **Nota:** Requiere la red `net-dev` (creada con el stack `database`) y Docker Desktop con backend WSL2 + drivers NVIDIA.
- **Incluye:**
  - Contenedor `ollama` (`ollama/ollama:latest`)
- **Puerto expuesto:**
  - Ollama API → `localhost:11434` (y accesible internamente en `http://ollama:11434` desde otros contenedores en `net-dev`)
- **Persistencia:** Los modelos descargados se almacenan en el volumen `ollama-data`.
- **Configuración:** Variables de entorno definidas en `.env`.

### 🔹 Keycloak
Stack para autenticación y gestión de identidades (SSO).
- **Nota:** Requiere el stack `database` levantado previamente.
- **Incluye:**
  - Contenedor `Keycloak 26.7.2`
  - Usa MySQL del stack `database/` como base de datos
- **Puerto expuesto:**
  - Keycloak → `localhost:8080`
- **Persistencia:** Los datos de la base de datos se almacenan en el volumen del stack `database/` y no se pierden al reiniciar contenedores.
- **Configuración:** Variables de entorno definidas en `.env`.
- **Uso previsto:** Pruebas de login, OAuth2 y gestión de usuarios en entornos locales.

### 🔹 Observability
Stack de observabilidad, recolección de métricas y visualización para Keycloak y servicios auxiliares.
- **Nota:** Requiere la red `net-dev` y Keycloak con métricas habilitadas (`KC_METRICS_ENABLED: true`).
- **Incluye:**
  - Prometheus (TSDB y motor de recolección de métricas)
  - Grafana con fuentes de datos y dashboards preconfigurados para Keycloak
- **Puertos expuestos:**
  - Grafana → `localhost:3000` (Usuario: `admin` / Contraseña: `admin`)
  - Prometheus → `localhost:9090`
- **Persistencia:** Volúmenes nombrados de Docker para datos históricos de Prometheus y configuración de Grafana.
- **Uso previsto:** Monitoreo en tiempo real de rendimiento HTTP, JVM Heap %, hilos, conexiones MySQL y telemetría de autenticación desglosada por Realm y Client ID.

### 🔹 qBittorrent
Stack de cliente BitTorrent accesible mediante interfaz web (WebUI).
- **Nota:** Requiere la red `net-dev` (creada con el stack `database`).
- **Incluye:**
  - Contenedor `qbittorrent` (`lscr.io/linuxserver/qbittorrent:latest`)
- **Puertos expuestos:**
  - WebUI → `localhost:8081` (para evitar conflicto con Keycloak en `8080`)
  - Torrents (TCP/UDP) → `6881`
- **Persistencia:** Configuración en el volumen `qbittorrent-config` y descargas en la ruta definida por `QBITTORRENT_DOWNLOADS_PATH` en `.env`.

---

## 🚨 **Avisos:**
- Este proyecto es para uso en entornos locales o de desarrollo. 
- No uses credenciales reales de producción. 
- Su uso en producción es bajo tu propia responsabilidad.
