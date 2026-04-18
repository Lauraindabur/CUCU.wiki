Esta pagina resume la decision arquitectonica tomada para aplicar el patron Strangler en el proyecto, la justificacion de la funcionalidad elegida y la separacion tecnica lograda entre el monolito Django y el nuevo microservicio.

## Objetivo

Aplicar el patron Strangler para permitir la convivencia entre el monolito en Django y un nuevo microservicio en Flask, redirigiendo el trafico de una funcionalidad especifica sin reemplazar todo el sistema de una sola vez.

## 1. Decision del modulo

Se selecciono el modulo de pagos como funcionalidad a migrar.

### Matriz de decision

| Modulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento |
| --- | --- | --- | --- |
| payments | Alta | Alto | Bajo |
| notifications | Media | Medio | Bajo |
| market | Alta | Medio | Medio |
| geo | Baja | Bajo | Bajo |

## 2. Justificacion de la decision

Se selecciono el modulo de pagos porque constituye una funcionalidad critica del sistema, con reglas de negocio sensibles, potencial de evolucion frecuente y necesidad de aislamiento operativo. Su extraccion a un microservicio permite desacoplar una parte importante del flujo transaccional sin intervenir todo el monolito, lo que lo convierte en un candidato adecuado para aplicar el Strangler Pattern. Ademas, su exposicion mediante una API REST facilita la coexistencia entre la version legacy y la nueva implementacion.

## 3. Separacion tecnica

### Parte Flask

**Parte Flask**  
Se implementó el microservicio de pagos en Flask para extraer del monolito Django una funcionalidad con limites claros, contrato HTTP definido y posibilidad de evolucionar de forma independiente.

La eleccion de Flask se justificó porque permite construir un servicio pequeño, directo y enfocado en una sola responsabilidad, sin la sobrecarga de un framework mas grande. Para un modulo como pagos, donde se requiere exponer endpoints REST, validar datos, responder en JSON y simular procesamiento, Flask ofrece una base simple, mantenible y facil de desplegar en contenedores.

Este modulo es buen candidato para aplicar Strangler Pattern porque el dominio de pagos esta bien delimitado respecto al resto del sistema. La funcionalidad puede aislarse detras de una nueva ruta `/api/v2/payments`, mientras el monolito sigue atendiendo el resto de endpoints sin interrupciones. Esto permite migrar de forma gradual, reducir riesgo y validar el comportamiento del nuevo servicio antes de seguir extrayendo otros modulos.

**Implementacion realizada**  
El microservicio de pagos quedo definido como un servicio REST independiente encargado unicamente de crear pagos y consultar su estado.

Comportamiento definido:

- `POST /api/v2/payments` registra una solicitud de pago y ejecuta una simulacion de procesamiento.
- `GET /api/v2/payments/<id>` consulta el estado actual de un pago previamente creado.
- La entrada se valida antes de procesarse, verificando usuario, pedido, monto, moneda y metodo de pago.
- Las respuestas se entregan siempre en formato JSON.
- Los errores se manejan de forma estructurada con codigos `400`, `404` y `500`.
- La logica de negocio se separo de la capa HTTP para mantener el servicio ordenado y facilitar su evolucion.
- El procesamiento es simulado, por lo que no depende de una pasarela real y puede usarse en pruebas de migracion e integracion.

**Valor arquitectonico**  
Esta separacion permite que pagos tenga su propio ciclo de despliegue, escalado y mantenimiento, sin obligar a modificar continuamente el monolito. Tambien deja preparado el camino para reemplazar mas adelante la simulacion por una integracion real con proveedores externos, manteniendo estable el contrato de la API.

**Archivos relacionados con esta parte**  
- `payment_microservice/app/`: implementacion del microservicio Flask.
- `payment_microservice/requirements.txt`: dependencias del servicio.
- `payment_microservice/Dockerfile`: empaquetado del microservicio para Docker.
- `payment_microservice/docker-compose.example.yml`: referencia de integracion con el entorno contenedorizado.

### Parte Docker


