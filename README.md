# Arch Linux VM para VirtualBox (ASIR)

Máquina virtual de Arch Linux para **ASIR**, con contenedores, servidor web, herramientas de red y agentes de IA. ASIR usa ahora **la misma imagen v1.6.0** que [archlinux-vm](https://github.com/balejosg/archlinux-vm).

## 🚀 Enlaces y Descargas
* 🌐 **Página Web / GitHub Pages**: [https://balejosg.github.io/archlinux-vm-asir/](https://balejosg.github.io/archlinux-vm-asir/)
* 📖 **Caso de Estudio (Cómo se hizo con IA)**: [https://balejosg.github.io/archlinux-vm-asir/como-se-hizo.html](https://balejosg.github.io/archlinux-vm-asir/como-se-hizo.html)
* 📦 **Descarga directa (.ova, ~1.3 GB)**: [ArchLinux.ova (v1.6.0)](https://github.com/balejosg/archlinux-vm/releases/download/v1.6.0/ArchLinux.ova)
  * **Checksum SHA-256**: `3ccdc392f0ae335ff1b8c3c67dc38b6c1fda064570d656566bf5f4a539a13ac6`

---

## 🔑 Credenciales y Mapeo de Puertos NAT

| Parámetro | Valor |
| :--- | :--- |
| **Usuario** | `alumno` |
| **Contraseña** | `alumno` |
| **Permisos de Administrador** | `sudo` completo habilitado |
| **Conexión SSH** | Puerto anfitrión `2222` (`ssh -p 2222 alumno@127.0.0.1`) |
| **Servidor web (`nginx`)** | `http://localtest.me:8080` (ficheros en `/srv/http`) |
| **Terminal Web (`ttyd`)** | `http://localtest.me:7681` |
| **Carpeta compartida Host** | Sincronización en caliente en `/home/alumno/trabajo` |
| **Localización y Teclado** | España (`es_ES.UTF-8`, `KEYMAP=es`, zona horaria `Europe/Madrid`) |
| **Guest Additions** | `virtualbox-guest-utils` preinstalado y activo |

---

## 🌿 Proyectos de sostenibilidad

La carpeta `proyectos-sostenibilidad/` de este repositorio conserva los proyectos de la edición anterior (v1.0.0). **No vienen incluidos en la imagen v1.6.0**, que tampoco trae los reenvíos de los puertos 1883, 3000 y 8086.

---

## 📁 Cómo vincular tu carpeta local de trabajo

1. En VirtualBox: **Dispositivos ➡️ Carpetas compartidas ➡️ Preferencias...**
2. Añade (+) la carpeta de tu ordenador real donde guardas tus proyectos.
3. Nombre de la carpeta: **`trabajo`**
4. Marca: **Automontar** y **Hacer permanente**.
5. Al arrancar la VM se montará sola en `~/trabajo` (o escribe `montar-trabajo` en la terminal).

---

## 💡 ¿Cómo reproducir o modificar este entorno?

Los scripts de `scripts/` crean la edición ASIR anterior (v1.0.0), no la imagen v1.6.0:
* `scripts/crear-vm-asir.sh`: Script para automatizar la descarga de la imagen base de Arch Linux, creación del disco VDI y registro de hardware en VirtualBox.
* `scripts/provision-asir-sostenible.sh`: Script de aprovisionamiento interno del sistema.

Para interactuar con el agente en tu máquina Linux:
* **Antigravity CLI**: `paru -S antigravity-cli` y ejecuta `agy`.
* **OpenCode (100% Libre y Gratuito)**: `curl -fsSL https://opencode.ai/install | bash` y ejecuta `opencode`.
