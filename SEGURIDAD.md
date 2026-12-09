# Seguridad del sistema

Cómo se autentica y se autoriza cada comunicación del sistema, cómo se cumple cada punto del §9 del enunciado y qué
limitaciones quedan. Responde al punto del §12: "una descripción de las decisiones de seguridad, autenticación y
autorización".

Los tests se nombran como `Clase.método` y están en el repositorio que se indica: **turnos**
([turnos-service](https://github.com/MLucentiniProgramacion2/turnos-service)), **catálogo**
([catalogo-service](https://github.com/MLucentiniProgramacion2/catalogo-service)) o **app**
([turnos-app-kmp](https://github.com/MLucentiniProgramacion2/turnos-app-kmp)).

## 1. Identidades y tokens

| Token | Quién lo emite | Quién lo usa | Qué lleva | Detalle |
| --- | --- | --- | --- | --- |
| **JWT de usuario** | turnos, al hacer login (`POST /api/authenticate`) | la app, con los dos servicios | `sub` = login, `auth` = roles, `userId` = id interno; vence a las 24 h | [Contratos §3](CONTRATOS_ENTRE_SERVICIOS.md#3-jwt-de-usuario), ADR 0003 de turnos |
| **Token técnico de servicio** | turnos, uno nuevo por pedido | turnos, solo hacia `/api/service/**` del catálogo | `ROLE_SERVICE` sin roles de usuario, `aud` = `catalogo-service`, `iss` = `turnos-service`; turnos lo emite de 5 min y el catálogo acepta hasta 24 h | [Contratos §2](CONTRATOS_ENTRE_SERVICIOS.md#2-token-técnico-de-servicio), ADR 0005 de turnos y ADR 0007 del catálogo |
| **JWT técnico de la cátedra** | la cátedra | los dos servicios, hacia la API de la cátedra | La cuenta de integración | Solo en el entorno de cada servicio; nunca llega a la app ni a un log |

Los dos tokens propios se firman con **HS512** y la misma clave (`JWT_BASE64_SECRET`, en el entorno de los dos
servicios). Como la firma no dice qué clase de token es, cada endpoint exige la suya: un token de servicio da `403`
en cualquier endpoint de usuario, y un token de usuario da `403` en el endpoint de servicio. Todo token necesita
`exp`: sin él, `401` (el validador por defecto de Spring dejaba pasar un token sin vencimiento).

**Entre servicios se usa un JWT técnico, no el del usuario** (decisión que pide el §9):

- **Identidad:** el token dice que llama turnos (`iss`, `sub`) y para quién es (`aud`); un token de usuario robado no
  sirve en el endpoint de servicio.
- **Autorización:** el catálogo autoriza la operación de servicio por `ROLE_SERVICE`, `aud`, `iss` y vida acotada; los
  permisos del usuario los aplica turnos antes de llamar.
- **Trazabilidad:** turnos manda el login del usuario en `X-User-Login`, solo para el log del catálogo (no autoriza
  nada).
- **Validación:** en todos los casos se validan firma, vigencia y permisos.

## 2. Cada punto del §9

| §9 pide | Cómo se cumple | Dónde está probado |
| --- | --- | --- |
| Registro e inicio de sesión desde la app | La app usa `POST /api/register` y `POST /api/authenticate` de turnos (JHipster) | turnos `RegistroUsuarioIT.registroValidoQuedaActivoConSoloRoleUserAunqueElPedidoMandeOtraCosa`, `AuthenticateControllerIT.testAuthorize`; app `LoginViewModelTest.aSuccessfulLoginSavesTheSessionAndLeavesThePasswordEmpty`, `RegisterViewModelTest` |
| Contraseñas con hashing y fuera de respuestas y logs | BCrypt; ninguna respuesta trae la contraseña; el log de `dev` registra tipos, no valores; la app la saca del estado al mandar el pedido | turnos `RegistroUsuarioIT.elRegistroGuardaLaContrasenaConBCryptYNoEnTexto`, `RegistroUsuarioIT.elRegistroNoDejaElEmailNiLosNombresNiLaContrasenaEnElLog`, `LoggingAspectTest.enterDoesNotLogPasswordsOrPersonalDataPassedAsArguments`; app `LoginViewModelTest.thePasswordLeavesTheStateAsSoonAsTheRequestIsSent`, `RegisterValidationTest.thePasswordsAreNotInToString` |
| Emitir un JWT al autenticar | Turnos lo emite con HS512 | turnos `JwtUsuarioIT.loginEmiteTokenConSubAuthYUserIdDelUsuarioYSinAudNiIss`, `AuthenticateControllerIT.testAuthorizeFails` |
| Exigir y validar el JWT en las APIs protegidas | Los dos servicios son resource servers de Spring Security: firma, vigencia y `exp` obligatorio; sin token o inválido, `401` sin cuerpo | turnos `ServiceTokenRejectionIT.sinTokenDa401SinCuerpo`, `ServiceTokenRejectionIT.unTokenSinExpDa401AunqueEsteFirmado`; catálogo `JwtValidacionIT.unTokenDeUsuarioSinExpResponde401`, `ServiceTokenAuthorizationIT.conLaFirmaInvalidaResponde401`, `ServiceTokenAuthorizationIT.conUnTokenVencidoResponde401` |
| JWT en la comunicación entre servicios | Token técnico de servicio (sección 1) | turnos `ServiceTokenIssuerTest.llevaLosClaimsDelContratoYNadaDeUnUsuario`; catálogo `ServiceTokenAuthorizationIT.elTokenDeServicioDeTurnosPasa`, `ServiceTokenAuthorizationManagerTest.unTokenQueNoCumpleAlgunaCondicionNoPasa` |
| Autorizar cada operación según la identidad | Reglas por ruta y rol (`/api/**` usuario o admin, `/api/admin/**` admin, `/api/service/**` servicio); dentro de turnos, cada proceso se busca por su dueño | turnos `ServiceTokenRejectionIT.unUsuarioComunDa403SinCuerpoEnLaConsultaDeAdministrador`; catálogo `AutorizacionPorRolIT.unTokenSinRolesRecibe403`, `ManualSyncControllerIT.unUsuarioComunRecibe403` |
| Ningún usuario ve, modifica ni cancela lo de otro | Toda consulta de turnos filtra por el `userId` del token; un proceso ajeno responde `404`, igual que uno que no existe | turnos `ReservationStage3FlowsIT.otroUsuarioNoVeNiCancelaElProcesoAunqueLaCatedraDevuelvaLaReserva`, `CancelReservationControllerIT.cu10_3a_elProcesoDeOtroUsuarioEs404TambienParaUnAdministrador`, `ReservationProcessStatusControllerIT.cu08_2b_elProcesoDeOtroUsuarioEs404IgualQueUnoQueNoExiste`, `ReservationPhoneControllerIT.cu06_2b_elProcesoDeOtroUsuarioRespondeIgualQueUnoQueNoExisteYNoSeTocaNada` |
| Proteger los endpoints que no son públicos | Públicos solo el registro y el login de turnos, `/management/health` y `/management/info` (y `/.well-known/oauth-protected-resource`, sección 3). Lo demás pide token: `/management/**` y la documentación de la API, de administrador | turnos `ServiceTokenRejectionIT.managementInfoSigueSiendoPublica` y los `sinToken…401` de cada `*ControllerIT`; catálogo `ProfessionalControllerIT.sinTokenResponde401` |
| No confiar en identificadores enviados por el cliente | La identidad sale del token; ningún pedido acepta un id de usuario ni de integración (el `groupId` lo da el JWT técnico) | turnos `ReservationProcessControllerIT.cu04_laIdentidadSaleDelTokenUnUserIdEnElCuerpoSeIgnora`, `JwtUsuarioIT.securityUtilsDevuelveElIdDelUsuarioDesdeElToken` |
| Proteger la comunicación entre la app y los servicios | **A medias:** JWT en cada pedido, pero HTTP sin TLS (sección 3). La app solo acepta HTTP hacia el host local | app `ApiConfigTest.onlyHttpToTheComputerOrHttpsToAnyHostIsAllowed` |
| Autenticar la comunicación entre servicios | El catálogo valida firma, vigencia, rol, `aud`, `iss` y vida del token de servicio | catálogo `ServiceTokenAuthorizationIT.unTokenConFirmaValidaQueNoEsElDeServicioResponde403`, `ServiceTokenAuthorizationIT.elTokenDeServicioRecibe403EnLosEndpointsDeUsuario` |
| Externalizar credenciales, tokens y secretos | Todo por variables de entorno (`.env`, ignorado por Git y fuera de la imagen); los `.env.example` no tienen valores. Sin la variable, el servicio no arranca | turnos y catálogo `CatedraApiPropertiesTest.sinTokenNoArranca`; catálogo `CatedraRedisPropertiesTest.sinAlgunDatoNoArranca` |
| No exponer secretos en código, respuestas ni logs | Las propiedades con secretos los ocultan en `toString()` y en los endpoints de Actuator; el JWT nunca va a un log, ni en la app | turnos `ActuatorSecretsIT.niElTokenDeLaCatedraNiLaClaveDelJwtSalenPorActuator`, `CatedraApiPropertiesTest.toStringNoMuestraElToken`; catálogo `CatedraTokenExposureIT.envMuestraLaPropiedadSinElToken`, `CatedraRedisPropertiesTest.toStringNoMuestraNiLaContrasenaNiElUsuario`; app `AuthApiServiceTest.theTokenOfARejectedRequestDoesNotAppearInTheLogNorInTheErrorNorInAnyMessage`, `SessionStoreTest.theTokenIsNotInToString` |
| CORS según los clientes permitidos | El único cliente es la app Android, que no es un navegador: **ningún origen permitido**, en ningún perfil, en los dos servicios | turnos y catálogo `CorsSinOrigenesIT`, `CorsPorPerfilTest.unPreflightNoRecibeAccessControlAllowOriginEnNingunPerfil` |
| Validar los datos en cada límite | REST: Bean Validation con `400 VALIDATION_ERROR`, sin repetir el valor recibido. Kafka: un mensaje roto se descarta sin trabar la partición. Headers: el firewall de Spring Security, con `400` | turnos `ReservationProcessControllerIT.cu04_2b_sinUnCampoEsUn400DeValidacionConElCampo`, `ReservationEventListenerIT.cu05_2a_unMensajeRotoNoTrabaLaParticionNiSeRegistra`, `ExceptionTranslatorIT.unHeaderQueRechazaElFirewallEsUn400QueNoRepiteElValor`; catálogo `ProfessionalControllerIT.variosParametrosInvalidosDanUnFieldErrorCadaUno`, `KafkaCatalogUpdatedIT.losMensajesRotosSeDescartanYElSiguienteSeProcesa`, `ProfessionalAgendaControllerIT.unLoginConSaltoDeLineaLoRechazaElFirewallConUn400SinRepetirloNiLoguearlo` |
| Documentar decisiones y limitaciones | Este documento y los ADR de cada servicio | — |
| Rol administrador (opcional) | Turnos: consulta de solo lectura de los procesos de todos (`/api/admin/reservation-processes`, sin teléfono ni nombres). Catálogo: la sincronización manual. En los endpoints comunes, un administrador ve solo lo suyo | turnos `AdminReservationProcessControllerIT.cu12_2a_2b_matrizDeAutorizacion`, `AdminReservationProcessControllerIT.dpt14_unAdministradorEnLosEndpointsComunesVeSoloLoSuyo`; catálogo `ManualSyncControllerIT.unUsuarioComunRecibe403` |

Los `401` y `403` de los dos servicios van **sin cuerpo**: quien llama decide por el status y no recibe ningún detalle
del rechazo (turnos `ServiceTokenRejectionIT`, catálogo `ServiceTokenAuthorizationIT`).

## 3. Limitaciones

### HTTP sin TLS

El tráfico entre la app y los servicios, y entre turnos y el catálogo, va por **HTTP**. Lo que lo atenúa:

- el tráfico no sale de la computadora (emulador) ni del cable (teléfono por USB con `adb reverse`);
- los puertos se publican solo en `127.0.0.1` (y el del catálogo, también en la IP del gateway de Docker, para el
  contenedor de turnos); nunca en `0.0.0.0`, que los abriría también en la red de ZeroTier;
- la app solo acepta URL `http` hacia `10.0.2.2` y `localhost`. Lo controla `ApiConfig`, porque el motor CIO de Ktor
  no respetó la regla de cleartext de `network_security_config.xml` (medido);
- el JWT vive solo en memoria y dura 24 h.

Qué haría falta para pasar a TLS:

- **en los servicios:** un certificado y `server.ssl` en el perfil `prod` (el `application-prod.yml` de JHipster trae
  el ejemplo comentado), o un proxy con TLS delante. No se probó;
- **en la app** (leído en la documentación y el código de Ktor, no medido): el servidor tiene que ofrecer TLS 1.2,
  porque el cliente TLS de CIO no tiene TLS 1.3. Con un certificado de una CA pública, CIO usa sin configuración el
  gestor de confianza del sistema. Con una CA propia, hay que dársela al motor en el código
  (`engine { https { trustManager = ... } }`). Que CIO tome los `trust-anchors` de `network_security_config.xml` no
  está verificado: con la regla de cleartext no lo hizo. Detalle en DPA-11 de la app.

### Secretos en el entorno

Los secretos (`JWT_BASE64_SECRET`, el JWT técnico de la cátedra, la contraseña de Redis y las de las bases) están en el
`.env` de cada servicio, que Git ignora y que no entra en la imagen de Docker (`.dockerignore` en lista blanca). Quien
tenga acceso a Docker en la computadora puede leer el entorno de un contenedor. No hay un gestor de secretos.

### Una clave HS512 compartida

Con HS512 los dos servicios comparten la clave: la vida corta limita un **token** filtrado, no una **clave** filtrada,
con la que se puede firmar cualquier token (también uno de servicio). RS256 (turnos firma con la clave privada y el
catálogo valida con la pública) se descartó por costo (ADR 0003 de los dos servicios). Un token de servicio copiado
sirve en el catálogo hasta 24 horas; la firma, `aud`, `iss` y el rol lo limitan al endpoint de servicio.

### El JWT en memoria en la app

La app guarda el JWT solo en memoria (DPA-03): no queda en el teléfono, pero al cerrarla hay que volver a iniciar
sesión. Pide el token sin "recordarme" (24 h). Guardarlo cifrado en Android quedó fuera de alcance.

### `/.well-known/oauth-protected-resource`

Spring Security 7 publica este endpoint en los dos servicios por estar configurados como resource server; no hay
código propio. Medido: responde `200` sin token, con la URL del servicio, `bearer_methods_supported: ["header"]` y
`tls_client_certificate_bound_access_tokens: true`, aunque no hay TLS ni certificados de cliente. No expone secretos;
el último campo no describe el sistema real.

### CORS

Ningún origen está permitido. Un preflight no recibe ningún header `Access-Control-*`: en turnos responde `200` sin
ellos, y en el catálogo, a un endpoint protegido, lo corta la seguridad con `401`. En los dos casos un navegador no
deja leer la respuesta. Para usar el sistema desde una aplicación web habría que permitir su origen.

### El login revela si un usuario existe

El `401` de `POST /api/authenticate` (JHipster) dice en el `detail` si el usuario no existe o si la contraseña es
incorrecta (medido), y el registro avisa si el login ya está en uso. La app nunca muestra el `detail`.

### Kafka sin credenciales propias

El acceso a Kafka no lleva credenciales en la configuración de los servicios: lo da la red de ZeroTier de la cátedra.
Los topics son los de la cuenta técnica (llevan su `groupId`), y cada servicio usa su propio consumer group.
