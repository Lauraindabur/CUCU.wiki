# Entrega 2 — Migracion a Microservicios, Integracion y Resiliencia


# 1. Proposito

Este documento consolida la arquitectura, implementacion y evidencias tecnicas correspondientes a la Entrega 2 del proyecto de Arquitectura de Software.

**Objetivos técnicos principales:**
- **Migración Estratégica:** Trasladar gradualmente la lógica de negocio central, previamente acoplada en el monolito desarrollado en Django, hacia un ecosistema de microservicios independientes y ligeros desarrollados en Flask.
- **Continuidad Operativa:** Implementar el Patrón Estrangulador (Strangler Pattern) para garantizar que el sistema mantenga su operatividad y estabilidad mientras se reemplazan progresivamente sus componentes.
- **Enrutamiento Centralizado:** Exponer y consumir APIs de manera eficiente y unificada haciendo uso de Nginx como API Gateway, el cual se encarga del ruteo inteligente hacia las diferentes versiones de los servicios.
- **Desacoplamiento y Rendimiento:** Implementar mecanismos de comunicación asíncrona mediante un Message Broker (RabbitMQ) y Celery (respaldado por Redis) para mejorar el rendimiento, la resiliencia y evitar bloqueos en procesos críticos.
- **Internacionalización (i18n):** Incorporar soporte bilingüe robusto para asegurar que la plataforma pueda atender a un público más amplio.
## 2. Alcance
El alcance de esta entrega aborda la transformación estructural del proyecto, abarcando desde la concepción arquitectónica hasta las pruebas de estrés y continuidad. Las actividades y componentes contemplados incluyen:
- Diseño e implementación de la arquitectura de despliegue mediante contenedores Docker y configuración avanzada de ruteo con Nginx.
- Elaboración de un catálogo detallado de microservicios y los endpoints expuestos para su posterior consumo.
- Presentación de evidencias de integración exitosa entre los sistemas heredados (legacy en Django) y los nuevos dominios en Flask.
- Demostración de flujos de comunicación asíncrona en producción utilizando eventos con RabbitMQ y tareas diferidas con Celery.
- Evidencias funcionales de la implementación de internacionalización (i18n) a nivel de plataforma.
- Generación de una matriz de cobertura que refleja el avance porcentual de la migración de los distintos dominios del sistema.
- Ejecución de pruebas documentadas de resiliencia, monitoreo del estado de contenedores (health checks) y estrategias de continuidad operativa ante la caída simulada de microservicios.
## 3. Arquitectura de Solución
### 3.1 Patrón Arquitectónico y Estrategia de Migración
La transformación estructural del sistema se fundamenta primordialmente en el **Patrón Estrangulador (Strangler Pattern)**. Esta decisión arquitectónica permite una migración iterativa, incremental y de bajo riesgo operativo. En lugar de ejecutar una reescritura total y abrupta, el monolito heredado en Django coexiste armónicamente con los nuevos microservicios construidos con Flask.
Para lograr esta convivencia, se ha orquestado un **API Gateway apoyado en Nginx**. Este proxy inverso es la única puerta de contacto expuesta hacia el cliente (Navegador, Aplicación). Nginx tiene la responsabilidad de interceptar las peticiones e inspeccionar la ruta, desviando el tráfico hacia el componente que actualmente gobierna esa versión de la API:
- **Ruteo Legacy (v1):** Las funcionalidades aún no migradas se enrutan de forma transparente hacia el núcleo en Django.
- **Ruteo Desacoplado (v2 y v3):** Las peticiones dirigidas a los dominios refactorizados son canalizadas hacia microservicios web independientes en Flask (como Pagos, Mercado, Autenticación y Notificaciones), operando totalmente aislados del monolito.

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

| Componente Técnico | Rol Arquitectónico | Propósito y Responsabilidades |
|---|---|---|
| Nginx | API Gateway | Balanceo de carga, proxy inverso, manejo centralizado de políticas CORS, servido estático y enrutador por versión de endpoints. |
| Django App | Monolito (Legacy) | Conserva las interfaces de usuario iniciales, rutinas heredadas (v1) y componentes que esperan refactorización o retiro progresivo. |
| auth-service | Microservicio Flask | Control de acceso, emisión, validación y expiración de tokens JWT. |
| geo-service | Microservicio Flask | Geolocalización, cálculo de rutas e integración externa para geocodificación desacoplada. |
| market-service | Microservicio Flask | Administración de la entidad comercial: control de publicaciones activas y procesamiento de órdenes de compra. |
| payment-service | Microservicio Flask | Recepción, validación y tramitación de transacciones de pago, publicando eventos tras una confirmación exitosa. |
| notifications-service | Microservicio Flask | Core de comunicación para despachar alertas y notificaciones a los distintos actores del sistema. |
| support-service | Microservicio Flask | Auditoría integral del usuario mediante la métrica de confianza (Trust), calificaciones de experiencias (Ratings) y registros de transacciones. |
| RabbitMQ | Message Broker | Eje central de la arquitectura orientada a eventos para emitir mensajes transaccionales entre microservicios sin acoplar los nodos (ej: payment.processed). |
| Redis | In-Memory Store | Sirve principalmente como intermediario rápido y backend de estado para las tareas despachadas mediante Celery. |
| celery-worker | Trabajador Asíncrono | Instancia encargada de procesar tareas en background originadas por operaciones de larga duración en el modelo Django Legacy. |
| notifications-worker | Trabajador de Eventos | Un proceso consumidor ad-hoc diseñado para escuchar activamente la cola de RabbitMQ y disparar flujos en el sistema de notificaciones sin demorar las peticiones HTTP originales. |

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

