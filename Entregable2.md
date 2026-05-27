````markdown
# Arquitectura de Software 2026-I  
# Entrega 2 — Migracion a Microservicios, Integracion y Resiliencia

---

# 1. Proposito

Este documento consolida la arquitectura, implementacion y evidencias tecnicas correspondientes a la Entrega 2 del proyecto de Arquitectura de Software.

## Objetivo tecnico

- Migrar logica de negocio desde el monolito Django hacia microservicios independientes.
- Mantener continuidad operativa mediante Strangler Pattern.
- Exponer y consumir APIs usando Nginx API Gateway.
- Implementar comunicacion asincrona y soporte bilingue.

---

# 2. Alcance

Incluye:

- Arquitectura de despliegue y ruteo.
- Catalogo de servicios y endpoints.
- Evidencias de integracion.
- Evidencias de asincronia.
- Evidencias de internacionalizacion.
- Matriz de cobertura de migracion.
- Evidencias de resiliencia y continuidad operativa.

---

# 3. Arquitectura de Solucion

## 3.1 Patron arquitectonico principal

- Strangler Pattern para migracion incremental.
- API Gateway con Nginx.
- Compatibilidad legacy en v1.
- Microservicios desacoplados en v2/v3.

---

## 3.2 Diagrama general de arquitectura

```mermaid
flowchart TD

    Cliente[Cliente / Browser]

    subgraph AWS["AWS EC2 Instance"]

        subgraph Docker["Docker Compose Network"]

            Nginx[Nginx API Gateway]

            Django[Django Monolith]

            Auth[auth-service]
            Geo[geo-service]
            Market[market-service]
            Payment[payment-service]
            Notifications[notifications-service]
            Support[support-service]

            Rabbit[(RabbitMQ)]
            Redis[(Redis)]

            Celery[celery-worker]
            Worker[notifications-worker]

            DB[(PostgreSQL)]

        end
    end

    Cliente --> Nginx

    Nginx --> Django
    Nginx --> Auth
    Nginx --> Geo
    Nginx --> Market
    Nginx --> Payment
    Nginx --> Notifications
    Nginx --> Support

    Django --> Redis
    Redis --> Celery

    Payment --> Rabbit
    Rabbit --> Worker
    Worker --> Notifications

    Django --> DB
    Auth --> DB
    Geo --> DB
    Market --> DB
    Payment --> DB
    Notifications --> DB
    Support --> DB
```

---

## 3.3 Diagrama de flujo de pedidos

```mermaid
sequenceDiagram
    autonumber

    actor Cliente as Cliente HTTP

    participant API as PedidoCreateAPIView
    participant InSer as PedidoInputSerializer
    participant OS as OrderService
    participant PB as PedidoBuilder
    participant DB as Django ORM
    participant NS as NotificacionService
    participant NF as NotificacionFactory

    Cliente->>API: POST /pedidos

    API->>InSer: validar datos
    InSer-->>API: datos validados

    API->>OS: create_order()

    Note over OS: El total se calcula en backend

    OS->>PB: construir pedido

    PB->>DB: consultar publicaciones
    PB->>PB: calcular cantidades
    PB->>PB: calcular total

    PB->>DB: crear pedido
    PB->>DB: crear items

    DB-->>PB: pedido creado

    PB-->>OS: pedido

    OS->>NS: enviar notificacion

    NS->>NF: crear notificacion

    NF->>DB: guardar notificacion

    DB-->>NF: notificacion guardada

    NF-->>NS: notificacion
    NS-->>OS: notificacion enviada

    OS-->>API: pedido

    API-->>Cliente: 201 Created

    alt Publicacion no existe
        PB-->>OS: NotFoundError
        OS-->>API: NotFoundError
        API-->>Cliente: 404 Error
    else Datos invalidos
        PB-->>OS: ValidationError
        OS-->>API: ValidationError
        API-->>Cliente: 400 Error
    end
```

---

