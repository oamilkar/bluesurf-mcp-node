# bluesurf-mcp (Node.js)

Servidor MCP local para que Cursor u otros agentes lean tickets de **BlueSurf**,
adjunten un archivo, publiquen un comentario y registren tiempo en el daily report.
El CLI es `login`, `logout`, y sin argumentos el servidor por stdio.

El kanban se consulta con un POST de filtro. Las escrituras son
`adjuntar_archivo`, `agregar_comentario` y `registrar_tiempo`.

Hace falta **Node.js 20 o superior**.

## Instalación

```bash
npm install -g bluesurf-mcp
bluesurf-mcp --help
```

## Desarrollo

Desde esta carpeta:

```bash
npm install
npm run build
npm test
node dist/bin.js --help
```

`npm test` compila y corre la suite (sin red).  
`npm publish` compila antes de empaquetar. 

## Guardar credenciales (`login` / `logout`)

La contraseña no va en `mcp.json`. Una vez, en una terminal:

```bash
bluesurf-mcp login
```

Si no instalaste el paquete de forma global, el mismo login corre con `npx`:

```bash
npx -y bluesurf-mcp login
```

Pide usuario y contraseña, valida contra BlueSurf y guarda la contraseña en el
almacén del sistema (Credential Manager en Windows, Keychain en macOS, Secret
Service en Linux). También guarda ahí la **cookie de sesión** (`.AspNetCore.Identity.Application`)
para no tener que volver a hacer POST a `/api/login` al arrancar el servidor.
El username queda en un JSON local, sin la contraseña.

El servicio se llama `bluesurf-mcp-node` y el usuario vive en:

- Windows: `%LOCALAPPDATA%\bluesurf-mcp-node\config.json`
- macOS / Linux: `~/.config/bluesurf-mcp-node/config.json` (o `XDG_CONFIG_HOME`)

```bash
bluesurf-mcp logout
```

borra usuario, contraseña y cookie de sesión guardada.

## Configuración (variables de entorno)

El entorno **gana** sobre lo guardado con `login`.

Claves canónicas `BLUESURF_*`; se aceptan `SURF_*` como fallback.

- `BLUESURF_BASE_URL` — URL base (opcional; default `https://surf.bluepeople.com`).
- `BLUESURF_COOKIE` — cookie de sesión ya válida → usa `CookieAuth`.
- `BLUESURF_USERNAME` + `BLUESURF_PASSWORD` — credenciales → usa `CredentialsAuth`.

Precedencia: cookie en env → usuario/contraseña en env → `bluesurf-mcp login`.

`BLUESURF_COOKIE` / `SURF_COOKIE` **no** se vuelve a guardar en el keyring: solo
se usa en memoria.

Con credenciales (env o `login`), el servidor MCP **reutiliza un solo cliente**
por proceso, carga la cookie cacheada del keyring si existe y hace POST solo
cuando hace falta (p. ej. primera vez o tras un 401); tras un login exitoso por
credenciales actualiza la cookie en el keyring.

## Correr el servidor

```bash
bluesurf-mcp
```

Se comunica por **stdio**. Sin argumentos no pide contraseña: usa el entorno o
las credenciales de `login`.

## Registrar el MCP en Cursor

Con el paquete instalado de forma global:

```json
{
  "mcpServers": {
    "bluesurf": {
      "command": "bluesurf-mcp"
    }
  }
}
```

`npx` descarga el paquete y ejecuta su binario:

```json
{
  "mcpServers": {
    "bluesurf": {
      "command": "npx",
      "args": ["-y", "bluesurf-mcp"]
    }
  }
}
```

`-y` evita la pregunta de confirmación de npx. Las variables `BLUESURF_*` en `env` siguen siendo válidas como override.

Esa configuración no pide la contraseña. Antes de usarla, guárdala una vez; Cursor reutiliza lo que quede en el almacén del sistema:

```bash
npx -y bluesurf-mcp login
```

## Tools expuestas

- `mis_proyectos` — proyectos del usuario (id, smallCode, code, name).
- `buscar_mis_tickets(project, include_closed=false)` — tickets asignados al usuario.
- `obtener_ticket(code)` — detalle de un ticket por su código (p. ej. `PROJ-123`).
- `listar_adjuntos(code)` — archivos de la sección Files del ticket (id, name, is_image), sin descargarlos.
- `descargar_adjuntos(code, destino, archivo_id)` — guarda esos archivos en `destino`. Con `archivo_id` descarga solo uno; si no, todos. Devuelve id, name, path, content_type y size.
- `adjuntar_archivo(code, ruta)` — sube un archivo local a la sección Files. Devuelve id, name e is_image del archivo nuevo.
- `agregar_comentario(code, texto)` — publica un comentario. El texto se escapa y se envuelve en un párrafo HTML. Devuelve id, author, body y created_at.
- `proyectos_reporte` — proyectos activos para registrar tiempo (id, smallCode, code, name, categoryIds).
- `listar_categorias(proyecto)` — subcategorías del usuario. Con `proyecto` (smallCode) solo las de ese proyecto.
- `mi_reporte_diario(fecha)` — daily report de un día (`YYYY-MM-DD`). `cerrado` es true cuando `status` es 2.
- `registrar_tiempo(fecha, lineas, confirmar)` — agrega una o más líneas y reenvía el día en un solo guardado. Cada línea lleva `horas`, `categoria` y, si aplica, `descripcion`, `proyecto`, `ticket` y `pendiente`. Sin ticket la descripción es obligatoria. `confirmar` cierra el día; por defecto guarda un borrador.

## Usar el cliente desde Node

```bash
npm install bluesurf-mcp
```

```javascript
import { BlueSurfClient, CredentialsAuth } from "bluesurf-mcp";
```

El paquete es solo ESM. El consumidor entrega las credenciales o la cookie. El paquete no las guarda.
