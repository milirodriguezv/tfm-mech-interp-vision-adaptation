# Circuitos en modelos de visión: ¿qué cambia al adaptarlos?

Trabajo de Fin de Máster (Máster en Inteligencia Artificial, UAM).
Autora: Milagros Rodríguez Ventura. Tutores: Marcos Escudero Viñolo (VPU) y Ángel Lareo (GNB).

## Qué es

Estudio de interpretabilidad mecanicista en modelos de visión multimodales (CLIP).
Se usan autoencoders dispersos (SAEs), activation patching y ablación para encontrar
features y circuitos, y se compara qué se mantiene y qué cambia cuando el modelo se
adapta a una tarea nueva (linear probing, LoRA, fine-tuning completo).

## Estructura

```
tfm-mech-interp-vision-adaptation/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 00_exploracion/   # pruebas y tutoriales; no forman parte de los resultados
│   └── 01_..., 02_...    # experimentos del TFM, numerados
├── src/                  # código reutilizable (cargar modelos, extraer activaciones)
├── configs/              # parámetros de cada experimento
├── results/              # figuras y tablas finales (no los datos pesados)
└── notes/                # copias en markdown de lo importante del cuaderno
```

## Cómo correrlo

Los notebooks están pensados para Google Colab con GPU:

1. Abrir el notebook en Colab (`Archivo → Abrir cuaderno → GitHub`).
2. `Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU (T4)`.
3. Ejecutar la primera celda, que instala las dependencias.

En local hace falta Python 3.10 o superior:

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Herramientas principales

- [ViT-Prisma](https://github.com/Prisma-Multimodal/ViT-Prisma): interpretabilidad mecanicista en
  modelos de visión, con SAEs ya entrenados para todas las capas de CLIP y DINO.
- [SAELens](https://github.com/decoderesearch/SAELens) y
  [TransformerLens](https://github.com/TransformerLensOrg/TransformerLens): referencia en modelos de lenguaje.
- [nnsight](https://nnsight.net/): alternativa para intervenir cualquier modelo de PyTorch.
