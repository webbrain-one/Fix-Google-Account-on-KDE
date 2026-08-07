

# Solución a Problemas de Autenticación de Cuentas de Google e Integración con Drive en KDE Plasma

[![Compatibility](https://img.shields.io/badge/Tested%20on-Arch%20%7C%20Manjaro%20%7C%20Fedora%20%7C%20openSUSE%20%7C%20KDE%20Neon%20%7C%20Solus-blue)](https://shields.io/)

Una solución impulsada por la comunidad para resolver problemas críticos de autenticación entre los entornos de escritorio KDE Plasma y la integración con servicios de Google.

<p align="center">
<a href="./assets/this-app-is-blocked.jpg">
  <img src="./assets/this-app-is-blocked.jpg" alt="This app is blocked by Google" width="400">
</a>
<a href="./assets/kde-online-accounts.jpg">
  <img src="./assets/kde-online-accounts.jpg" alt="The KDE google online accounts" width="525">
</a>
<p>

## 📌 Descripción general

Este repositorio aborda dos problemas críticos de autenticación que afectan a usuarios de KDE en múltiples distribuciones:

1. Error **"Este navegador o aplicación no es seguro"** durante el inicio de sesión
2. Error **"Esta aplicación está bloqueada"** al acceder a Google Drive

La solución implica modificaciones estratégicas de configuración validadas en seis distribuciones principales de Linux.

## 🚀 Inicio rápido

### Requisitos previos

- Entorno KDE Plasma 5.24+ / 6.0+
- Paquete `` `kaccounts-integration` `` instalado
- Conexión a internet activa

### Instalación

```bash
curl -sSL https://raw.githubusercontent.com/Amm1rr/Fix-Google-Account-on-KDE/main/fix_kde_google_integration.sh | bash
```

### Postinstalación

```bash
kquitapp6 kded6  # Reiniciar servicios principales de KDE
systemctl --user restart plasma-kglobalaccel  # Actualizar servicios de escritorio
```

## 🛠 Problemas conocidos y soluciones

<details>
   <summary>
   <h3>Problema 1: Error de navegador no confiable</h3>
   </summary>

**Mensaje de error**:  
"Este navegador o aplicación no es seguro"

**Sistemas afectados**:  
Arch Linux y sus derivados que utilizan el paquete `signon-ui`

**Causa raíz**:  
El `fake-user-agent.patch` en `signon-ui` modifica los encabezados del navegador de una manera que activa las verificaciones de seguridad de Google.

**Solución**:  
Reconstrucción del paquete sin el parche problemático:

```bash
# Ejemplo para sistemas basados en Arch
asp export signon-ui
cd signon-ui/trunk
sed -i '/fake-user-agent.patch/d' PKGBUILD
makepkg -si
```

</details>

<details>
   <summary>
   <h3>Problema 2: Error de aplicación bloqueada</h3>
   </summary>

**Mensaje de error**:  
"Esta aplicación está bloqueada"

**Sistemas afectados**:  
Todas las distribuciones de Linux que utilizan KDE 5.24+ / 6.0+

**Causa raíz**:  
ID de cliente de OAuth no válido en la configuración del proveedor de Google de KDE:

```
317066460457-pkpkedrvt2ldq6g2hj1egfka2n7vpuoo.apps.googleusercontent.com
```

**Solución**:  
Reemplazar con el ID de cliente validado de GNOME:

```
45471411055-ornt4svd2miog6dnopve7qtmh5mnu6id.apps.googleusercontent.com
```

</details>

## 🔍 Implementación técnica

El script realiza las siguientes modificaciones críticas:

1. **Reemplazo de configuración**:

   ```bash
   /usr/share/accounts/providers/kde/google.provider
   ```

   - Reemplaza el ID de cliente de KDE con las credenciales validadas de GNOME
   - Actualiza los ámbitos (scopes) de OAuth para una integración correcta con Drive

2. **Modificaciones de ámbitos**:

   ```ini
   ; Antes
   ServiceScopes=https://www.googleapis.com/auth/drive

   ; Después
   ServiceScopes=https://www.googleapis.com/auth/drive.file
   ```

3. **Medidas de seguridad**:
   ```bash
   # Crear copias de seguridad con marca de tiempo
   cp /usr/share/accounts/providers/kde/google.provider{,.bak_$(date +%s)}
   ```

## 🔄 Consideraciones postactualización

Después de las actualizaciones del marco de KDE, vuelva a ejecutar el script para:

1. Verificar la integridad de la configuración
2. Reaplicar las modificaciones necesarias
3. Validar los permisos del servicio

## 📚 Documentación

### Estructura de archivos

```
/usr/share/accounts/providers/kde/
├── google.provider          # Configuración principal
└── google-drive.provider    # Configuración específica de Drive
```

### Parámetros críticos

| Parámetro     | Valor original            | Valor modificado                  |
| ------------- | ------------------------- | ------------------------------- |
| ClientId      | ID de OAuth específico de KDE     | ID de OAuth de GNOME                  |
| ServiceScopes | Acceso completo a Drive         | Acceso restringido específico a archivos |
| UserAgent     | Cadena de agente específica de KDE | Cadena de agente compatible con GNOME   |

## 🚨 Solución de problemas

### Problemas comunes

1. **Permiso denegado**:

   ```bash
   sudo chmod +x /usr/share/accounts/providers/kde/google.provider
   ```

2. **Acceso parcial a Drive**:
   Vuelva a autenticarse a través de Configuración del sistema de KDE > Cuentas en línea

3. **Fallos postactualización**:
   ```bash
   sudo pacman -Syu kaccounts-integration
   curl -sSL https://raw.githubusercontent.com/Amm1rr/Fix-Google-Account-on-KDE/main/fix_kde_google_integration.sh | bash
   ```

## 📜 Referencias

1. [Discusión en el foro de KDE](https://discuss.kde.org/t/kde-online-accounts-not-signing-in/3411/38)
2. [Documentación de la API de OAuth de Google](https://developers.google.com/identity/protocols/oauth2)
3. [Implementación de Cuentas en línea de GNOME](https://gitlab.gnome.org/GNOME/gnome-online-accounts)

## 🙏 Créditos

Agradecimiento especial a [Bruno Gonçalves](https://discuss.kde.org/u/Bruno_Goncalves) por el diagnóstico inicial del problema y el prototipo de la solución.
