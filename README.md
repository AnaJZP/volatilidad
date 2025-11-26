# Volatilidad en Mercados Financieros 📈

Este repositorio contiene notebooks en Python enfocados al análisis y modelación de **volatilidad financiera**, pensados como material de apoyo para la materia de **Econometría Financiera** de la Especialidad en Administración en Riesgos Financieros (SEPI–ESE–IPN).

El objetivo principal es ilustrar, paso a paso:

- Cómo trabajar con **modelos de volatilidad** tipo ARCH/GARCH y algunas variantes.
- Cómo automatizar la **búsqueda de modelos** mediante ciclos (loops) y criterios de selección.
- Cómo **visualizar y comparar** la volatilidad condicional estimada y sus pronósticos.

Repositorio en GitHub:  
[`https://github.com/AnaJZP/volatilidad`](https://github.com/AnaJZP/volatilidad)

---

## 📂 Estructura del repositorio

```text
volatilidad/
├── ARCH_GARCH.ipynb
├── Loop_Volatilidad.ipynb
├── README.md
└── requirements.txt
```

---

## 📘 ARCH_GARCH.ipynb

Este notebook desarrolla:

- Introducción a la **volatilidad condicional** en series financieras.
- Formulación y estimación de modelos:
  - ARCH(p)
  - GARCH(p, q)
  - (y otras variantes, según avance del cuaderno)
- Interpretación de resultados:
  - Parámetros estimados y su significancia.
  - Criterios de información (AIC, BIC).
- Gráficos comunes:
  - Serie de precios y rendimientos.
  - Volatilidad condicional estimada.
  - Pronósticos.

---

## 🔁 Loop_Volatilidad.ipynb

Este notebook automatiza la experimentación con modelos de volatilidad:

- Búsqueda sistemática de órdenes (p, q) mediante **loops**.
- Comparación entre modelos usando:
  - AIC
  - BIC
  - Log-likelihood
- Visualización final “limpia” de:
  - Volatilidad estimada vs. observada.
  - Pronósticos sobre periodos de prueba.

---

## ⚙️ Instalación y uso

### 1. Clonar el repositorio

```bash
git clone https://github.com/AnaJZP/volatilidad.git
cd volatilidad
```

### 2. (Opcional) Crear entorno virtual

```bash
python -m venv venv
# macOS / Linux
source venv/bin/activate
# Windows
.env\Scriptsctivate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Abrir los notebooks

Con Jupyter:

```bash
jupyter notebook
```

O desde **Visual Studio Code**, usando la extensión *Jupyter*.

---

## 🖼️ Visualización de Plotly en VS Code

Para que los gráficos interactivos se muestren bien en Visual Studio Code, añade al inicio de cada notebook:

```python
import plotly.io as pio
pio.renderers.default = "vscode"
print("✅ Plotly configurado para VS Code")
```

---

## 📚 Dependencias

Archivo `requirements.txt`:

```
numpy
pandas
matplotlib
plotly
yfinance
statsmodels
arch
jupyter
```

---

## 🎓 Uso didáctico

Este repositorio se puede utilizar para:

- Prácticas y tareas de Econometría Financiera.
- Explicar diferencias entre volatilidad histórica y condicional.
- Comparación entre modelos ARCH/GARCH.
- Proyectos de análisis financiero y riesgos.
- Extensión hacia modelos EGARCH, GJR-GARCH, etc.

---

## 👩‍🏫 Autoría y licencia

Desarrollado por **Ana Lorena Jiménez-Preciado**.

```text
© 2025 Ana Lorena Jiménez-Preciado. Todos los derechos reservados.
Uso académico y personal permitido citando la fuente.
```
