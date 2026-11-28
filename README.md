
# FORM-IC-01 — Microservicios en VALORANT

## Datos generales

- Estudiante: Leonel Leonidas Zambrano Triviño
- Universidad: Universidad Técnica Estatal de Quevedo
- Carrera: Ingeniería en Software
- Asignatura: Aplicaciones Distribuidas
- Empresa investigada: Riot Games
- Arquitectura: Microservicios

## Descripción

Investigación individual sobre la arquitectura de
microservicios utilizada en VALORANT, sus beneficios,
desafíos, escalabilidad y aplicación al proyecto de
gestión documental para la titulación de la UTEQ.

## Compilación

Compilador: pdfLaTeX.

Archivo principal: main.tex.

### Dependencias

- MiKTeX o TeX Live.
- Biber.
- biblatex.
- biblatex-ieee.
- babel (español).
- geometry.
- graphicx.
- lmodern.
- hyperref.

### Orden de compilación

```sh
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado se genera en main.pdf.

Para compilar el documento de entrega del SGA:

```sh
pdflatex entrega-sga.tex
```

## Estructura

- main.tex: código fuente de la investigación.
- main.pdf: investigación compilada.
- referencias.bib: referencias bibliográficas.
- capturas/: evidencias anotadas de la fuente oficial.
- entrega-sga.tex: documento de entrega.
- entrega-sga.pdf: PDF con el enlace del repositorio.

## Fuentes

- Riot Games: Scalability and Load Testing for VALORANT.
- https://doi.org/10.1002/spe.3069
- https://doi.org/10.3390/app12115507

## Uso de inteligencia artificial

Se utilizó ChatGPT como apoyo en la búsqueda de
referencias, organización del contenido, elaboración
del borrador y preparación del código LaTeX.

