# 3. Documento de Integración de Diagramas  
## SGPG-FESC

Este documento explica cómo se relacionan entre sí los diagramas dinámicos producidos para el SGPG-FESC.

---

## 3.1 Integración Casos de Uso → Secuencias → Estados

### CU01 Proponer Proyecto
- **Secuencia asociada:** Registro y validación de la propuesta.  
- **Estado impactado:** Borrador → Propuesta Enviada.

### CU07 Solicitar Sustentación
- **Secuencia asociada:** Verificación de avance, envío a plagio, cambio de estado.  
- **Estado impactado:** En Desarrollo → Aprobado para Sustentación.

### CU08 Programar Sustentación
- **Secuencia simple:** Asignación de fecha y notificaciones.  
- **Estado impactado:** Aprobado → Programado para Sustentación.

### CU09 Sustentar Proyecto
- **Secuencias:**  
  - Detallada (flujos normal + alternativos).  
  - Numerada (equivalente a comunicación).  
- **Estado impactado:**  
  - Programado → En Sustentación →  
    - Aprobado  
    - Aplazado (Correcciones)  
    - Reprobado

### CU11 Registrar Correcciones
- **Estado impactado:** Aplazado → En Desarrollo.

### CU13 Archivar Proyecto
- **Estado impactado:** Aprobado → Archivado.

---

## 3.2 Integración Diagrama de Estados

El diagrama de estados:
- Refleja el resultado de los casos de uso CU01, CU07, CU08, CU09, CU11 y CU13.
- Controla el orden secuencial del ciclo de vida del proyecto.
- Usa guardas como:  
  - `[docsCompletos && avance == 100%]`  
  - `[nota >= 3.0]`  
  - `[nota < 3.0 && requiereCorrecciones]`

---

## 3.3 Conclusión de la Integración

Los diagramas se integran coherentemente:
- **Casos de uso** → definen funciones.  
- **Secuencias** → demuestran cómo se ejecuta cada caso.  
- **Secuencia numerada** → simula el diagrama de comunicación.  
- **Estados** → validan el ciclo de vida completo.

Esta integración asegura que el modelo dinámico es consistente.