## 3.4 Componentes principales

| Componente | Responsabilidad |
|---|---|
| Nginx | API Gateway y balanceo |
| Django | Legacy monolith y UI |
| auth-service | Autenticacion |
| geo-service | Geocodificacion y rutas |
| market-service | Publicaciones y pedidos |
| payment-service | Pagos |
| notifications-service | Notificaciones |
| support-service | Trust, ratings y transacciones |
| RabbitMQ | Broker de eventos |
| Redis | Broker Celery |
| celery-worker | Tareas asincronas Django |
| notifications-worker | Procesamiento de eventos |

---

## 3.5 Ruteo por version

| Version | Destino |
|---|---|
| v1 | Monolito Django |
| v2 | payment-service y geo-service |
| v3 | auth, market, notifications y support |

---

# 4. Infraestructura y Ejecucion

## 4.1 Servicios Docker Compose

| Servicio | Puerto |
|---|---|
| nginx | 80 |
| django | 8000 interno |
| payment-service | 8080 |
| geo-service | 8081 |
| notifications-service | 8082 |
| auth-service | 8083 |
| market-service | 8084 |
| support-service | 8085 |
| rabbitmq | 5672 |
| rabbitmq management | 15672 |
| redis | 6379 |

---

## 4.2 Comandos base

```bash
docker compose up -d
docker compose ps
```

---

# 5. API Gateway y Endpoints

## 5.1 Endpoints principales

