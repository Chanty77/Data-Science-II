# Data Science II – Práctica de Fundamentos de Python

## 1. Descripción del proyecto

Este repositorio contiene una práctica de programación en Python orientada a desarrollar conocimientos fundamentales aplicados a Ciencia de Datos.

El ejercicio simula situaciones sencillas de gestión comercial y permite trabajar con variables, estructuras de datos, lógica de programación y funciones para realizar cálculos estadísticos básicos.

## 2. Objetivos

- Definir variables y reconocer distintos tipos de datos.
- Manipular listas y recorrer sus elementos.
- Aplicar estructuras condicionales para resolver situaciones de negocio.
- Utilizar diccionarios para almacenar y consultar información.
- Crear funciones reutilizables para realizar cálculos.
- Interpretar los resultados obtenidos durante la ejecución del código.

## 3. Estructura del repositorio

```text
Data-Science-II/
│
├── README.md
└── practica_python.ipynb
```

**Descripción de los archivos:**

- `README.md`: documentación general, objetivos e instrucciones de ejecución.
- `practica_python.ipynb`: notebook con el desarrollo de las cuatro tareas, código Python y resultados de ejecución.

## 4. Tecnologías y entorno de ejecución

- Lenguaje: Python 3.
- Entorno de desarrollo: Google Colab.
- Control de versiones y publicación: GitHub.

**Dependencias:** el ejercicio utiliza funciones y estructuras nativas de Python. No requiere instalar bibliotecas externas.

## 5. Desarrollo de las actividades

### Tarea 1 – Definición de variables

Se definieron variables para representar información de un producto:

- `producto`: nombre del producto.
- `precio`: precio de venta.
- `stock`: cantidad disponible.
- `descuento_disponible`: indicador booleano de disponibilidad de descuento.

Se utilizó una expresión `f-string` para mostrar los datos de manera organizada.

**Evidencia esperada:** impresión de los datos del producto, incluyendo nombre, precio, stock y disponibilidad de descuento.

### Tarea 2 – Lógica de negocio (listas, bucles y condicionales)

Se creó una lista denominada `precios` con diferentes valores numéricos.

Mediante un bucle `for` y una estructura `if/else`, se clasificaron los precios:

- Mayor a 100: "Caro".
- Menor o igual a 100: "Económico".

**Evidencia esperada:** clasificación individual de cada precio de la lista.

### Tarea 3 – Estructuras de datos (diccionarios)

Se creó un diccionario denominado `almacen` para representar productos y sus cantidades disponibles.

Se realizaron las siguientes operaciones:

- Creación del diccionario.
- Incorporación de un nuevo producto.
- Consulta del stock de un producto específico.
- Visualización del contenido actualizado del almacén.

**Evidencia esperada:** consulta del stock de Batería y visualización del diccionario con el nuevo producto Espejo.

### Tarea 4 – Modularización con funciones

Se desarrolló la función:

`def resumen_estadistico(numeros):`

La función recibe una lista numérica y devuelve un diccionario con tres resultados:

- `suma_total`: suma de los valores.
- `promedio`: media aritmética.
- `cantidad_elementos`: cantidad de valores procesados.

Se probó con la lista `[10, 20, 30]`.

**Evidencia esperada:**

```python
{
    'suma_total': 60,
    'promedio': 20.0,
    'cantidad_elementos': 3
}
```

## 6. Instrucciones de ejecución

1. Ingresar al repositorio de GitHub.
2. Abrir el archivo `practica_python.ipynb`.
3. Seleccionar la opción para abrirlo en Google Colab o acceder mediante el siguiente enlace:

   [Abrir notebook en Google Colab](https://colab.research.google.com/github/Chanty77/Data-Science-II/blob/main/practica_python.ipynb)

4. Ejecutar las celdas en orden utilizando el botón "Ejecutar" o la opción "Ejecutar todo".
5. Verificar los resultados que aparecen debajo de cada celda de código.

## 7. Verificación de los criterios de la práctica

| Criterio | Evidencia en el notebook |
|---|---|
| Variables y tipos de datos | Tarea 1 |
| Uso de f-strings | Tarea 1 |
| Lista con valores numéricos | Tarea 2 |
| Bucle y condicionales | Tarea 2 |
| Diccionario y actualización | Tarea 3 |
| Consulta de elementos | Tarea 3 |
| Función con un parámetro | Tarea 4 |
| Retorno de un diccionario | Tarea 4 |
| Ejecución y resultados | Salidas de las cuatro tareas |

## 8. Conclusión

La práctica permitió aplicar los fundamentos de Python mediante ejercicios vinculados con situaciones comerciales sencillas.

Se trabajó con distintos tipos de datos, estructuras de control, colecciones y funciones, incorporando también la interpretación de los resultados obtenidos.

El desarrollo constituye una base para continuar avanzando en programación, análisis y manipulación de datos.

---

**Autor:** Santiago Santillán  
**Formación:** Data Science II  
**Área de interés:** Data Analytics | Data Science | Business Intelligence
