# Comandos de Git 
## 1. `git init`

### Qué hace?

Inicializa un nuevo repositorio Git en la carpeta actual.

### Cuándo usarlo?

Cuando quieres empezar a usar Git para rastrear cambios en un proyecto.

### Ejemplo:

``` bash
git init
```

Esto crea un directorio oculto `.git/` donde Git almacena toda la
información del repositorio.

La informacion en `.git/`no se podra ver que ya que se encuentra oculta.

---

## 2. `git add`

### Qué hace?

Agrega archivos al área de *(Staging Area)*, es decir, los prepara para ser
confirmados (commit).

### Cuándo usarlo?

Cada vez que modifiques o crees archivos y quieras incluir esos cambios
en un commit.

### Ejemplos:

Agregar un archivo específico:

``` bash
git add archivo.txt
```

Agregar todos los archivos modificados:

``` bash
git add .
```

----

## 3. `git commit`

### Qué hace?

Crea una versión guardada del proyecto con los cambios agregados con
`git add`.

### Cuándo usarlo?

Cuando tengas cambios que quieras guardar como un punto estable en la
historia del proyecto.

### Ejemplo:

``` bash
git commit -m "Descripción del cambio realizado"
```
---
## 4. `git checkout`

### Que hace?

Se utilizar para saltar entre ramas

### Cuando Utilizarlo?

Se utilizar cuando estamos en el `main` o `master` y decidimos entrar a otra rama

### Ejmplo

```bash
git checkout html
```
lo que realiza este comando es saltar a la rama `html`.

#### Tambien existe otros comando para crear ramas y entrar de una a la rama

```bash
git checkout -b html "Crea y ingresa a la rama"
```

---

## 5. `git merge`

### Qué hace?

Une los cambios de una rama con otra.

### Cuándo usarlo?

Cuando tienes una rama con cambios y quieres integrarla en otra, por
ejemplo `main`.

### Ejemplo:

``` bash
git merge nombre-de-la-rama
```

Si hay conflictos, Git te pedirá que los resuelvas manualmente antes de
finalizar el merge.

---
## Conclusión

Estos comandos son la base del uso de Git para trabajar de forma local y
mantener un control organizado del historial de tu proyecto.