Para asegurar que los servicios no colisionen en el clúster de desarrollo y se comuniquen fluidamente en una red privada virtual (Docker Network), se estandarizaron los puertos internos:


| Contenedor o Servicio | Puerto Interno | Función |
|---|---|---|
| nginx | 80 | Punto de entrada público general de la plataforma. |
| django | 8000 | Servidor WSGI (Gunicorn) levantando la instancia legacy. |
| payment-service | 8080 | Interfaz de exposición del servicio en Flask. |
| geo-service | 8081 | Interfaz de exposición del servicio en Flask. |
| notifications-service | 8082 | Interfaz de exposición del servicio en Flask. |
| auth-service | 8083 | Interfaz de exposición del servicio en Flask. |
| market-service | 8084 | Interfaz de exposición del servicio en Flask. |
| support-service | 8085 | Interfaz de exposición del servicio en Flask. |
| rabbitmq | 5672 | Bus principal de mensajería AMQP para microservicios. |
| rabbitmq (management) | 15672 | Interfaz de administración web para colas y workers. |
| redis | 6379 | Conexión directa hacia el nodo Redis para uso de Celery. |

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

## 6.1 Demostración de Servicios a Proveer (market-service)

Para validar que los dominios refactorizados están operativos y son consumibles externamente, se diseñó e implementó un flujo para inyectar publicaciones (Publications) directamente hacia el backend en Flask a través del API Gateway (Nginx).

### Evidencia de Integración utilizando PowerShell

```powershell
# Definición estructurada de una carga útil (Payload JSON)

$payload = @{
  autor_id = 1
  titulo = "Demo rubrica endpoint JSON"
  descripcion = "Evidencia de servicio a proveer, integración exitosa."
  precio = 25000
  direccion_texto = "Bogota"
} | ConvertTo-Json

# Operación de Escritura (POST) y validación de creación (HTTP 201)

Invoke-WebRequest `
  -Method POST `
  -Uri "http://localhost/api/v3/publications" `
  -ContentType "application/json" `
  -Body $payload `
  -UseBasicParsing

# Operación de Lectura (GET) para validar persistencia en base de datos (HTTP 200)

Invoke-WebRequest `
  -Method GET `
  -Uri "http://localhost/api/v3/publications" `
  -UseBasicParsing
```

### Resultado esperado

| Operación | Código HTTP esperado | Resultado |
|---|---|---|
| POST /api/v3/publications | 201 Created | Publicación creada correctamente |
| GET /api/v3/publications | 200 OK | Publicaciones retornadas en formato JSON |

---

## 6.2 Servicios Consumidos e Interconexión Dinámica

El modelo arquitectónico implementado permite una interconexión desacoplada entre dominios funcionales anteriormente concentrados en el monolito Django.

Actualmente, flujos complejos como:

- Checkout
- Carrito de compras
- Gestión logística
- Publicaciones
- Órdenes
- Notificaciones

son ejecutados mediante comunicación interna entre microservicios expuestos dentro de la red virtual Docker Compose y orquestados a través del API Gateway (Nginx).

Esta aproximación elimina el acoplamiento rígido característico del monolito inicial y facilita:

- Escalabilidad horizontal
- Separación de responsabilidades
- Resiliencia operativa
- Migración incremental mediante Strangler Pattern

---

## 6.3 Implementación Práctica del Patrón Adapter (Adapter Pattern)

Para integraciones propensas a cambios externos, especialmente aquellas relacionadas con proveedores de geolocalización y servicios cartográficos consumidos desde geo-service, se implementó el patrón estructural Adapter.

El Adapter Pattern desacopla completamente el dominio interno del sistema respecto a:

- Formatos externos JSON/XML
- Estructuras variables de proveedores
- Cambios de APIs externas
- Dependencias específicas de implementación

Gracias a esta capa de adaptación:

- El dominio interno permanece estable.
- Los proveedores pueden cambiar sin afectar la lógica central.
- Se habilitan mecanismos de fallback controlado.
- Se garantiza continuidad operativa ante fallos externos.

### Beneficios arquitectónicos obtenidos