| Dominio | Endpoint |
|---|---|
| Pagos | /api/v2/payments |
| Geolocalizacion | /api/v2/geocode |
| Geolocalizacion | /api/v2/route |
| Auth | /api/v3/auth/* |
| Market | /api/v3/publications |
| Market | /api/v3/orders |
| Notifications | /api/v3/notifications |
| Support | /api/v3/trust/* |
| Support | /api/v3/ratings |
| Support | /api/v3/transactions |

---

## 5.2 Health checks

Todos los microservicios exponen:

```text
/health
```

Respuesta esperada:

```json
{
  "status": "ok"
}
```

---

# 6. Evidencias de Integracion

## 6.1 Servicio a proveer

### Evidencia ejecutada

- POST /api/v3/publications -> 201
- GET /api/v3/publications -> 200
- Content-Type -> application/json

### Payload de prueba

```powershell
$payload = @{
  autor_id = 1
  titulo = "Demo rubrica endpoint JSON"
  descripcion = "Evidencia de servicio a proveer"
  precio = 25000
  direccion_texto = "Bogota"
} | ConvertTo-Json
```

### Ejecucion

```powershell
Invoke-WebRequest -Method POST -Uri "http://localhost/api/v3/publications" -ContentType "application/json" -Body $payload -UseBasicParsing

Invoke-WebRequest -Method GET -Uri "http://localhost/api/v3/publications" -UseBasicParsing
```

---

## 6.2 Servicio a consumir

- Consumo de servicios mediante API Gateway.
- Integracion de flujos de checkout, seguimiento y publicaciones.
- Comunicacion entre dominios usando endpoints v2 y v3.

---

## 6.3 API de terceros con Adapter

- Geocodificacion desacoplada mediante capas de dominio e infraestructura.
- Integracion con proveedores externos usando Adapter Pattern.
- Fallback de proveedores externos.

---

# 7. Comunicacion Asincrona

## 7.1 RabbitMQ

### Flujo

1. Cliente crea pago.
2. payment-service publica evento.
3. notifications-worker consume evento.
4. notifications-service persiste notificacion.

### Evento principal

```text
payment.processed
```

### Cola utilizada

```text
payments.events
```

---

## 7.2 Redis + Celery

### Flujo

1. Cliente crea pago v1.
2. Django encola tarea Celery.
3. celery-worker ejecuta proceso.
4. Notificacion persistida.

---

# 8. Internacionalizacion (i18n)

- Implementacion con LocaleMiddleware.
- Idiomas soportados:
  - es
  - en
- Uso de gettext y etiquetas trans.
- Persistencia mediante django_language.
- Navegacion bilingue sin recarga critica.

---

# 9. Usabilidad y UX

Mejoras aplicadas:

- Consistencia de mensajes.
- Feedback visual de formularios.
- Validaciones robustas.
- Navegacion mas clara.
- Eliminacion de textos quemados.
- Estandarizacion bilingue.

---

# 10. Resiliencia Operativa

## 10.1 Healthchecks

Configurados para:

- nginx
- django
- payment-service
- geo-service
- notifications-service
- auth-service
- market-service
- support-service
- redis
- rabbitmq

---

## 10.2 Prueba de caida controlada

### Secuencia

1. Verificacion inicial -> 200
2. Caida de support-service
3. Validacion continuidad UI
4. Recuperacion servicio
5. Confirmacion healthy

### Resultado

El sistema mantiene operacion principal aun con falla parcial de servicios no criticos.

---

# 11. Matriz de Cobertura de Migracion

## 11.1 Cobertura por dominio

| Dominio funcional | Legacy | Microservicio | Cobertura |
|---|---|---|---:|
| Auth | accounts | auth_microservice | 90% |
| Geo | geo | geo_microservice | 90% |
| Market | market | market_microservice | 80% |
| Payments | payments | payment_microservice | 85% |
| Notifications | notifications | notifications_microservice | 85% |
| Support | trust/ratings/transactions | support_microservice | 90% |

---

## Cobertura total estimada

```text
86.7%
```

---

# 12. Trazabilidad con Requisitos

| Requisito | Estado |
|---|---|
| Docker Compose | Cumplido |
| AWS + EC2 | Cumplido |
| Nginx Gateway | Cumplido |
| Flask microservices | Cumplido |
| Servicio JSON | Cumplido |
| Adapter Pattern | Cumplido |
| RabbitMQ | Cumplido |
| Redis + Celery | Cumplido |
| i18n bilingue | Cumplido |

---

# 13. Procedimiento de Verificacion

```powershell
docker compose up -d

docker compose restart nginx

Invoke-WebRequest -Uri "http://localhost/health" -UseBasicParsing

Invoke-WebRequest -Uri "http://localhost/api/v2/geocode?q=bogota" -UseBasicParsing

Invoke-WebRequest -Uri "http://localhost/api/v3/publications" -UseBasicParsing

Invoke-WebRequest -Uri "http://localhost/api/v3/orders" -UseBasicParsing

Invoke-WebRequest -Uri "http://localhost/api/v3/notifications?usuario_id=1" -UseBasicParsing

Invoke-WebRequest -Uri "http://localhost/api/v3/ratings?usuario_id=1" -UseBasicParsing
```

---

# 14. Evidencia Ejecutada

## Estado de contenedores

- auth-service -> healthy
- django -> healthy
- geo-service -> healthy
- market-service -> healthy
- notifications-service -> healthy
- payment-service -> healthy
- support-service -> healthy
- rabbitmq -> healthy
- redis -> healthy

---

## Resultados HTTP

| Endpoint | Resultado |
|---|---|
| GET /health | 200 |
| GET /api/v2/geocode | 200 |
| GET /api/v3/publications | 200 |
| GET /api/v3/orders | 200 |
| GET /api/v3/notifications | 200 |
| GET /api/v3/ratings | 200 |
| GET /api/v3/transactions | 404 controlado |

---

# 15. Conclusiones

- Se implemento exitosamente una arquitectura hibrida basada en microservicios.
- El sistema mantiene compatibilidad con el monolito legacy.
- Se aplico Strangler Pattern para migracion incremental.
- Se implementaron mecanismos de resiliencia y asincronia.
- La cobertura migrada supera el 70%, cumpliendo el criterio de excelencia arquitectonica.
- El despliegue en AWS mediante Docker Compose y Nginx Gateway opera correctamente.
```
````
