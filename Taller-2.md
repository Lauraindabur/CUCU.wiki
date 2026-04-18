# Taller 02 - Strangler Pattern

## Documentacion de la parte de Nginx y seleccion del modulo

Este documento resume la parte del taller asociada a la seleccion de la funcionalidad a migrar y a la orquestacion del trafico con Nginx dentro de una migracion hibrida de monolito a microservicios.

## Objetivo

Aplicar el patron Strangler para permitir la convivencia entre el monolito en Django y un nuevo microservicio en Flask, redirigiendo el trafico de una funcionalidad especifica sin reemplazar todo el sistema de una sola vez.

## Modulo seleccionado

Se selecciono el modulo de pagos como funcionalidad a migrar.

## Matriz de decision

| Modulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento | Decision |
| --- | --- | --- | --- | --- |
| Pagos | Alta | Medio-Alto | Medio-Bajo | Seleccionado |
| Notificaciones | Media | Medio | Bajo | No seleccionado |
| Geo | Media | Alto | Medio | No seleccionado |
| Autenticacion | Alta | Medio | Alto | No seleccionado |

## Justificacion de la seleccion

El modulo de pagos fue elegido porque cumple mejor con los criterios del taller y representa una funcionalidad critica del sistema.

- Frecuencia de cambio: las reglas de validacion, los estados del pago, el manejo de errores y la integracion con pasarelas pueden cambiar con frecuencia.
- Consumo de recursos: aunque no sea el modulo mas pesado en calculo, si concentra operaciones sensibles, validaciones, persistencia y potencial integracion externa.
- Acoplamiento controlable: depende del flujo de pedidos, pero su logica puede aislarse detras de una API REST sin migrar el resto del monolito.
- Impacto de negocio: cualquier falla en pagos afecta directamente la operacion principal, por lo que aislar esta funcionalidad mejora mantenibilidad y evolucion futura.

## Solucion arquitectonica

Se configuro Nginx como gateway de entrada para bifurcar el trafico entre el monolito y el microservicio.

- Las rutas legacy `/api/v1/` siguen siendo atendidas por Django.
- La funcionalidad nueva de pagos se expone mediante `/api/v2/payments` y se envia al microservicio de pagos.
- El resto del trafico del sistema continua llegando al monolito.

### Snippet arquitectonico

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

## Implementacion realizada

La configuracion oficial de borde quedo centralizada en el archivo `nginx.conf` de la raiz del proyecto.

Comportamiento definido:

- `/api/v1/...` se reescribe a `/api/...` y se reenvia a Django.
- `/api/v2/payments` se reenvia al microservicio `payment-service:8080`.
- `/api/v2/pagos` se mantiene como compatibilidad y se redirige a `/api/v2/payments`.
- `/`, `/static/` y `/media/` permanecen en Django.
- `/health` permite verificar rapidamente que Nginx esta arriba.

## Archivos relacionados con esta parte

- `nginx.conf`: configuracion principal del proxy reverso.
- `docker-compose.nginx.snippet.yml`: referencia para integrar Nginx en Compose.
- `payment_microservice/docker-compose.example.yml`: ajustado para usar la configuracion oficial de Nginx en la raiz.

## Estado actual

La parte de Nginx y de seleccion arquitectonica ya quedo implementada. Lo pendiente para cerrar la infraestructura completa es la integracion final del `docker-compose.yml` por parte del equipo encargado de Docker.

## Conclusion

La solucion aplica correctamente el patron Strangler, ya que permite mantener operativo el monolito mientras la funcionalidad de pagos empieza a migrarse a un microservicio independiente. Esto reduce riesgo, evita una reescritura total y prepara al sistema para una evolucion gradual.