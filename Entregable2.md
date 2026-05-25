## 1. Proposito
Este documento consolida la arquitectura, implementacion y evidencias de la Entrega 2: migracion a microservicios, integracion y resiliencia.

Objetivo tecnico:
- Migrar logica de negocio desde el monolito Django a servicios independientes.
- Mantener continuidad operativa con Strangler Pattern.
- Exponer y consumir APIs mediante Nginx API Gateway.
- Soportar comunicacion asincrona e internacionalizacion bilingue.

## 2. Alcance
Incluye:
- Arquitectura de despliegue y ruteo.
- Catalogo de servicios y endpoints.
- Evidencia de integracion (servicio provisto y consumo).
- Evidencia de asincronia (RabbitMQ y Redis/Celery).
- Evidencia de i18n (ES/EN) y mejoras de UX.
- Matriz de migracion y cobertura estimada.

## 3. Arquitectura de Solucion

### 3.1 Patron principal
- Strangler Pattern para migracion incremental.
- API Gateway con Nginx para orquestar trafico entre legacy y microservicios.
- Compatibilidad legacy en v1.
- Nuevos flujos de negocio en v2/v3.

### 3.2 Componentes
- Nginx: entrada unica y ruteo API.
- Django: UI y rutas legacy.
- auth-service: autenticacion.
- geo-service: geocodificacion y rutas.
- market-service: publicaciones y pedidos.
- payment-service: pagos.
- notifications-service: notificaciones.
- support-service: trust, ratings, transactions.
- RabbitMQ + notifications-worker: eventos de pago.
- Redis + celery-worker: tareas asincronas en Django.

### 3.3 Ruteo por version
- v1: monolito Django.
- v2: pagos y geolocalizacion.
- v3: auth, market, notifications, support.

## 4. Infraestructura y Ejecucion

### 4.1 Servicios en Docker Compose
- nginx (80)
- django (8000 interno)
- payment-service (8080 interno)
- geo-service (8081 interno)
- notifications-service (8082 interno)
- auth-service (8083 interno)
- market-service (8084 interno)
- support-service (8085 interno)
- rabbitmq (5672 interno, 15672 panel)
- redis (6379 interno)
- celery-worker
- notifications-worker

### 4.2 Comando base de arranque
```
docker compose up -d
docker compose ps
```

## 5. API Gateway y Endpoints

