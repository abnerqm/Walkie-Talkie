# Walkie-Talkie
**Creado por Ing. Abner Quisiyupanqui**

Walkie-Talkie que funciona **solo con GitHub**: sin servidor propio y sin Render.
La voz va **directo de celular a celular** por internet (datos móviles o WiFi).
GitHub publica la app web y además **arma la APK de Android automáticamente**.

## Qué hay en esta carpeta
| Carpeta / archivo | Para qué sirve |
|---|---|
| `app/` | La app (pantalla, botón, audio) |
| `app/codigos.txt` | **Tus códigos de activación** (los editas directo en GitHub) |
| `app/config.js` | Máximo de personas por canal |
| `assets/` | Ícono para la APK |
| `.github/workflows/app.yml` | Instrucciones para que GitHub publique la app y arme la APK |

## Subirla a GitHub (una sola vez)
1. Crea un repositorio **nuevo y público**, por ejemplo `walkie-talkie-app`.
2. **Add file → Upload files** y arrastra: la carpeta `app`, la carpeta `assets` y `LEEME.md`.
   (Si ya tenías una versión anterior, reemplaza toda la carpeta `app` y borra `app/codigo.html`, `app/admin.html` y `app/lista.json` si existen.) Toca **Commit changes**.
3. La carpeta `.github` a veces no se sube arrastrando (empieza con punto). Créala a mano:
   **Add file → Create new file**, en el nombre escribe exactamente `.github/workflows/app.yml`,
   pega el contenido del archivo `app.yml` y toca **Commit changes**.
4. **Settings → Pages → Source: GitHub Actions**.
5. **Settings → Actions → General → Workflow permissions: Read and write permissions → Save**.
6. Ve a la pestaña **Actions → Publicar app y APK → Run workflow**. Espera ~5 minutos hasta ver ✅.

## Dónde queda la app
- **APK Android:** pestaña **Releases** del repositorio → `Walkie-Talkie.apk`.
  Link directo para tu equipo: `https://github.com/abnerqm/walkie-talkie-app/releases/latest/download/Walkie-Talkie.apk`
  (cambia `walkie-talkie-app` si tu repositorio tiene otro nombre).
  Al instalar, Android pide permitir "instalar apps desconocidas": acepta.
- **Versión web (también iPhone):** `https://abnerqm.github.io/walkie-talkie-app/`
  En iPhone: Safari → Compartir → **Agregar a inicio**.

Cada vez que cambias algo y lo subes, GitHub vuelve a armar todo solo.

## Códigos de activación (desde GitHub)
Todo se maneja en el archivo **`app/codigos.txt`** de tu repositorio:

1. En GitHub entra a `app` → `codigos.txt` → toca el lápiz ✏️.
2. Escribe **un código por línea**. Puede ser el DNI. Después puedes poner el nombre:
   ```
   12345678 Abner Quisiyupanqui
   87654321 Carlos Mamani
   44556677 Luis Quispe
   ```
3. Toca **Commit changes**. En 1–2 minutos ya funciona en todos los celulares
   (la APK lee el archivo por internet, **no hace falta reinstalarla**).
4. Le dices a cada persona su código. La persona lo escribe en la app → **Guardar y continuar** → activa el interruptor.
   Si dejó el nombre vacío, la app pone el nombre que escribiste en el archivo.

- **Quitar acceso:** borra la línea de esa persona y haz Commit. La próxima vez que active la app, quedará bloqueada.
- **Un código = un celular a la vez:** si alguien intenta usar el mismo código en otro celular mientras el primero está activo, le sale "Este código ya está activo en otro celular".
- Los códigos de ejemplo (`12345678`, `87654321`, `OBRA2026`) **bórralos** y pon los tuyos.

## Cómo se usa
1. Pon tu nombre, tu código de activación y el canal.
2. Toca el interruptor → **ACTIVADO**. Permite el micrófono.
3. Mantén presionado **HABLAR**; suelta para escuchar.
4. Con ACTIVADO sigues escuchando aunque salgas a otras apps.

## Para que siga escuchando en segundo plano (Android)
Ajustes → Apps → Walkie-Talkie → Batería → **Sin restricciones**.

## Límites (para que sepas qué esperar)
- Hasta **12 personas por canal** (cada celular se conecta con todos los demás).
  Para grupos grandes, usa varios canales.
- Necesita **internet** (datos o WiFi con internet). No funciona en un WiFi sin internet.
- Para encontrarse, los celulares usan un servicio público y gratuito (PeerJS). La voz no pasa por él,
  pero si ese servicio se cae, la app no puede conectar hasta que vuelva.
- Algunas redes muy cerradas (WiFi corporativos, algunos datos móviles) pueden bloquear la conexión directa
  entre dos celulares específicos. Si pasa, prueba con WiFi en uno de ellos.
- Si cierras la app por completo (deslizándola en recientes), deja de escuchar.
