# 🐙 Guía de Supervivencia Git y GitHub

> **El concepto mental clave:**  
> **Git** es la herramienta local en tu computadora que toma "fotos" (commits) de tu código.  
> **GitHub** es el disco duro en la nube (la red social) donde subes esas fotos para no perderlas.

---

## 1️⃣ La Primera Vez (Conectar tu PC con GitHub)

Este es el proceso que **solo se hace una vez por proyecto**. Es como comprar una carpeta nueva, ponerle nombre y avisarle a la nube que la vas a usar.

```bash
# 1. En tu computadora (Avisa que esta carpeta usará Git)
git init

# 2. Mete todos los archivos actuales a la caja
git add .

# 3. Sella la caja con una etiqueta descriptiva
git commit -m "Mi primer commit: Todo listo"

# 4. Cambia el nombre de la rama por defecto a 'main' (el estándar moderno)
git branch -M main

# 5. Dile a tu PC cuál es la URL de tu "almacén" en GitHub
# (Copia esta URL directamente de tu repositorio recién creado en github.com)
git remote add origin https://github.com/tu-usuario/tu-repositorio.git

# 6. Sube la caja a la nube por primera vez (la 'u' enlaza tu PC con la nube para siempre)
git push -u origin main
```

---

## 2️⃣ El Día a Día (Tu rutina de trabajo)

Ya conectaste todo. Hoy abres tu PC, programas un par de horas, cambias el color de un botón y creas una nueva sección. Ya es hora de ir a dormir. Para guardar tu progreso en la nube haces **la santa trinidad**:

```bash
# 1. ¿Qué modifiqué hoy? Mete TODO a la caja de envío
git add .

# 2. Ponle una etiqueta a la caja explicando qué hiciste
git commit -m "Cambié el color del footer y agregué la galería"

# 3. Envía la caja a GitHub
git push
```
*Tip de pro: No necesitas hacer `push` después de cada `commit`. Puedes hacer 5 commits durante el día y un solo `push` al final del día.*

---

## 3️⃣ Ramas (Branches): Universos Paralelos

Las ramas sirven para no dañar el código que ya funciona (tu rama `main`).
Imagina que la página ya está subida en Vercel y un cliente la está viendo, pero tú quieres experimentar un nuevo diseño loquísimo de Navbar. Si lo haces en `main` y te equivocas, rompes el sitio público. Para eso usas una rama.

### El flujo de trabajo con ramas

```bash
# 1. Crear un universo paralelo (rama) y viajar hacia él inmediatamente
git checkout -b feature-nuevo-navbar

# (Aquí programas, modificas, rompes cosas... no pasa nada, estás en otra rama)

# 2. Guardas tus cambios en ese universo paralelo
git add .
git commit -m "Probando diseño loco en el navbar"

# 3. Subir esa rama a GitHub (para tener un respaldo o para que otro programador la vea)
git push origin feature-nuevo-navbar
```

### Regresar al mundo real (main) y fusionar (Merge)

Tu nuevo Navbar quedó hermoso y ahora quieres que sea el código oficial.

```bash
# 1. Vuelves al universo original (cuidado: ¡tu código loco desaparecerá de tu pantalla! Es normal)
git checkout main

# 2. Te traes los cambios del universo paralelo hacia main
git merge feature-nuevo-navbar

# 3. Ahora que main tiene el nuevo Navbar, lo subes a la nube pública
git push
```

---

## 🆘 Auxilio / Comandos Salvavidas

- **¿Qué archivos he modificado pero aún no he guardado en una caja?**
  ```bash
  git status
  ```

- **¿Quiero descartar TODOS los cambios que hice hoy porque arruiné el código y quiero volver a la última vez que hice un commit?**
  ```bash
  git checkout . 
  # ⚠️ ADVERTENCIA: Destruye todo lo que no esté guardado.
  ```

- **¿Quiero ver el historial de las cajas (commits) que he hecho?**
  ```bash
  git log --oneline
  ```

- **¿Estoy trabajando con otra persona (o en otra laptop mía) y quiero bajar los cambios que hicieron ellos?**
  ```bash
  git pull
  ```
