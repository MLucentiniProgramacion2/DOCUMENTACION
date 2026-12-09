# Ejecución del sistema completo

Cómo levantar los dos servicios y la app juntos, comprobar que funcionan, correr las pruebas y apagar todo sin
perder datos. Responde a los puntos del §12 sobre los pasos reproducibles para ejecutar la solución y las
instrucciones para correr las pruebas. El detalle de cada componente está en su README:
[turnos-service](https://github.com/MLucentiniProgramacion2/turnos-service#readme),
[catalogo-service](https://github.com/MLucentiniProgramacion2/catalogo-service#readme) y
[turnos-app-kmp](https://github.com/MLucentiniProgramacion2/turnos-app-kmp#readme).

## 1. Requisitos

| Para | Hace falta |
| --- | --- |
| Los dos servicios | Docker con Docker Compose (probado con Engine 29.8 y Compose v5.5). La imagen se compila adentro de Docker: no hace falta Java |
| Llegar a la cátedra | La red de ZeroTier de la cátedra conectada (`sudo zerotier-cli listnetworks`) y los datos de la cuenta técnica de integración |
| La app | JDK 21 para Gradle, el Android SDK con la plataforma 36, y un emulador con API 24 o superior o un teléfono Android por USB |
| Las pruebas de los servicios | Java 25 y Docker corriendo (Testcontainers) |
| Las comprobaciones de este documento | `curl` y `jq` |

Los tres repositorios se clonan uno al lado del otro.

## 2. Configuración

Cada servicio lee su configuración de un `.env` en su carpeta, que Git ignora. Se arma desde el ejemplo y se
completa siguiendo la sección "Configuración" de su README:

```bash
cd catalogo-service && cp .env.example .env    # y completarlo
cd ../turnos-service && cp .env.example .env   # y completarlo
```

Lo que tiene que coincidir entre los dos (sin valores en ningún documento):

| Variable | Catálogo | Turnos |
| --- | --- | --- |
| `JWT_BASE64_SECRET` | la misma clave | la misma clave |
| `CATEDRA_API_URL`, `CATEDRA_JWT` | los de la cuenta técnica | los mismos |
| `CATEDRA_KAFKA_BOOTSTRAP_SERVERS` | el de la cuenta técnica | el mismo |
| `CATEDRA_KAFKA_CONSUMER_GROUP` | el grupo de la cuenta + `-catalogo` | el grupo de la cuenta + `-turnos` (nunca el mismo) |
| Topics | `CATEDRA_KAFKA_CATALOG_TOPIC` | `CATEDRA_KAFKA_ACTIONS_TOPIC`, `CATEDRA_KAFKA_PHONE_TOPIC` y `CATEDRA_GROUP_ID` |
| Redis | `CATEDRA_REDIS_HOST`, `_PORT`, `_USERNAME`, `_PASSWORD` | — |
| El otro servicio | — | `CATALOGO_API_URL` = `http://localhost:8081` (el Compose la cambia por `http://host.docker.internal:8081`) |
| Base propia | `CATALOGO_DB_*` | `TURNOS_DB_*` |

`*_APP_BIND` y `DOCKER_GATEWAY_IP` se dejan como vienen: los puertos quedan en `127.0.0.1`.

## 3. Levantar, en orden

Primero el catálogo, porque turnos le pide la agenda en cada consulta y en cada reserva:

```bash
cd catalogo-service && docker compose up -d --build --wait
cd ../turnos-service && docker compose up -d --build --wait
```

`--build` construye la imagen (unos 2 minutos la primera vez, unos 20 segundos después) y `--wait` espera a que el
contenedor quede `healthy`. Con la base del catálogo vacía, el primer arranque hace el snapshot de la cátedra en
segundo plano: mientras tanto, la búsqueda responde `503 CATALOG_NOT_INITIALIZED` con `Retry-After`.

## 4. Comprobar que están sanos

```bash
docker ps --format '{{.Names}}\t{{.Status}}'   # catalogo-app, catalogo-db, turnos-app y turnos-db: (healthy)
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8081/management/health   # 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/management/health   # 200
```

Para ver que el catálogo tiene su copia y que turnos llega a él, con un usuario registrado (desde la app o con
`POST /api/register`, como muestra el README de turnos). El token queda en una variable, sin mostrarlo:

```bash
read -r -p 'Usuario: ' USUARIO; read -r -s -p 'Clave: ' CLAVE; echo
TOKEN=$(jq -n --arg u "$USUARIO" --arg p "$CLAVE" '{username:$u,password:$p}' \
  | curl -s -X POST http://127.0.0.1:8080/api/authenticate -H 'Content-Type: application/json' -d @- | jq -r .id_token)
unset CLAVE
curl -s http://127.0.0.1:8081/api/sync/status -H "Authorization: Bearer $TOKEN" | jq '{localVersion, lastSuccess, lastError}'
curl -s "http://127.0.0.1:8081/api/professionals?enabled=true&size=3" -H "Authorization: Bearer $TOKEN" | jq '{catalogVersion, totalElements}'
unset TOKEN
```

`localVersion` tiene que ser un número y la búsqueda tiene que traer profesionales.

## 5. La app

Desde `turnos-app-kmp`, con el emulador abierto (la app llega a la computadora por `10.0.2.2`):

```bash
./gradlew :composeApp:installDebug
```

Con un teléfono por USB y la depuración USB activada, se redirigen los dos puertos y se compila apuntando a
`localhost`:

```bash
adb reverse tcp:8080 tcp:8080
adb reverse tcp:8081 tcp:8081
./gradlew :composeApp:installDebug -Pturnosapp.target=usb
```

En la app: registrarse o iniciar sesión, buscar un profesional, ver sus turnos, reservar con el teléfono, seguir el
proceso, y ver y cancelar las reservas en "Mis reservas". Reservar crea un hold real en la cátedra.

## 6. Un administrador (opcional)

No hay usuarios por defecto. Un administrador es un usuario registrado al que se le agrega `ROLE_ADMIN` en la base de
turnos, como muestra la sección "Administrador" del
[README de turnos](https://github.com/MLucentiniProgramacion2/turnos-service#administrador). Hace falta para la
consulta administrativa de turnos y la sincronización manual del catálogo.

## 7. Las pruebas

| Repositorio | Comando | Necesita | Qué corre |
| --- | --- | --- | --- |
| catalogo-service | `./mvnw clean verify` | Java 25 y Docker | 583 unitarios y 366 de integración, con PostgreSQL, Kafka y Redis de Testcontainers y la cátedra simulada |
| turnos-service | `./mvnw clean verify` | Java 25 y Docker | 1058 unitarios y 349 de integración, con PostgreSQL y Kafka de Testcontainers y la cátedra y el catálogo simulados |
| turnos-app-kmp | `./gradlew :composeApp:testDebugUnitTest` | JDK 21 y el Android SDK | 304 tests de la lógica de la app (ViewModels, servicios con `MockEngine` y funciones puras) en la JVM |

Las cantidades son las del cierre del proyecto (9/12/2026). Los tests de los servicios no usan el `.env` ni la
cátedra real. GitHub Actions corre lo mismo en cada pull request hacia `develop` y `main` y en cada push a `develop`.
Qué prueba cada evidencia del enunciado: [`EVIDENCIAS.md`](EVIDENCIAS.md).

## 8. Apagar sin perder datos

En el orden inverso, primero turnos:

```bash
cd turnos-service && docker compose stop
cd ../catalogo-service && docker compose stop
```

`docker compose stop` espera hasta 90 s el cierre ordenado (el contenedor sale con `143`). Los datos quedan en los
volúmenes `turnos-service_turnos-db-data` y `catalogo-service_catalogo-db-data`. **Nunca `docker compose down -v`**:
borra los volúmenes, con los usuarios, las reservas y la copia del catálogo. Para volver a levantar, el paso 3 (sin
`--build` si no cambió el código). Si se usó `adb reverse`: `adb reverse --remove-all`.

## 9. Si algo no anda

| Síntoma | Qué mirar |
| --- | --- |
| Los servicios no llegan a la cátedra | ZeroTier conectado (`sudo zerotier-cli listnetworks`) |
| Turnos responde `503 CATALOG_UNAVAILABLE` | El catálogo levantado y `healthy` (paso 4) |
| El catálogo responde `503 CATALOG_NOT_INITIALIZED` | El snapshot inicial todavía no terminó o la cátedra no respondió: `GET /api/sync/status` muestra el último error |
| Un servicio no arranca | Le falta una variable obligatoria del `.env`: el log del contenedor (`docker compose logs`) dice cuál |
| La app no conecta | Los dos `curl` del paso 4; en un teléfono, los `adb reverse` |
| El puerto ya está en uso | Otra instancia del servicio corriendo con `./mvnw` |
