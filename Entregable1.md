## 1) Justificación de la estructura de carpetas

El proyecto está organizado como un **monolito modular** en Django, separando el dominio por **bounded contexts** (apps). Cada app representa un subdominio del sistema y mantiene una estructura consistente por capas, lo que reduce acoplamiento y facilita la evolución del proyecto.

### 1.1 Raíz del proyecto

- [manage.py](manage.py): punto de entrada para comandos de Django.
- `db.sqlite3`: base de datos local de desarrollo.
- [config/](config/): configuración del proyecto (settings, urls, ASGI/WSGI) y vistas web.
- [common/](common/): utilidades compartidas (por ejemplo, excepciones de dominio) para evitar duplicación entre apps.
- [templates/](templates/): HTML para UI mínima de soporte/pruebas.

### 1.2 Apps (módulos de negocio)

Las apps principales del dominio son:

- `accounts/`: usuarios y autenticación (registro/login).
- `market/`: publicaciones y pedidos (creación, detalle y aceptación por vendedor).
- `payments/`: pagos y autorización (incluye selección de gateway por Factory).
- `transactions/`: transacciones derivadas de pagos (garantiza consistencia 1:1 con pedido).
- `notifications/`: notificaciones (consulta del usuario y marcado como leída).

Apps auxiliares (Próximos avances):

- `geo/`, `trust/`, `ratings/`: módulos con modelos/admin/tests y vistas mínimas.

### 1.3 Capas dentro de las apps: `api/`, `domain/`, `infra/`

A partir del requerimiento de arquitectura por capas, cada app mantiene (cuando aplica) esta estructura:

- `api/` (Presentación)
  - `api_views.py`: controladores HTTP con DRF (APIView) y traducción de errores a HTTP.
  - `serializers.py`: DTOs de entrada/salida para la API (validación de forma/estructura).

- `domain/` (Negocio)
  - `services.py`: casos de uso (orquestación y reglas de negocio).
  - `builders.py`: patrones creacionales para construir agregados complejos.

- `infra/` (Infraestructura)
  - `gateways.py`, `factories.py` u otros adaptadores para integrar variantes o dependencias externas.

Esta separación permite:

- **SRP**: la lógica HTTP se limita a `api/`; el dominio vive en `domain/`; integraciones se aíslan en `infra/`.
- **Testabilidad**: los casos de uso (servicios/builders) se prueban sin necesidad de HTTP.
- **Escalabilidad organizacional**: equipos pueden trabajar por app con menos conflicto.
- **Evolución a microservicios**: cada app ya encapsula su dominio + capa de entrada + infraestructura.

### 1.4 Mapeo actual

- `accounts/`
  - [accounts/api/api_views.py](accounts/api/api_views.py), [accounts/api/serializers.py](accounts/api/serializers.py)
  - [accounts/domain/services.py](accounts/domain/services.py)

- `market/`
  - [market/api/api_views.py](market/api/api_views.py), [market/api/serializers.py](market/api/serializers.py)
  - [market/domain/services.py](market/domain/services.py), [market/domain/builders.py](market/domain/builders.py)
  - [market/infra/](market/infra/) (presente; actualmente sin adaptadores)

- `payments/`
  - [payments/api/api_views.py](payments/api/api_views.py), [payments/api/serializers.py](payments/api/serializers.py)
  - [payments/domain/services.py](payments/domain/services.py)
  - [payments/infra/gateways.py](payments/infra/gateways.py) (Factory + Gateways)

- `notifications/`
  - [notifications/api/api_views.py](notifications/api/api_views.py), [notifications/api/serializers.py](notifications/api/serializers.py)
  - [notifications/domain/services.py](notifications/domain/services.py)
  - [notifications/infra/factories.py](notifications/infra/factories.py)

- `transactions/`
  - [transactions/domain/builders.py](transactions/domain/builders.py)
  - [transactions/api/](transactions/api/) y [transactions/infra/](transactions/infra/) existen para mantener consistencia de estructura (actualmente sin implementación en esas capas).

---

## 2) Diagrama de secuencia (funcionalidad más compleja)

Funcionalidad seleccionada: **Creación de Pedido** (agregado `Pedido` + `PedidoItem`) con cálculo del total en backend y envío de notificación al vendedor.

- Presentación (DRF): [market/api/api_views.py](market/api/api_views.py) → `PedidoCreateAPIView`
- DTO de entrada: [market/api/serializers.py](market/api/serializers.py) → `PedidoCreateInputSerializer`
- Caso de uso: [market/domain/services.py](market/domain/services.py) → `OrderService.create_order`
- Builder: [market/domain/builders.py](market/domain/builders.py) → `PedidoBuilder.build`
- Notificación: [notifications/domain/services.py](notifications/domain/services.py) → `NotificacionService.enviar` → [notifications/infra/factories.py](notifications/infra/factories.py)

