# Análisis de requisitos

## Proyecto Noroeste Diseño S.L.

## 1. Requisitos funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RF01 | **Almacenamiento compartido centralizado:** Disponer de una ubicación centralizada en red accesible desde los equipos habituales de los trabajadores para centralizar planos, diseños y archivos de gran tamaño, evitando la dispersión de versiones en distintos equipos. | Must |
| RF02 | **Gestión de usuarios y control de acceso:** Asignar una cuenta de usuario individual a cada uno de los 20 trabajadores, permitir la revocación inmediata del acceso ante bajas laborales y restringir el acceso a las carpetas de facturación y nóminas exclusivamente a Administración y Dirección. | Must |
| RF03 | **Copias de seguridad automatizadas:** Ejecutar copias de seguridad automáticas diarias de la información corporativa que permitan restaurar documentos correspondientes a los últimos 30 días. | Must |
| RF04 | **Acceso remoto cifrado:** Permitir que los 6 trabajadores en teletrabajo accedan de forma simultánea y mediante comunicaciones cifradas a los recursos de red que tengan autorizados desde sus domicilios. | Must |
| RF05 | **Monitorización y alertas de fallos:** Enviar avisos automáticos ante fallos críticos en los servidores o en las copias de seguridad y ofrecer un panel para consultar el estado general de los servicios. | Should |
| RF06 | **Documentación y formación básica:** Entregar documentación técnica/operativa sobre el funcionamiento de la infraestructura y realizar una sesión de formación básica para el personal de la empresa. | Should |
| RF07 | **Crecimiento modular de capacidad y puestos:** Permitir la ampliación futura de capacidad de almacenamiento y la incorporación de nuevos empleados sin tener que sustituir toda la infraestructura troncal. | Could |

## 2. Requisitos no funcionales

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RNF01 | **Capacidad útil inicial:** El sistema de almacenamiento compartido debe ofrecer inicialmente al menos 4 TB de capacidad útil para alojar los documentos de la empresa (partiendo de unos 2 TB actuales y margen de crecimiento). | Must |
| RNF02 | **Recuperación ante fallos (RTO):** Ante una caída o fallo del sistema de almacenamiento, el acceso a los datos debe recuperarse en un tiempo máximo de 2 horas. | Must |
| RNF03 | **Seguridad en las comunicaciones:** Todo acceso remoto desde el exterior y la gestión/administración remota de los sistemas deben realizarse a través de canales cifrados. | Must |
| RNF04 | **Rendimiento y disponibilidad en jornada laboral:** La red local (Ethernet Gigabit) y el acceso de los usuarios (incluyendo 6 conexiones remotas concurrentes y transferencia de archivos pesados como planos y diseños) deben operar con fluidez de lunes a viernes entre las 8:00 y las 17:00, minimizando interrupciones. | Should |
| RNF05 | **Mantenibilidad sin departamento IT interno:** La solución debe ser sencilla de operar y mantener en el día a día sin contar con un departamento de informática propio en la plantilla, apoyándose en alertas y documentación clara. | Should |

## 3. Justificación de prioridades

- **Requisito:** RF03 (Copias de seguridad automatizadas)
- **Justificación:** La propia dirección señala que lo más crítico para el negocio es no perder información de los clientes, por lo que contar con respaldos diarios automatizados y un historial de 30 días es indispensable antes de tocar o consolidar los datos.

- **Requisito:** RF04 (Acceso remoto cifrado)
- **Justificación:** Actualmente los empleados que teletrabajan recurren a dispositivos externos o envíos por correo electrónico, lo que supone riesgos de seguridad y desincronización; habilitar un acceso remoto simultáneo y cifrado resuelve una necesidad operativa real y protege los datos.

- **Requisito:** RF05 (Monitorización y alertas de fallos)
- **Justificación:** Al no existir un departamento informático interno, detectar a tiempo fallos en servidores o copias de seguridad es muy importante para reaccionar rápido, aunque resulta secundario frente a tener operativas las bases de almacenamiento, permisos, respaldos y acceso remoto.

## 4. Restricciones del proyecto

