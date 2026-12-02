# Proyecto Final: Survival — Computación Gráfica (2026-2)

> **Universidad Nacional Autónoma de México · Facultad de Ingeniería**  
> **Materia:** Computación Gráfica e Interacción Humano-Computadora (1590) · **Grupo:** 4  
> **Profesor:** Ing. José Ramón Pérez Athié · **Semestre:** 2026-2

Videojuego interactivo 3D de supervivencia zombi por oleadas en primera persona (FPS), ambientado en un entorno urbano nocturno inspirado en la arquitectura, iconografía y cultura popular mexicana. Implementa el pipeline gráfico completo en Unity con iluminación mixta (*Lightmap Baking* + linterna dinámica), *Occlusion Culling*, animaciones jerárquicas y procedurales, economía progresiva y cinemática de escape.

---

## Galería del juego

![Escenario urbano nocturno](media/captura-01.png)

| Combate e iluminación dinámica | Entorno interactivo y mecánicas |
| :---: | :---: |
| ![Combate contra la horda](media/captura-02.png) | ![Entorno y mejoras](media/captura-03.png) |

---

## Accesos rápidos

| Recurso | Descripción | Enlace |
| :--- | :--- | :--- |
| **Juego y proyecto Unity** | Instalador, ejecutable y proyecto fuente en Unity (Google Drive) | [Abrir carpeta en Drive](https://drive.google.com/drive/folders/1TmVMfdEieurFquRBFX-ZS-y0Jb9cN8DU?usp=sharing) |
| **Video explicativo** | Demostración y explicación técnica del proyecto | [Ver video en Drive](https://drive.google.com/file/d/1WBhJvodYCyPQ0j9fLIJJbDnwwhJGaqYP/view?usp=drive_link) |
| **Reporte técnico (ES)** | Documentación completa en español (35 págs.) | [`docs/reportes/proyecto-final-es.pdf`](docs/reportes/proyecto-final-es.pdf) |
| **Final Report (EN)** | Documentación completa en inglés (35 págs.) | [`docs/reportes/final-project-en.pdf`](docs/reportes/final-project-en.pdf) |

---

## Estructura del repositorio

```text
PROYECTO-FINAL-CG-SEMESTRE-2026-2/
├── README.md                     # Guía general, galería, controles, requisitos y créditos
├── docs/
│   ├── README.md                 # Índice y resumen técnico de los reportes
│   └── reportes/
│       ├── proyecto-final-es.pdf # Reporte final en español
│       └── final-project-en.pdf  # Reporte final en inglés
├── recursos/
│   ├── README.md                 # Guía de descarga e instalación desde Google Drive
│   ├── archivos-proyecto.txt     # Enlace al instalador, ejecutable y proyecto Unity
│   └── video-explicativo.txt     # Enlace al video demostrativo
└── media/
    ├── captura-01.png            # Vista principal del entorno nocturno
    ├── captura-02.png            # Combate e iluminación dinámica
    └── captura-03.png            # Entorno interactivo y mecánicas
```

---

## Requisitos mínimos del sistema

* **Sistema Operativo:** Windows 10 / 11 de 64 bits.
* **Procesador:** Intel Core i3 / AMD Ryzen 3 o superior.
* **Memoria RAM:** 4 GB mínimos disponibles.
* **Gráficos:** GPU dedicada o integrada compatible con OpenGL 3.0 o superior (soporte de *shaders* y texturas PBR).
* **Almacenamiento:** 500 MB de espacio libre en disco.

---

## Instalación rápida

Para instrucciones detalladas sobre la descarga del proyecto completo y del instalador, consulta [`recursos/README.md`](recursos/README.md).

1. Descarga el archivo `Instalador_Proyecto_Final.exe` desde la [carpeta de Google Drive](https://drive.google.com/drive/folders/1TmVMfdEieurFquRBFX-ZS-y0Jb9cN8DU?usp=sharing).
2. Ejecuta el asistente de **InstallForge** y selecciona la ruta de instalación.
3. El instalador extraerá automáticamente el ejecutable principal y las dependencias del motor (`MonoBleedingEdge` y datos gráficos).
4. Abre la carpeta instalada y ejecuta la aplicación del juego.

---

## Mapa de controles

| Entrada | Acción |
| :--- | :--- |
| `W` `A` `S` `D` | Desplazamiento espacial del jugador (caminar) |
| `Shift Izquierdo` | Esprintar / correr (consume barra de estamina) |
| `Espacio` | Saltar (gravedad acumulativa por código) |
| `Movimiento del Mouse` | Control de cámara / línea de visión |
| `Clic Izquierdo` | Disparar arma táctica (mecánica *Hitscan*) |
| `R` | Recargar munición (gestión estricta de inventario) |
| `F` | Encender / apagar linterna táctica acoplada al arma |
| `E` | Interactuar con el entorno (comprar *Perk* "Double Tap" o pagar peaje de escape) |

---

## Mecánicas principales

* **Sistema de estamina:** Agotar por completo la barra activa un enfriamiento penalizado que impide correr temporalmente.
* **Economía inflacionaria:** La máquina de *Perks* ("Double Tap") duplica de forma permanente el daño del arma, pero duplica su costo después de cada compra.
* **Bonificaciones aleatorias:** Al eliminar enemigos existe probabilidad condicional de soltar potenciadores físicos (munición al máximo o multiplicador de puntos dobles).
* **Condiciones de fin de partida:**
  * **Derrota:** Al llegar la salud a cero se detiene la partida y se activa una caída procedural de cámara.
  * **Victoria:** Al reunir la cuota requerida en la pared de peaje final y presionar `E`, se limpia el mapa y se activa la cinemática de escape en metro.

---

## Equipo de desarrollo

| Integrante | Número de cuenta |
| :--- | :---: |
| Arroyo Solano Víctor Julian | `423529834` |
| Hernández Cruz Carlos Iván | `320075669` |
| Martínez García Luis Ángel | `423035975` |
| Rodríguez Jaramillo Alejandro | `320199866` |

---

## Declaración académica

Software desarrollado con fines estrictamente educativos, académicos y sin fines de lucro para la Facultad de Ingeniería de la UNAM (mayo de 2026). Las mecánicas y elementos de cultura popular mexicana se emplean exclusivamente como ejercicio práctico de computación gráfica, animación e iluminación en tiempo real, fungiendo como alivio cómico y sin intención comercial o ideológica.
