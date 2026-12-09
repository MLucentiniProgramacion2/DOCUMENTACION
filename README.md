# DOCUMENTACION

**Proyecto integrador · Programación II 2026 · Universidad de Mendoza**

Máximo Lucentini

Documentación general del sistema de reserva de turnos con profesionales. El sistema está formado por una app Android (Kotlin Multiplatform) y dos servicios backend en Java, cada uno con su propia base de datos PostgreSQL, que se integran con el servicio de la cátedra por REST, Redis y Kafka.

## Repositorios del sistema

| Repositorio | Contenido |
| --- | --- |
| [catalogo-service](https://github.com/MLucentiniProgramacion2/catalogo-service) | Servicio de catálogo: copia local de categorías, profesionales y horarios, sincronizada con la cátedra, y búsqueda sobre esos datos |
| [turnos-service](https://github.com/MLucentiniProgramacion2/turnos-service) | Servicio de turnos: usuarios, autenticación (emite el JWT), disponibilidad y proceso de reserva |
| [turnos-app-kmp](https://github.com/MLucentiniProgramacion2/turnos-app-kmp) | App Android en Kotlin Multiplatform |
| DOCUMENTACION (este repositorio) | Documentación general del sistema |

## La documentación que pide el enunciado (§12)

| Pide | Dónde está |
| --- | --- |
| README con requisitos, configuración y pasos para ejecutar | El README de cada repositorio ([turnos](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/README.md), [catálogo](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/README.md), [app](https://github.com/MLucentiniProgramacion2/turnos-app-kmp/blob/develop/README.md)) y, para el sistema completo, [EJECUCION.md](EJECUCION.md) |
| Diagrama de arquitectura | [ARQUITECTURA.md](ARQUITECTURA.md) |
| Contratos entre los dos servicios | [CONTRATOS_ENTRE_SERVICIOS.md](CONTRATOS_ENTRE_SERVICIOS.md) |
| Modelo de datos de cada servicio | [Turnos](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/docs/modelo-de-datos.md) y [catálogo](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/docs/modelo-de-datos.md) |
| Estrategia de sincronización completa e incremental | [sincronizacion.md](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/docs/sincronizacion.md) del catálogo |
| Estrategia de idempotencia y recuperación | Catálogo: [sincronizacion.md §5 y §8](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/docs/sincronizacion.md). Turnos: [reservas.md §4 y §6](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/docs/reservas.md) |
| Decisiones de seguridad, autenticación y autorización | [SEGURIDAD.md](SEGURIDAD.md) |
| Instrucciones para correr las pruebas | La sección "Tests" de cada README, resumida en [EJECUCION.md §7](EJECUCION.md#7-las-pruebas) |

Para la presentación: [EVIDENCIAS.md](EVIDENCIAS.md) dice qué test y qué pedido de Postman prueban cada evidencia del
§11, y [postman/](postman/README.md) tiene las colecciones para probar los servicios levantados.

## Dónde está cada documentación

**En este repositorio**, lo que abarca a todo el sistema o a más de un componente:

| Documento | Contenido |
| --- | --- |
| [PLAN_DE_TRABAJO.md](PLAN_DE_TRABAJO.md) | Las cuatro etapas del proyecto |
| [CRONOGRAMA.md](CRONOGRAMA.md) | Las tareas de cada día |
| [ARQUITECTURA.md](ARQUITECTURA.md) | Diagrama con la app, los dos servicios, sus bases y las integraciones con la cátedra; responsabilidades y propiedad de los datos |
| [CONTRATOS_ENTRE_SERVICIOS.md](CONTRATOS_ENTRE_SERVICIOS.md) | Operaciones que turnos consume del catálogo, DTO, autenticación (token técnico de servicio y JWT de usuario) y errores |
| [SEGURIDAD.md](SEGURIDAD.md) | Identidades y tokens, cómo se cumple cada punto de seguridad del enunciado y las limitaciones |
| [EJECUCION.md](EJECUCION.md) | Orden y pasos para levantar los dos servicios y la app juntos, correr las pruebas y apagar todo |
| [EVIDENCIAS.md](EVIDENCIAS.md) | Las evidencias del §11, cada una con sus tests y su pedido de Postman |
| [postman/](postman/README.md) | Colecciones de Postman de turnos y del catálogo |

**En cada repositorio**, la documentación específica de ese servicio o de la app:

- README con requisitos, configuración, ejecución y cómo correr los tests;
- casos de uso (`docs/use-cases/`);
- decisiones técnicas como ADR (`docs/adr/`);
- modelo de datos del servicio (`docs/modelo-de-datos.md`);
- estrategias propias del servicio: sincronización completa e incremental en el catálogo (`docs/sincronizacion.md`), y
  máquina de estados de la reserva en turnos, con su idempotencia y recuperación (`docs/reservas.md`).
