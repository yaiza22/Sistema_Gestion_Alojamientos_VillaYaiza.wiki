#  Gestión de Riesgos — Sistema de Gestión de Alojamientos Villa Yaiza

> Matriz de riesgos identificados para el desarrollo del sistema, elaborada con base en el contexto técnico, operativo y académico del proyecto.

---

## 📐 Criterios de evaluación

### Probabilidad

| Nivel | Valor | Descripción |
|-------|-------|-------------|
| Baja | 1 | Poco probable que ocurra durante el proyecto |
| Media | 2 | Puede ocurrir en algún momento del desarrollo |
| Alta | 3 | Es probable que ocurra si no se toma acción |

### Impacto

| Nivel | Valor | Descripción |
|-------|-------|-------------|
| Bajo | 1 | Retraso menor o problema fácilmente recuperable |
| Medio | 2 | Afecta una funcionalidad o entrega parcialmente |
| Alto | 3 | Compromete una entrega, módulo completo o el despliegue |

### Nivel de riesgo (Probabilidad × Impacto)

| Puntaje | Clasificación |
|---------|--------------|
| 1 – 2 | 🟢 Bajo |
| 3 – 4 | 🟡 Medio |
| 6 – 9 | 🔴 Alto |

---

## Matriz de riesgos

### Riesgos técnicos

| ID | Riesgo | Probabilidad | Impacto | Nivel | Plan de mitigación | Responsable |
|----|--------|:---:|:---:|:---:|---|---|
| RT-01 | **Incompatibilidad entre versiones** de Django, DRF o WeasyPrint con la versión de Python del entorno de desarrollo | Alta (3) | Medio (2) | 🔴 6 | Fijar versiones exactas en `requirements.txt` y documentar la versión de Python requerida.  | Backend |
| RT-02 | **Conflictos de reservas** (doble booking) por falta de validación de rangos de fechas en la API | Media (2) | Alto (3) | 🔴 6 | Implementar validación de solapamiento de fechas en el serializer de `Reserva` antes de exponer el endpoint. Aprovechar las consultas nativas de rango de PostgreSQL. | Backend |
| RT-03 | **Pérdida de datos** en SQLite durante el desarrollo por corrupción del archivo o conflictos de Git | Media (2) | Alto (3) | 🔴 6 | No versionar `db.sqlite3` (ya en `.gitignore`). Cada desarrollador mantiene su BD local. Migrar a PostgreSQL/Neon antes de las pruebas integradas. | Backend |
| RT-04 | **Fallo en la generación de PDF** con WeasyPrint por dependencias del sistema operativo (GTK en Windows) | Alta (3) | Medio (2) | 🔴 6 | Documentar instalación de dependencias del sistema para WeasyPrint. Considerar usar un entorno Linux (WSL o Docker) si los problemas persisten. | Backend |
| RT-05 | **El modo offline de la PWA** no sincroniza correctamente las reservas al recuperar conexión | Media (2) | Alto (3) | 🔴 6 | Implementar y probar Background Sync con Workbox en escenarios reales de pérdida de conexión. Priorizar pruebas en campo (en la finca). | Frontend |
| RT-06 | **Incompatibilidad CORS** entre el backend en Render y el frontend en Vercel en producción | Media (2) | Medio (2) | 🟡 4 | Configurar `django-cors-headers` correctamente antes del despliegue, incluyendo los dominios de Vercel en `CORS_ALLOWED_ORIGINS`. | Backend |
| RT-07 | **Límites del plan gratuito** de Render, Vercel o Neon generan caídas o pérdida de datos en producción | Media (2) | Alto (3) | 🔴 6 | Monitorear el uso de cada servicio. Neon mantiene datos sin inactividad; Render puede pausar instancias gratuitas — documentar comportamiento esperado al stakeholder. | Equipo |
| RT-08 | **Imágenes del inventario** ocupan espacio excesivo en el servidor de Render por falta de límite de tamaño | Baja (1) | Medio (2) | 🟢 2 | Implementar validación de tamaño y formato en el modelo (`ImageField`) antes de aceptar subidas. | Backend |

---

### Riesgos de gestión y equipo

| ID | Riesgo | Probabilidad | Impacto | Nivel | Plan de mitigación | Responsable |
|----|--------|:---:|:---:|:---:|---|---|
| RG-01 | **Carga académica simultánea** del equipo genera retrasos en entregas | Alta (3) | Medio (2) | 🔴 6 | Definir un cronograma con hitos claros y revisiones semanales. Priorizar funcionalidades del MVP sobre características secundarias. | Equipo |
| RG-02 | **Integración tardía** entre backend y frontend genera errores difíciles de depurar cerca de la entrega | Alta (3) | Alto (3) | 🔴 9 | Realizar integraciones parciales y tempranas desde que el primer endpoint REST esté disponible. No esperar a que todo el backend esté completo. | Equipo |
| RG-03 | **Cambios en los modelos** durante el desarrollo generan migraciones conflictivas entre los miembros del equipo | Alta (3) | Medio (2) | 🔴 6 | Comunicar cualquier cambio en `models.py` al equipo antes de hacer commit. Acordar una rama de desarrollo (`dev`) separada de `main`. | Backend |
| RG-04 | **Falta de validación con el stakeholder** (Ana Lucía) genera un producto que no se ajusta a las necesidades reales | Media (2) | Alto (3) | 🔴 6 | Programar sesiones de validación periódicas con Ana Lucía, especialmente al completar el módulo de reservas y el flujo de contratos. | Equipo |
| RG-05 | **Rotación o baja participación** de algún miembro del equipo en etapas críticas | Baja (1) | Alto (3) | 🟡 3 | Documentar el código y mantener el README actualizado para que cualquier miembro pueda retomar el trabajo. | Equipo |

---

### Riesgos operativos / del entorno

| ID | Riesgo | Probabilidad | Impacto | Nivel | Plan de mitigación | Responsable |
|----|--------|:---:|:---:|:---:|---|---|
| RO-01 | **Problemas de señal en la finca** impiden el uso del sistema durante eventos si el modo offline falla | Alta (3) | Alto (3) | 🔴 9 | El soporte offline es un requisito crítico. Probar la PWA en condiciones reales de baja conectividad antes de la entrega final. | Frontend |
| RO-02 | **El stakeholder no adopta el sistema** por dificultad de uso o falta de familiaridad con herramientas digitales | Media (2) | Alto (3) | 🔴 6 | Diseñar la interfaz con flujos simples y en español. Incluir una sesión de demostración y entrenamiento básico con Ana Lucía antes del cierre del proyecto. | Frontend |
| RO-03 | **Datos de prueba irreales** durante el desarrollo generan un sistema que no refleja la operación del negocio | Media (2) | Medio (2) | 🟡 4 | Usar datos de ejemplo basados en reservas reales de Villa Yaiza (con permiso del stakeholder) para poblar la BD de pruebas. | Equipo |

---

## 📊 Resumen de exposición

| Nivel | Cantidad | IDs |
|-------|:--------:|-----|
| 🔴 Alto | 11 | RT-01, RT-02, RT-03, RT-04, RT-05, RT-07, RG-01, RG-02, RG-03, RG-04, RO-01, RO-02 |
| 🟡 Medio | 3 | RT-06, RG-05, RO-03 |
| 🟢 Bajo | 1 | RT-08 |

> Los riesgos de mayor prioridad son **RG-02** (integración tardía backend-frontend) y **RO-01** (fallo del modo offline en la finca), por su combinación de alta probabilidad e impacto alto sobre el producto final.

---

*Documento vivo — se actualizará conforme avance el proyecto.*  
*Última revisión: 2026-04*