| ID | Restricción | Implicaciones |
| --- | --- | --- |
| R01 | **Presupuesto máximo de 8.000 euros:** El coste total de la modernización no puede superar los 8.000 €. | Condiciona el alcance de hardware, licencias o servicios contratados; obliga a priorizar lo imprescindible (*Must*) y a aprovechar recursos ya disponibles. |
| R02 | **Plazo máximo de seis semanas:** El proyecto debe completarse dentro de una ventana de 6 semanas. | Limita la complejidad de las implantaciones y obliga a planificar tareas en paralelo, pruebas y entregas de forma ajustada. |
| R03 | **Reutilización de equipos y no renovación de PCs ni desarrollo a medida:** Deben aprovecharse los equipos actuales viables (20 PCs con Windows 11, servidor de 5 años, NAS de 4 TB, red Gigabit, fibra de 600 Mbps); no se renuevan los ordenadores de los usuarios ni se desarrollan aplicaciones propias. | Impide comprar 20 puestos nuevos o software a medida; exige evaluar el estado del servidor de 5 años y del NAS actual para ver qué se reutiliza, amplía o sustituye dentro del presupuesto. |
| R04 | **Conservación de datos y mínima interrupción en horario laboral (L-V, 8:00–17:00):** Debe preservarse toda la información actual (~2 TB) y acordar previamente con dirección cualquier parada de servicio. | Requiere migraciones cuidadosas, respaldos previos y programar cortes o mantenimientos sensibles fuera de las horas de mayor actividad o con autorización previa. |
| R05 | **Dedicación no exclusiva del equipo técnico:** El responsable de proyecto, el técnico de sistemas y el técnico de redes y seguridad atienden a otros clientes. | La disponibilidad real de cada perfil dependerá de la planificación y puede limitar avances simultáneos si coinciden picos de carga en otras cuentas. |

## 5. Criterios de aceptación

| Requisito | Criterio de aceptación |
| --- | --- |
| RF02 | Crear cuentas de prueba para un usuario de Administración, uno de Dirección, uno del Departamento Técnico y uno comercial; comprobar que solo Administración y Dirección pueden leer/modificar carpetas de facturación y nóminas, que el acceso a sus recursos autorizados funciona y que al desactivar/dar de baja una cuenta se bloquea de inmediato su acceso. |
| RF03 | Verificar que la tarea programada de copia de seguridad se ejecuta automáticamente a diario y realizar una prueba de restauración de un archivo modificado o eliminado dentro del margen de los últimos 30 días, confirmando su integridad. |
| RNF02 | Simular o reproducir un fallo en el sistema de almacenamiento principal/activo durante las pruebas y medir el tiempo hasta que los usuarios autorizados recuperan el acceso a sus datos, verificando que el tiempo total no supera las 2 horas. |

## 6. Información pendiente de confirmar

1. **Estado real y compatibilidad del servidor actual (5 años de antigüedad) y del NAS de 4 TB:** ¿Qué características/estado tienen ambos equipos, cuál es su capacidad útil real disponible y si resulta viable reutilizarlos o conviene destinar parte del presupuesto a reforzar o sustituir alguno?
2. **Distribución exacta y volumen de los ~2 TB actuales y ritmo de crecimiento:** ¿Cómo se reparten hoy esos ~2 TB entre planos/diseños pesados, documentación general y archivos de facturación/nóminas, y qué crecimiento anual de datos se estima?
3. **Condiciones de red y teletrabajo (IP pública/CGNAT, ancho de banda de subida y necesidades de los 6 puestos remotos):** ¿La fibra de 600 Mbps dispone de IP pública (estática o dinámica) y qué velocidad de subida tiene, qué tipos/tamaños de archivos abren en remoto los 6 trabajadores simultáneos y si se aceptan cortes puntuales en algún tramo horario concreto (por ejemplo, a primera o última hora)?
```[cite: 1, 2, 3, 4, 5, 6, 7]

### Pasos rápidos para subirlo a tu repositorio
1. Abre tu carpeta local de `proyecto-noroeste` y guarda el contenido anterior en `requisitos.md` (sin modificar `README.md`)[cite: 1, 3].
2. Ejecuta en terminal:
   ```bash
   git status
   git add requisitos.md
   git commit -m "Añadir catálogo de requisitos de Noroeste Diseño S.L."
   git push
   ```[cite: 3]

¿Quieres que revisemos o ajustemos algún matiz de `README.md` o algún requisito concreto antes de hacer el *commit*?