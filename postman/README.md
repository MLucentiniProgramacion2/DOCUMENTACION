# Colecciones de Postman

Dos colecciones para probar los servicios levantados ([`EJECUCION.md`](../EJECUCION.md)): `Turnos` (usuarios,
disponibilidad, una reserva de punta a punta, administración y errores) y `Catalogo` (búsqueda, categorías,
sincronización, la agenda de servicio y errores). Cada pedido de `Turnos` tiene sus tests; qué evidencia del §11
muestra cada uno está en [`EVIDENCIAS.md`](../EVIDENCIAS.md).

Cubren todos los endpoints de los casos de uso de los dos servicios. No cubren los que trae JHipster en turnos para la
cuenta y la administración de usuarios (`/api/account/**`, `/api/admin/users`, `/api/authorities`), salvo
`GET /api/account`, ni `/management/**` fuera de la salud.

## Importarlas

1. En Postman, *Import* y elegir los dos archivos `.postman_collection.json` de esta carpeta.
2. Crear un *Environment* (por ejemplo, "Local") con las variables de abajo y elegirlo arriba a la derecha.

## Variables del Environment

| Variable | Qué poner |
| --- | --- |
| `turnos` | La URL base de turnos: `http://localhost:8080` |
| `catalogo` | La URL base del catálogo: `http://localhost:8081` |
| `loginA`, `claveA` | Un usuario con `ROLE_ADMIN` (cómo se crea: [`EJECUCION.md` §6](../EJECUCION.md#6-un-administrador-opcional)) |
| `loginB`, `claveB` | Un usuario común, que la colección `Turnos` registra si no existe (carpeta 1). `loginB` tiene un valor por defecto en la colección; `claveB` hay que completarla |
| `userToken`, `userTokenB` | No se completan: los cargan los pedidos de login |
| `serviceToken` | Un token de servicio válido (ver [`CONTRATOS_ENTRE_SERVICIOS.md` §2](../CONTRATOS_ENTRE_SERVICIOS.md#2-token-técnico-de-servicio)), firmado como dice [la sección siguiente](#firmar-el-servicetoken); sin él, los pedidos que lo usan fallan o se saltean |

Ninguna de las dos colecciones trae contraseñas, tokens ni direcciones: todo sale del Environment.

## Firmar el `serviceToken`

Turnos firma un token de servicio nuevo en cada pedido al catálogo y nunca lo muestra. Para Postman se firma uno a mano,
con la misma clave (`JWT_BASE64_SECRET`) y los claims del contrato, y una vida de 24 horas, el máximo que acepta el
catálogo: sirve todo el día. En una terminal parada en `turnos-service`:

```bash
( set -a; . ./.env; set +a
python3 - <<'PY'
import base64, hashlib, hmac, json, os, time
ahora = int(time.time())
claims = {"sub": "turnos-service", "iss": "turnos-service", "aud": ["catalogo-service"],
          "auth": "ROLE_SERVICE", "iat": ahora, "exp": ahora + 86400}
b64 = lambda b: base64.urlsafe_b64encode(b).rstrip(b"=").decode()
cuerpo = b64(json.dumps({"alg": "HS512"}).encode()) + "." + b64(json.dumps(claims).encode())
firma = hmac.new(base64.b64decode(os.environ["JWT_BASE64_SECRET"]), cuerpo.encode(), hashlib.sha512).digest()
print(cuerpo + "." + b64(firma))
PY
)
```

- Los paréntesis cargan el `.env` en una subshell: sus variables no quedan en la terminal. Python lee la clave del
  entorno; no aparece en la línea de comandos ni en el historial, y el script nunca la imprime: imprime solo el token.
- Lo que imprime se pega en `serviceToken` del Environment, **solo en *Current value***: ese valor queda en la
  computadora y no se sincroniza con la nube de Postman.
- El token no se commitea ni se comparte: con él cualquiera consulta la agenda del catálogo durante 24 horas. Al día
  siguiente se firma otro.

## La carpeta 3 de `Turnos` crea una reserva real

**La carpeta 3 crea, confirma y cancela una reserva real en la cátedra**: un hold con el profesional 202, en un turno
libre cerca del final del horizonte de 60 días, con un teléfono ficticio, y al final la cancela. Necesita ZeroTier,
el catálogo y Kafka. Si el usuario A ya tiene una reserva en curso, iniciar la reserva responde `409
RESERVATION_IN_PROGRESS` y el resto de la carpeta falla: hay que esperar a que venza o terminarla.

## Orden en el Runner

1. **`Turnos`, entera y en orden**, con el *Collection Runner*: 0. Salud, 1. Usuarios (registra a B y carga los
   tokens), 2. Disponibilidad (elige los turnos), 3. Reserva de punta a punta, 4. Administración y 5. Errores. La
   carpeta 3 depende de la 2 y la 4 de la 3. Los pedidos que esperan un evento de Kafka se repiten solos cada 2 s
   hasta ver el estado esperado.
2. **`Catalogo`**, después: usa el `userToken` que cargó `Turnos` (o el de su pedido Login, que se puede correr
   primero). "Sincronizar con snapshot" vuelve a cargar la copia entera desde la cátedra.
