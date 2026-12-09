# Evidencias del enunciado (§11)

Para cada evidencia mínima del §11, el test automatizado que la prueba y, si existe, el pedido de la colección de
Postman que la muestra contra el sistema levantado. Los tests se nombran como `Clase.método` y están en el
repositorio que se indica: **catálogo** ([catalogo-service](https://github.com/MLucentiniProgramacion2/catalogo-service)),
**turnos** ([turnos-service](https://github.com/MLucentiniProgramacion2/turnos-service)) o **app**
([turnos-app-kmp](https://github.com/MLucentiniProgramacion2/turnos-app-kmp)). Todos corren con el build de cada
repositorio ([`EJECUCION.md` §7](EJECUCION.md#7-las-pruebas)).

Los pedidos de Postman se nombran como "colección › carpeta › pedido". La colección de Turnos se corre con el Runner,
en orden; su carpeta 3 crea, confirma y cancela una reserva real en la cátedra.

## 1. Una inicialización desde snapshot

- **Tests:** catálogo `SyncEndToEndIT.conLaBaseVaciaElArranqueHaceElSnapshotYLasConsultasInformanSuVersion` (con la
  base vacía, el arranque hace el snapshot y las consultas informan su versión);
  `ExecuteFullSyncUseCaseImplTest.aplicaElSnapshotYGuardaLaVersionEnUnaSolaTransaccionPedidaAntesDeAbrirla`.
- **Postman:** Catalogo › Sincronizar con snapshot (`POST /api/admin/sync?mode=SNAPSHOT`, administrador) y
  Catalogo › Estado (`GET /api/sync/status`: `lastSuccess.path` = `SNAPSHOT`).
- **Cómo funciona:** [`sincronizacion.md` del catálogo](https://github.com/MLucentiniProgramacion2/catalogo-service/blob/develop/docs/sincronizacion.md).

## 2. Una actualización incremental del catálogo

- **Tests:** catálogo
  `SyncEndToEndIT.unAvisoConRedisUnaVersionAdelanteAplicaPorIncrementalYSeVeEnLaBusquedaYEnLaAgenda`;
  `ApplyIncrementalSyncUseCaseImplTest.variasVersionesSeAplicanEnOrdenUnaTransaccionPorVersion`.
- **Postman:** Catalogo › Sincronizar (`POST /api/admin/sync`, modo normal: `path` = `INCREMENTAL` si la cátedra
  publicó una versión nueva, o `NONE` si la copia está al día) y Catalogo › Estado.

## 3. Recuperación mediante snapshot luego de una discontinuidad

- **Tests:** catálogo `SyncEndToEndIT.conLaCopiaFueraDeLaVentanaDeRedisElAvisoTerminaEnUnSnapshot`,
  `SyncEndToEndIT.siElIncrementalNoPuedeSeguirAMitadDeCaminoConservaLoAplicadoYTerminaEnUnSnapshot`;
  `IncorporateChangesUseCaseImplTest.conLaLocalUnaAntesDeLaMasViejaDisponibleVaSnapshotAunqueExistaElCambio`,
  `IncorporateChangesUseCaseImplTest.siFaltaUnCambioEnElMedioVaSnapshotSinAplicarNada`.
- **Postman:** no hay pedido. Contra la cátedra no se puede provocar: su Redis es de solo lectura.

## 4. Búsquedas resueltas sobre datos locales

- **Tests:** catálogo `SyncEndToEndIT.unAvisoConRedisUnaVersionAdelanteAplicaPorIncrementalYSeVeEnLaBusquedaYEnLaAgenda`
  (la búsqueda ve lo que se aplicó en la copia);
  `ProfessionalControllerIT.duranteUnaSincronizacionSinConfirmarRespondeConLaUltimaCopiaSinBloquearse`;
  `SearchProfessionalsUseCaseImplTest` (el caso de uso solo usa los puertos de la copia local).
- **Postman:** Catalogo › Buscar y Catalogo › Categorías: cada respuesta trae la `catalogVersion` de la copia.

## 5. Filtros por categoría, nombre, estado habilitado y disponibilidad

- **Tests:** catálogo `JpaProfessionalSearchIT.porCategoriaDevuelveSoloLosDeEsaCategoria`,
  `JpaProfessionalSearchIT.elNombreSeBuscaEnElNombreEnElApellidoYCruzandoLosDos`,
  `JpaProfessionalSearchIT.conEnabledFalseDevuelveSoloLosDeshabilitados`,
  `JpaProfessionalSearchIT.losFiltrosSeCombinan`; `ProfessionalControllerIT.filtraPorCategoriaYPorNombre`,
  `ProfessionalControllerIT.conDiaDevuelveLosQueAtiendenEseDia`,
  `ProfessionalControllerIT.laDisponibilidadSeCombinaConEnabled`.
- **Postman:** Catalogo › Buscar (por nombre), Catalogo › Buscar por disponibilidad (día y franja), Catalogo ›
  Categorías habilitadas.

## 6. Una reserva confirmada mediante el flujo REST y Kafka

- **Tests:** turnos `ReservationFlowsIT.unaReservaQueTerminaConfirmada`,
  `ReservationStage3FlowsIT.confirmadaConsultadaListadaYCanceladaConElEventoTardioSinEfecto` (REST de la app, hold y
  confirmación por REST con la cátedra simulada, y el pedido de teléfono, el envío y el resultado por Kafka).
- **Postman:** Turnos › 3. Reserva de punta a punta: Iniciar reserva, Esperar el pedido de teléfono, Informar
  teléfono y Esperar el resultado (`CONFIRMED`), contra la cátedra real.
- **Cómo funciona:** [`reservas.md` de turnos](https://github.com/MLucentiniProgramacion2/turnos-service/blob/develop/docs/reservas.md).

## 7. Una reserva que expira sin completar la información solicitada

- **Tests:** turnos `ReservationFlowsIT.unaReservaQueVenceSinInformarElTelefono`,
  `ReservationStage3FlowsIT.unaReservaQueExpiraLaAppLaVeExpiradaYSePuedeVolverAReservar`,
  `ReservationStage3FlowsIT.unPedidoDeTelefonoQueNoLlegaNuncaTerminaExpiradoPorLaReconciliacion`.
- **Postman:** no hay pedido. A mano: iniciar una reserva (desde la app o con Turnos › 3 › Iniciar reserva) y no
  informar el teléfono; pasado `expiresAt`, el proceso queda `EXPIRED`.

## 8. Consulta y cancelación de una reserva propia, sin acceso cruzado entre usuarios comunes

- **Tests:** turnos `ReservationStage3FlowsIT.otroUsuarioNoVeNiCancelaElProcesoAunqueLaCatedraDevuelvaLaReserva`,
  `ReservationStage3FlowsIT.confirmadaConsultadaListadaYCanceladaConElEventoTardioSinEfecto`,
  `CancelReservationControllerIT.cu10_3a_elProcesoDeOtroUsuarioEs404TambienParaUnAdministrador`,
  `ReservationProcessStatusControllerIT.cu08_2b_elProcesoDeOtroUsuarioEs404IgualQueUnoQueNoExiste`,
  `ReservationPhoneControllerIT.cu06_2b_elProcesoDeOtroUsuarioRespondeIgualQueUnoQueNoExisteYNoSeTocaNada`.
- **Postman:** Turnos › 3: Mis reservas, Cancelar reserva y Cancelar otra vez (propias); Estado del proceso de A
  visto por B, Mis reservas de B (aislamiento), B intenta cancelar la de A y Teléfono de B en el proceso de A
  (`404` o ausente).

## 9. Procesamiento idempotente de un mensaje duplicado

- **Tests:**
  - turnos `ReservationEventListenerIT.cu05_3_1a_elMismoEventoDosVecesSeAplicaUnaSolaVez`,
    `ReservationEventListenerIT.cu07_2_1a_yElTardio_unResultadoDuplicadoYUnoTardioSobreUnFinalNoCambianNada`,
    `ReservationStage3FlowsIT.unAppointmentConfirmedDespuesDeExpiredNoLoReabreYUnDuplicadoNoRepiteEfectos`;
  - catálogo `KafkaCatalogUpdatedIT.elMismoEventoDosVecesPideUnSoloSnapshot`,
    `SyncEndToEndIT.elMismoAvisoOtraVezNoCambiaNada`,
    `SyncEndToEndIT.unAvisoViejoQueLlegaFueraDeOrdenNoCambiaNadaYQuedaRegistrado`.
- **Postman:** un mensaje de Kafka no se puede duplicar desde Postman. La colección muestra la idempotencia de los
  pedidos REST: Turnos › 3 › Repetir la misma reserva (`200` con el mismo proceso), Teléfono repetido (`409`) y
  Cancelar otra vez (`200`).

## 10. Separación efectiva de datos entre los dos servicios

- **Cómo se cumple:** cada servicio tiene su propia base PostgreSQL, con su usuario y su contraseña, en su propio
  Docker Compose; ninguno tiene la configuración de la base del otro. Turnos obtiene la agenda solo por el contrato
  REST del catálogo, con el token de servicio.
- **Tests:** turnos `CatalogoAgendaClientIT.elPedidoLlevaElTokenDeServicioYNoElDeLaCatedraNiElDelUsuario`; catálogo
  `ProfessionalAgendaControllerIT.devuelveElProfesionalSuCategoriaYSusHorariosHabilitadosEnOrdenConLaVersion`. Ningún
  test prueba la ausencia de acceso a la otra base: es estructural.
- **Postman:** Catalogo › Agenda (con el token de servicio) y Turnos › 2. Disponibilidad › Turnos disponibles (turnos
  pide la agenda al catálogo).
- **Propiedad de cada dato:** [`ARQUITECTURA.md` §3](ARQUITECTURA.md#3-propiedad-de-los-datos).

## 11. Rechazo de accesos no autenticados o no autorizados

- **Tests:**
  - turnos `ServiceTokenRejectionIT.sinTokenDa401SinCuerpo`,
    `ServiceTokenRejectionIT.unTokenDeServicioDa403EnLosEndpointsDeUsuario`,
    `ServiceTokenRejectionIT.unUsuarioComunDa403SinCuerpoEnLaConsultaDeAdministrador`,
    `AdminReservationProcessControllerIT.cu12_2a_2b_matrizDeAutorizacion`;
  - catálogo `ServiceTokenAuthorizationIT.sinTokenResponde401`,
    `ServiceTokenAuthorizationIT.conLaFirmaInvalidaResponde401`,
    `ServiceTokenAuthorizationIT.unTokenConFirmaValidaQueNoEsElDeServicioResponde403`,
    `AutorizacionPorRolIT.unTokenSinRolesRecibe403`, `ManualSyncControllerIT.unUsuarioComunRecibe403`.
- **Postman:** Catalogo › Errores (Sin token, Servicio en endpoint de usuario, Usuario en la agenda); Turnos › 5.
  Errores (Sin token, Token inválido, Token de servicio en turnos) y Turnos › 4 › Usuario común en admin.
- **Detalle:** [`SEGURIDAD.md`](SEGURIDAD.md).

## 12. Pruebas automatizadas de los comportamientos principales

| Repositorio | Comando | Tests al cierre (9/12/2026) |
| --- | --- | --- |
| catalogo-service | `./mvnw clean verify` | 583 unitarios y 366 de integración |
| turnos-service | `./mvnw clean verify` | 1058 unitarios y 349 de integración |
| turnos-app-kmp | `./gradlew :composeApp:testDebugUnitTest` | 304 |

GitHub Actions los corre en cada pull request hacia `develop` y `main` y en cada push a `develop`. Las pruebas de
punta a punta de cada servicio son `SyncEndToEndIT` (catálogo) y `ReservationFlowsIT` y `ReservationStage3FlowsIT`
(turnos).
