# TECNOLOGICO NACIONAL DE MEXICO
## INSTITUTO TECNOLOGICO DE MILPA ALTA II
### **# Práctica 2: Ramas y Pull Requestb**
**Gonzalez Garcia Daniela Zoe**
No. Control: **241190095**
Fundamentos de Ingenieria de SOftware
Ingenieria en Sistemas Computacionales
Docente: Ing. Diego Alberto Bollas Paredes
30/11/2026

---


**Objetivo:** simular el flujo de trabajo real: crear una rama, hacer cambios, subirla a GitHub, abrir un Pull Request y fusionarlo.
**Duración estimada:** 25-30 minutos.
**Requisito:** haber completado la Práctica 1 (usaremos el mismo repositorio).
**Comandos que usarás:** `switch`, `branch`, `push`, `pull`, `merge`, `restore`, `revert`.

## Paso 1. Asegurarte de estar actualizado

```bash
git switch master
git pull
```

**Resultado:** 
![Imagen 1](Imagenes/imagen1.png)

## Paso 2. Crear una rama nueva

```bash
git switch -c agrega-seccion-metas
git branch
```

**Resultado:**
![Imagen 2](Imagenes/imagen2.png) 

## Paso 3. Hacer cambios en la rama

Edita el `README.md` agregando una sección:

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
```
**Resultado:**
![Imagen 3](Imagenes/imagen3.png)

Revisa y guarda:

```bash
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
```
**Resultado:**
![Imagen 4](Imagenes/imagen4.png)

## Paso 4. Comprobar que `master` no cambió

```bash
git switch master
cat README.md
```

**Resultado:**
![Imagen 5](Imagenes/imagen5.png) 

Regresa a tu rama:

```bash
git switch agrega-seccion-metas
cat README.md
```

**Resultado:**
![Imagen 6](IMagenes/imagen6.png)

## Paso 5. Subir la rama a GitHub

```bash
git push -u origin agrega-seccion-metas
```
**Resultado:**
![Imagen 7](Imagenes/imagen7.png)

## Paso 6. Abrir el Pull Request

1. En GitHub, verás un aviso amarillo **"Compare & pull request"**. Haz clic en él (o ve a la pestaña *Pull requests* → *New pull request*).
2. Base: `master` ← Compare: `agrega-seccion-metas`.
3. Título: `Agrega sección de metas`.
4. Descripción: una o dos líneas explicando el cambio.
5. Haz clic en **Create pull request**.
6. Revisa la pestaña **Files changed**: verás las líneas agregadas en verde.

**Resultado:**
![Imagen 8](Imagenes/imagen8.png)

## Paso 7. Fusionar (Merge)

1. Haz clic en **Merge pull request** → **Confirm merge**.
2. Opcional: haz clic en **Delete branch** para limpiar.

**Resultado:**
![Imagen 9](Imagenes/imagen9.png)

## Paso 8. Actualizar tu copia local

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```

**Resultado:**
![Imagen 10](Imagenes/imagen10.png)

## Paso 9. Practicar cómo deshacer errores

Haz un cambio equivocado a propósito:

```bash
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
```
**Resultado:**
![Imagen 11](Imagenes/imagen11.png)

**Opción A: descartar el cambio (aún sin commit)**

```bash
git restore pendientes.md
git status
```

**Resultado:**
![Imagen 12](Imagenes/imagen12.png) 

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

**Resultado:** 
![Imagen 13](Imagenes/imagen13.png)
![Imagen 14](Imagenes/imagen14.png)

Sube todo a GitHub:

```bash
git push
```
**Resultado:**
![Imagen 15](Imagenes/imagen15.png)
## Punto de control

- En GitHub, la pestaña **Pull requests → Closed** muestra tu PR fusionado.
- `README.md` en `master` incluye la sección de metas.
- El historial muestra el commit equivocado y su `revert`.

---
## Conclusión

Al finalizar esta práctica aprendí a trabajar con ramas en Git, comprendiendo que permiten realizar modificaciones sin afectar directamente la versión principal de un proyecto, también aprendí a subir ramas a GitHub, crear Pull Requests y fusionar los cambios mediante la opción Merge, además, conocí dos formas de corregir errores: `git restore`, que permite descartar modificaciones que todavía no se han guardado en un commit, y `git revert`, que crea un nuevo commit para deshacer cambios anteriores. 
Esta práctica me ayudó a comprender la importancia de organizar el trabajo, revisar las modificaciones y mantener un historial de versiones cuando se desarrolla un proyecto de manera individual o colaborativa.

---

## Problemas frecuentes

| Problema | Posible causa y solución |
|---|---|
| `fatal: not a git repository` | No estás dentro de la carpeta del repo. Usa `cd` hacia ella. |
| `Author identity unknown` | Falta configurar `user.name` y `user.email`. |
| `Permission denied (publickey)` | Tu clave SSH no está agregada en GitHub. Revisa la sección de configuración de la guía. |
| `remote origin already exists` | Ya conectaste el remoto. Revisa con `git remote -v` o cámbialo con `git remote set-url origin URL`. |
| `rejected ... fetch first` | El remoto tiene cambios que no tienes. Ejecuta `git pull` y vuelve a intentar el `push`. |
| El editor se queda abierto tras `git revert` o un merge | Guarda y cierra el editor (en Vim: `Esc`, luego `:wq` y `Enter`). |
