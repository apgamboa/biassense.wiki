# 📚 **Bias Sense – Wiki del Proyecto**  

*Demo final **Sábado 19 Jul 2025***  

---

## 🎯 Objetivo MVP  
1. **Detectar sesgos** en un texto en inglés (puede tener más de uno).  
2. **Mostrar etiquetas** y porcentaje de cada sesgo.  
3. **Subrayar** las frases que causan el sesgo.  
4. **Reescribir** el texto en una versión neutral (sin sesgo).  

---

## 🛠️ Stack Tecnológico

| Capa | Herramienta | ¿Para qué? |
|------|-------------|-----------|
| Prepro & EDA | `pandas` (dataframes), `numpy` (vectores), `matplotlib` (gráficas) | Limpiar y explorar los datos |
| Embeddings | **Qwen** (modelo HF) | Convertir texto → vectores numéricos |
| Modelo | `scikit‑learn` + `transformers` | Clasificar texto en múltiples etiquetas |
| Texto neutral | **Qwen generativo** | Parafrasear sin sesgo |
| API | **FastAPI** (framework web ligero) + **Docker** (contenedor) | Servir predicciones fuera del notebook |
| UI | **Streamlit** (web para data science) | Entrada de texto y visualización |
| CI/CD | **Render / Streamlit Cloud** | Desplegar sin pasos manuales |
| Tracking | **MLflow** (opcional) | Guardar experimentos y métricas |

---

## 👥 Equipo y responsabilidades  

| Persona | Rol | Tareas clave |
|---------|-----|-------------|
| **Ana** | Data & QA | Limpieza, EDA, calidad de etiquetas, validación de resultados |
| **Vicente** | Embeddings & NLP | Qwen embeddings + análisis de sentimiento + generación neutral |
| **Gerardo** | Datos → Modelo | Split correcto, baseline, fine‑tune, métricas |
| **Rafael** | DevOps / Backend | API FastAPI, Docker, despliegue continuo |
| **Jared** | Organización Técnica / UI | Estructura repo, CI/CD, Streamlit, integración final |

---

## 📂 Estructura de carpetas

```
bias-sense/
├─ data/                # raw, interim, processed
├─ notebooks/           # exploraciones y prototipos
├─ bias_sense/          # código fuente
│  ├─ data_layer/       # limpieza y split
│  ├─ embedding/        # Qwen wrapper
│  ├─ models/           # entrenamiento y eval
│  ├─ rewrite/          # texto neutral
│  ├─ explain/          # subrayado con LIME
│  ├─ service/          # FastAPI
│  └─ utils/
├─ frontend/            # app Streamlit
├─ docker/              # Dockerfile.api y compose
├─ tests/               # pytest
└─ artifacts/           # modelos entrenados
```

---

## 🗓️ Plan de Actividades por etapa – Bias Sense

| Actividades | Ana <br>(Data & QA) | Vicente <br>(Embeddings & Gen) | Gerardo <br>(Modelos & FE) | Rafael <br>(API & Infra) | Jared <br>(Plan & UI) |
|--------|---------------------|--------------------------------|----------------------------|--------------------------|-----------------------|
| **Ciclo local mínimo** | • Revisar dataset limpio.<br>• Entregar notebook EDA inicial. | • Generar embeddings Qwen para 1 000 textos de prueba.<br>• Documentar tamaño y tiempo. | • Implementar `split_train_val_test()` (estratificado).<br>• Baseline **LogisticRegression** (bag-of-words). | • Inicializar CI (lint + pytest).<br>• Crear `Dockerfile.api` base. | • Crear estructura carpetas / README.<br>• Configurar GH Action para CI. |
| **Embeddings y baseline robusto** | • Agrupar 39 aspects → ~6 etiquetas finales.<br>• Validar balance de clases. | • Embeddings definitivos + feature **sentimiento**.<br>• Guardar `.npy` en `artifacts/`. | • Entrenar modelo multilabel con embeddings.<br>• `evaluation.py` imprime macro/micro-F1. | • FastAPI mock (`/predict` dummy JSON).<br>• Build imagen y push a GHCR `:dev`. | • Streamlit minimal (textarea + JSON).<br>• Conectar a API mock. |
| **Funciones extra** | • QA de outputs (25 textos de prueba).<br>• Feedback de FP/FN. | • Prompt engineering → texto neutral.<br>• Implementar `rewrite/qwen_rewriter.py`. | • Fine-tune transformer multilabel.<br>• Error analysis y ajuste umbrales. | • `docker-compose.yml` (API + UI).<br>• Test local de contrato (`pytest`). | • Subrayado con **LIME**.<br>• Visualización coloreada en Streamlit. |
| **Deploy & QA final** | • Redactar `docs/model_card.md`.<br>• Validación final sobre 25 textos “gold”. | • Optimizar latencia / memoria embeddings.<br>• Refactor prompt si es necesario. | • Exportar `model.pkl`, `label_binarizer.pkl`.<br>• Registrar métricas en MLflow. | • Despliegue API en Render.<br>• Configurar workflow CD. | • Despliegue Streamlit Cloud.<br>• Slides y demo. |

