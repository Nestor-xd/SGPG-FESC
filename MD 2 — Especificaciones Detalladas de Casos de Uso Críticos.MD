# 2. Especificaciones de Casos de Uso Críticos  
## Sistema SGPG-FESC

Se documentan los tres casos de uso más críticos:  
- CU01 Proponer Proyecto  
- CU07 Solicitar Sustentación  
- CU09 Sustentar Proyecto  

---

## 2.1 CU01 – Proponer Proyecto

**Actor principal:** Estudiante  
**Precondiciones:**  
- El estudiante está registrado y tiene acceso al sistema.

**Postcondiciones:**  
- Propuesta registrada en estado “Propuesta Enviada”.

### Flujo principal:
1. El estudiante ingresa al sistema.  
2. Selecciona “Registrar nueva propuesta”.  
3. Diligencia la información requerida.  
4. Envía la propuesta.  
5. El sistema valida el formato (CU14).  
6. El sistema verifica requisitos administrativos (CU15).  
7. Si todo es correcto, registra la propuesta.  
8. El sistema notifica a la coordinación.

### Flujos alternativos:
**A1 – Formato inválido:**  
- El sistema muestra errores; el estudiante corrige.

**A2 – Requisitos incumplidos:**  
- El sistema rechaza la propuesta y muestra el motivo.

---

## 2.2 CU07 – Solicitar Sustentación

**Actores:** Estudiante, Sistema de Plagio, Coordinación.  
**Precondiciones:**  
- Documento final cargado y avance completado.

**Postcondiciones:**  
- Estado cambia a “Aprobado para Sustentación”.

### Flujo principal:
1. El estudiante abre su proyecto.  
2. Selecciona “Solicitar sustentación”.  
3. El sistema verifica documento final y avance.  
4. Envía el documento al Sistema de Plagio (CU16).  
5. Recibe porcentaje de similitud.  
6. Si es válido, registra la solicitud.  
7. El sistema cambia el estado.  
8. El sistema notifica a la coordinación.

### Flujos alternativos:
**A1 – Sin documento final:**  
- El sistema impide avanzar.

**A2 – Plagio elevado:**  
- El sistema rechaza la solicitud.

---

## 2.3 CU09 – Sustentar Proyecto

**Actores:** Estudiante, Jurados, Tutor, Coordinación.  
**Precondiciones:**  
- Proyecto “Programado para Sustentación”.

**Postcondiciones:**  
- Resultado: Aprobado, Aplazado o Reprobado.

### Flujo principal:
1. El estudiante ingresa a la sala.  
2. Coordinación abre sesión.  
3. El tutor presenta el proyecto.  
4. Exposición del estudiante.  
5. Ronda de preguntas.  
6. Cierre por parte del tutor.  
7. Jurados registran calificaciones individuales.  
8. El sistema calcula la nota final.  
9. Se determina el veredicto.  
10. El sistema registra resultado y genera acta.  
11. El sistema notifica a los actores.

### Flujos alternativos:
**A1 – Jurado ausente:** Reprogramar sustentación.  
**A2 – Fallo técnico:** Reprogramar por incidente.  
**A3 – Resultado Aplazado:** Pasa a “Aplazado (Correcciones)”.  
**A4 – Reprobado:** El sistema registra estado “Reprobado”.

