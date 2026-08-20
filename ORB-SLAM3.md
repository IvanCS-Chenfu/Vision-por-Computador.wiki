<a id="inicio-orb-slam3"></a>

# ORB-SLAM3

> Arquitectura e implementación interna de ORB-SLAM3 en C++, usando la hoja SLAM como teoría general.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Visión por Computador |
| Tema | ORB-SLAM3 |
| Nivel | Básico → Avanzado |
| Entorno | Ubuntu 24.04 LTS |
| C++ | C++17 + CMake |
| Lenguajes | C++ |
| Aplicaciones | Percepción, reconstrucción, navegación, localización y robótica |

## 🧭 Antes de leer esta hoja

- [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM) para la teoría general, que no se repite aquí.
- [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV) para ORB, geometría multivista y calibración.
- [Grafos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Grafos) y [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) para fundamentos matemáticos.

---

<a id="indice"></a>

## 📑 Índice general

- [1. ORB-SLAM3 como sistema](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3#1-sistema)
- [1.1. Fuente canónica y revisión](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3#1-1-fuente)
- [1.2. Modos de sensor](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3#1-2-sensores)
- [2. Arquitectura y threads](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3#2-arquitectura)
- [3. Datos principales](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3#3-datos)
- [4. Frontend ORB y Frame](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2)#4-frontend)
- [4.1. ORBextractor](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2)#4-1-orbextractor)
- [4.2. Frame y asociaciones](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2)#4-2-frame)
- [5. Tracking e inicialización](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2)#5-tracking)
- [6. LocalMapping](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2)#6-localmapping)
- [7. Optimizer y Bundle Adjustment](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3)#7-optimizer)
- [8. DBoW2, place recognition y loops](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3)#8-bow-loop)
- [9. LoopClosing y corrección](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(3)#9-loopclosing)
- [10. Atlas y multi-map](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4)#10-atlas)
- [11. IMU y preintegración](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4)#11-imu)
- [12. Sincronización y ciclo de vida](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(4)#12-concurrencia)
- [13. Configuración y vocabulario](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5)#13-config)
- [14. Compilación y datasets](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5)#14-build)
- [15. Recorrido del código fuente](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5)#15-walkthrough)
- [16. Extender, depurar y evaluar](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(5)#16-extender)

---

## 🧠 Mapa general de la hoja

```mermaid
flowchart LR
S[System] --> T[Tracking]
T --> LM[LocalMapping]
T --> LC[LoopClosing]
T --> A[Atlas / Map]
LM --> O[Optimizer]
LC --> O
LC --> A
T --> IMU[IMU preintegration]
T --> D[DBoW2]
D --> LC
click T "https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src"
click A "https://github.com/UZ-SLAMLab/ORB_SLAM3/tree/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src"
```

<a id="1-sistema"></a>

# 1. ORB-SLAM3 como sistema

ORB-SLAM3 es una biblioteca feature-based para SLAM visual, visual-inercial y multi-map con configuraciones monocular, stereo y RGB-D, incluyendo modelos pinhole y fisheye. Esta hoja no enseña SLAM desde cero: la teoría general se consulta en [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM). Aquí se estudia cómo ORB-SLAM3 organiza esa teoría en clases, threads y decisiones de ingeniería.

### Bibliografía y enlaces de interés

- [Repositorio oficial](https://github.com/UZ-SLAMLab/ORB_SLAM3) — Fuente canónica del código.
- [ORB-SLAM3 TRO](https://arxiv.org/abs/2007.11898) — Paper principal.
- [Inertial-only optimization](https://arxiv.org/abs/2003.05766) — Inicialización visual-inercial.
- [ORB-SLAM Atlas](https://arxiv.org/abs/1908.11585) — Arquitectura multi-map.
- [ORB-SLAM2](https://arxiv.org/abs/1610.06475) — Base stereo/RGB-D.

<a id="1-1-fuente"></a>

## 1.1. Fuente canónica y revisión

La documentación interna usa **UZ-SLAMLab/ORB_SLAM3** en el commit `4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4`. Esta revisión fija nombres y relaciones entre clases. El repositorio `bharath5673/ORB-SLAM3` se conserva como referencia auxiliar de instalación en Ubuntu 22.04, pero su propia guía clona el repositorio oficial; por ello no se usa como fuente del algoritmo.

El repositorio local de Visión por Computador no copia ORB-SLAM3. `ORB-SLAM3/utils/obtener_orbslam3.sh` clona la revisión en `third_party/`, carpeta ignorada por Git.

- [System.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/System.cc)
- [Tracking.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Tracking.cc)
- [LocalMapping.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/LocalMapping.cc)
- [LoopClosing.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/LoopClosing.cc)
- [Optimizer.cc](https://github.com/UZ-SLAMLab/ORB_SLAM3/blob/4452a3c4ab75b1cde34e5505a36ec3f9edcdc4c4/src/Optimizer.cc)

<a id="1-2-sensores"></a>

## 1.2. Modos de sensor

`System::eSensor` selecciona la modalidad. Monocular depende de inicialización y escala visual; stereo/RGB-D pueden crear puntos con profundidad desde el inicio; modos inertiales incorporan preintegración IMU y estados adicionales.

La modalidad altera datos disponibles y ramas de tracking, pero comparte gran parte de la infraestructura de mapa, place recognition y optimización. Por eso conviene estudiar la arquitectura común antes de cada ejecutable de `Examples/`.

<a id="2-arquitectura"></a>

# 2. Arquitectura y threads

ORB-SLAM3 separa responsabilidades. **Tracking** consume frames y estima pose; **LocalMapping** crea/depura estructura local y ejecuta optimización local; **LoopClosing** busca lugares, corrige loops y participa en merge de mapas; **Viewer** es opcional. **Atlas** gestiona uno o más mapas.

Esta separación permite trabajo concurrente, pero obliga a sincronizar cambios de mapa y estados. Para teoría de frontend/backend consulta [SLAM](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM#3-frontend) y [backend](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/SLAM-(2)#4-backend).

```mermaid
flowchart LR
Input --> Tracking
Tracking --> LocalMapping
Tracking --> LoopClosing
Tracking --> Atlas
LocalMapping --> Atlas
LoopClosing --> Atlas
LocalMapping --> Optimizer
LoopClosing --> Optimizer
```

<a id="3-datos"></a>

# 3. Datos principales: Frame, KeyFrame, MapPoint, Map y Atlas

`Frame` representa una observación temporal con features, calibración y estado necesario para tracking. `KeyFrame` conserva una selección persistente para mapa/optimización/place recognition. `MapPoint` representa landmarks 3D y sus observaciones. `Map` agrupa keyframes y puntos; `Atlas` permite gestionar múltiples mapas y cambios entre ellos.

El diseño diferencia datos efímeros de tracking de estructura persistente. Seguir esta frontera al leer el código evita confundir “feature de un frame” con “landmark del mapa”.

### Lectura recomendada del código

1. `include/Frame.h`
2. `include/KeyFrame.h`
3. `include/MapPoint.h`
4. `include/Map.h`
5. `include/Atlas.h`
6. después sus `.cc` correspondientes.


### Mapa de clases orientado al flujo

| Responsabilidad | Clases/archivos clave |
|---|---|
| interfaz pública | `System` |
| entrada y pose | `Tracking`, `Frame` |
| extracción | `ORBextractor` |
| cámara | `GeometricCamera`, `Pinhole`, `KannalaBrandt8` |
| mapa persistente | `KeyFrame`, `MapPoint`, `Map`, `Atlas` |
| base de lugares | `ORBVocabulary`, `KeyFrameDatabase` |
| mapa local | `LocalMapping` |
| loops/merge | `LoopClosing`, `Sim3Solver` |
| optimización | `Optimizer` + g2o modificado |
| IMU | `ImuTypes`, campos inertiales de Frame/KeyFrame/Tracking |

### Regla de lectura

Cuando una función recibe o devuelve una transformación, anotar inmediatamente la convención. Cuando cambia un `MapPoint`, buscar qué locks y observaciones se actualizan. Cuando un thread solicita parar a otro, seguir el protocolo completo antes de juzgar el algoritmo.

### System no es el algoritmo completo

`System` expone la API y coordina componentes, pero gran parte de la lógica está distribuida. Una lectura que solo siga `System.cc` explica cómo se llama ORB-SLAM3, no cómo funciona. Por eso el recorrido de esta wiki sigue datos y threads.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [ORB-SLAM3-(2) →](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2))

> **Siguiente lectura recomendada:** [Continuar con la siguiente página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3-(2))

---

[⬆️ Volver al índice de esta página](#indice)
[🏠 Volver a la primera página](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/ORB-SLAM3)
