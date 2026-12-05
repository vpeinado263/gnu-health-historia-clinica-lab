# python-tryton
Prácticas y desarrollo de módulos Tryton con Python.

> Sitio publicado: [historia-clinica-gnu-health.vercel.app](https://historia-clinica-gnu-health.vercel.app) · [Código del sitio](sitio/index.html) · [Informe completo en PDF](docs/historia-clinica-gnu-health.pdf)

![Diagrama de flujo: antes cada dato estaba en otra pantalla; ahora se busca al paciente, tres piezas nuevas arman una ficha única con alerta de alergia y pestañas, y el resultado es menos clics y menos pantallas.](sitio/img/diagrama-flujo.png)

## Documentación

- [Instalación y configuración del laboratorio](docs/instalacion.md): decisiones, entorno, red y verificación de GNU Health.
- [Informe completo en PDF](docs/historia-clinica-gnu-health.pdf): memoria del proyecto, análisis SQL y módulos desarrollados.

## Python, PostgreSQL y GNU Health

Repositorio de prácticas del curso Desarrollo de Software Aplicado a Sistemas de Gestión Hospitalaria y Tecnologías Biomédicas. Reúne ejercicios de programación con Python y Tryton, consultas SQL e investigación de la estructura de un sistema de información hospitalaria real.

Prácticas 1 y 2 — PostgreSQL con una base simulada

Se trabajó con PostgreSQL 16 en Docker y DBeaver, utilizando la base ficticia hospital_practice.

Actividad 1 — Primeras consultas: consultas SELECT, selección de columnas, filtros, ordenamiento y limitación de resultados.

Actividad 2 — Indicadores hospitalarios: consultas con relaciones entre tablas (JOIN), funciones de agregación (COUNT), agrupamientos (GROUP BY) y filtros de grupos (HAVING) para obtener indicadores.

Ambas actividades incluyen archivos SQL y sus respectivos informes PDF en evidencia_entrega.

Prácticas 3 y 4 — Exploración y aplicación en GNU Health

Se utiliza una máquina virtual con GNU Health y PostgreSQL para estudiar el esquema real de la base de datos y las relaciones entre sus entidades.

Actividad 3 — Exploración del esquema real: identificación del entorno, inspección de tablas y columnas, análisis de claves primarias y foráneas y exploración de relaciones entre pacientes, citas, profesionales y evaluaciones. Incluye consultas de solo lectura, evidencias e informe PDF.

Actividad 4 — Trabajo final GNU Health: espacio destinado a integrar los conocimientos de SQL y aplicarlos a un caso concreto sobre la base real de GNU Health, documentando las consultas, su propósito y sus resultados.

Prácticas de Python y Tryton

Las carpetas dia-1, dia-2 y dia-3 reúnen ejercicios progresivos de Python, clases y métodos, y la construcción de un módulo de práctica para Tryton, incluyendo modelos, vistas XML y configuración del módulo.

Objetivo general: desarrollar habilidades de programación, consultas SQL y análisis de estructuras de datos aplicadas a sistemas de gestión hospitalaria, avanzando desde una base simulada hacia el entorno real de GNU Health.

## Historia Clínica orientada a problemas sobre GNU Health

Proyecto del Nivel 2 - Equipo 3 - Hospital Universitario. Extiende GNU Health con una historia clínica única, sin modificar el código oficial.

### El problema y la solución

En GNU Health la información clínica de un paciente está repartida en muchos módulos: consultas, diagnósticos, recetas, estudios, vacunas. Para entender un caso, el profesional recorre varias pantallas.

Se desarrolló, sin tocar el código oficial, una Historia Clínica orientada a problemas: se busca al paciente por DNI o número de historia clínica y se ve todo en una sola ficha, con los problemas relevantes marcados y una alerta de alergia crítica. Está instalada en el servidor de la institución, con pacientes de prueba.

El resultado esperado es menos pantallas y menos clics, la información clave en un solo lugar, el problema clínico como eje de la historia y la alergia siempre visible.

### Módulos

| Módulo | Ruta | Función |
| --- | --- | --- |
| `z_health_patient_id` | `module/z_health_patient_id` | Agrega la pestaña Identificación en la ficha del paciente. |
| `z_health_hcop` | `module/z_health_hcop` | Agrega la casilla HCOP a las condiciones del paciente para marcar los problemas clínicos relevantes. |
| `z_health_historia_clinica` | `module/z_health_historia_clinica` | Buscador, lista de resultados y ficha única de solo lectura con alerta de alergia, identidad y pestañas de antecedentes, consultas, recetas, laboratorio, imágenes y vacunación. |

### Instalación de los módulos

El orden de instalación respeta las dependencias entre módulos:

1. `z_health_patient_id` — pestaña Identificación (sin dependencias).
2. `z_health_hcop` — campo HCOP en condiciones (sin dependencias).
3. `z_health_historia_clinica` — buscador y ficha única; **depende de los dos anteriores** para mostrar la pestaña Identificación y el campo HCOP.

Pasos:
1. Copiar las tres carpetas `module/z_health_*` a `local/modules` del servidor GNU Health.
2. Enlazarlas dentro de `trytond/modules`.
3. Actualizar cada módulo en orden con: `trytond-admin -c <archivo de configuración> -d <base> --update=<módulo>`.
4. Reiniciar el servidor.

Probado en GNU Health 5.0 (Tryton 7.0.33, PostgreSQL 15). No se debe modificar el código oficial.

### Límites

- No es una demostración en vivo: las pantallas son capturas de una imagen de laboratorio de GNU Health 5.0 (Tryton 7.0.33, PostgreSQL 15).
- Todos los pacientes y datos son ficticios.
- Los módulos se agregan sin modificar el código oficial y se pueden quitar.
- Proyecto de investigación y aprendizaje, no validado para uso clínico.

## Sitio web estático

El sitio presenta el proyecto, los módulos, las capturas y el trabajo futuro. Está construido con HTML y CSS propios: no usa JavaScript, CDN, fuentes externas ni dependencias de terceros.

La carpeta `sitio/` contiene el sitio ya generado y listo para publicar:

```text
sitio/
├── index.html
├── estilos.css
├── favicon.svg
├── favicon.png
├── apple-touch-icon.png
├── vercel.json
├── img/
│   ├── diagrama-flujo.png
│   ├── mapa-mental.png
│   └── capturas/
└── pdf/
    └── historia-clinica-gnu-health.pdf
```

Para abrirlo localmente alcanza con abrir `sitio/index.html` en el navegador. También se puede publicar la carpeta `sitio/` en cualquier servidor estático.

### Despliegue en Vercel

El sitio está publicado en **<https://historia-clinica-gnu-health.vercel.app>**.

Configuración del proyecto en Vercel:

- **Root Directory:** `sitio`
- **Framework Preset:** Other
- **Build Command:** sin build (`null` en `sitio/vercel.json`)
- **Output Directory:** `.`
- **Production Branch:** `main`

El archivo `sitio/vercel.json` mantiene la configuración estática. El proyecto está conectado al repositorio de GitHub, por lo que cada push a `main` genera una nueva publicación.

Para volver a publicar, alcanza con hacer push a `main` o usar **Redeploy** desde el dashboard de Vercel. La CLI no es necesaria para compilar ni para servir el sitio.

### Estructura del sitio

- **Resumen:** problema, mejora y beneficio del proyecto.
- **Diagramas:** diagrama de flujo y mapa mental de preguntas frecuentes.
- **Módulos:** los tres módulos propios con su ruta en el repositorio (`module/z_health_*`).
- **Capturas:** recorrido visual por la búsqueda, la ficha, los antecedentes, las consultas, las recetas, el laboratorio, las imágenes y la vacunación.
- **Trabajo futuro:** maqueta de la barra reducida y mejoras propuestas.
- **Instalación y límites:** pasos de instalación y alcance del proyecto.

### Licencia y datos

Los módulos extienden GNU Health, que se distribuye bajo GPL-3. El archivo `LICENSE` se agrega aparte en el repositorio. Todos los pacientes y datos que se muestran son ficticios.
