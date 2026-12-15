# Agente · Observatorio G02 · El crédito del país

**Qué es:** un programa que **vigila nuestros datos de crédito y morosidad** y sigue un ciclo de 4 pasos:

1. **Observa:** lee los datos que guarda el robot en `data/indicadores_g02.csv` (Banco Mundial, Ecuador, 2015 a 2025).
2. **Decide:** con una regla, ve si el crédito o la morosidad cambiaron más de lo normal de un año a otro.
3. **Actúa:** la IA redacta un aviso de una frase para el comité de riesgos.
4. **Registra:** anota lo que pasó en una bitácora (`bitacora_agente_g02.jsonl`).

**Con qué está hecho:** Python en Google Colab y **Qwen** (`qwen2.5:1.5b`), un modelo de IA abierto y gratis que corre con **Ollama**, sin clave y sin pagar por consulta.

**Regla de oro:** el programa calcula, la IA explica y redacta, y una persona revisa y decide.

## Los archivos

| Archivo | Qué es |
|---|---|
| **`AGENTE_G02_Credito.ipynb`** | **El agente del proyecto.** Trabaja con nuestros datos de crédito y morosidad. Es el que se muestra. |
| `TALLER_TA_A3_LLM_Agentes.ipynb` | El taller del profe de la semana 14, tal como lo entregó. Ahí practicamos con datos de la clase (precio por m² de sectores de Quito). El cuaderno del agente usa su mismo bloque 1 y su misma forma de trabajar. |

## Cómo correr el agente del proyecto

Ábrelo directo en Colab:
https://colab.research.google.com/github/uide-programacion-inteligencia-mercados/observatorio-g02/blob/main/agente/AGENTE_G02_Credito.ipynb

Pulsa ▶ en cada bloque, en orden, y espera la marca verde:

1. **Bloque 1 · Encender el modelo** (1 a 5 minutos). Debe decir `MODO: ollama | MODELO: qwen2.5:1.5b`. Si dice `simulado`, pulsa ▶ otra vez.
2. **Bloque 2 · Cómo era y cómo es:** elige *Morosidad bancaria* o *Crédito al sector privado*. Debe decir `Datos leídos del GitHub del grupo`.
3. **Bloque 3 · Crédito frente a morosidad:** responde la pregunta del comité.
4. **Bloque 4 · Escenario, riesgo y recomendación** (opcional): proyecta un año y la IA llena un informe que revisa Pydantic.
5. **Bloque 5 · El agente:**
   - año **2025** y regla **5**: avisa por la morosidad, que bajó de 4,82 % a 4,45 % (-7,6 %);
   - regla **8**: no avisa, así se ve que **la regla decide y la IA solo redacta**;
   - año **2023**: avisa por el salto de la morosidad, de 3,16 % a 4,72 % (+49,6 %).

Si el GitHub no responde, el cuaderno usa una copia de los datos guardada adentro y lo dice.

## Cómo encaja con el observatorio

```
Datos → Pipeline → Agente → Reportes
```

- El **pipeline** (`robot_banco_mundial.py`) trae y guarda `data/indicadores_g02.csv` todos los días.
- El **agente** lee ese archivo, decide con su regla y la IA redacta el aviso.
- Una persona revisa el aviso y puede pasarlo al **informe** que llega al comité por Slack.

## Lo que aprendimos

- En el taller, la IA dijo que un sector bajó por "fluctuaciones del mercado", algo que nunca le dimos.
- Por eso las cifras las calcula el programa, el pedido le prohíbe inventar cifras y causas, cada bloque trae una línea **COMPRUÉBALO** y la decisión es de una persona.
