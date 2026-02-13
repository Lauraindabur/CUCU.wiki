# Módulo: Publicación de Comida Casera (CUCU)

*Problema:*
La publicación de comida casera implicaba validar los datos del plato, gestionar la lógica de negocio y notificar a los usuarios, todo mezclado en la vista. Esto dificultaba todo el mantenimiento del programa.

*Solución Arquitectónica:*
- *Service Layer:* Se creó CucuService para orquestar el flujo de publicación.
- *Factory:* NotificacionFactory decide si enviar notificaciones reales o simuladas, dependiendo de la variable de entorno CUCU_ENV.
- *Builder:* CucuBuilder permite construir el objeto CUCU paso a paso, validando que todos los campos estén presentes antes de guardar.

*Snippet Clave:*
```python
# core/services.py
from domain.cucu_builder import CucuBuilder
from infra.notificacion_factory import NotificacionFactory

class CucuService:
    def __init__(self, notificador=None):
        self.notificador = notificador or NotificacionFactory.crear_notificador()

    def diseñar_cucu(self, datos):
        builder = CucuBuilder()
        cucu_obj = (
            builder
            .con_titulo(datos['titulo'])
            .con_descripcion(datos['descripcion'])
            .con_precio(datos['precio'])
            .con_ubicacion(datos['ubicacion'])
            .build()
        )
        cucu_obj.save()
        self.notificador.enviar(f"Nuevo CUCU publicado: {cucu_obj.titulo}")
        return cucu_obj

```
---

# Módulo: Notificaciones

*Problema:*
La lógica de notificación estaba mezclado dentro de la vista y no permitía cambiar fácilmente entre un entorno de pruebas y uno real.

*Solución Arquitectónica:*
- *Factory:* NotificacionFactory selecciona el tipo de notificador según la variable de entorno CUCU_ENV.
    - Si es MOCK, imprime en consola.
    - Si es REAL, simula el envío real.

*Snippet Clave:*

```python
# infra/notificacion_factory.py
import os

class Notificador:
    def enviar(self, mensaje):
        print(f"[REAL] Notificación: {mensaje}")

class NotificadorMock:
    def enviar(self, mensaje):
        print(f"[MOCK] Notificación: {mensaje}")

class NotificacionFactory:
    @staticmethod
    def crear_notificador():
        entorno = os.environ.get('CUCU_ENV', 'MOCK')
        if entorno == 'REAL':
            return Notificador()
        return NotificadorMock()

```
---


# Módulo: Construcción de CUCU (Builder)

*Problema:*
La creación del objeto CUCU era propensa a errores y no validaba todos los campos requeridos antes de guardar.

*Solución Arquitectónica:*
- *Builder:* CucuBuilder permite construir el objeto paso a paso, validando que todos los campos estén presentes antes de llamar a build().

*Snippet Clave:*

```python
# domain/cucu_builder.py
class CucuBuilder:
    def __init__(self):
        self._titulo = None
        self._descripcion = None
        self._precio = None
        self._ubicacion = None

    def con_titulo(self, titulo):
        self._titulo = titulo
        return self

    def con_descripcion(self, descripcion):
        self._descripcion = descripcion
        return self

    def con_precio(self, precio):
        self._precio = precio
        return self

    def con_ubicacion(self, ubicacion):
        self._ubicacion = ubicacion
        return self

    def build(self):
        if not all([self._titulo, self._descripcion, self._precio, self._ubicacion]):
            raise ValueError("Faltan datos para crear el CUCU")
        return Cucu(
            titulo=self._titulo,
            descripcion=self._descripcion,
            precio=self._precio,
            ubicacion=self._ubicacion
        )
```

---

# Módulo: Vista (View)

*Problema:*
La vista mezclaba lógica de negocio y detalles de infraestructura, dificultando el testeo y la reutilización.

*Solución Arquitectónica:*
- La vista (DiseñarCucuView) solo recibe la petición y delega todo el flujo a CucuService.

*Snippet Clave:*
```python
# core/views.py
from django.views import View
from django.http import JsonResponse
from django.utils.decorators import method_decorator
from django.views.decorators.csrf import csrf_exempt
from .services import CucuService
import json

@method_decorator(csrf_exempt, name='dispatch')
class DiseñarCucuView(View):
    def post(self, request):
        datos = json.loads(request.body)
        cucu = CucuService().disenhar_cucu(datos)
        return JsonResponse({'id': cucu.id, 'titulo': cucu.titulo})

```
---

# Diagrama de clases
![CUCU](https://github.com/user-attachments/assets/c32a9999-01bc-4303-ab13-713e5c306e28)

