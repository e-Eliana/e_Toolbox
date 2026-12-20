# e_Toolbox

Portal público de entrada al entorno de herramientas.

## Arquitectura

- **Este repositorio (`e-Eliana/e_Toolbox`) es público.** Contiene únicamente la página de entrada y los recursos públicos del portal.
- **`e-Eliana/Toolbox` es privado.** Conserva las herramientas, scripts, HTML y assets originales.
- El acceso al contenido privado se controla con los permisos nativos de GitHub.

## Publicación con GitHub Pages

1. Abrir **Settings → Pages** en este repositorio.
2. En **Build and deployment**, seleccionar **Deploy from a branch**.
3. Elegir la rama **main** y la carpeta **/(root)**.
4. Guardar. GitHub publicará el portal estático.

## Acceso

El botón principal dirige al repositorio privado. Cada visitante debe iniciar sesión en GitHub con una cuenta que tenga permiso de lectura en `e-Eliana/Toolbox`.

**Límite importante:** GitHub Pages es hosting estático. No puede validar por sí solo una contraseña compartida ni mantener secretos de servidor. Este portal no simula una protección con contraseña: usa el control de acceso real de GitHub para el repositorio privado.
