# Wiki Técnica

## 1) Justificación de la estructura de carpetas

El proyecto está organizado como un **monolito modular** en Django, separando el dominio por **bounded contexts** (apps). Cada app mantiene una estructura consistente (presentación + aplicación/servicios + dominio/modelos), lo que facilita mantener SRP y evita acoplamientos accidentales.

### Raíz del proyecto

- `manage.py`: punto de entrada para comandos de Django.
- `db.sqlite3`: base de datos local de desarrollo.
- `config/`: configuración del proyecto (settings, urls, ASGI/WSGI) y vistas web para la UI.
- `common/`: utilidades compartidas (por ejemplo, excepciones de dominio) para evitar duplicación entre apps.
- `templates/`: HTML de la UI (flujo simple para probar el API desde navegador).

### Apps (módulos de negocio)

Cada app representa un subdominio y agrupa su lógica:

- `accounts/`: usuarios, autenticación (registro/login).
- `market/`: publicaciones y pedidos (incluye creación de pedido y aceptación por vendedor).
- `payments/`: pagos y autorización de pago (incluye integración a pasarela vía factory).
- `transactions/`: transacciones derivadas de pagos (builder para asegurar consistencia 1:1 con pedido).
- `notifications/`: notificaciones y su consulta/marcado como leída.
- `geo/`, `trust/`, `ratings/`: módulos auxiliares del dominio (modelos y vistas mínimas según avance).

### Capas dentro de las apps (patrón repetido)

- `models.py`: entidades del dominio (ORM).
- `serializers.py` (y/o `api/serializers.py`): DTOs de entrada/salida para la API (sin lógica de negocio).
- `api_views.py` / `views.py`: capa de presentación DRF (control HTTP).
- `services.py`: orquestación de casos de uso (lógica de negocio).
- `builders.py` / `infra/factories.py`: patrones creacionales para agregados complejos o variantes de lógica.
- `urls.py`: endpoints del módulo.
- `migrations/`: migraciones del esquema.

Esta separación permite:

- **SRP**: las Views manejan HTTP, los Serializers validan estructura/datos, y los Services contienen reglas del negocio.
- **Testabilidad**: la lógica principal queda en servicios/builders, fácil de probar sin HTTP.
- **Escalabilidad organizacional**: equipos pueden trabajar por app con menor conflicto.


## 2) Diagrama de secuencia (funcionalidad más compleja)

Funcionalidad seleccionada: **Creación de Pedido** (agregado `Pedido` + `PedidoItem`s) con cálculo de total en backend y notificación al vendedor.

- Endpoint típico: `POST /api/pedidos` (también existe alias `POST /pedidos`).
- Capa de presentación: `PedidoCreateAPIView`.
- Orquestación: `OrderService.create_order`.
- Construcción del agregado: `PedidoBuilder.build`.
- Notificación: `NotificacionService.enviar` → `NotificacionFactory.crear`.

### Diagrama (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente (UI/HTTP)
    participant API as DRF PedidoCreateAPIView
    participant InSer as PedidoCreateInputSerializer
    participant OS as OrderService
    participant PB as PedidoBuilder
    participant DB as Base de datos (ORM)
    participant NS as NotificacionService
    participant NF as NotificacionFactory

    Cliente->>API: POST /api/pedidos {telefono, publicacion_id|publicacion_ids, total?}
    API->>InSer: serializer.is_valid(raise_exception=True)
    InSer-->>API: validated_data

    API->>OS: create_order(user, telefono, publicacion_id?, publicacion_ids?, total?)
    note over OS: El total se ignora/calcula en backend

    OS->>PB: for_user(user)
    OS->>PB: with_telefono(telefono)
    OS->>PB: with_publicacion_id(publicacion_id)
    OS->>PB: with_publicacion_ids(publicacion_ids)
    OS->>PB: build()

    PB->>DB: Consultar publicaciones (validar existen)
    PB->>PB: Calcular cantidades (ids repetidos)
    PB->>PB: Calcular total backend (sumatoria)
    PB->>DB: Crear Pedido
    PB->>DB: Crear PedidoItem(s)
    DB-->>PB: Pedido creado

    PB-->>OS: Pedido

    OS->>NS: enviar(usuario=vendedor, tipo="pedido", mensaje=...)
    NS->>NF: crear(usuario, tipo, mensaje)
    NF->>DB: INSERT Notificacion
    DB-->>NF: Notificacion
    NF-->>NS: Notificacion
    NS-->>OS: Notificacion

    OS-->>API: Pedido
    API-->>Cliente: 201 Created + PedidoOutputSerializer

    alt Publicación no existe
        PB-->>OS: NotFoundError
        OS-->>API: NotFoundError
        API-->>Cliente: 404 {"detail": "..."}
    else Regla de negocio inválida (ej. teléfono vacío)
        PB-->>OS: ValidationError
        OS-->>API: ValidationError
        API-->>Cliente: 400 {"detail": "..."}
    end
