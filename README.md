# NEXO MULTIVERSE

Proyecto de juego de peleas 2D crossover con **IKEMEN GO**, ambientado en un multiverso de anime, videojuegos y cine.

## Objetivo
- Plataforma inicial: Android ARM64; objetivo adicional: PC.
- Orientación horizontal y controles táctiles en Android.
- Idioma: español.
- Modos planeados: Arcade, Versus local, Supervivencia y Entrenamiento.
- Roster objetivo: 100 personajes.

## Estado actual
Este repositorio contiene la documentación inicial, una plantilla de roster de 100 espacios y las guías para integrar personajes, escenarios y preparar una compilación Android.

**Todavía no es una versión jugable:** no incluye el motor IKEMEN GO, personajes instalados, escenarios completos ni un APK personalizado. Los 100 espacios del roster son planificación, no personajes jugables.

## Estructura
- `roster/roster.csv`: planificación de 100 espacios.
- `characters/`: guía para integrar personajes compatibles.
- `stages/`: guía para integrar escenarios.
- `docs/ANDROID_BUILD.md`: etapas de compilación y pruebas Android.

## Licencias y atribución
Antes de integrar o redistribuir personajes, sprites, voces, música o escenarios de terceros, se debe comprobar que exista permiso o una licencia compatible. Registrar siempre la fuente y la atribución correspondiente.

## Próximas etapas
1. Fijar una versión de IKEMEN GO y validar el entorno de compilación.
2. Preparar la base del juego y la pantalla de selección.
3. Integrar contenido con licencias verificadas.
4. Configurar controles táctiles y probar en Android real.
