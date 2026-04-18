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

AQUI AGREGA LAURA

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

## Conclusion

La solucion aplica correctamente el patron Strangler, ya que permite mantener operativo el monolito mientras la funcionalidad de pagos empieza a migrarse a un microservicio independiente. Esto reduce riesgo, evita una reescritura total y prepara al sistema para una evolucion gradual.