---

## 📌 Recomendaciones generales

- **Ciclo completo local** antes de añadir complejidad (dato → predicción).
- **Iterar pequeño**: agregar features o modelos en ramas cortas.
- **Reunión rápida** al inicio de cada clase (≤ 15 min).
- **Datos congelados** después del jueves 10 de Julio para estabilidad.

---
# ¿Qué significa **Split** en Machine Learning?

En proyectos de NLP (o cualquier ML) **hacer _split_** consiste en **dividir el dataset original en varios subconjuntos** con propósitos diferentes:

| Subconjunto | Propósito | Proporción típica |
|-------------|-----------|-------------------|
| **Train** (entrenamiento) | El modelo “aprende” ajustando sus parámetros. | 60 – 80 % |
| **Validation** (validación) | Se monitoriza el rendimiento mientras se ajustan hiperparámetros y se detecta sobre-ajuste. | 10 – 20 % |
| **Test** (prueba) | Solo se usa una vez al final: estimar rendimiento real en datos nunca vistos. | 10 – 20 % |

---

## Estratificación

En clasificación multiclase o multilabel se procura que la distribución de etiquetas sea **similar** en cada subconjunto.  
Se consigue usando `stratify=labels` en `train_test_split` (scikit-learn) o con librerías especializadas como `iterative-stratification`.

```python
from sklearn.model_selection import train_test_split

# y puede ser una matriz multilabel (One-Hot) o un vector multiclass
X_train, X_temp, y_train, y_temp = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

X_val, X_test, y_val, y_test = train_test_split(
    X_temp, y_temp, test_size=0.5, random_state=42, stratify=y_temp
)
```

Al dividir el dataset en partes (entrenamiento, prueba, etc.), nos aseguramos de que cada parte tenga las mismas proporciones de etiquetas que el conjunto original; así, por ejemplo, si el 30 % de los textos totales muestran sesgo político, cada subgrupo también tendrá cerca de un 30 % con esa etiqueta. Para lograrlo se usa un parámetro llamado stratify, que le dice a la función de división que reparta las filas manteniendo esas proporciones.

---

### 📦 Respuesta estándar de la API **Bias Sense**

A continuación se muestra el **formato JSON** que nuestro backend debe devolver tras analizar un texto.  
El frontend Streamlit lo utilizará para:

* Dibujar las barras de probabilidad por tipo de sesgo.  
* Resaltar las frases problemáticas en el texto original.  
* Mostrar la versión neutral reescrita.

```json
{
  "labels": {
    "politics": 0.70,
    "gender":   0.45
  },
  "spans": [
    { "start": 4,  "end": 31, "label": "politics" },
    { "start": 56, "end": 85, "label": "gender"  }
  ],
  "neutral_text": "Rewritten neutral version of the input…"
}
```

| Clave          | Tipo                | Descripción                                                                                                                                                                      |
|----------------|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **labels**     | objeto `{str: float}` | Probabilidad (0–1) asignada a cada categoría de sesgo en el texto completo. Solo aparecen las etiquetas evaluadas por el modelo.                                                 |
| **spans**      | lista de objetos    | Fragmentos “culpables”. Cada elemento indica:<br>• `start` y `end` → posiciones (índices de caracteres) en el texto original.<br>• `label` → categoría de sesgo asociada.         |
| **neutral_text** | string              | Versión reescrita del texto sin sesgo (generada por el modelo o stub mientras se entrena el generador).                                                                          |

> **Nota:** si el modelo no identifica frases concretas, se devolverá `"spans": []`; el frontend mostrará un aviso en lugar de resaltar texto.