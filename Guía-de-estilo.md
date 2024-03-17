**Introducción**

Este documento sirve como guía para establecer estilos y convenciones de codificación consistentes en el proyecto "devSport". Adherirse a estas pautas mejora la legibilidad, mantenibilidad y colaboración dentro del equipo de desarrollo.

**Convenciones de Nomenclatura**

- **Clases:** Utiliza PascalCase para los nombres de clases. (por ejemplo, MyClass)
- **Métodos y Funciones:** Utiliza camelCase para los nombres de métodos y funciones. (por ejemplo, myMethod)
- **Variables:** Utiliza camelCase para los nombres de variables. (por ejemplo, myVariable)
- **Constantes:** Utiliza letras mayúsculas separadas por guiones bajos para las constantes. (por ejemplo, MY_CONSTANT)
- **Identificadores:** Elige nombres descriptivos y significativos para los identificadores para mejorar la claridad del código.

**Instrucciones Condicionales**
- **Sentencias if:** Utiliza llaves {} incluso para sentencias if de una sola línea.

```
if (condición)
{
    // código aquí
}
```

- **Operador Ternario:** Utiliza con moderación y solo para condiciones simples que mejoren la legibilidad.

```
int resultado = (condición) ? valor1 : valor2;
```

**Bucles**
- **Bucles while:** Utilízalos cuando el número de iteraciones no se conoce de antemano.

```
while (condición
{
    // código aquí
}
```

- **Bucles for:** Utilízalos para iterar sobre un rango o una colección.

```
for (int i = 0; i < longitud; i++) 
{
    // código aquí
}
```

**Comentarios**
- **Comentarios en línea:** Utiliza con moderación y solo cuando sea necesario. Los comentarios deben explicar el por qué, no el cómo.

- **Comentarios de Métodos/Funciones:** No será necesario incluir comentarios a las funciones, puesto que se indicará de manera concreta el tipado y los valores de retorno.

- **Comentarios de Clases:** Proporciona una visión general de la funcionalidad y el uso de la clase,para los modelos, será necesario explicar los diferentes campos a los que está asociado en la base de datos, además de sus tipados y una corta explicación de de cada uno de ellos.


- **Nomenclatura de Ramas:** Utiliza nombres descriptivos y concisos para las ramas que reflejen el propósito de los cambios seguidos del nombre del propietario de la rama (por ejemplo, "programer1/backend").





