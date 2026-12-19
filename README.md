# Lotus

Tracker diario de metas basado en el mandala chart. Funciona sin internet y guarda todo en tu navegador.

## Publicarlo en GitHub Pages
1. Creá un repositorio nuevo (puede ser privado si tenés GitHub Pro; si no, público).
2. Subí **todo el contenido de esta carpeta**. En la página de GitHub "Add file → Upload files", **arrastrá** los archivos y la carpeta `icons` juntos (si los elegís con el botón, las carpetas no se suben) (index.html, sw.js, manifest.webmanifest y la carpeta icons/) a la raíz del repositorio.
3. En el repo: Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
4. En un par de minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Instalarlo como app
Abrí esa dirección en Chrome o Edge y tocá el ícono de instalar en la barra de direcciones (o Menú → "Instalar Lotus"). Se abre en su propia ventana y funciona sin conexión.

## Tus datos
- Viven solo en el navegador de esa PC (IndexedDB). No se suben a ningún lado.
- **Respaldo automático:** en Configuración → Respaldo → "Activar respaldo automático", elegí un archivo en una carpeta tuya (ideal: una carpeta sincronizada con Drive u OneDrive). Lotus lo reescribe cada vez que registrás algo. Si el navegador pide permiso de nuevo, aparece "Reconectar" en la barra lateral.
- **Exportar / importar:** desde Configuración. Importar reemplaza todo por el contenido del archivo.

## Atajos de teclado (pestaña Hoy)
- ← / → : día anterior / siguiente
- Shift + flechas: mover la selección por el grid
- Enter: marcar o desmarcar la acción seleccionada
- N: escribir la nota de la acción seleccionada
- Esc: cerrar el panel

## Ver una demostración
Agregá `#demo` al final de la dirección: carga datos de ejemplo en memoria, sin tocar tus datos.

## Actualizar la app
Si cambiás algo en los archivos, subí la versión nueva y cambiá `lotus-v1` por `lotus-v2` (y así) en la primera línea de `sw.js`, para que el navegador descargue la versión nueva.

## Estructura del código
`index.html` está dividido en capas: fechas, datos iniciales, almacenamiento, lógica (funciones puras sin DOM), estado, interfaz y respaldo. Para migrar a React, la lógica y el almacenamiento se reutilizan tal cual; solo se reescribe la interfaz. El formato del respaldo lleva `"format": 1` para poder leer datos viejos en versiones futuras.
