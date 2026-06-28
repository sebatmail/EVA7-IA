# 🛡️ Detección de Ataques DDoS con Inteligencia Artificial

¡Bienvenidos a nuestro proyecto de Evaluación Sumativa! 🚀 
Este repositorio contiene un modelo de Machine Learning (Random Forest) diseñado para analizar flujos de red y detectar ataques DDoS con altísima precisión.

Desarrollado por: **Sebastián y Laura** 👩‍💻👨‍💻

---

## 📁 Estructura del Proyecto

Para mantener todo organizado, el proyecto se divide en las siguientes carpetas:

- 📂 `data/raw/` ➔ Aquí debe ir el archivo gigantesco `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv` (ignorado en Git por su tamaño).
- 📂 `notebooks/` ➔ Contiene el código fuente `02_preprocessing_and_model.ipynb` donde ocurre toda la magia (limpieza, balanceo con SMOTE y entrenamiento).
- 📄 `index.html` ➔ Una página web interactiva con nuestras presentaciones en video y el enlace al informe final.
- 📄 `Informe_IA_Evaluacion_Sumativa_Final.docx` ➔ El documento final con todos los hallazgos y capturas de pantalla reales de las métricas.

---

## ⚙️ Guía de Instalación Paso a Paso (¡Para que funcione a la primera!)

Si deseas correr este código en tu propia computadora, debes instalar las herramientas exactas que usamos. Sigue estos pasos en tu terminal de VS Code:

### Paso 1: Activar el Entorno Virtual 🧠
El entorno virtual (`.venv`) aísla nuestro proyecto para evitar problemas de compatibilidad. Actívalo con este comando:
```powershell
.\.venv\Scripts\activate
```
*(Si usas Bash en lugar de PowerShell, el comando es `source .venv/Scripts/activate`)*

### Paso 2: Instalar las Librerías 📚
Con el entorno activado (verás un `(.venv)` a la izquierda de tu terminal), pega este comando exacto para instalar todo el stack matemático y de Inteligencia Artificial que necesita el modelo:
```powershell
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn ipykernel
```
*⚠️ Nota de los desarrolladores: Incluimos `ipykernel` para que Jupyter pueda conectarse correctamente dentro de VS Code sin perder variables en la memoria.*

### Paso 3: Ejecutar la IA 💻
1. Abre el archivo `notebooks/02_preprocessing_and_model.ipynb`.
2. En la esquina **superior derecha**, haz clic en el botón para seleccionar el Kernel (suele decir Python 3.x o Select Kernel).
3. Selecciona **"Python Environments"** y elige obligatoriamente el que dice **`.venv`** (nuestro entorno aislado).
4. Dale al botón **"Run All"** y observa cómo la IA aprende a cazar tráfico anómalo. 🕵️‍♂️ (Al usar `n_jobs=1` el entrenamiento tomará cerca de 1 minuto).

---

## 🎥 Presentación Final

Haz doble clic en el archivo `index.html` para abrirlo en tu navegador web. Ahí encontrarás nuestra página oficial de entrega con:
- La presentación en video de Sebastián (5 mins).
- La presentación en video de Laura (5 mins).
- Botón de descarga directa de nuestro informe `.docx` final. ✨
