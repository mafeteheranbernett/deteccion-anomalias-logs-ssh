# Detección de anomalías en logs SSH con aprendizaje no supervisado

Proyecto académico que analiza registros de autenticación SSH para identificar direcciones IP con comportamiento sospechoso, asociado a posibles **ataques de fuerza bruta**. Sigue la metodología **CRISP-DM** y está desarrollado en Python sobre Google Colab.

## Objetivo

Entender cómo se comportan los intentos de autenticación en un servidor SSH y construir un modelo que agrupe las IPs por perfil de actividad, para señalar cuáles merecen una alerta o un posible bloqueo.

## Dataset

- **Fuente:** [OpenSSH – Loghub (LogPai)](https://github.com/logpai/loghub/tree/master/OpenSSH)
- **Archivo:** `SSH.log`, un registro de texto plano de autenticación del servicio `sshd` en el host `LabSZ`
- **Tamaño:** 655.147 líneas (~70 MB), con 1.243 direcciones IP distintas
- **Periodo:** del 10 de diciembre al 7 de enero

> El dataset **no se incluye en este repositorio**. Descárgalo desde el enlace anterior.

## Qué hace el notebook

1. **Comprensión y preparación de datos:** convierte el log a un CSV estructurado (Mes, Día, Hora, Host, Proceso, PID, Mensaje) con expresiones regulares, y lo divide de forma cronológica en 70 % entrenamiento y 30 % prueba.
2. **EDA automático:** reporte con `ydata-profiling` y ajustes identificados a partir de él.
3. **Análisis descriptivo:** intentos diarios, porcentaje de intentos fallidos, IPs distintas por día, estadísticas de fallos por IP y proporción de intentos contra usuarios inexistentes.
4. **Análisis diagnóstico (α = 5 %):** correlaciones de Spearman y Pearson, chi-cuadrado, prueba exacta de Fisher y V de Cramér, y comparación de umbrales de ataque (3, 5 y 10 intentos fallidos).
5. **Análisis predictivo (no supervisado):**
   - Variables agregadas por IP (eventos, intentos fallidos, usuarios inválidos, PIDs distintos, entre otras).
   - **K-Means** (elección de k con método del codo y silhouette), **Bisecting K-Means** y **DBSCAN**.
   - Evaluación con Silhouette, Calinski-Harabasz y Davies-Bouldin, y visualización con PCA.
   - Aplicación de los modelos entrenados al conjunto de prueba.
6. **Alertas:** perfilado de clústeres, un score de riesgo por IP y una lista de IPs anómalas, comparada con un criterio simple por percentil 95.

## Tecnologías

Python · pandas · NumPy · SciPy · scikit-learn · Matplotlib · Seaborn · ydata-profiling · Google Colab

## Cómo ejecutarlo

1. Abre `deteccion_anomalias_ssh.ipynb` en [Google Colab](https://colab.research.google.com/).
2. Descarga `SSH.log` desde Loghub y súbelo a tu Google Drive.
3. Ajusta las rutas de Drive del notebook (por ejemplo `/content/drive/MyDrive/Data/...`) a las de tu cuenta.
4. Ejecuta el resto de las celdas en orden.

## Resultados

Las tablas, gráficas, métricas y la lista de IPs en alerta quedan visibles en el notebook. Al final se exportan dos CSV con las IPs clasificadas y las IPs anómalas.

## Autores

**Marcela Lizeth Jimenez Gutierres, María Fernanda Teherán Bernett, Joseph Joaquín Trujillo León**
Estudiantes de Ingeniería de Sistemas – Fundación Universitaria Los Libertadores
GitHub: [mafeteheranbernett](https://github.com/mafeteheranbernett)
