sql-select-fundamentals

-- Pregunta 1: ¿Por qué es mala práctica usar SELECT * en producción?
-- El primer motivo a mencionar es el rendimiento de la consulta. Al utilizar *, ya que la consulta no solo que llevará más tiempo de procesamiento
-- El segundo motivo podría ser la utilidad de la consulta, ya que arrojará un resultado muy extenso.

-- Pregunta 2: ¿Por qué son importantes los alias para un stakeholder no técnico?
-- La utilización de alias permite la comprensión de las consultas para aquellas personas que no utilizan términos técnicos o terminología en otro idioma. Un ejemplo es colocar el alias "monto_total" sobre la columna total_amount.