| Beneficio | Impacto |
|---|---|
| Desacoplamiento | Reduce dependencia directa de APIs externas |
| Mantenibilidad | Facilita reemplazo de proveedores |
| Resiliencia | Permite fallback y tolerancia a fallos |
| Escalabilidad | Simplifica integración futura de nuevos proveedores |
| Estabilidad del dominio | Evita contaminación del Core con detalles externos |
---
# 7. Comunicación Asíncrona y Procesamiento en Background

## 7.1 Comunicación vía Eventos en RabbitMQ (Entorno Microservicios)

Las rutinas transaccionales donde el usuario no necesita esperar la finalización completa de procesos internos fueron transformadas hacia una arquitectura orientada a eventos utilizando RabbitMQ como Message Broker central.

Esta estrategia permite desacoplar completamente los microservicios y reducir significativamente los tiempos de respuesta percibidos por el cliente final.

### Flujo operacional del evento de pago

1. El usuario cliente invoca la API y completa exitosamente el flujo de pago.
2. El `payment-service` registra la transacción en su base de datos local.
3. Simultáneamente, el servicio publica un evento estándar (`payment.processed`) hacia la cola principal `payments.events`.
4. El proceso desacoplado `notifications-worker` permanece escuchando continuamente la cola RabbitMQ en segundo plano.
5. Al consumir el evento, el worker invoca internamente al `notifications-service`.
6. El servicio persiste la notificación y deja disponible la información para el usuario final.
7. La petición HTTP original finaliza inmediatamente sin bloquear la navegación del cliente.

---

### Flujo simplificado del evento

```mermaid
flowchart LR

    Cliente --> PaymentService

    PaymentService --> DB[(Base de Datos)]

    PaymentService --> RabbitMQ[(RabbitMQ)]

    RabbitMQ --> Worker[notifications-worker]

    Worker --> NotificationsService

    NotificationsService --> NotificationsDB[(Notificaciones)]
```

---

### Beneficios obtenidos

| Beneficio | Impacto |
|---|---|
| Desacoplamiento | Los servicios no dependen directamente entre sí |
| Escalabilidad | Los consumidores pueden crecer horizontalmente |
| Rendimiento | El cliente no espera tareas secundarias |
| Resiliencia | Fallos temporales no detienen el flujo principal |
| Arquitectura orientada a eventos | Mayor flexibilidad y tolerancia a carga |

---

## 7.2 Comunicación Asíncrona vía Redis + Celery (Entorno Legacy Django)

Para mantener un alto rendimiento en los flujos que temporalmente permanecen dentro del monolito Django (v1), se implementó un esquema de procesamiento asíncrono utilizando Redis y Celery.

Redis funciona como broker rápido en memoria y Celery como ejecutor distribuido de tareas diferidas.

---

### Flujo de tareas diferidas

1. Un cliente solicita una operación pesada dentro del entorno Django.
2. La vista Django genera la tarea pero evita ejecutarla directamente.
3. La tarea es serializada y enviada hacia Redis.
4. El proceso independiente `celery-worker` consume la tarea desde Redis.
5. El worker ejecuta la operación en background.
6. El servidor web queda libre para seguir atendiendo nuevas peticiones concurrentes.

---

### Flujo simplificado Celery

```mermaid
flowchart LR

    Cliente --> Django

    Django --> Redis[(Redis)]

    Redis --> CeleryWorker[celery-worker]

    CeleryWorker --> Resultado[(Resultado Persistido)]
```

---

### Beneficios obtenidos

| Beneficio | Impacto |
|---|---|
| Alta disponibilidad | El servidor HTTP no queda bloqueado |
| Escalabilidad | Las tareas pueden distribuirse entre múltiples workers |
| Rendimiento | Mejora tiempos de respuesta al usuario |
| Procesamiento en background | Operaciones densas ocurren fuera del request principal |
| Compatibilidad legacy | Permite optimizar el monolito sin migrarlo completamente |
---
# 8. Internacionalización (i18n)

Con el objetivo de garantizar accesibilidad y usabilidad internacional, la plataforma implementa soporte bilingüe completo utilizando el sistema nativo de internacionalización de Django.

La solución fue diseñada para permitir una experiencia transparente y persistente entre múltiples idiomas sin afectar la navegación del usuario.

---

# 8. Internacionalización (i18n)

## 8.1 Mecanismos centrales de internacionalización

Se hizo uso de `LocaleMiddleware` para interceptar automáticamente cada solicitud HTTP y configurar dinámicamente la región e idioma asociado a la sesión del usuario. Este mecanismo permite que toda la plataforma responda de forma contextual según la preferencia lingüística seleccionada.


## 8.2 Idiomas soportados

Actualmente la plataforma soporta:

| Idioma | Código |
|---|---|
| Español | es |
| Inglés | en |

---

## 8.3 Persistencia de idioma

La preferencia seleccionada por el usuario se almacena utilizando la cookie nativa:

```text
django_language
```

Gracias a esto:

- El usuario conserva el idioma entre páginas.
- La experiencia se mantiene tras reinicios del navegador.
- La navegación bilingüe es completamente transparente.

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