### 2.1 Diagrama

<img width="632" height="738" alt="image" src="https://github.com/user-attachments/assets/d6db324c-2f32-4d3f-9059-9d0def1a0c1a" />


```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente (HTTP)
    participant API as DRF PedidoCreateAPIView (market/api)
    participant InSer as PedidoCreateInputSerializer (market/api)
    participant OS as OrderService (market/domain)
    participant PB as PedidoBuilder (market/domain)
    participant DB as ORM (Django)
    participant NS as NotificacionService (notifications/domain)
    participant NF as NotificacionFactory (notifications/infra)

    Cliente->>API: POST /.../pedidos {telefono, publicacion_id|publicacion_ids, total?}
    API->>InSer: is_valid(raise_exception=True)
    InSer-->>API: validated_data

    API->>OS: create_order(user, telefono, publicacion_id?, publicacion_ids?, total?)
    note over OS: El total se ignora y se calcula en backend

    OS->>PB: for_user(user)
    OS->>PB: with_telefono(telefono)
    OS->>PB: with_publicacion_id(publicacion_id)
    OS->>PB: with_publicacion_ids(publicacion_ids)
    OS->>PB: build()

    PB->>DB: Consultar publicaciones (validar existen)
    PB->>PB: Contabilizar cantidades (ids repetidos)
    PB->>PB: Calcular total (sumatoria)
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
    API-->>Cliente: 201 + PedidoOutputSerializer

    alt Publicación no existe
        PB-->>OS: NotFoundError
        OS-->>API: NotFoundError
        API-->>Cliente: 404 {"detail": "..."}
    else Regla inválida (ej. teléfono vacío)
        PB-->>OS: ValidationError
        OS-->>API: ValidationError
        API-->>Cliente: 400 {"detail": "..."}
    end
```

---

## 3) Preparación para un API Gateway (visión de escalabilidad)

El sistema está preparado para operar detrás de un **API Gateway** porque ya cumple varios principios clave para escalado y desacoplamiento.

### 3.1 API stateless + autenticación

- La comunicación es HTTP y la autenticación se basa en tokens (JWT). Esto favorece el **escalado horizontal** (múltiples instancias), ya que el backend no depende de sesiones en memoria.
- Configuración actual en [config/settings.py](config/settings.py): DRF usa `TokenAuthentication` y `JWTAuthentication` (SimpleJWT).

### 3.2 Separación por dominios (apps) y rutas

- La separación por apps permite enrutar por responsabilidad (accounts/market/payments/notifications). Un Gateway puede:
  - aplicar rate limits por endpoint,
  - centralizar autenticación/autorización,
  - agregar logging/tracing,
  - habilitar caching donde aplique.
- Enrutamiento central en [config/urls.py](config/urls.py): `accounts`, `market` y `payments` están incluidos tanto en rutas "alias" (sin prefijo) como bajo `/api/`; `notifications` solo está bajo `/api/`.

### 3.3 Capas listas para extracción (camino a microservicios)

La estructura `api/domain/infra` permite extraer un dominio a un servicio independiente con cambios mínimos:

- `api/` se reemplaza por otra interfaz (REST, gRPC, colas), sin tocar reglas de negocio.
- `domain/` contiene la lógica estable del negocio.
- `infra/` encapsula gateways/factories (por ejemplo, `payments/infra/gateways.py`) para reemplazar implementaciones sin afectar el dominio.

Ejemplo de evolución:

- `market` podría convertirse en “Order Service”.
- `payments` en “Payment Service”.
- `notifications` en “Notification Service”.

El Gateway solamente reescribiría/rutearía:

- `POST /api/pedidos` → `market`
- `POST /api/pagos` → `payments`
- `GET/POST /api/notificaciones` → `notifications`

### 3.4 Consistencia de errores

- Se usan excepciones de dominio centralizadas en `common/` (ValidationError, NotFoundError, ConflictError, etc.) y las APIViews las traducen a respuestas HTTP de forma consistente (por ejemplo, `{"detail": "..."}`).
- Esto facilita a un Gateway y a clientes frontends manejar errores de manera uniforme.

### 3.5 Versionamiento (siguiente paso)

- Un API Gateway facilita versionar rutas (por ejemplo, `/api/v1/...`).
- El sistema ya está modularizado y es compatible con una migración mecánica a rutas versionadas cuando sea necesario.
