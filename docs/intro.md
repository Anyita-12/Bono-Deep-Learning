# Demostraciones y cálculos de Deep Learning

**Bonificación de Deep Learning · Universidad del Norte · Noviembre de 2026**

Autora: Anyely Sanjuan Benavides · Profesor: Dr. Lihki Rubio

```{figure} images/portada_tienda.png
:width: 100%
:align: center
:name: fig-portada

Composiciones sucesivas de la función tienda. Una red profunda de dos neuronas por capa las calcula de forma exacta, mientras que una red de una sola capa oculta necesita una cantidad de neuronas que se duplica con cada composición (capítulo 7). Elaboración propia.
```

## Descripción del proyecto

Este libro reúne siete ejercicios de las clases 2 y 3 del curso de Deep Learning: un cálculo numérico, una verificación y cinco demostraciones. Cada capítulo enuncia el resultado, define los símbolos con sus dimensiones, presenta la demostración paso a paso y la contrasta con un experimento en Python cuyo código y salidas están en el mismo cuaderno.

Los tres primeros capítulos corresponden al perceptrón multicapa. El capítulo 1 desarrolla a mano, con apoyo de código, cinco iteraciones de gradiente descendente sobre la red de ejemplo de la clase y analiza el efecto de la tasa de aprendizaje. El capítulo 2 demuestra la fórmula de la derivada de la sigmoide logística. El capítulo 3 deduce la condición sobre la longitud de paso que garantiza la convergencia del gradiente descendente para el error cuadrático medio.

Los cuatro capítulos siguientes corresponden a las redes convolucionales. El capítulo 4 demuestra que la retropropagación calcula el gradiente correcto con un costo proporcional al del paso hacia adelante. El capítulo 5 obtiene los gradientes de una capa convolucional. El capítulo 6 demuestra la fórmula del campo receptivo de capas apiladas. El capítulo 7 demuestra que, para cierta familia de funciones, una red profunda necesita un número de neuronas que crece de forma lineal con la profundidad, mientras que una red de una sola capa necesita un número exponencial.

Durante el trabajo encontré dos resultados que complementan el material de clase. En el ejemplo numérico de la sección 2.7, el factor de la derivada de la pérdida aparece como el doble de la pérdida en lugar del doble del error; el capítulo 1 usa el valor corregido y explica la diferencia. En el teorema del capítulo 7, la cota inferior para redes de una capa se puede mejorar en una neurona, y el capítulo incluye la demostración y una red que la alcanza.

## Contenido

```{tableofcontents}
```

## Uso de inteligencia artificial

Para elaborar este trabajo usé Claude (Anthropic) como apoyo en la programación, el análisis y la redacción. Revisé, verifiqué y aprobé todo el contenido, y asumo la responsabilidad por él.

## Referencia

Rubio, L. (2026). *Deep Learning* [Libro en línea]. Universidad del Norte. https://lihkir.github.io/DeepLearning/
