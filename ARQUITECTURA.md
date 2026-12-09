# Arquitectura del sistema

Qué componentes tiene el sistema, cómo se comunican, quién es dueño de cada dato y cómo se hace una reserva de punta
a punta. Responde al punto del enunciado §12: "un diagrama de arquitectura que muestre la aplicación Android, los dos
servicios backend, sus bases de datos y las integraciones con el servicio de cátedra".

El detalle de cada parte está en su repositorio; acá se resume y se enlaza.

## 1. Componentes y comunicaciones

```mermaid
flowchart LR
    app["App Android<br/>Kotlin Multiplatform, MVVM<br/>sin base propia"]

    subgraph pc["Computadora local (un Docker Compose por servicio)"]
        turnos["turnos-service :8080<br/>usuarios, disponibilidad y reservas"]
        tdb[("turnos-db<br/>PostgreSQL 18")]
        catalogo["catalogo-service :8081<br/>copia del catálogo y búsqueda"]
        cdb[("catalogo-db<br/>PostgreSQL 18")]
    end

    subgraph catedra["Servicio de la cátedra (por ZeroTier)"]
        api["API REST"]
        redis[("Redis<br/>catedra:sync:*")]
        kafka{{"Kafka"}}
    end

    app -- "HTTP, REST<br/>JWT de usuario" --> turnos
    app -- "HTTP, REST<br/>JWT de usuario" --> catalogo
    turnos -- "HTTP, REST<br/>token técnico de servicio" --> catalogo
    turnos -- "JDBC<br/>usuario y contraseña propios" --> tdb
    catalogo -- "JDBC<br/>usuario y contraseña propios" --> cdb
    catalogo -- "REST: snapshot<br/>JWT técnico de la cátedra" --> api
    turnos -- "REST: ocupaciones, holds,<br/>reservas y cancelación<br/>JWT técnico de la cátedra" --> api
    catalogo -- "lectura (HMGET, MGET)<br/>usuario y contraseña, ACL de solo lectura" --> redis
    kafka -- "topic de catálogo: CatalogUpdated" --> catalogo
    kafka -- "topic de acciones: pedido de teléfono y resultados" --> turnos
    turnos -- "topic de teléfono: AdditionalInformationSubmitted" --> kafka
```