```


## 3) Preparación para un API Gateway (visión de escalabilidad)

El sistema está razonablemente preparado para operar detrás de un **API Gateway** porque:

### 3.1 API stateless y autenticación

- La API se consume vía HTTP y se apoya en autenticación basada en token (JWT en `accounts/services.py` y `IsAuthenticated` en endpoints protegidos), lo cual favorece el **escalado horizontal** (múltiples instancias) al no depender de sesión en memoria.

### 3.2 Enrutamiento claro y prefijo `/api/`

- En [config/urls.py](../config/urls.py) existen rutas bajo `/api/` para los módulos principales, lo que permite al Gateway:
  - rutar `/api/accounts/*`, `/api/market/*`, etc. (o directamente `/api/*` hacia el backend)
  - aplicar políticas (rate limit, auth, caching) por prefijo.
- También existen “aliases” sin prefijo (ej. `/login`, `/pedidos`). Esto es útil para pruebas/UX local; si se desea una integración más estándar con Gateway, se recomienda promover `/api/...` como única superficie pública.

### 3.3 Separación por módulos (camino a microservicios)

- Cada app contiene sus modelos/servicios/endpoints, lo que facilita una evolución a microservicios si el proyecto lo requiere:
  - `accounts` como servicio de identidad
  - `market` como servicio de pedidos/publicaciones
  - `payments` como servicio de pagos
  - `notifications` como servicio de notificaciones

En un escenario futuro, el Gateway podría:

- Reescribir/rutar `POST /api/pedidos` a un servicio `market`.
- Reescribir/rutar `POST /api/pagos` a un servicio `payments`.
- Centralizar observabilidad (tracing), cuotas y políticas.

### 3.4 Contratos de error y consistencia

- El código ya usa excepciones de dominio (`ValidationError`, `NotFoundError`, `ConflictError`, etc.) que se traducen a HTTP en las APIViews.
- Recomendación de estandarización (para facilitar gateway + clientes): mantener un contrato consistente, por ejemplo:
  - `{"detail": "mensaje"}` para errores
  - o un esquema `{ "error": {"code": "...", "message": "..."} }`

### 3.5 Versionamiento (siguiente paso natural)

- El Gateway facilita versionamiento (`/api/v1/...`). El proyecto ya tiene el prefijo `/api/`, por lo que migrar a `/api/v1/` es un cambio mecánico en rutas/rewrites.


## Referencias rápidas del código

- URLs del proyecto: [config/urls.py](../config/urls.py)
- Crear pedido (presentación): [market/api_views.py](../market/api_views.py)
- Crear pedido (servicio): [market/services.py](../market/services.py)
- Builder de Pedido: [market/builders.py](../market/builders.py)
- Pagos (servicio + factory de gateway): [payments/services.py](../payments/services.py), [payments/gateways.py](../payments/gateways.py)
- Notificaciones (service + factory): [notifications/services.py](../notifications/services.py), [notifications/infra/factories.py](../notifications/infra/factories.py)
