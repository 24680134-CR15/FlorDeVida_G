# Proyecto de Graficación – Figura Tipo Flor  

## Introducción  

En este trabajo de la materia de Graficación desarrollé una composición geométrica utilizando programación en Blender mediante un código base en Python. La práctica consistió en generar una figura con forma de flor, partiendo de un círculo central y agregando varios círculos alrededor que simulan los pétalos.  

El objetivo fue aplicar los conocimientos vistos en clase para crear una figura de manera automática, evitando el modelado manual y aprovechando la lógica de programación. A través de este ejercicio pude comprender cómo el código puede utilizarse como una herramienta creativa para construir diseños simétricos y visualmente atractivos dentro del entorno 3D.

Para comenzar el desarrollo del proyecto, trabajamos a partir de un código base proporcionado por el profesor. Este código nos sirvió como punto de partida para comprender la estructura del programa y la forma en que se generaban las figuras dentro del entorno. 
A partir de esa base, realizamos los ajustes necesarios para adaptarlo a nuestro objetivo y lograr la figura tipo flor.
```python
import bpy
import math

# Limpiar escena
bpy. ops.object.select_all(action='SELECT' )
bpy.ops.object.delete()

# Parámetros de la figura
radio = 3
angulo_actual = 0
paso_angular = 60 # Cada 60 grados para obtener 6 círculos alrededor

# 1. Círculo Central
bpy.ops.mesh.primitive_circle_add(radius=radio, location=(0, 0, 0), vertices=64)

# --- INICIO DEL PATRÓN REPETITIVO

# Círculo 1 (Manual)
x1 = radio * math.cos(math. radians(angulo_actual) )
y1 = radio * math.sin(math. radians(angulo_actual) )
bpy.ops.mesh.primitive_circle_add(radius=radio, location=(x1, y1, 0), vertices=64)

# Círculo 2 (Manual)
angulo_actual += paso_angular
x2 = radio * math.cos(math. radians(angulo_actual) )
y2 = radio * math. sin(math. radians(angulo_actual))
bpy.ops.mesh.primitive_circle_add(radius=radio, location=(x2, y2, 0), vertices=64)

# TODO: El alumno debe implementar un ciclo WHILE para completar
# los círculos restantes hasta llegar a los 360 grados.
```
<img width="720" height="655" alt="image" src="https://github.com/user-attachments/assets/4b16890f-d187-4fa6-902f-ed68a9fce23c" />

Posteriormente, fue necesario modificar el código base para que la figura se completara correctamente. En un inicio, los círculos no cerraban la forma de la flor, por lo que tuvimos que ajustar los valores del ángulo y la repetición del proceso hasta lograr que todos los “pétalos” se acomodaran de manera uniforme. 
Con estos cambios conseguimos que la flor quedara completa y visualmente equilibrada.

```python
import bpy
import math

# Limpiar escena
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()

# Parámetros de la figura
radio = 3
angulo_actual = 0
paso_angular = 10 # Cada 60 grados para obtener 6 círculos alrededor

# 1. Círculo Central
bpy.ops.mesh.primitive_circle_add(radius=radio, location=(0, 0, 0), vertices=64)


# Círculo 1 (Manual)
x1 = radio * math.cos(math.radians(angulo_actual))
y1 = radio * math.sin(math.radians(angulo_actual))
bpy.ops.mesh.primitive_circle_add(radius=radio, location=(x1, y1, 0), vertices=64)

# Círculo 2 (Manual)
angulo_actual += paso_angular
x2 = radio * math.cos(math.radians(angulo_actual))
y2 = radio * math.sin(math.radians(angulo_actual))
bpy.ops.mesh.primitive_circle_add(radius=radio, location=(x2, y2, 0), vertices=64)



angulo_actual += paso_angular

while angulo_actual < 360:
    x = radio * math.cos(math.radians(angulo_actual))
    y = radio * math.sin(math.radians(angulo_actual))
    
    bpy.ops.mesh.primitive_circle_add(
        radius=radio,
        location=(x, y, 0),
        vertices=64
    )
    
    angulo_actual += paso_angular
```

<img width="587" height="557" alt="image" src="https://github.com/user-attachments/assets/9d3a97cc-e9d3-4570-9c22-8e41da98c83b" />

Finalmente, comenzamos a experimentar con el código para observar cómo cambiaba el resultado al modificar distintos valores. Probamos, por ejemplo, aumentar el número de repeticiones de los círculos, lo que permitió generar una figura más densa y con mayor cantidad de “pétalos”. 
Esta parte del proceso fue importante, ya que nos ayudó a entender mejor cómo pequeños cambios en el código pueden influir directamente en la forma y el diseño final.

<img width="565" height="569" alt="image" src="https://github.com/user-attachments/assets/954c67fb-5128-47d8-8b33-7daa317f47ca" />


