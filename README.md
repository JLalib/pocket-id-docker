# Pocket ID Docker Setup

Autenticación sin contraseñas con Passkeys para tu Home Lab 🔐🚀

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/pocket-id-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/pocketid/pocket-id)
[![License](https://img.shields.io/badge/Licencia-AGPLv3-blue)](https://github.com/pocket-id/pocket-id/blob/main/LICENSE)

## 📋 Descripción general

Pocket ID es un proveedor de identidad basado en el estándar OIDC (OpenID Connect) que destaca por su enfoque radical en la seguridad moderna y la simplicidad extrema. A diferencia de las soluciones tradicionales que dependen de bases de datos de contraseñas, Pocket ID implementa exclusivamente la autenticación mediante Passkeys. Esta tecnología, basada en la API de WebAuthn, permite que el usuario se identifique utilizando su propia biometría (huella dactilar o reconocimiento facial), el PIN de seguridad de su dispositivo o llaves físicas de seguridad tipo Yubikey.

Entre sus características principales destaca su arquitectura ligera, diseñada específicamente para entornos donde herramientas como Keycloak resultan excesivamente pesadas y complejas de administrar. Ofrece un panel de control minimalista desde el cual se pueden gestionar usuarios y aplicaciones vinculadas de forma intuitiva. Además, al eliminar las contraseñas, Pocket ID mitiga de raíz ataques de phishing y el uso de credenciales débiles. Su compatibilidad con el ecosistema FIDO2 garantiza que la clave privada nunca abandona tu dispositivo físico, lo que convierte a este servidor de identidad en un bastión de seguridad para cualquier infraestructura de red.

## ✨ Características principales

- **Autenticación sin contraseñas**: Solo soporta Passkeys (WebAuthn/FIDO2).
- **Basado en OIDC**: Compatible con cualquier aplicación que soporte OpenID Connect.
- **Interfaz mínima**: Panel de administración sencillo para gestionar usuarios y clientes.
- **Seguridad mejorada**: Resistente a phishing, fuerza bruta y credenciales robadas.
- **Auto-hospedado**: Total control sobre tus datos de identidad.
- **Integración con Jellyfin**: Existe un plugin SSO para acceder a tu media con huella o llave de seguridad.
- **Docker oficial**: Imagen disponible en Docker Hub y GHCR.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Puerto 1411 disponible (o configurable)
- Acceso HTTPS obligatorio para usar WebAuthn (los navegadores bloquean biometría en HTTP)
- Espacio en disco para el volumen de datos (`./data`)

## 🐳 Instalación

### Docker Compose (Recomendado)

Copia los archivos oficiales del repositorio de Pocket ID:

```bash
curl -o docker-compose.yml https://raw.githubusercontent.com/pocket-id/pocket-id/main/docker-compose.yml
curl -o .env.example https://raw.githubusercontent.com/pocket-id/pocket-id/main/.env.example
```

Luego:

```bash
cp .env.example .env
# Edita .env para establecer al menos:
#   - SECRET_KEY (32 bytes aleatorios: openssl rand -base64 32)
#   - PUID y PGID (tus IDs de usuario y grupo para permisos de volumen)
#   - BASE_URL (la URL bajo la cual será accesible el servicio, ej: https://pocket-id.tudominio.com)
```

Finalmente, levanta el contenedor:

```bash
docker compose up -d
```

## ⚙️ Configuración

### Variables de entorno principales (en `.env`)

| Variable | Descripción | Comentario |
|----------|-------------|------------|
| `SECRET_KEY` | Clave secreta para firmar sesiones (mínimo 32 bytes) | **Obligatorio**. Genera con: `openssl rand -base64 32` |
| `PUID` | ID de usuario para el volumen | Obtén con `id -u` |
| `PGID` | ID de grupo para el volumen | Obtén con `id -g` |
| `BASE_URL` | URL pública del servicio (ej: https://pocket-id.example.com) | **Obligatorio** para el registro de Passkeys |
| `ADMIN_EMAIL` | Email del usuario administrador inicial | Se creará al primer inicio si no existe |
| `ADMIN_NAME` | Nombre del admin | Opcional |
| `SMTP_*` | Configuración de correo para notificaciones | Opcional |

### Configuración avanzada

- **Puerto personalizado**: Cambia el mapeo en `docker-compose.yml` si 1411 está en uso.
- **Actualizaciones**: Para actualizar, ejecuta `docker compose pull` y luego `docker compose up -d`.
- **Logs**: Usa `docker compose logs -f` para ver la salida en tiempo real.

## 🚀 Primeros pasos

1. **Preparar el entorno**
   ```bash
   mkdir pocket-id-docker && cd pocket-id-docker
   curl -o docker-compose.yml https://raw.githubusercontent.com/pocket-id/pocket-id/main/docker-compose.yml
   curl -o .env.example https://raw.githubusercontent.com/pocket-id/pocket-id/main/.env.example
   cp .env.example .env
   ```

2. **Configurar .env**
   ```bash
   # Genera la clave secreta
   SECRET_KEY=$(openssl rand -base64 32)
   echo "SECRET_KEY=$SECRET_KEY" >> .env
   echo "PUID=$(id -u)" >> .env
   echo "PGID=$(id -g)" >> .env
   echo "BASE_URL=https://pocket-id.tudominio.com" >> .env   # Cambia por tu dominio
   echo "ADMIN_EMAIL=tuemail@ejemplo.com" >> .env
   ```

3. **Iniciar el servicio**
   ```bash
   docker compose up -d
   ```

4. **Acceder al panel de administración**
   Abre tu navegador y ve a la URL definida en `BASE_URL` (debe ser HTTPS).
   - Completa el registro del usuario administrador (si no se definió `ADMIN_EMAIL`).
   - Registra tu primer dispositivo de confianza (Passkey) usando tu huella, rostro, PIN o llave de seguridad.

5. **Crear clientes OIDC**
   - En el panel de admin, ve a "Clients" y crea un nuevo cliente para cada servicio que quieras integrar (por ejemplo, Jellyfin).
   - Anota el `Client ID` y `Client Secret` para configurarlos en el servicio objetivo.

6. **Integrar con Jellyfin (opcional)**
   - Instala el plugin SSO: https://github.com/9p4/jellyfin-plugin-sso
   - En Jellyfin, configure el proveedor OIDC con:
     - Issuer URL: `https://pocket-id.tudominio.com`
     - Client ID: [el generado en Pocket ID]
     - Client Secret: [el secreto generado]
   - Guarda y reinicia Jellyfin. Ahora podrás iniciar sesión con tu Passkey.

## 💡 Casos de uso

- **Autenticación segura para Home Lab**: Reemplaza los logins tradicionales por verificación biométrica o de llave de seguridad.
- **Inicio de sesión único (SSO)**: Centraliza el acceso a múltiples servicios (Jellyfin, Nextcloud, etc.) con un solo Passkey.
- **Resistencia al phishing**: Las credenciales están vinculadas al dispositivo y no pueden ser robadas por sitios falsos.
- **Control total**: Tus datos de identidad nunca salen de tu infraestructura.

## 🔒 HTTPS con Caddy (acceso remoto seguro)

Dado que WebAuthn requiere un contexto seguro, es esencial exponer Pocket ID mediante HTTPS. Puedes usar Caddy para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile

```caddy
pocket-id.tudominio.com {
    reverse_proxy localhost:1411
}
```

> **Importante**: Asegúrate de que `BASE_URL` en tu `.env` coincida exactamente con la URL utilizada en Caddy (incluyendo el protocolo `https://`).

### Acceso remoto seguro

1. Configura Caddy con tu dominio y apunta a `localhost:1411`.
2. HTTPS se habilita automáticamente con Let's Encrypt.
3. Accede desde cualquier lugar: `https://pocket-id.tudominio.com`
4. Registra tus Passkeys y disfruta de un inicio de sesión sin contraseñas.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Copia de seguridad de los datos
```bash
# Detén el contenedor primero si deseas una copia consistente
docker compose pause
cp -r ./data ./data-backup-$(date +%Y%m%d)
docker compose unpause
```

### Restaurar desde copia de seguridad
```bash
docker compose stop
rm -rf ./data
cp -r ./data-backup-YYYYMMDD ./data
docker compose start
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar el servicio
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

## 📝 Licencia

Este proyecto se basa en [Pocket ID](https://github.com/pocket-id/pocket-id) que está licenciado bajo la [GNU AGPLv3](https://github.com/pocket-id/pocket-id/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Pocket ID: Autenticación sin contraseñas con Passkeys](https://genbyte.blogspot.com/2026/05/pocket-id-autenticación-sin-contraseñas-passkeys.html)