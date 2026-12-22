<div align="center">

<img src="assets/logo.png" alt="Trasteo Tweaks Logo" width="128" height="128" />

# Trasteo Tweaks

**Optimizador nativo, transparente y 100% reversible para Windows 10 y Windows 11.**

[![Release](https://img.shields.io/github/v/release/stekodev1/trasteo-tweaks-releases?label=Última%20versión&color=22D3EE&style=for-the-badge)](https://github.com/stekodev1/trasteo-tweaks-releases/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0891B2?style=for-the-badge&logo=windows)](https://github.com/stekodev1/trasteo-tweaks-releases/releases/latest)
[![Reversible](https://img.shields.io/badge/Cambios-100%25%20Reversibles-A3E635?style=for-the-badge)](#seguridad-y-reversibilidad)
[![Discord](https://img.shields.io/badge/Discord-Comunidad%20Oficial-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Rf93d8ypvG)

<br />

### ⬇️ Descarga oficial (v3.0.3)

| Edición | Descripción | Descarga directa |
|---|---|---|
| **Portable (`Trasteo.exe`)** | Un único `.exe` autocontenido. Sin instalación, sin WebView2, listo para abrir. | [**Descargar Trasteo.exe**](https://github.com/stekodev1/trasteo-tweaks-releases/releases/latest/download/Trasteo.exe) |
| **Instalador (`Setup`)** | Instalador clásico con accesos directos y desinstalador que permite revertir todo. | [**Descargar Instalador**](https://github.com/stekodev1/trasteo-tweaks-releases/releases/latest/download/TrasteoTweaks-Setup-3.0.3.exe) |
| **Integridad (`SHA-256`)** | Sumas oficiales para verificar los binarios descargados. | [**Ver SHA256SUMS.txt**](https://github.com/stekodev1/trasteo-tweaks-releases/releases/latest/download/SHA256SUMS.txt) |

</div>

---

## ✨ Capturas reales

<div align="center">
  <img src="assets/preview-inicio.png" alt="Trasteo Tweaks — Inicio" width="100%" />
  <br /><br />
  <img src="assets/preview-privacidad.png" alt="Trasteo Tweaks — Privacidad e IA" width="100%" />
  <br /><br />
  <img src="assets/preview-instalador.png" alt="Trasteo Tweaks — Instalador Rápido" width="100%" />
</div>

---

## 🚀 Qué incluye Trasteo Tweaks

- **187 ajustes curados y documentados** organizados en **Privacidad e IA**, **Rendimiento** e **Interfaz y Windows**, con etiquetas de riesgo claras (`Seguro`, `Medio`, `Avanzado`, `Arriesgado`) e **Inspector técnico** que muestra exactamente qué clave de Registro, servicio o tarea se va a tocar antes de aplicar.
- **5 perfiles de 1 clic con vista previa editable:** *Esencial*, *Limpieza Pro*, *Sistema Limpio*, *Gaming* y *Privacidad Total*.
- **Cola de cambios pendientes:** marca varios interruptores, revisa la lista completa y aplícalos juntos como una sesión reversible.
- **Guard del sistema y avisos por hardware:** detecta CPU (incluidas AMD Ryzen X3D e Intel híbridas), GPU/VRAM, RAM, disco, reinicios pendientes, Windows Update y espacio libre sin datos inventados.
- **Debloat UWP seguro:** elimina apps preinstaladas innecesarias y permite reinstalarlas, manteniendo **Microsoft Store, Winget, Seguridad de Windows, Terminal y Calculadora protegidos con candado**.
- **Instalador Rápido (60 apps oficiales):** instala en silencio o actualiza programas esenciales (`winget upgrade --all`) solo desde IDs oficiales.
- **Limpiador con lista blanca, Red (DNS con prueba de latencia real) e Inicio (`HKCU\Run`) + Validador de Hosts.**
- **Copia y Deshacer:** historial persistente por sesiones, revertir por sesión o **Deshacer todo**, exportación `.reg` y código compartible para el Discord.
- **Paleta de comandos `Ctrl+K`** e idioma **Español / English** en vivo.

---

## 🛡️ Seguridad y reversibilidad

- **Nunca aplica cambios solo:** toda modificación requiere acción explícita del usuario.
- **Punto de restauración automático** antes del primer cambio y en ajustes avanzados.
- **Aislamiento HKCU real:** modifica únicamente el perfil del usuario interactivo (`HKEY_USERS\<SID>`).
- **Lista negra estricta:** nunca desactiva Windows Defender, nunca elimina el archivo de paginación ni Prefetch, no instala drivers de kernel ni aplica mitos placebo.
- **Cero telemetría:** consulta [PRIVACY.md](PRIVACY.md).

---

## 🔍 Verificar descarga y aviso de SmartScreen

Comprueba la integridad del archivo en PowerShell:

```powershell
Get-FileHash .\Trasteo.exe -Algorithm SHA256
```

- **Trasteo.exe (`v3.0.3`):** `C5D0B51D9618615B8BA99D74C9FE1F6E300B1CE815026E8A55BAA7FD2F122DCC`
- **TrasteoTweaks-Setup-3.0.3.exe (`v3.0.3`):** `34FD168017D70D778BF4EC183EA5FC26BE201B264C0F6843A83347309F49D873`

> **Nota sobre Windows SmartScreen:** al ser una aplicación nueva aún sin certificado comercial de firma de código, Windows puede mostrar *"Windows protegió su PC"* la primera vez. Pulsa **Más información → Ejecutar de todas formas** y acepta el aviso de Administrador (UAC).

---

## 💬 Comunidad y soporte

¿Dudas, sugerencias o quieres compartir tu configuración? Únete al Discord oficial:

👉 **[discord.gg/Rf93d8ypvG](https://discord.gg/Rf93d8ypvG)**

---

<sub>© 2026 Trasteo Tweaks. Todos los derechos reservados. Consulta [LICENSE](LICENSE) y [PRIVACY.md](PRIVACY.md).</sub>
