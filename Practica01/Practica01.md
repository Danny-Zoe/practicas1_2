# TECNOLOGICO NACIONAL DE MEXICO
## INSTITUTO TECNOLOGICO DE MILPA ALTA II
### **Práctica 1: Tu primer repositorio, de local a GitHub**
**Gonzalez Garcia Daniela Zoe**
No. Control: **241190095**
Fundamentos de Ingenieria de SOftware
Ingenieria en Sistemas Computacionales
Docente: Ing. Diego Alberto Bollas Paredes
30/11/2026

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

**Resultado:** 
![Imagen 1](Imagenes/imagen%201.png)

## Paso 2. Revisar el estado

```bash
git status
```

**Resultado:** 
![Imagen 2](Imagenes/imagen%202.png)

## Paso 3. Crear tu primer archivo

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
```

**Resultado:** 
![Imagen 3](Imagenes/imagen%203.png)

## Paso 4. Agregarlo al staging y hacer el primer commit

```bash
git add pendientes.md
git status
git commit -m "Crea lista de pendientes"
```
**Resultado:** 
![Imagen 4](Imagenes/imagen%204.png)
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

**Resultado:** 
![Imagen 5](Imagenes/imagen%205.png)

Guarda el cambio:

```bash
git add .
git commit -m "Agrega dos tareas a la lista"
```
**Resultado:**
![Imagen 6](Imagenes/imagen%206.png)


## Paso 6. Un tercer commit con un archivo nuevo

```bash
echo "Proyecto de práctica para aprender Git" > README.md
git add README.md
git commit -m "Agrega README"
```
**Resultado:**
![Imagen 7](Imagenes/imagen%207.png)

## Paso 7. Revisar el historial

```bash
git log --oneline
```

**Resultado:** 
![Imagen 8](Imagenes/imagen%208.png)
*(Los códigos serán distintos en tu equipo.)*

## Paso 8. Crear el repositorio en GitHub

1. Entra a <https://github.com> e inicia sesión.
2. Haz clic en **New** (o el botón **+** → *New repository*).
3. Nombre: `practica1_2`.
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
**Resultado:**
![Imagen 9](Imagenes/imagen%209.png)

> Si usas HTTPS, la URL será `https://github.com/TU-USUARIO/practica-git.git`.

## Punto de control

- Recarga la página del repositorio en GitHub: deben aparecer `pendientes.md` y `README.md`.
- Haz clic en **commits**: deben aparecer tus 3 commits con sus mensajes.

**Resultado:**
![Imagen 10](Imagenes/imagen%2010.png)
![Imagen 11](Imagenes/imagen%2011.png)
## Extra

Crea un archivo `.gitignore` que ignore los archivos `*.log` y la carpeta `secretos/`. Crea un archivo `prueba.log` y verifica con `git status` que Git **no** lo muestra. Luego haz commit y push del `.gitignore`.
**Resultado:**
![Imagen 12](Imagenes/imagen%2012.png)

---

## Conclusion
## Conclusión

Al finalizar esta práctica aprendí a crear y administrar un repositorio utilizando Git, así como a registrar los cambios de un proyecto mediante commits, también comprendí la diferencia entre agregar archivos al área de preparación y guardar los cambios definitivamente. 
Aprendí a consultar el historial con `git log`, identificar modificaciones con `git diff` y conectar un repositorio local con GitHub para publicar mis archivos, finalmente, conocí la utilidad del archivo `.gitignore` para evitar que determinados archivos se incluyan en el seguimiento.
 Esta práctica me permitió comprender mejor cómo funciona el control de versiones y la importancia de utilizar estas herramientas para organizar y mantener mis proyectos.