Se implementó una estrategia de contenedorización que permite que tanto el monolito en Django como el microservicio en Flask se ejecuten de forma aislada pero coordinada. Docker encapsula cada servicio junto con sus dependencias, evitando conflictos de versiones y garantizando consistencia entre entornos.

La elección de Docker se justifica porque facilita el despliegue reproducible, permite el escalado independiente de cada componente y asegura aislamiento operativo, lo cual es clave en una arquitectura basada en Strangler Pattern donde coexisten múltiples tecnologías.

**Implementación realizada**  
Se definieron Dockerfiles independientes para cada servicio:

- **Django (raíz del proyecto)**  
  - Imagen base ligera `python:3.13-slim`  
  - Instalación de dependencias desde `requirements.txt`  
  - Exposición del puerto `8000`  
  - Ejecución mediante `python manage.py runserver 0.0.0.0:8000`  

- **Flask (payment_microservice/)**  
  - Imagen base ligera `python:3.12-slim`  
  - Instalación de dependencias específicas del microservicio  
  - Exposición del puerto `8080`  
  - Ejecución mediante `gunicorn --bind 0.0.0.0:8080 --workers 1 --threads 4 run:app`  
  - Uso de un volumen persistente en `/app/data` para almacenamiento de datos de pagos (SQLite)  

La orquestación se realiza mediante un archivo `docker-compose.yml` centralizado que coordina los siguientes servicios:

- **Nginx** como gateway de entrada (puerto 80 público)  
- **Django** como aplicación monolítica (puerto 8000 interno)  
- **payment-service** como microservicio de pagos (puerto 8080 interno)  

Cada servicio incluye:

- Dependencias explícitas para controlar el orden de inicio  
- Variables de entorno necesarias para su configuración  
- Volúmenes para persistencia de datos  
- Política de reinicio automático (`unless-stopped`)  

**Flujo de comunicación**  
El tráfico externo ingresa a través de Nginx, el cual actúa como punto de entrada único y redirige las solicitudes hacia Django o el microservicio de pagos según la ruta definida.

**Valor arquitectónico**  
Esta contenedorización permite que ambos servicios evolucionen de forma independiente sin conflictos de dependencias. Cada componente puede escalarse, actualizarse y desplegarse sin afectar al otro. El uso de volúmenes asegura la persistencia de datos, mientras que la configuración centralizada garantiza consistencia entre entornos de desarrollo, pruebas y producción.

**Archivos relacionados con esta parte**

- `Dockerfile` (raíz): definición de la imagen para Django  
- `payment_microservice/Dockerfile`: definición de la imagen para Flask  
- `docker-compose.yml`: orquestación de los servicios  
- `.dockerignore`: exclusión de archivos innecesarios en las imágenes  
- `requirements.txt`: dependencias del monolito  
- `payment_microservice/requirements.txt`: dependencias del microservicio  

### Parte Nginx

Se configuro Nginx como gateway de entrada para bifurcar el trafico entre el monolito y el microservicio.

- Las rutas legacy `/api/v1/` siguen siendo atendidas por Django.
- La funcionalidad nueva de pagos se expone mediante `/api/v2/payments` y se envia al microservicio de pagos.
- El resto del trafico del sistema continua llegando al monolito.

#### Snippet arquitectonico

```nginx
server {
    listen 80;

    location /api/v1/ {
        rewrite ^/api/v1/(.*)$ /api/$1 break;
        proxy_pass http://django:8000;
    }

    location /api/v2/payments {
        proxy_pass http://payment-service:8080;
    }

    location / {
        proxy_pass http://django:8000;
    }
}
```

#### Implementacion realizada

La configuracion oficial de borde quedo centralizada en el archivo `nginx.conf` de la raiz del proyecto.

Comportamiento definido:

- `/api/v1/...` se reescribe a `/api/...` y se reenvia a Django.
- `/api/v2/payments` se reenvia al microservicio `payment-service:8080`.
- `/api/v2/pagos` se mantiene como compatibilidad y se redirige a `/api/v2/payments`.
- `/`, `/static/` y `/media/` permanecen en Django.
- `/health` permite verificar rapidamente que Nginx esta arriba.

