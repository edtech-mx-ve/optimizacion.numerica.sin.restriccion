<div align="center">

# OPTIMIZACIÓN NUMÉRICA

### Unidad 2 · Práctica: Solución de Ejercicios de Optimización Numérica sin Restricciones

**Optimización univariada y multivariada: ejercicios matemáticos y casos prácticos.**

**Python · SciPy · NumPy · SymPy · pandas · Matplotlib · Google Colab · Jupyter / Binder**

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/edtech-mx-ve/optimizacion.numerica.sin.restriccion/main?urlpath=lab/tree/Unidad-2_Practica_Optimizacion_Numerica_Sin_Restricciones.ipynb)
[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edtech-mx-ve/optimizacion.numerica.sin.restriccion/blob/main/Unidad-2_Practica_Optimizacion_Numerica_Sin_Restricciones.ipynb)

[Repositorio GitHub](https://github.com/edtech-mx-ve/optimizacion.numerica.sin.restriccion) · [Notebook de la práctica](Unidad-2_Practica_Optimizacion_Numerica_Sin_Restricciones.ipynb)

</div>

## 1. Presentación y alcance

La práctica corresponde a la Unidad 2 del programa de Optimización. Su propósito es resolver problemas de optimización numérica sin restricciones mediante la formulación del modelo generado, el análisis del modelo sugerido y el cálculo de la optimización con SciPy u otra biblioteca.

**Institución:** Instituto Internacional de Aguascalientes.  
**Maestría:** Inteligencia Artificial para la Transformación Digital.  
**Programa:** Optimización · Unidad 2.  
**Alumno:** Antonio Nicolás Toro González.  
**Tutor:** Dr. Luis Julián Domínguez Pérez.  
**Fecha:** diciembre de 2026.

Se desarrolla una demostración introductoria, siete ejercicios matemáticos y tres casos prácticos. Cada ejercicio incluye su fundamentación matemática, implementación computacional, representación gráfica cuando corresponde y conclusión.

## 2. Métodos y ejercicios

**Demostración introductoria:** minimización escalar mediante Brent (`scipy.optimize.minimize_scalar`).

**I. Ejercicios matemáticos**

| N.º | Ejercicio | Clasificación | Método o procedimiento |
|:---|:---|:---|:---|
| 02 | Gráfica de minimización | Univariado | Representación gráfica |
| 03 | Maximización de ganancias | Univariado | Brent |
| 04 | Gráfica de maximización | Univariado | Representación gráfica |
| 05 | Minimización multivariada | Multivariado | BFGS |
| 06 | Sucesión de Fibonacci | Fundamento algorítmico | Generación iterativa |
| 07 | Búsqueda de Fibonacci | Univariado | Método de Fibonacci |
| 08 | Métodos iterativos de optimización | Multivariado | Búsqueda lineal con Wolfe<br><br>Descenso más pronunciado<br><br>Newton modificado |

**II. Casos prácticos**

| N.º | Ejercicio | Clasificación | Método |
|:---|:---|:---|:---|
| 09 | Ubicación óptima de un centro de distribución | Multivariado | Weiszfeld y BFGS |
| 10 | Regresión logística por máxima verosimilitud | Multivariado | Newton (IRLS) y BFGS |
| 11 | Equilibrio de tres resortes | Multivariado | BFGS |

La sucesión de Fibonacci constituye un fundamento algorítmico, no un problema de optimización propiamente dicho.

## 3. Resultados de referencia

| **Ejercicio** | **Resultado** | **Interpretación** |
|:---|:---|:---|
| Demostración | x=6; f=−32 | Mínimo global único. |
| 02 | Vértice (6,−32) | Visualización de la convexidad. |
| 03 | 40 muebles; 800 u.m. | Máximo global del modelo. |
| 04 | Vértice (40,800) | Visualización de la concavidad. |
| 05 | (2,3); f=1.5 | Mínimo global único. |
| 06 | F₁₅=610 | Fundamento de la búsqueda por intervalos. |
| 07 | x≈2; f≈−43 | Mínimo dentro de [−2.5,2.5]. |
| 08 | Himmelblau (3,2)<br><br>Beale (3,0.5) | Convergencia y curvatura final positiva. |
| 09 | (8.1484,5.2391); costo 96.1150 | Ubicación óptima del centro de distribución. |
| 10 | θ≈(−10.9274,0.4960,0.1003)<br><br>Probabilidad de aprobación: 63.9 % | Probabilidad estimada de aprobar<br>con 6 horas de estudio y 85 % de asistencia.<br><br>Regresión logística sobre datos simulados. |
| 11 | (1.8152,−0.4332) m; 6.6116 J | Equilibrio mecánico local estable. |

Los intervalos gráficos no constituyen restricciones de optimización. El ejercicio 07 busca el mínimo en el intervalo indicado. La regresión logística utiliza datos simulados y no constituye una evaluación predictiva fuera de muestra. El ejercicio 11 establece estabilidad local, sin certificar optimalidad global.

### 3.1. Experimentación con puntos iniciales

Los ejercicios 05 y 08 incluyen celdas opcionales para analizar la influencia de la inicialización sobre la convergencia. Se conservan los valores y el estado de activación del notebook recibido.

## 4. Enfoque metodológico

**Planteamiento → modelo matemático → método numérico → implementación → resultados → visualización → conclusión.**

La práctica es autónoma: no requiere archivos de datos externos, GPU, credenciales ni módulos propios instalados por separado. SymPy permite calcular derivadas cuando Autograd no está instalado.

## 5. Estructura de archivos

```text
optimizacion.numerica/
├── README.md
├── Unidad-2_Practica_Optimizacion_Numerica_Sin_Restricciones.ipynb
├── requirements.txt
└── runtime.txt
```

| Componente | Aplicación |
|:---|:---|
| NumPy | Cálculo numérico y álgebra lineal. |
| SciPy | Optimización, búsqueda lineal y funciones especiales. |
| SymPy | Derivación simbólica. |
| pandas | Tablas de resultados. |
| Matplotlib | Visualización científica. |
| packaging | Comprobación de versiones de dependencias. |
| IPython y matplotlib-inline | Presentación de resultados y figuras en Jupyter. |

El archivo `requirements.txt` fija las versiones directas disponibles en el entorno local de preparación. `runtime.txt` solicita Python 3.11 a Binder. No se fija el conjunto completo de dependencias transitivas.

## 6. Implementación y ejecución

### 6.1. Binder

Abrir [Ejecutar en Binder](https://mybinder.org/v2/gh/edtech-mx-ve/optimizacion.numerica.sin.restriccion/main?urlpath=lab/tree/Unidad-2_Practica_Optimizacion_Numerica_Sin_Restricciones.ipynb) y, una vez disponible JupyterLab, seleccionar **Run → Run All Cells**. Las sesiones son temporales; descargar el notebook si se desea conservar los cambios.

### 6.2. Google Colab

Abrir [el notebook en Colab](https://colab.research.google.com/github/edtech-mx-ve/optimizacion.numerica.sin.restriccion/blob/main/Unidad-2_Practica_Optimizacion_Numerica_Sin_Restricciones.ipynb) y seleccionar **Entorno de ejecución → Ejecutar todas**. Utilizar CPU.

### 6.3. JupyterLab local

En PowerShell, desde la raíz del repositorio y con Python 3.11 instalado:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m jupyterlab
```

Abrir el notebook desde la URL indicada por Jupyter y ejecutar las celdas en orden.

### 6.4. Verificación

El archivo recibido contiene 52 celdas, 18 de código, 12 imágenes PNG almacenadas y el reporte de 21 pruebas superadas. No contiene salidas de tipo error. Estos son resultados almacenados en el notebook, no una nueva ejecución en Binder. Se conserva el archivo íntegro.

## 7. Publicación

Repositorio público de destino: [https://github.com/edtech-mx-ve/optimizacion.numerica](https://github.com/edtech-mx-ve/optimizacion.numerica.sin.restriccion), rama `main`. Publicar los cuatro archivos en la raíz y comprobar que el enlace de Binder abre el notebook y que todas las celdas se ejecutan sin errores.

La construcción remota del entorno y la publicación están pendientes. Los enlaces no acreditan por sí mismos un despliegue operativo.

Documentación: [Binder](https://mybinder.readthedocs.io/en/latest/) · [repo2docker](https://repo2docker.readthedocs.io/en/latest/config_files/).

## 8. Limitaciones y uso académico

Newton inexacto, gradiente conjugado y región de confianza no se aplican en esta práctica. Revisar la autorización para publicar los nombres y los ejercicios incluidos en el notebook. No se requieren secretos ni servicios de pago.

## 9. Referencias de consulta

Las referencias de clase, fundamentos matemáticos, fuentes complementarias y documentación computacional se incluyen en el apartado **Referencias de consulta** del notebook.

Fuente docente: Domínguez Pérez, L. J. (2026). *Optimización sin restricciones* [Material de clase y ejercicios]. Instituto Internacional de Aguascalientes.

---

<div align="center">

**OPTIMIZACIÓN NUMÉRICA · Unidad 2**

*Fundamentación matemática, implementación computacional e interpretación de resultados.*

</div>

