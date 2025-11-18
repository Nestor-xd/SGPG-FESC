# 4. Análisis de Cobertura  
## SGPG-FESC

---

## 4.1 Cobertura Requisitos → Casos de Uso

- Todos los requisitos RF1–RF15 se mapean al menos a un caso de uso.
- No existen requisitos sin representación (“huérfanos”).
- Cada caso de uso depende de uno o varios requisitos funcionales.

---

## 4.2 Cobertura Casos de Uso → Diagramas

- CU01, CU07 y CU09 tienen:  
  - Especificación detallada  
  - Diagrama de secuencia  
  - Transición de estado correspondiente  
- Casos de uso secundarios (CU03, CU04, CU11, CU13) también aparecen en el diagrama de estados.

---

## 4.3 Cobertura de Estados

- Cada transición del diagrama de estados corresponde a uno o más casos de uso.  
- No existen “saltos vacíos”: cada cambio de estado está respaldado por un CU.

---

## 4.4 Conclusión

El SGPG-FESC está completamente cubierto por el modelado UML:  
- Requisitos → Casos de Uso  
- Casos de Uso → Secuencias  
- Secuencias → Estados  

**No existen vacíos funcionales ni diagramas inconexos.**
