# Lotus

Tracker diario de metas basado en el mandala chart. Funciona sin internet y guarda todo en tu navegador.

## Instalarlo como app
Abrí https://santiagosufia.github.io/lotus en Chrome o Edge y tocá el ícono de instalar en la barra de direcciones (o Menú → "Instalar Lotus"). Se abre en su propia ventana y funciona sin conexión.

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

## Estructura del código
`index.html` está dividido en capas: fechas, datos iniciales, almacenamiento, lógica (funciones puras sin DOM), estado, interfaz y respaldo. Para migrar a React, la lógica y el almacenamiento se reutilizan tal cual; solo se reescribe la interfaz. El formato del respaldo lleva `"format": 1` para poder leer datos viejos en versiones futuras.
