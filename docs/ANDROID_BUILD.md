# Plan de compilación Android

## Objetivo
Generar una aplicación Android ARM64 de IKEMEN GO con el contenido de NEXO MULTIVERSE, orientación horizontal y controles táctiles.

## Importante
El paquete Android del motor por sí solo no es una versión personalizada de NEXO MULTIVERSE. Hay que integrar la configuración, el screenpack y los recursos del juego y después compilar y probar el APK.

## Flujo de trabajo
1. Revisar la documentación y scripts oficiales de compilación de IKEMEN GO.
2. Seleccionar una versión estable o fijar un commit probado del motor.
3. Preparar el screenpack y la configuración del juego.
4. Integrar recursos con licencias verificadas.
5. Compilar para Android ARM64 en un entorno compatible.
6. Instalar y probar en el dispositivo objetivo.
7. Corregir errores de controles, audio, gráficos y rendimiento.

## Criterios de aceptación
- Instalación limpia.
- Inicio sin cierres inesperados.
- Menú legible en horizontal.
- Controles táctiles utilizables.
- Una pelea de prueba estable antes de ampliar el roster.
