# Demostraciones y cálculos de Deep Learning

Jupyter Book con siete ejercicios de las clases 2 (perceptrón multicapa) y 3 (redes convolucionales) del curso de Deep Learning de la Universidad del Norte. Profesor: Dr. Lihki Rubio. Autora: Anyely Sanjuan Benavides.

Libro publicado: https://anyita-12.github.io/Bono-Deep-Learning/

| Capítulo | Contenido |
|---|---|
| 1 | Cinco iteraciones de gradiente descendente en un MLP |
| 2 | Derivada de la sigmoide logística |
| 3 | Longitud de paso para el error cuadrático medio |
| 4 | Retropropagación como regla de la cadena en modo inverso |
| 5 | Gradientes de una capa convolucional |
| 6 | Campo receptivo de capas convolucionales apiladas |
| 7 | Beneficio de la profundidad |

## Estructura

```
docs/                 contenido del libro
  intro.md            portada
  01_...07_*.ipynb    capítulos, guardados con sus salidas
  08_referencias.md   referencias en APA 7
  images/             figuras generadas por los cuadernos
  _static/, _templates/   panel de autora
requirements.txt      dependencias para ejecutar los cuadernos
requirements-docs.txt dependencias para compilar el libro
```

## Reproducir

Los cuadernos se ejecutan desde la carpeta `docs` y guardan sus figuras en `docs/images`. El libro no vuelve a ejecutarlos (`execute_notebooks: "off"`).

```
py -m pip install -r requirements.txt -r requirements-docs.txt
jupyter-book build docs/ --all
ghp-import -n -p -f docs/_build/html
```