| Comunicación | Protocolo | Autenticación | Detalle |
| --- | --- | --- | --- |
| App → turnos | HTTP, REST con JSON | JWT de usuario en `Authorization: Bearer`, salvo registro y login | [`api-rest.md` de turnos](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/docs/api-rest.md) |
| App → catálogo | HTTP, REST con JSON | El mismo JWT de usuario, que el catálogo valida con la clave compartida | [Contratos §3](CONTRATOS_ENTRE_SERVICIOS.md#3-jwt-de-usuario) |
| Turnos → catálogo | HTTP, REST con JSON | Token técnico de servicio, uno nuevo por pedido | [Contratos §1 y §2](CONTRATOS_ENTRE_SERVICIOS.md) |
| Cada servicio → su base | JDBC | Usuario y contraseña propios, por variables de entorno | Ninguno llega a la base del otro |
| Catálogo y turnos → API de la cátedra | REST | JWT técnico de la cuenta de integración, solo en el entorno de cada servicio | Contrato de la cátedra §6 a §12 |
| Catálogo → Redis | Protocolo de Redis | Usuario y contraseña de la cuenta técnica; el catálogo solo lee | Contrato de la cátedra §14 |
| Kafka ↔ catálogo y turnos | Protocolo de Kafka | Sin credenciales en la configuración: se llega por la red de ZeroTier. Cada servicio con su propio consumer group | Contrato de la cátedra §15 |

Los dos servicios **no comparten base de datos ni se hablan por Kafka**: la única operación entre ellos es la agenda
vigente de un profesional. Las credenciales de la cátedra nunca llegan a la app. Seguridad de cada flecha:
[`SEGURIDAD.md`](SEGURIDAD.md).

## 2. Responsabilidades

| Componente | Hace | No hace |
| --- | --- | --- |
| **App Android** | Registro, login, búsqueda, disponibilidad, reserva con el teléfono, seguimiento del proceso, mis reservas, cancelación y el estado del catálogo. Guarda el JWT solo en memoria | No tiene base de datos ni habla con la cátedra |
| **turnos-service** | Dueño de los usuarios: registro, login y emisión del JWT. Disponibilidad (agenda del catálogo menos ocupaciones de la cátedra), proceso de reserva con su máquina de estados, eventos de Kafka, mis reservas, cancelación y reconciliación de procesos pendientes | No guarda una réplica del catálogo: pide la agenda en cada consulta y en cada reserva |
| **catalogo-service** | Copia local de categorías, profesionales y horarios, sincronizada por snapshot (REST) e incremental (Redis, avisado por Kafka). Búsqueda con filtros sobre la copia, estado de la sincronización y la agenda vigente para turnos | No tiene usuarios propios: solo valida el JWT que emite turnos. Nunca le pregunta a la cátedra por cada búsqueda |
| **Cátedra** | Fuente de verdad del catálogo, de los holds y de las reservas | — |

Por dentro, los dos servicios tienen la base generada con JHipster (seguridad, usuarios, configuración y Liquibase) y
las funcionalidades de negocio escritas a mano en arquitectura hexagonal (dominio, casos de uso con puertos y
adaptadores), con las reglas verificadas por ArchUnit en cada build. La app sigue MVVM, con un ViewModel por
pantalla.

## 3. Propiedad de los datos

| Dato | Dueño | Dónde está |
| --- | --- | --- |
| Usuarios, contraseñas (BCrypt) y roles | turnos | `turnos-db` (`jhi_user` y sus tablas) |
| Procesos de reserva y eventos de reserva ya procesados | turnos | `turnos-db` (`reservation_process`, `processed_event`) |
| Categorías, profesionales y horarios | la cátedra; el catálogo guarda una **copia** que nadie edita | `catalogo-db` (`professional_category`, `professional`, `weekly_schedule`) |
| Versión aplicada, estado de la sincronización y avisos ya procesados | catálogo | `catalogo-db` (`sync_status`, `processed_event`) |
| Holds, reservas y ocupaciones | la cátedra | Turnos guarda los identificadores como referencia, no como FK |

Cada tabla, sus restricciones y qué se protege:
[modelo de datos de turnos](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/docs/modelo-de-datos.md#3-la-propiedad-qué-es-de-quién)
y [del catálogo](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/docs/modelo-de-datos.md#3-la-propiedad-qué-es-de-quién).

## 4. Una reserva de punta a punta

```mermaid
sequenceDiagram
    actor U as Usuario
    participant A as App Android
    participant T as Turnos
    participant C as Catálogo
    participant API as API cátedra
    participant K as Kafka

    U->>A: elige profesional y semana
    A->>T: GET /api/professionals/{id}/availability (JWT de usuario)
    T->>C: GET /api/service/professionals/{id}/agenda (token de servicio)
    C-->>T: agenda vigente (copia local)
    T->>API: GET /api/appointment-occupancies (JWT técnico)
    API-->>T: turnos CONFIRMED y HELD
    T-->>A: días con su estado y turnos libres
    U->>A: confirma un turno
    A->>T: POST /api/reservation-processes
    T->>C: agenda vigente (valida el turno)
    T->>API: POST /api/appointment-holds y luego /confirm
    API-->>T: hold, expiresAt y 202
    T-->>A: 202 con el proceso (WAITING_FOR_PHONE_REQUEST)
    K-->>T: AdditionalInformationRequested
    loop cada 2 s mientras la pantalla está a la vista
        A->>T: GET /api/reservation-processes/{id}
        T-->>A: estado del proceso
    end
    U->>A: informa el teléfono
    A->>T: POST /api/reservation-processes/{id}/phone
    T->>K: AdditionalInformationSubmitted (clave = reservationProcessId)
    T-->>A: 202 (PHONE_SUBMITTED)
    alt teléfono válido
        K-->>T: AppointmentConfirmed
    else teléfono rechazado
        K-->>T: AdditionalInformationRejected (se puede reintentar hasta expiresAt)
    else vencido o inválido
        K-->>T: AppointmentProcessExpired o AppointmentProcessInvalid
    end
    A->>T: GET /api/reservation-processes/{id}
    T-->>A: CONFIRMED o el estado final
```

Si un evento se pierde, se repite o llega tarde, turnos converge solo: deduplica por `eventId`, la máquina de estados
solo avanza y la reconciliación le pregunta a la cátedra al arrancar y cada 60 s. Detalle en
[`reservas.md` de turnos](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/docs/reservas.md).

## 5. La sincronización del catálogo

El catálogo arranca con un snapshot por REST y después aplica los cambios versión por versión desde Redis, cuando
Kafka avisa (`CatalogUpdated`), al arrancar y en una comprobación periódica cada 5 minutos por si se perdió un aviso.
Si falta una versión, pasa a snapshot. Detalle, idempotencia y recuperación:
[`sincronizacion.md` del catálogo](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/docs/sincronizacion.md).

## 6. Despliegue

Cada servicio se levanta con su propio Docker Compose (la aplicación y su PostgreSQL), en la misma computadora. Los
puertos se publican en `127.0.0.1`; el contenedor de turnos llega al catálogo por la IP del gateway de Docker. La app
corre en el emulador (llega por `10.0.2.2`) o en un teléfono por USB (`adb reverse` y `localhost`). Los dos
servicios necesitan la red de ZeroTier para llegar a la cátedra. Los pasos: [`EJECUCION.md`](EJECUCION.md).
