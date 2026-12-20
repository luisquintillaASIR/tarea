# Práctica con Git y Github

Proyecto realizado para la utilización de Git y GitHub
mediante el desarrollo de una página web en HTML.

## Índice

- [Instalación](#instalación)
- [Estructura](#estructura)
- [Mejoras](#mejoras)
- [Control de versiones](#control-de-versiones)

## Instalación

Para descargar el proyecto:

```bash
git clone https://github.com/luisquintillaASIR/tarea.git
cd tarea
```

Para visualizar la página desde Ubuntu WSL:

```bash
explorer.exe "$(wslpath -w index.html)"
```


## Estructura

- index.html: página principal del proyecto.
- README.md: documentación del proyecto.
- .gitignore: archivo con los archivos que son ignorados..
- .vscode/: carpeta de configuración local excluida del repositorio.

## Mejoras

### Menú de navegación

Se ha añadido un menú con dos enlaces internos:
Inicio y Acerca del proyecto.

Esta mejora se ha realizado en la rama feature/rama1.

### Tabla informativa

Se ha añadido una tabla con las herramientas utilizadas
en el proyecto: Git, GitHub y WSL.

Esta mejora se ha realizado en la rama feature/tabla.

Ambas mejoras se han incorporado a main mediante
Pull Requests utilizando merge commits.

## Control de versiones

### ¿Qué es Git?

Git es una herramienta de control de versiones que permite
registrar los cambios realizados en los archivos de un
proyecto y recuperar versiones anteriores.

### Diferencia entre Git y GitHub

Git permite gestionar las versiones del proyecto localmente.
GitHub es una plataforma que permite almacenar repositorios
remotos para facilitar el trabajo colaborativo.

### Ventajas de trabajar con ramas

Las ramas permiten desarrollar nuevas funcionalidades
sin modificar directamente la rama principal.

Una vez comprobado que los cambios funcionan correctamente,
se pueden incorporar a main mediante una fusión.

Durante este proyecto también se ha resuelto un conflicto
de fusión en el archivo index.html.

