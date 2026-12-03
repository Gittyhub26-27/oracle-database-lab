He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E008

## Entrada 1
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
En INC-808 la vista U8.V_CAMPANA devuelve 0 filas porque SEGMENTO_VETADO tiene un NULL. ¿Cómo reescribo la vista con NOT EXISTS excluyendo clientes sin segmento y sin borrar el NULL?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE VIEW u8.v_campana AS
SELECT c.id_cliente, c.nombre
FROM u8.cliente c
WHERE c.segmento IS NOT NULL
  AND NOT EXISTS (SELECT 1 FROM u8.segmento_vetado sv WHERE sv.segmento = c.segmento);
```
- **Dónde lo usé (parte, script o pregunta):** Parte D, incidente INC-808
- **Propósito (para qué lo necesitaba):** Reescribir la vista de campaña evitando el problema de NOT IN con NULL sin modificar los datos de la tabla
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Selecciona id_cliente y nombre de u8.cliente filtrando primero los que tienen segmento no nulo (IS NOT NULL) y descartando mediante NOT EXISTS los que coinciden con algún segmento de u8.segmento_vetado
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** docs/bitacora/lab8/evidencia/incidentes/20261203T124323Z_INC-808_verificar.txt
