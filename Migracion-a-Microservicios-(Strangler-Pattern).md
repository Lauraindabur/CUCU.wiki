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

Espacio reservado para que el equipo documente aqui la extraccion de la logica de pagos hacia Flask.

Sugerencias para completar esta seccion:

- Endpoint o endpoints expuestos por el microservicio.
- Logica de negocio aislada del monolito.
- Manejo de errores y respuestas JSON.
- Estructura general del microservicio.

### Parte Docker

Espacio reservado para que el equipo documente aqui la contenedorizacion e integracion con Docker.

Sugerencias para completar esta seccion:

- Dockerfile del microservicio.
- Servicio agregado en docker-compose.yml.
- Red o comunicacion entre Django, Flask y Nginx.
- Variables de entorno o volumenes necesarios.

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

## Estado actual

La decision del modulo ya quedo justificada y la parte de Nginx ya quedo implementada. Queda pendiente completar en esta misma pagina la documentacion detallada de Flask y Docker por parte del resto del equipo.

## Conclusion

La solucion aplica correctamente el patron Strangler, ya que permite mantener operativo el monolito mientras la funcionalidad de pagos empieza a migrarse a un microservicio independiente. Esto reduce riesgo, evita una reescritura total y prepara al sistema para una evolucion gradual.