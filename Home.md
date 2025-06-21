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

## 🗓️ Roadmap resumido  

| Sprint | Fechas 2025 | Qué se entrega | PR grupal |
|--------|-------------|----------------|-----------|
| **S0** Kick‑off | *Sa 21 – Ma 24 Jun* | Repo + dataset raw + estructura | Sa 21 Jun |
| **S1** Ciclo local | *Ma 24 – Sa 28 Jun* | Limpieza inicial, baseline, CI verde | Ju 26 & Sa 28 Jun |
| **S2** Embeddings + modelo | *Ma 1 – Sa 5 Jul* | Embeddings Qwen + multilabel estable + API mock | Ju 3 & Sa 5 Jul |
| **S3** Funciones extra | *Ma 8 – Sa 12 Jul* | Generación neutral + subrayado + API real + Compose | Ju 10 & Sa 12 Jul |
| **S4** Deploy & QA | *Ma 15 – Vi 18 Jul* | API en Render + UI Streamlit Cloud + model card | Ju 17 Jul |
| **Demo** | *Sa 19 Jul* | Presentación final & live demo | — |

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

## 📌 Reglas de oro

- **Ciclo completo local** antes de añadir complejidad (dato → predicción).
- **Iterar pequeño**: agregar features o modelos en ramas cortas.
- **Reunión rápida** al inicio de cada clase (≤ 15 min).
- **Datos congelados** después del jueves 10 de Julio para estabilidad.
- **Backup**: versión `v0`, `v1`, `v2` en `artifacts/` para rollback.

---

*(Última actualización: 21 Jun 2025)*
