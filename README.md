# Menú digital QR

## Preparación
- Crear un repositorio privado de GitHub, preferiblemente propiedad del restaurante.
- Colocar el menú final en `public/assets/menu.webp` (pendiente).
- Personalizar el título y reemplazar `506XXXXXXXX` por el número de WhatsApp real, sin espacios ni signo +.
- Guardar los originales en `private/originales.zip`.

## Cloudflare Pages
Conectar el repositorio y configurar:
- Production branch: main (o la rama utilizada).
- Framework preset: None.
- Build command: vacío.
- Build output directory: public.
- Root directory: raíz del repositorio.

Publicar y comprobar que el menú carga y que `/private/originales.zip` no devuelve el archivo. Solo `public/` debe formar parte del despliegue. El nombre `private` por sí solo no protege nada. Cloudflare puede acceder al repositorio durante el despliegue, pero los originales no se sirven al visitante.

## Actualización
Reemplazar `public/assets/menu.webp`, hacer commit y push. Mantener la URL del sitio para conservar el QR. Evitar archivos ZIP grandes y versiones innecesarias en Git; el historial conserva versiones anteriores.

## Prueba local
Desde la raíz: `python3 -m http.server 8000 --directory public`. Abrir http://localhost:8000. No servir la raíz del repositorio.
