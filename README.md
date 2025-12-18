# Taller-QuasiQ-ProbGenerator

Sistema en Qiskit para generar quasi-probabilidades desde estados cuánticos, analizar su distribución estadística y visualizar resultados. Incluye algoritmos de simulación, pruebas de uniformidad y herramientas gráficas para investigación y educación en computación cuántica.

## 📋 Descripción

Este proyecto implementa un sistema completo para la generación y análisis de **quasi-probabilidades** derivadas de estados cuánticos, utilizando la biblioteca Qiskit para simular circuitos cuánticos. El sistema permite transformar probabilidades cuánticas en secuencias numéricas escaladas y analizar sus propiedades estadísticas.

## ✨ Características Principales

- **Generación de Quasi-Probabilidades**: Algoritmo cuántico para crear secuencias a partir de estados cuánticos
- **Análisis Estadístico Completo**: Pruebas de uniformidad, entropía, autocorrelación y distribución de dígitos
- **Visualización Integral**: 6 tipos de gráficos para análisis comprensivo
- **Configuración Flexible**: Parámetros ajustables de circuitos cuánticos
- **Simulación Eficiente**: Soporte para cálculo exacto (statevector) y por muestreo

## 🚀 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/Taller-QuasiQ-ProbGenerator.git
cd Taller-QuasiQ-ProbGenerator

# Instalar dependencias
pip install qiskit qiskit-aer numpy matplotlib scipy
```

## 📊 Uso Básico

```python
# Importar funciones principales
from quantum_simulator import quantum_quasi_probability_generator
from analysis import analyze_quasi_probabilities, visualize_quasi_probabilities

# Generar quasi-probabilidades
values, n_qubits = quantum_quasi_probability_generator(
    n=3,
    theta_x=np.pi/2,
    theta_y=np.pi/3,
    theta_z=np.pi/3,
    L=100,
    use_statevector=True
)

# Analizar resultados
results = analyze_quasi_probabilities(values, title="Análisis de Quasi-Probabilidades")

# Visualizar
visualize_quasi_probabilities(values, results)
```

## 📈 Visualizaciones Incluidas

1. **Histograma** - Distribución de valores escalados (0-999)
2. **Serie Temporal** - Primeros 100 valores generados
3. **Autocorrelación** - Dependencia entre valores con diferentes lags
4. **Distribución de Dígitos** - Frecuencia de dígitos en unidades, decenas y centenas
5. **Gráfico de Dispersión** - Valores consecutivos
6. **Resumen Estadístico** - Métricas clave y pruebas de hipótesis

## 🔧 Parámetros Configurables

| Parámetro | Descripción | Valor por defecto |
|-----------|-------------|-------------------|
| `n` | Número de qubits | 3 |
| `theta_x, theta_y, theta_z` | Ángulos de rotación | π/4, π/3, π/6 |
| `L` | Longitud de secuencia | 100 |
| `fs` | Factor de escala | 1/100 |
| `use_statevector` | Método de cálculo | True |

## 📁 Estructura del Proyecto

```
Taller-QuasiQ-ProbGenerator/
├── Taller_2025_UNT.ipynb       # Cuaderno principal con implementación
├── README.md                   # Este archivo
├── requirements.txt            # Dependencias del proyecto
└── examples/                   # Ejemplos de uso adicionales
```

## 🔬 Aplicaciones

- **Investigación**: Estudio de propiedades estadísticas de sistemas cuánticos
- **Educación**: Enseñanza de computación cuántica y probabilidad
- **Desarrollo**: Generación de números pseudoaleatorios basados en mecánica cuántica
- **Simulación**: Pruebas de algoritmos cuánticos y sus distribuciones

## 📚 Referencias Técnicas

- **Qiskit**: Framework de computación cuántica de IBM
- **Estados Cuánticos**: Representación mediante vectores de estado
- **Circuitos Cuánticos**: Rotaciones RX, RY, RZ y puertas Hadamard
- **Análisis Estadístico**: Pruebas chi-cuadrado, entropía Shannon, autocorrelación

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue para discutir cambios mayores o crea un pull request con mejoras.

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👥 Autores

- **UNIVERSIDAD NACIONAL DE TRUJILLO** - Departamento de Física
- **Equipo de Investigación en Computación Cuántica**

---

*Nota: Este proyecto fue desarrollado como parte de un taller de investigación en computación cuántica.*
