Objetivos
Simular sesiones de usuarios en un entorno e-commerce.
Modelar intenciones ocultas mediante HMM.
Analizar patrones de navegación y compra.
Calcular métricas de conversión.
Detectar puntos de abandono.
Visualizar transiciones entre estados.
Implementar un predictor de conversión.
Generar recomendaciones UX basadas en datos.
Tecnologías Utilizadas
Python
NumPy
Pandas
Matplotlib
Programación Orientada a Objetos (POO)
Estados Ocultos

Los estados ocultos representan la intención real del usuario:

Estado	Descripción
Navegando	El usuario explora el sitio
Buscando	El usuario intenta encontrar algo específico
Comprando	El usuario tiene intención de compra
Observaciones

Las observaciones representan acciones visibles del usuario:

Observación	Descripción
Click	Interacción con elementos del sitio
Scroll	Desplazamiento dentro de páginas
Compra	Acción de compra realizada
Matriz de Transición

Representa las probabilidades de cambio entre estados ocultos.

Estado Actual	Navegando	Buscando	Comprando
Navegando	0.5	0.4	0.1
Buscando	0.3	0.5	0.2
Comprando	0.2	0.3	0.5
Matriz de Emisión

Representa la probabilidad de generar una acción observable desde un estado oculto.

Estado	Click	Scroll	Compra
Navegando	0.6	0.35	0.05
Buscando	0.5	0.4	0.1
Comprando	0.2	0.3	0.5
Funcionalidades Implementadas
Simulación de Sesión de Usuario

Genera una secuencia de:

Estados ocultos
Acciones observables
Transiciones entre comportamientos
Métricas de E-Commerce

El sistema calcula:

Tasa de conversión
Tiempo promedio en cada fase
Puntos de abandono
Camino más común del usuario


Visualizaciones

El proyecto genera múltiples gráficos para análisis visual:

Timeline de intenciones del usuario
Gráfico de acciones observadas
Funnel de conversión
Heatmap de transiciones
Matriz de transición
Matriz de emisión
Interpretación del Modelo

El HMM permite inferir intenciones ocultas usando probabilidades y observaciones visibles.

En un entorno real, este tipo de modelos puede utilizarse para:

Analítica web
UX Analytics
Sistemas de recomendación
Predicción de comportamiento
Optimización de conversiones
Detección de abandono de usuarios
