# Limpieza de Datos en Excel — Reporte de Ventas

Caso práctico de limpieza y normalización de datos en Microsoft Excel. El proyecto simula un escenario típico de freelance: un cliente entrega un archivo de ventas desordenado, con múltiples problemas de calidad, y se debe entregar una versión limpia, validada y lista para análisis.

---

## 🎯 Sobre el caso

**Escenario:** Una empresa entrega un Excel con 58 registros de ventas que arrastra problemas de calidad: encabezados mal ubicados, duplicados, fechas en formatos mixtos, nombres inconsistentes, emails con errores de integridad y precios mezclados entre texto y número.

**Resultado:** Un archivo final con **50 registros únicos**, totalmente normalizados, con formato profesional para pesos chilenos y porcentajes, y documentación completa del proceso para que el cliente pueda auditar cada cambio.

---

## 📊 Antes vs Después

| Métrica | Antes (archivo original) | Después (archivo limpio) |
|---|---|---|
| Filas totales | 58 (incluye basura) | 50 (datos válidos) |
| Encabezados ubicados en | Fila 4 | Fila 1 |
| Filas vacías intermedias | 3 | 0 |
| Registros duplicados | 5 | 0 |
| Formatos de fecha | 4 formatos mezclados | 1 formato uniforme |
| Campos cliente inconsistentes | ~15 casos | 0 |
| Emails con errores | ~12 casos | 0 |
| Formatos de precio | Texto y número mezclados | Número (CLP) |
| Notas/basura fuera de tabla | 2 filas | 0 |

---

## 🛠️ Técnicas aplicadas

El proyecto utiliza herramientas y funciones nativas de Excel, sin macros ni complementos externos. Esto asegura compatibilidad y mantenibilidad:

| Problema | Solución | Técnica / Función |
|---|---|---|
| Encabezados en fila 4 | Eliminación de filas decorativas | Manipulación de filas |
| Basura al final | Eliminación de notas sueltas | Manipulación de filas |
| 5 duplicados exactos | Conservar único | `Datos → Quitar duplicados` |
| Filas vacías intermedias | Eliminar en lote | `Ir a especial → Celdas en blanco` |
| 4 formatos de fecha mezclados | Detección automática y normalización | `FECHA + COINCIDIR + HALLAR + SI` |
| Nombres inconsistentes | Normalización tipográfica | `ESPACIOS + NOMPROPIO` |
| Emails con errores | Normalización a minúsculas y sin espacios | `MINUSC + SUSTITUIR + ESPACIOS` |
| Precios mixtos | Limpieza de prefijos y conversión a número | `SUSTITUIR + VALOR + SI + ESNUMERO` |
| Descuento ilegible | Formato visual sin perder el valor real | Formato de celda: % |
| Precios en CLP | Formato moneda chilena | Formato personalizado: `"$"#.##0` |

---

## 📂 Estructura del archivo entregable

El archivo `ventas_limpio.xlsx` contiene **3 hojas**:

1. **`01_Datos_Originales`** — Copia exacta del archivo recibido. No se modifica. Sirve como referencia y auditoría.
2. **`02_Datos_Limpios`** — Versión final lista para análisis: 50 registros, 10 columnas, todos los campos normalizados.
3. **`03_Resumen_Proceso`** — Documentación completa del proceso: resumen ejecutivo, tabla antes/después, listado de problemas y soluciones.

---

## 💡 Decisiones del analista

Durante la limpieza se tomaron decisiones de criterio que es importante documentar:

- **Fechas ambiguas (ej. `09/03/2025`):** se asumió formato chileno `dd/mm/yyyy` cuando ambos números eran ≤ 12, dado el contexto local del cliente. Para fechas con un componente > 12 (ej. `04/19/2025`), se asumió formato USA y se invirtieron.
- **Encabezados normalizados a `snake_case` en minúsculas:** alineado con el estándar usado en bases de datos relacionales para facilitar futuros análisis o cargas a SQL.
- **Precios mantenidos como número entero (sin decimales):** porque los pesos chilenos no usan decimales en la práctica. El formato visual `$#.##0` se aplica solo para la visualización; el valor interno sigue siendo un número operable.
- **Columnas auxiliares eliminadas en el entregable final:** las fórmulas intermedias se convirtieron a valores fijos antes de eliminar las columnas originales, asegurando que el archivo final sea independiente y portable.

---

## ⚙️ Por qué este enfoque es escalable

Aunque este caso son 50 filas, las mismas fórmulas y técnicas se aplican exactamente igual a archivos de **5.000 o 50.000 filas**. La metodología:

- Detección automática del formato de fecha → permite procesar miles de fechas con una sola fórmula
- Funciones nativas Excel → no requieren macros ni programación; el cliente puede mantenerlo
- Documentación del proceso → cualquier persona puede entender qué se hizo, sin depender del analista original

---

## 👤 Autor

**Sebastián Alarcón** — Analista de Datos & SQL
[LinkedIn](https://www.linkedin.com/in/siaiproyectos) · [GitHub](https://github.com/siaiproyectos)