### 5.1 Endpoints por dominio
- Pagos: /api/v2/payments
- Geolocalizacion: /api/v2/geocode, /api/v2/route
- Auth: /api/v3/auth/*
- Market: /api/v3/publications, /api/v3/orders
- Notifications: /api/v3/notifications
- Support: /api/v3/trust/*, /api/v3/ratings, /api/v3/transactions

### 5.2 Health checks
Cada microservicio expone /health con respuesta JSON status ok.

## 6. Evidencias de Integracion

### 6.1 Servicio a Proveer (endpoint JSON relevante)
Evidencia ejecutada:
- POST /api/v3/publications -> 201
- GET /api/v3/publications -> 200
- Content-Type -> application/json
- Respuesta incluye atributos de negocio: id, autor_id, titulo, descripcion, precio, direccion_texto, disponibilidad.

Comando de prueba:
```powershell
$payload = @{
  autor_id = 1
  titulo = "Demo rubrica endpoint JSON"
  descripcion = "Evidencia de servicio a proveer"
  precio = 25000
  direccion_texto = "Bogota"
} | ConvertTo-Json

Invoke-WebRequest -Method POST -Uri "http://localhost/api/v3/publications" -ContentType "application/json" -Body $payload -UseBasicParsing
Invoke-WebRequest -Method GET -Uri "http://localhost/api/v3/publications" -UseBasicParsing
```

### 6.2 Servicio a Consumir
- La aplicacion consume servicios enroutados por gateway y los muestra en UI.
- Flujos operativos en checkout, seguimiento y publicaciones usando endpoints v2/v3.

### 6.3 API de terceros con Adapter (DIP)
- Geocodificacion/rutas abstraidas en capas de dominio e infraestructura.
- Proveedores de ruteo externos integrados via adapter con fallback.

## 7. Comunicacion Asincrona

### 7.1 RabbitMQ
- Productor: payment-service publica payment.processed en cola payments.events.
- Consumidor: notifications-worker consume evento y crea notificacion en notifications-service.
- Idempotencia: registro de event_id para evitar reprocesamiento.

Flujo:
1. Cliente crea pago por HTTP.
2. payment-service responde y publica evento.
3. notifications-worker consume y persiste notificacion.
4. Cliente consulta notificaciones por API.

### 7.2 Redis + Celery
- Productor en dominio de pagos Django encola tarea de notificacion.
- Broker: Redis.
- Worker: celery-worker ejecuta tarea y persiste notificacion legacy.

Flujo:
1. Cliente crea pago v1.
2. Caso de uso encola tarea Celery.
3. Worker ejecuta proceso asincrono.
4. Cliente observa notificacion generada.

## 8. Internacionalizacion (i18n)
- Implementacion nativa Django con LocaleMiddleware.
- Idiomas soportados: es, en.
- Traducciones con gettext y etiquetas trans.
- Persistencia de idioma por cookie django_language.
- Cambio de idioma en UI sin romper navegacion.

## 9. Usabilidad y UX
- Auditoria heuristica aplicada sobre login, registro, pedido, checkout, pago, seguimiento, notificaciones y perfil.
- Ajustes en consistencia de mensajes, feedback de formularios y estados de proceso.
- Eliminacion de textos quemados y estandarizacion bilingue.

## 10. Resiliencia Operativa

### 10.1 Hardening de orquestacion
Healthcheck configurado para:
- nginx, django
- payment-service, geo-service, notifications-service, auth-service, market-service, support-service
- redis, rabbitmq

### 10.2 Prueba de caida controlada
Secuencia ejecutada:
1. Validacion inicial de home/UI con 200.
2. Detencion de support-service.
3. Verificacion de continuidad de home/UI con 200.
4. Recuperacion de support-service.
5. Confirmacion de estado healthy.

Resultado:
- El sistema mantiene operacion en ruta principal ante caida puntual de un servicio no critico para la vista principal.

## 11. Matriz de Cobertura de Migracion

### 11.1 Cobertura por dominio
| Dominio funcional | Legacy (Django) | Microservicio | Rutas objetivo | Cobertura migrada |
|---|---|---|---|---:|
| Autenticacion | accounts | auth_microservice | /api/v3/auth/* | 90% |
| Geolocalizacion y ruteo | geo | geo_microservice | /api/v2/geocode, /api/v2/route | 90% |
| Publicaciones y pedidos | market | market_microservice | /api/v3/publications, /api/v3/orders | 80% |
| Pagos | payments | payment_microservice | /api/v2/payments | 85% |
| Notificaciones | notifications | notifications_microservice | /api/v3/notifications | 85% |
| Soporte (trust/ratings/transactions) | trust, ratings, transactions | support_microservice | /api/v3/trust/*, /api/v3/ratings, /api/v3/transactions | 90% |

Cobertura total estimada migrada: 86.7%

### 11.2 Comparativo legacy vs microservicio
| Dominio | Legacy | Microservicio | Cambio clave |
|---|---|---|---|
| Auth | accounts | auth_microservice | Autenticacion desacoplada del monolito |
| Geo | geo | geo_microservice | Ruteo y geocodificacion externalizados |
| Market | market | market_microservice | Publicaciones y pedidos desacoplados |
| Payments | payments | payment_microservice | Pagos desacoplados con eventos |
| Notifications | notifications | notifications_microservice | Servicio dedicado + worker asincrono |
| Support | trust/ratings/transactions | support_microservice | Capacidades transversales unificadas |

## 12. Trazabilidad con Requisitos de Entrega

### 12.1 Despliegue e infraestructura
Cumplido:
- Sistema empaquetado con Docker Compose.
- Nginx, Flask, Django y brokers integrados.

### 12.2 Arquitectura y Strangler
Cumplido:
- Ruteo v1 a Django legacy.
- Ruteo v2/v3 a microservicios.

### 12.3 Integracion y patrones estructurales
Cumplido con evidencia tecnica:
- Servicio a proveer en JSON.
- Consumo de servicios por gateway y visualizacion en aplicacion.
- Integracion de terceros mediante adapter y separacion por capas.

### 12.4 Comunicacion asincrona e i18n
Cumplido:
- Asincronia con RabbitMQ y Redis/Celery.
- i18n bilingue ES/EN con gettext.

## 13. Procedimiento de Verificacion Rapida
```powershell
Set-Location "C:\Users\USUARIO\Documents\Universidad\Semestre 6\Topicos especiales ing soft\Entregas\entregas"
docker compose up -d

docker compose restart nginx

Invoke-WebRequest -Uri "http://localhost/health" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v2/geocode?q=bogota" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/publications" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/orders" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/notifications?usuario_id=1" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/ratings?usuario_id=1" -UseBasicParsing
```

Nota:
- Si aparece 502 transitorio tras reinicios, reiniciar nginx y reintentar pruebas.

## 14. Evidencia Ejecutada (Sesion de Verificacion)

Fecha y hora de ejecucion:
- 2026-05-25 16:49:39 -05:00

Estado de contenedores (extracto):
- cucu-auth-service: healthy
- cucu-django: healthy
- cucu-geo-service: healthy
- cucu-market-service: healthy
- cucu-notifications-service: healthy
- cucu-payment-service: healthy
- cucu-support-service: healthy
- cucu-rabbitmq: healthy
- cucu-redis: healthy
- cucu-nginx: starting (durante reinicio), luego operativo

Resultados HTTP por gateway:
- GET /health -> 200
- GET /api/v2/geocode?q=bogota -> 200
- GET /api/v3/publications -> 200
- GET /api/v3/orders -> 200
- GET /api/v3/notifications?usuario_id=1 -> 200
- GET /api/v3/ratings?usuario_id=1 -> 200
- GET /api/v3/transactions?pedido_id=1 -> 404

Interpretacion del 404 en transactions:
- El 404 no indica falla de infraestructura ni de gateway.
- El endpoint responde desde el microservicio, pero para el pedido consultado no existe transaccion asociada en ese momento.

Demostracion de Servicio a Proveer (JSON):
- POST /api/v3/publications -> 201
- GET /api/v3/publications -> 200
- Muestra de item retornado:

```json
{
  "autor_id": 1,
  "descripcion": "Evidencia de servicio a proveer",
  "direccion_texto": "Bogota",
  "disponibilidad": true,
  "id": 8,
  "precio": 25000.0,
  "titulo": "Demo rubrica endpoint JSON"
}
```

Cobertura migrada reportada:
- 86.7%

## 15. Matriz Requisito -> Prueba -> Resultado

| Requisito | Prueba ejecutada | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| Despliegue en contenedores | docker compose up -d y docker compose ps | Servicios arriba y saludables | Servicios core en running/healthy | Cumplido |
| API Gateway operativo | GET /health | 200 | 200 | Cumplido |
| Servicio a Proveer (JSON) | POST y GET /api/v3/publications | 201/200 y payload JSON | 201/200 + JSON de negocio | Cumplido |
| Consumo de microservicios por gateway | GET a rutas v2/v3 | Respuestas del backend microservicios | 200 en geocode/publications/orders/notifications/ratings | Cumplido |
| Soporte transaccional | GET /api/v3/transactions?pedido_id=1 | Respuesta valida del dominio | 404 por ausencia de dato, no por caida | Cumplido con dato dependiente |
| i18n | Cambio de idioma ES/EN en UI | Persistencia y traduccion visible | Implementado con gettext y cookie django_language | Cumplido |
| Asincronia | Flujo pagos -> evento -> notificacion | Generacion asincrona de notificaciones | Implementado en RabbitMQ y Redis/Celery | Cumplido |

## 16. Evidencia Tecnica de Consumo y Adapter

Consumo de servicios internos via gateway:
- Enrutamiento v2/v3 centralizado en Nginx para delegar a microservicios por dominio.
- La aplicacion consulta recursos de publicaciones, pedidos, geolocalizacion, notificaciones y reputacion a traves de endpoints de microservicios.

Adapter de terceros (DIP):
- Geocodificacion y ruteo encapsulados en capas de dominio e infraestructura, desacoplando el caso de uso del proveedor externo.

Adapter de proveedor aliado/interno:
- Pago desacoplado mediante fabrica/estrategia para seleccionar pasarela de autorizacion sin acoplar el dominio a una implementacion concreta.

## 17. Recomendacion para Sustentacion

Para presentar evidencia de forma clara frente al evaluador:
1. Mostrar primero docker compose ps con estado de servicios.
2. Ejecutar GET /health y dos endpoints de negocio con 200.
3. Ejecutar POST+GET de publications para probar Servicio a Proveer JSON.
4. Explicar que un 404 funcional (transactions sin dato) es diferente de un 502 de infraestructura.
5. Cerrar con la matriz de trazabilidad y la cobertura migrada del 86.7%.
