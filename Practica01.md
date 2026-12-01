

### Nombre de la institución:Tecnologico de Milpa Alta II

### Materia: Fundamentos de Ingenieria de Software

### Alumno(a): Meza Galvan Xochitl Valeria

### Docente:Ing. Diego Alberto Bollas Paredes

### Fecha: 30 de noviembre de 2026

# Práctica 1: Tu primer repositorio, de local a GitHub
---
### **Introducción**

En esta práctica se aprenderá a utilizar Git y GitHub como herramientas fundamentales para el control de versiones y la administración de proyectos de software. Se realizarán diferentes actividades, como la creación de un repositorio local, la elaboración y modificación de archivos, el registro de cambios mediante commits y la revisión del historial de versiones. Asimismo, se aprenderá a conectar un repositorio local con GitHub para subir los archivos y mantener un respaldo del proyecto en la nube. Con estas actividades se busca comprender la importancia del control de versiones y adquirir conocimientos básicos para organizar y administrar proyectos de programación.

---
**Objetivo:** crear un proyecto, guardar varias versiones con commits, revisar el historial y subirlo a GitHub.
**Duración estimada:** 20-25 minutos.
**Comandos que usarás:** `init`, `status`, `add`, `commit`, `log`, `diff`, `remote`, `push`.

**Requisitos previos:**
- Git instalado (`git --version` funciona).
- Identidad configurada (`user.name` y `user.email`).
- Cuenta en GitHub con autenticación lista (token o SSH).

---
## Paso 1. Crear la carpeta e iniciar el repositorio

```bash
mkdir practica-git
cd practica-git
git init
```

**Deberías ver:** un mensaje como `Initialized empty Git repository in .../practica-git/.git/`

![captura uno](./imagenes/cap1.png)

## Paso 2. Revisar el estado

```bash
git status
```

**Deberías ver:** `On branch master` y `No commits yet`. Git aún no tiene nada que guardar.

![captura uno](./imagenes/cap2.png)

## Paso 3. Crear tu primer archivo

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```

**Deberías ver:** `pendientes.md` aparece en rojo como *Untracked files* (archivo sin seguimiento).

![captura uno](./imagenes/cap3.png)

## Paso 4. Agregarlo al staging y hacer el primer commit

```bash
git add pendientes.md
git status
```

**Deberías ver:** el archivo ahora en verde como *Changes to be committed*.

```bash
git commit -m "Crea lista de pendientes"
```
![captura uno](./imagenes/cap4.png)

## Paso 5. Hacer un segundo cambio

Agrega contenido al archivo:

```bash
echo "- Aprender Git" >> pendientes.md
echo "- Crear mi cuenta de GitHub" >> pendientes.md
```

Mira qué cambió antes de guardarlo:

```bash
git diff
```

**Deberías ver:** las líneas nuevas marcadas con `+` en verde.

![captura](./imagenes/cap5.png)

Guarda el cambio:

```bash
git add .
git commit -m "Agrega dos tareas a la lista"
```
![captura](./imagenes/cap6.png)

## Paso 6. Un tercer commit con un archivo nuevo

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```
![captura](./imagenes/cap7.png)

## Paso 7. Revisar el historial

```bash
git log --oneline
```
![captura](./imagenes/cap8.png)

**Deberías ver:** tres líneas, una por cada commit, de la más reciente a la más antigua. Por ejemplo:

```
c3a91f2 Agrega README
8be4d07 Agrega dos tareas a la lista
1f6a2cc Crea lista de pendientes
```

*(Los códigos serán distintos en tu equipo.)*

## Paso 8. Crear el repositorio en GitHub

1. Entra a <https://github.com> e inicia sesión.
2. Haz clic en **New** (o el botón **+** → *New repository*).
3. Nombre: `practica-git`.
4. Déjalo **vacío**: no marques "Add a README" ni otros archivos iniciales.
5. Haz clic en **Create repository**.

## Paso 9. Conectar y subir

Copia la URL que GitHub te muestra y úsala (ejemplo con SSH):

```bash
git remote add origin git@github.com:TU-USUARIO/practica-git.git
git remote -v
git branch -M master
git push -u origin master
```

> Si usas HTTPS, la URL será `https://github.com/TU-USUARIO/practica-git.git`.

![](./imagenes/cap9.png)

## Punto de control

- Recarga la página del repositorio en GitHub: deben aparecer `pendientes.md` y `README.md`.
- Haz clic en **commits**: deben aparecer tus 3 commits con sus mensajes.

![](./imagenes/cap10.png)

## Extra

Crea un archivo `.gitignore` que ignore los archivos `*.log` y la carpeta `secretos/`. Crea un archivo `prueba.log` y verifica con `git status` que Git **no** lo muestra. Luego haz commit y push del `.gitignore`.

![](./imagenes/Captura%20de%20pantalla%202026-11-30%20220027.png)

---
### **Conclusión**
Al finalizar esta práctica, se logró comprender el funcionamiento básico de Git y GitHub, así como la importancia de utilizar estas herramientas durante el desarrollo de proyectos de software. Se aprendió a crear repositorios, agregar archivos, registrar modificaciones mediante commits, consultar el historial de cambios y subir un proyecto a GitHub. Además, se conoció la utilidad del archivo .gitignore para evitar que determinados archivos o carpetas sean incluidos en el seguimiento del repositorio. En conclusión, esta práctica permitió desarrollar habilidades para administrar proyectos de manera organizada, mantener un control de sus diferentes versiones y contar con un respaldo de los archivos en una plataforma en línea.