#### Archivos relacionados con esta parte

- `nginx.conf`: configuracion principal del proxy reverso.
- `docker-compose.nginx.snippet.yml`: referencia para integrar Nginx en Compose.
- `payment_microservice/docker-compose.example.yml`: ajustado para usar la configuracion oficial de Nginx en la raiz.

## 4. Impacto esperado en el sistema

La adopción del Strangler Pattern y la extracción del módulo de pagos hacia un microservicio en Flask generan un impacto progresivo en la arquitectura del sistema, mejorando su flexibilidad y permitiendo evolucionar sin comprometer la estabilidad del monolito en Django.

Uno de los efectos más importantes es el aislamiento del riesgo, ya que los cambios en la lógica de pagos dejan de afectar directamente al resto del sistema. Esto permite trabajar sobre el microservicio de forma independiente, con mayor control sobre pruebas y despliegues.

En este contexto, se introducen varias mejoras clave:

- Aislamiento de la lógica de pagos respecto al monolito  
- Ciclos de despliegue independientes entre Django y Flask  
- Centralización de logs y métricas del módulo de pagos  

Adicionalmente, esta decisión arquitectónica no solo resuelve una necesidad puntual, sino que prepara el sistema para evolucionar hacia un modelo más modular. La separación facilita que otros módulos puedan migrarse progresivamente siguiendo el mismo patrón, sin necesidad de una reescritura completa.

Esto habilita nuevas capacidades en el sistema como:

- Posibilidad de extraer futuros microservicios (notifications, geo, etc.)  
- Trabajo paralelo de equipos sin generar conflictos directos  
- Base preparada para despliegues en entornos orquestados como Kubernetes  

Desde el punto de vista de riesgos, la migración se realiza de manera controlada, permitiendo validar el nuevo servicio sin afectar la operación actual. El sistema continúa funcionando mientras el tráfico se redirige progresivamente, lo que reduce el impacto ante posibles fallos.

## 5. Diagrama de la nueva arquitectura (texto/mermaid)

```mermaid
graph TB
    Cliente[" Cliente Externo<br/>HTTP Port 80"]
    
    Nginx[" Nginx<br/>Port 80<br/>Proxy Reverso<br/>Gateway de entrada"]
    
    subgraph Django[" Monolito Django"]
        DjangoServer["Django Server<br/>Port 8000<br/>manage.py runserver"]
        DjangoApps["Aplicaciones:<br/>- accounts<br/>- market<br/>- geo<br/>- notifications<br/>- ratings<br/>- transactions<br/>- trust"]
    end
    
    subgraph Flask[" Microservicio Flask - PAYMENTS"]
        FlaskServer["Flask + Gunicorn<br/>Port 8080<br/>Payment Service"]
        FlaskModules["Módulos:<br/>- routes (/api/v2/payments)<br/>- services<br/>- validators<br/>- repositories"]
    end
    
    DBDjango["SQLite<br/>Django DB<br/>db.sqlite3<br/>accounts, market,<br/>geo, notifications"]
    
    DBFlask["SQLite<br/>Payments DB<br/>/app/data/payments.db<br/>Aislada del monolito"]
    
    Cliente -->|HTTP| Nginx
    
    Nginx -->|/api/v1/*| DjangoServer
    Nginx -->|/api/v2/payments| FlaskServer
    Nginx -->|/static/* /media/* /default/*| DjangoServer
    
    DjangoServer --> DjangoApps
    DjangoApps --> DBDjango
    
    FlaskServer --> FlaskModules
    FlaskModules --> DBFlask
    
    style Cliente fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style Nginx fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style Django fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style Flask fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style DBDjango fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style DBFlask fill:#fce4ec,stroke:#880e4f,stroke-width:2px
```
## Conclusion

La solucion aplica correctamente el patron Strangler, ya que permite mantener operativo el monolito mientras la funcionalidad de pagos empieza a migrarse a un microservicio independiente. Esto reduce riesgo, evita una reescritura total y prepara al sistema para una evolucion gradual.