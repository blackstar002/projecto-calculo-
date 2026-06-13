# Calculadora de Límites con Interfaz Gráfica

Este proyecto es una aplicación desarrollada en Python que permite calcular límites matemáticos utilizando una interfaz gráfica amigable. Además, permite visualizar funciones mediante gráficos generados con Matplotlib.

## Requisitos

Antes de ejecutar el programa, debes tener instalado Python 3.10 o superior.

### Librerías necesarias

El proyecto utiliza las siguientes librerías:

- sympy → Para realizar cálculos simbólicos.
- customtkinter → Para crear la interfaz gráfica moderna.
- matplotlib → Para generar gráficos de funciones matemáticas.

## Instalación

Abre una terminal y ejecuta los siguientes comandos:

```bash
pip install sympy
pip install customtkinter
pip install matplotlib

O instala todas las dependencias de una sola vez:

pip install sympy customtkinter matplotlib
Importaciones utilizadas

El proyecto utiliza las siguientes importaciones:

import sympy as sp
import customtkinter as ctk
import matplotlib.pyplot as plt
from matplotlib.backends.backend_tkagg import FigureCanvasTkAgg
from matplotlib.figure import Figure
import math
