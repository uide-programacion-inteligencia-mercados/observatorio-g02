# Agente · Observatorio G02 · El crédito del país

**Qué es:** un programa que vigila los datos y sigue un ciclo de 4 pasos:

1. **Observa:** mira los datos.
2. **Decide:** con una regla, ve si algo cambió más de lo normal.
3. **Actúa:** la IA redacta el aviso para el gerente.
4. **Registra:** anota lo que pasó.

**Con qué está hecho:** Python en Google Colab y **Qwen** (`qwen2.5:1.5b`), un modelo de IA abierto y gratis que corre con **Ollama**, sin clave y sin pagar por consulta.

**Regla de oro:** el programa calcula, la IA explica y redacta, y la persona revisa y decide.

## De dónde sale

Es el taller **P3-TA-A3 · Un modelo y un agente para el observatorio** de la semana 14 (3 de diciembre de 2026). Cada integrante lo hizo de forma individual, con su sector:

| Integrante | Sector |
|---|---|
| Diana Andrade | Tumbaco |
| Anthony Landeta | Cumbayá |
| Paula Paredes | Conocoto |
| Saúl Robalino | Cumbayá |
| David Urigüen | Carcelén |

El cuaderno **`TALLER_TA_A3_LLM_Agentes.ipynb`** es el que dio el profe y no tiene cambios. Usa los datos de práctica de la clase (precio por m² por sector de Quito), no los del observatorio.

## Cómo correrlo

Ábrelo directo en Colab:
https://colab.research.google.com/github/uide-programacion-inteligencia-mercados/observatorio-g02/blob/main/agente/TALLER_TA_A3_LLM_Agentes.ipynb

Pulsa ▶ en cada bloque, en orden, y espera la marca verde:

1. **Bloque 1 · Encender el modelo** (1 a 5 minutos). Debe decir `MODO: ollama | MODELO: qwen2.5:1.5b`. Si dice `simulado`, pulsa ▶ otra vez.
2. **Bloque 2 · Cómo era y cómo es:** elige tu sector.
3. **Bloque 3 · Quién creció más** y **Bloque 4 · Tu estimación** (opcionales).
4. **Bloque 5 · El agente:** con la regla en 5 %, avisa cuando un sector sube o baja 5 % o más en una semana. Con la regla en 8 % no avisa. Así se ve que **la regla decide y la IA solo redacta**.

## Cómo encaja con el observatorio

```
Datos → Pipeline → Agente → Reportes
```

- Nuestro robot (`robot_banco_mundial.py`) ya sigue el mismo ciclo, pero con reglas y sin IA:
  - **observa:** trae el crédito y la morosidad del Banco Mundial;
  - **decide:** revisa las reglas de calidad;
  - **actúa:** guarda los datos, escribe el informe o abre una alerta;
  - **registra:** anota en `logs/bitacora_g02.jsonl` y `logs/salud_g02.csv`.
- **Siguiente paso:** aplicar la regla del agente al crédito y la morosidad, y que la IA redacte el aviso para el informe que llega a Slack. Una persona lo revisa antes de enviarlo.

## Lo que aprendimos

- La IA a veces inventa. En una prueba dijo que un sector bajó por "fluctuaciones del mercado", algo que nunca le dimos.
- Por eso las cifras las calcula el programa, cada respuesta trae una línea **COMPRUÉBALO** y la decisión es de una persona.
