Frieren Plymouth Theme

Este es un tema animado para Plymouth inspirado en Frieren: Beyond Journey's End. Está optimizado para Arch Linux con Kernel Zen, garantizando un arranque fluido a pantalla completa.

🚀 Características

    124 Frames: Animación de alta densidad para una transición cinematográfica.

    Escalado Dinámico: Se adapta automáticamente a cualquier resolución (probado en 1366x768).

    Lógica Resiliente: Control de velocidad manual sin dependencias de librerías externas.

🛠️ Requisitos

    plymouth

    imagemagick (para redimensionar imágenes si es necesario)

    Kernel linux-zen (recomendado) o linux

📂 Instalación

    Clonar y Mover:
    Copia la carpeta frieren a la ruta de temas del sistema:
    Bash

    sudo cp -r frieren /usr/share/plymouth/themes/

    Establecer el Tema:
    Bash

    sudo plymouth-set-default-theme -R frieren

    Configuración Crítica (Early KMS):

    Asegúrate de que estas líneas se vean así:

        MODULES=()

        HOOKS=(base udev plymouth autodetect ...)

    Actualizar el Kernel:
    Bash

    sudo mkinitcpio -p linux-zen

⚙️ Personalización (frieren.script)

Si deseas ajustar la velocidad de la animación, busca la variable paso en el archivo .script:

    paso = 3; (Más rápido)

    paso = 5; (Más lento, recomendado para Kernel Zen)

🎨 Créditos

    Arte Original: [JustPing https://www.deviantart.com/justping/art/Steam-Workshop-Frieren-Finalizado-1302652639].

    Desarrollo del Script: Sebastian (Adaptación de lógica universal y optimización para Kernel Zen).
