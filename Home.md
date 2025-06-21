# 📚 **Bias Sense – Wiki del Proyecto**  

*Demo final **Sábado 19 Jul 2025***  

---

## 🎯 Objetivo MVP  
1. **Detectar sesgos** en un texto en inglés (puede tener más de uno).  
2. **Mostrar etiquetas** y porcentaje de cada sesgo.  
3. **Subrayar** las frases que causan el sesgo.  
4. **Reescribir** el texto en una versión neutral (sin sesgo).  

---

## 🛠️ Stack Tecnológico (con explicación breve)  

| Capa | Herramienta | ¿Para qué? |
|------|-------------|-----------|
| Prepro & EDA | `pandas` (dataframes), `numpy` (vectores), `matplotlib` (gráficas) | Limpiar y explorar los datos |
| Embeddings | **Qwen** (modelo HF) | Convertir texto → vectores numéricos |
| Modelo | `scikit‑learn` + `transformers` | Clasificar texto en múltiples etiquetas |
| Texto neutral | **Qwen generativo** | Parafrasear sin sesgo |
| API | **FastAPI** (framework web ligero) + **Docker** (contenedor) | Servir predicciones fuera del notebook |
| UI | **Streamlit** (web para data science) | Entrada de texto y visualización |
| CI/CD | **GitHub Actions** (automatiza pruebas) + **Render / Streamlit Cloud** | Desplegar sin pasos manuales |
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

## 📂 Estructura de carpetas (resumen)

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

## 🗓️ Plan Semanal de Actividades – Bias Sense

| Semana | Ana <br>(Data & QA) | Vicente <br>(Embeddings & Gen) | Gerardo <br>(Modelos & FE) | Rafael <br>(API & Infra) | Jared <br>(Plan & UI) |
|--------|---------------------|--------------------------------|----------------------------|--------------------------|-----------------------|
| **Semana 1 – Ciclo local mínimo** | • Revisar dataset limpio.<br>• Entregar notebook EDA inicial. | • Generar embeddings Qwen para 1 000 textos de prueba.<br>• Documentar tamaño y tiempo. | • Implementar `split_train_val_test()` (estratificado).<br>• Baseline **LogisticRegression** (bag-of-words). | • Inicializar CI (lint + pytest).<br>• Crear `Dockerfile.api` base. | • Crear estructura carpetas / README.<br>• Configurar GH Action para CI. |
| **Semana 2 – Embeddings y baseline robusto** | • Agrupar 39 aspects → ~6 etiquetas finales.<br>• Validar balance de clases. | • Embeddings definitivos + feature **sentimiento**.<br>• Guardar `.npy` en `artifacts/`. | • Entrenar modelo multilabel con embeddings.<br>• `evaluation.py` imprime macro/micro-F1. | • FastAPI mock (`/predict` dummy JSON).<br>• Build imagen y push a GHCR `:dev`. | • Streamlit minimal (textarea + JSON).<br>• Conectar a API mock. |
| **Semana 3 – Funciones extra** | • QA de outputs (25 textos de prueba).<br>• Feedback de FP/FN. | • Prompt engineering → texto neutral.<br>• Implementar `rewrite/qwen_rewriter.py`. | • Fine-tune transformer multilabel.<br>• Error analysis y ajuste umbrales. | • `docker-compose.yml` (API + UI).<br>• Test local de contrato (`pytest`). | • Subrayado con **LIME**.<br>• Visualización coloreada en Streamlit. |
| **Semana 4 – Deploy & QA final** | • Redactar `docs/model_card.md`.<br>• Validación final sobre 25 textos “gold”. | • Optimizar latencia / memoria embeddings.<br>• Refactor prompt si es necesario. | • Exportar `model.pkl`, `label_binarizer.pkl`.<br>• Registrar métricas en MLflow. | • Despliegue API en Render.<br>• Configurar workflow CD. | • Despliegue Streamlit Cloud.<br>• Ensayo demo y slides. |

---

### Cadencia de Pull-Requests
- **Jueves** al final de clase → PR de integración intermedia.  
- **Sábado** al cierre de la sesión → PR principal de la semana.  
- `main` protegido: CI verde + 1 review (Ana o Jared).
---

## 🔁 Flujo CI/CD (simple)  

1. **CI** (`python-ci.yml`):  
   - Se ejecuta en cada _push_ o _pull‑request_.  
   - Pasos: **Black** (formato) → **Pylint** (>7) → **Pytest**.  
2. **Docker build** (`docker-build.yml`):  
   - Construye imagen FastAPI y la publica en GHCR.  
3. **CD API**: Render detecta imagen `latest` y actualiza servicio.  
4. **CD UI**: Streamlit Cloud se redepliega cuando `main` cambia.  

**Cadencia PR**: Jueves (al final del dia) o Sábado (2 horas antes del final de la clase).  
`main` protegido: CI verde + 1 review (Ana o Jared).

---

## 📌 Recomendaciones generales

- **Ciclo completo local** antes de añadir complejidad (dato → predicción).
- **Iterar pequeño**: agregar features o modelos en ramas cortas.
- **Reunión rápida** al inicio de cada clase (≤ 15 min).
- **Datos congelados** después del jueves 10 de Julio para estabilidad.
- **Backup**: versión `v0`, `v1`, `v2` en `artifacts/` para rollback.

---

*(Última actualización: 21 Jun 2025)*
