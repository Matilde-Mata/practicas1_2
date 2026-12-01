### Nombre de la institución:Tecnologico de Milpa Alta II

### Materia: Fundamentos de Ingenieria de Software

### Alumno(a): Meza Galvan Xochitl Valeria

### Docente:Ing. Diego Alberto Bollas Paredes

### Fecha: 30 de noviembre de 2026

# Práctica 2: Ramas y Pull Request

**Objetivo:** simular el flujo de trabajo real: crear una rama, hacer cambios, subirla a GitHub, abrir un Pull Request y fusionarlo.
**Duración estimada:** 25-30 minutos.
**Requisito:** haber completado la Práctica 1 (usaremos el mismo repositorio).
**Comandos que usarás:** `switch`, `branch`, `push`, `pull`, `merge`, `restore`, `revert`.

## Paso 1. Asegurarte de estar actualizado

```bash
git switch master
git pull
```

**Deberías ver:** `Already up to date.`
---
![](./imagenes/C1.png)
---
## Paso 2. Crear una rama nueva

```bash
git switch -c agrega-seccion-metas
git branch
```

**Deberías ver:** una lista con `master` y `* agrega-seccion-metas` (el asterisco indica la rama actual).
---
![](./imagenes/C2.png)
---
## Paso 3. Hacer cambios en la rama

Edita el `README.md` agregando una sección:

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
```
![](./imagenes/C3.png)

Revisa y guarda:

```bash
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
```
![](./imagenes/C3.1.png)

## Paso 4. Comprobar que `master` no cambió

```bash
git switch master
cat README.md
```

**Deberías ver:** el README **sin** la sección de metas. Tus cambios viven solo en la otra rama.

Regresa a tu rama:

```bash
git switch agrega-seccion-metas
cat README.md
```

**Deberías ver:** ahora sí aparece la sección "Metas".

![](./imagenes/C4.png)

## Paso 5. Subir la rama a GitHub

```bash
git push -u origin agrega-seccion-metas
```
![](./imagenes/C5.png)

## Paso 6. Abrir el Pull Request

1. En GitHub, verás un aviso amarillo **"Compare & pull request"**. Haz clic en él (o ve a la pestaña *Pull requests* → *New pull request*).
2. Base: `master` ← Compare: `agrega-seccion-metas`.
3. Título: `Agrega sección de metas`.
4. Descripción: una o dos líneas explicando el cambio.
5. Haz clic en **Create pull request**.
6. Revisa la pestaña **Files changed**: verás las líneas agregadas en verde.

## Paso 7. Fusionar (Merge)

1. Haz clic en **Merge pull request** → **Confirm merge**.
2. Opcional: haz clic en **Delete branch** para limpiar.

## Paso 8. Actualizar tu copia local

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```

**Deberías ver:** el commit de las metas ya dentro de `master`, y la rama local eliminada.

![](./imagenes/C8.png)

## Paso 9. Practicar cómo deshacer errores

Haz un cambio equivocado a propósito:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
```

**Opción A: descartar el cambio (aún sin commit)**

```bash
git restore pendientes.md
git status
```

**Deberías ver:** `nothing to commit, working tree clean`.

**Opción B: revertir un commit ya hecho**

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git add .
git commit -m "Agrega texto por error"
git log --oneline
git revert HEAD
```

(Se abrirá el editor con un mensaje; guarda y cierra.) Revisa de nuevo:

```bash
git log --oneline
cat pendientes.md
```

**Deberías ver:** un nuevo commit "Revert ..." y el archivo sin el texto equivocado. El historial conserva ambos movimientos.

Sube todo a GitHub:

```bash
git push
```
![](./imagenes/C9.png)

## Punto de control

- En GitHub, la pestaña **Pull requests → Closed** muestra tu PR fusionado.
- `README.md` en `master` incluye la sección de metas.
- El historial muestra el commit equivocado y su `revert`.

---
![](./imagenes/UL.png)

## Problemas frecuentes

| Problema | Posible causa y solución |
|---|---|
| `fatal: not a git repository` | No estás dentro de la carpeta del repo. Usa `cd` hacia ella. |
| `Author identity unknown` | Falta configurar `user.name` y `user.email`. |
| `Permission denied (publickey)` | Tu clave SSH no está agregada en GitHub. Revisa la sección de configuración de la guía. |
| `remote origin already exists` | Ya conectaste el remoto. Revisa con `git remote -v` o cámbialo con `git remote set-url origin URL`. |
| `rejected ... fetch first` | El remoto tiene cambios que no tienes. Ejecuta `git pull` y vuelve a intentar el `push`. |
| El editor se queda abierto tras `git revert` o un merge | Guarda y cierra el editor (en Vim: `Esc`, luego `:wq` y `Enter`). |
