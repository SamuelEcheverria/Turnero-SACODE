# Turnero SACODE

Especificación de la API del sistema de gestión de turnos para sucursales.

**Documentación:** https://samuelecheverria.github.io/Turnero-SACODE/

**Estado:** versión 1.0.0, en revisión.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `docs/openapi.yaml` | La especificación, en OpenAPI 3.1. Es el único archivo que se edita para cambiar la API. |
| `docs/index.html` | La página que muestra la especificación con [Scalar](https://github.com/scalar/scalar). |
| `docs/scalar.js` | Copia de Scalar 1.89.0, para no depender de otro servidor. No se edita. |
| `docs/scalar-LICENSE.txt` | Licencia de Scalar (MIT). |

## Ver la documentación en tu computadora

Necesitas Python 3. Desde la carpeta del repositorio:

```bash
python3 -m http.server 8000 --directory docs
```

Luego abre http://localhost:8000. Si abres `index.html` con doble clic no funciona, porque el navegador no deja leer el archivo de la especificación.

## Hacer un cambio

1. Edita `docs/openapi.yaml`.
2. Comprueba que siga siendo válido (necesitas Node.js):

   ```bash
   npx @redocly/cli lint docs/openapi.yaml
   ```

   El aviso `info-license` es normal, porque el proyecto todavía no tiene una licencia definida.
3. Sube el cambio a la rama `main`. La página se actualiza sola en unos minutos.

## Publicación en GitHub Pages

Se configura una sola vez, en **Settings > Pages**:

- **Source:** Deploy from a branch
- **Branch:** `main`, carpeta `/docs`

## Quién usa la API

| Quién | Cómo se identifica |
|---|---|
| Administrador, gerente, técnico y cajero | Token de sesión (`Authorization: Bearer`) |
| Kioskos, pantallas y sistema central | Clave en la cabecera `X-API-Key` |
| Cliente | Código del QR de su ticket, sin cuenta |

La dirección del servidor que aparece en la especificación es provisional. Se cambia en `servers`, dentro de `docs/openapi.yaml`.
