# PROYECTO-FINAL-CG-SEMESTRE-2026-2

================================================================================
UNIVERSIDAD NACIONAL AUTÓNOMA DE MÉXICO
FACULTAD DE INGENIERÍA
Materia: Computación Gráfica e Interacción Humano-Computadora (1590)
Grupo: 4
Semestre: 2026-2
================================================================================
                    MANUAL DE USUARIO Y GUÍA DE INSTALACIÓN
                            "PROYECTO FINAL: SURVIVAL"
================================================================================

1. DESCRIPCIÓN GENERAL DEL JUEGO
--------------------------------------------------------------------------------
Este videojuego es un sistema gráfico interactivo tridimensional bajo la categoría
de entretenimiento, específicamente un shooter en primera persona (FPS) de 
supervivencia zombi por oleadas/rondas. El entorno virtual sitúa al usuario en un 
escenario urbano nocturno inspirado de manera directa en la iconografía, 
arquitectura y elementos de la cultura popular mexicana (como tiendas locales, 
puestos de comida y elementos decorativos interactivos).

El objetivo es resistir hordas de enemigos con dificultad, velocidad y salud 
escaladas dinámicamente en cada ronda, acumulando puntos económicos para adquirir 
mejoras de daño y activar la cinemática del escape final.

2. REQUISITOS MÍNIMOS DEL SISTEMA
--------------------------------------------------------------------------------
Para garantizar un rendimiento óptimo de cuadros por segundo (FPS) y la correcta 
ejecución del pipeline de renderizado e iluminación, se sugieren las siguientes 
especificaciones de hardware:
* Sistema Operativo: Windows 10 / 11 de 64 bits.
* Procesador: Intel Core i3 / AMD Ryzen 3 o superior.
* Memoria RAM: 4 GB mínimos disponibles.
* Gráficos: Tarjeta dedicada o gráficos integrados compatibles con OpenGL 3.0 
  o superior (Soporte nativo para sombreadores y mapas de texturas PBR).
* Almacenamiento: 500 MB de espacio libre en disco.

3. INSTRUCCIONES DE INSTALACIÓN
--------------------------------------------------------------------------------
El proyecto se distribuye mediante un paquete instalador portable automatizado:
1. Ejecute el archivo instalador "Instalador_Proyecto_Final.exe".
2. Siga las instrucciones del asistente de InstallForge para seleccionar la 
   ruta de destino en su equipo local.
3. El instalador extraerá de forma automática el archivo ejecutable principal 
   junto con las dependencias críticas de texturas y el motor (incluyendo la 
   carpeta "MonoBleedingEdge" y los datos gráficos necesarios).
4. Una vez concluido el proceso, acceda al directorio seleccionado y ejecute 
   el archivo de aplicación del juego.

4. MAPA DE CONTROLES COMPLETO
--------------------------------------------------------------------------------
La interfaz humano-computadora está configurada bajo los estándares de la 
industria para garantizar una respuesta fluida e intuitiva:

* [ W ] [ A ] [ S ] [ D ] : Desplazamiento espacial relativo del jugador (Caminar).
* [ SHIFT IZQUIERDO ]    : Esprintar / Correr (Consume barra de estamina).
* [ ESPACIO ]            : Saltar (Sujeto a gravedad acumulativa por código).
* [ MOVIMIENTO MOUSE ]   : Control de la línea de visión / Rotación de la cámara.
* [ CLICK IZQUIERDO ]    : Disparar arma táctica (Mecánica de Hitscan).
* [ R ]                  : Recargar munición (Cálculo estricto de inventario).
* [ F ]                  : Encender / Apagar linterna táctica acoplada al arma.
* [ E ]                  : Interactuar con el entorno urbano (Comprar mejoras en la 
                           máquina de Perks "Double Tap" o activar la pared de peaje 
                           para el escape final).

5. MECÁNICAS PRINCIPALES Y CONSEJOS DE SUPERVIVENCIA
--------------------------------------------------------------------------------
* Sistema de Estamina: Evite agotar la barra de estamina por completo; si llega 
  a cero, se activará un enfriamiento severo que le impedirá correr temporalmente.
* Economía Inflacionaria: La máquina de Perks duplica permanentemente el daño de 
  su armamento básico (Double Tap), pero duplica su costo tras cada uso para 
  limitar la acumulación de recursos. Trabaje su puntería para optimizar gastos.
* Bonificaciones Aleatorias: Los zombis tienen una probabilidad condicional de 
  soltar potenciadores físicos al morir. Camine sobre ellos para rellenar de 
  golpe su munición o activar multiplicadores de puntos dobles.
* Condiciones de Fin de Partida:
  - DERROTA: Si la barra de salud llega a cero, el juego se detiene y se activa 
    una caída procedural de cámara simulando el colapso del personaje.
  - VICTORIA: Ahorre la cuota máxima exigida por la pared de peaje final y 
    presione [E] para limpiar el mapa y activar la cinemática de escape en metro.

6. DECLARACIÓN DE INTENCIONES (DISCLAIMER ACADÉMICO)
--------------------------------------------------------------------------------
Este software ha sido desarrollado con fines estrictamente educativos, académicos 
y sin fines de lucro para la Facultad de Ingeniería de la UNAM. El diseño toma 
como referencia empírica mecánicas de la industria del entretenimiento y recursos 
decorativos de la cultura popular mexicana única y exclusivamente como ejercicio 
práctico de programación de gráficos, animación e iluminación en tiempo real, 
furgiendo como alivio cómico y sin intenciones ideológicas o comerciales de lucro.

7. EQUIPO DE DESARROLLO (INTEGRANTES)
--------------------------------------------------------------------------------
* Arroyo Solano Víctor Julian - No. Cuenta: 423529834
* Hernández Cruz Carlos Iván - No. Cuenta: 320075669
* Martínez García Luis Ángel - No. Cuenta: 423035975
* Rodriguez Jaramillo Alejandro - No. Cuenta: 320199866

================================================================================
Universidad Nacional Autónoma de México - Facultad de Ingeniería - Mayo de 2026
================================================================================
