# Futuristic-City 



\# 🌆 Futuristic City View — OpenGL/GLUT Animation



An interactive 2D animated \*\*futuristic city\*\* built with \*\*C++ and OpenGL (GLUT)\*\*. The scene features a hover train, flying cars, ground vehicles, drifting clouds, and color-shifting skyscrapers — all controlled by keyboard and mouse input in real time.



\---



\## ✨ Features



\- 🚄 \*\*Hover Train\*\* gliding along an elevated track

\- 🚗 \*\*Two Ground Cars\*\* (red \& blue) driving on a scrolling road

\- 🛸 \*\*Two Flying Cars\*\* (orange \& green) hovering above the city

\- ☁️ \*\*Animated Clouds\*\* drifting across the sky

\- 🏢 \*\*Five Skyscrapers\*\* with randomized colors on demand

\- 🌳 \*\*Trees\*\* and \*\*Pillars\*\* for scene depth

\- 🎮 \*\*Real-time keyboard and mouse interaction\*\*



\---



\## 🎮 Controls



| Input | Action |

|-------|--------|

| `W` | Increase hover train speed |

| `Space` | Decrease hover train speed |

| `A` | Increase ground car speed |

| `D` | Decrease ground car speed |

| `S` | Decrease / stop flying car speed |

| \*\*Left Mouse Click\*\* | Increase flying car speed |

| \*\*Right Mouse Click\*\* | Randomize building colors |



\---



\## 🛠 Technologies Used



| Component | Details |

|-----------|---------|

| Language | C++ |

| Graphics API | OpenGL (fixed-function pipeline) |

| Windowing / Input | GLUT (freeglut) |

| IDE (tested) | Code::Blocks / Visual Studio |



\---



\## 🚀 How to Run Locally



\### Prerequisites

\- A C++ compiler (MinGW / MSVC / g++)

\- \*\*freeglut\*\* library installed

\- OpenGL development libraries (usually bundled with your compiler/OS)



\### Steps (Windows — Code::Blocks)



1\. \*\*Install freeglut\*\*

&#x20;  - Download from \[freeglut.sourceforge.net](https://freeglut.sourceforge.net/)

&#x20;  - Copy `freeglut.h`, `freeglut\_std.h` → `MinGW/include/GL/`

&#x20;  - Copy `freeglut.dll` → `C:\\Windows\\System32\\` (or next to your `.exe`)

&#x20;  - Copy `libfreeglut.a`, `libfreeglut\_static.a` → `MinGW/lib/`



2\. \*\*Configure the project\*\*

&#x20;  - Create a new \*\*Console Application (C++)\*\* in Code::Blocks

&#x20;  - Add the source file to the project

&#x20;  - Linker settings → add: `-lfreeglut -lopengl32 -lglu32`



3\. \*\*Build \& Run\*\* (`F9`)



\### Steps (Linux)



```bash

sudo apt install freeglut3-dev

g++ main.cpp -o city -lGL -lGLU -lglut -lm

./city


