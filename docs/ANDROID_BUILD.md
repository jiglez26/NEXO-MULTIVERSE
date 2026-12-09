# Plan de compilación Android

## Objetivo
Preparar NEXO MULTIVERSE para dispositivos Android ARM64, en orientación horizontal y con controles táctiles.

## Compilación automatizada inicial
El repositorio incluye el workflow manual **Build IKEMEN GO for Android** en GitHub Actions. Este workflow:
1. Descarga el código oficial de IKEMEN GO desde la rama `develop`.
2. Ejecuta el script oficial `build/build_android.sh` en un runner Ubuntu con Docker.
3. Comprueba que se haya generado `engine/bin/ikemen-go.apk`.
4. Publica el APK como artefacto descargable de la ejecución durante 14 días.

Para iniciarlo: GitHub → pestaña **Actions** → **Build IKEMEN GO for Android** → **Run workflow**. La compilación puede tardar y puede fallar por cambios o dependencias del proyecto upstream.

## Alcance y limitaciones
Esta primera compilación genera el APK del motor IKEMEN GO con el contenido/screenpack que incluya el proyecto oficial en esa revisión. **Todavía no es el APK personalizado de NEXO MULTIVERSE**: no integra los 100 personajes, escenarios propios, identidad gráfica ni todos los modos configurados.

## Etapas siguientes
1. Fijar una versión concreta de IKEMEN GO después de validar la compilación inicial.
2. Integrar un screenpack propio de NEXO MULTIVERSE.
3. Preparar y probar personajes y escenarios con licencias verificadas.
4. Configurar controles táctiles, orientación horizontal y resolución.
5. Personalizar nombre, icono y paquete Android.
6. Instalar y probar en hardware real: inicio, menú, combates, audio, controles, rendimiento y guardado.
7. Corregir errores y repetir las pruebas antes de considerar una versión de lanzamiento.

## Requisitos
La documentación oficial actual de IKEMEN GO indica Android 13 (API 33) y ARM64, además de una GPU compatible con OpenGL ES 3.2 o Vulkan. La compatibilidad final debe verificarse en el dispositivo real.

## Licencias
El motor IKEMEN GO usa licencia MIT; los recursos incluidos y cualquier contenido de terceros pueden tener licencias distintas. Revisar y conservar las atribuciones antes de redistribuir.
