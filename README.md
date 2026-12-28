<div align="center">

# 🩺 VitaLedger — Historial Clínico de Escritorio

**Expedientes médicos rápidos, trazables y sin depender de la nube.**

[![Java](https://img.shields.io/badge/Java-Desktop-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](#stack-técnico)
[![NetBeans](https://img.shields.io/badge/IDE-NetBeans-1B6AC6?style=flat-square&logo=apache-netbeans-ide&logoColor=white)](#stack-técnico)
[![SQLite](https://img.shields.io/badge/BD-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#arquitectura-de-datos)
[![Estado](https://img.shields.io/badge/Estado-Proyecto%20Académico-2ea44f?style=flat-square)](#)

</div>

> *"Un buen historial clínico no es solo papel digital: es memoria verificable cuando cada minuto cuenta."*

---

## ¿Qué resuelve?

En consultorios y centros ambulatorios locales —como los de **Maracaibo**—, los cortes eléctricos o la conexión intermitente suelen romper sistemas web. **VitaLedger** prioriza la continuidad operativa en local con un archivo SQLite portable, búsquedas instantáneas y auditoría básica de cambios.

## Módulos principales

- **Ficha del paciente:** datos demográficos, alergias críticas, grupo sanguíneo y contactos de emergencia visibles al abrir.
- **Línea de consultas:** motivo, anamnesis, signos vitales, diagnóstico CIE y evolución cronológica.
- **Búsqueda relacional:** filtrado por cédula, nombre o rango de fechas sin latencia de red.
- **Respaldo en un clic:** exportación de copias de seguridad locales antes de cerrar turno.
- **Control de acceso:** roles diferenciados para recepción y personal médico.

## Stack técnico

| Capa | Tecnología | Motivo de elección |
| :--- | :--- | :--- |
| Interfaz y lógica | **Java (NetBeans)** | Despliegue simple en equipos de escritorio existentes. |
| Persistencia | **SQLite** | Base embebida, cero servidor externo, respaldo directo. |
| Reportes | **Exportación local** | Impresión y archivo de resúmenes por paciente. |

## Estructura del repositorio

```text
vitaledger-clinico/
├── src/
│   ├── ui/          # Ventanas, formularios y tablas clínicas
│   ├── domain/      # Modelos: Paciente, Consulta, Receta
│   ├── dao/         # Consultas SQLite parametrizadas
│   └── security/    # Hash de claves y control de sesión
├── database/        # Scripts DDL e índices iniciales
└── docs/            # Diagramas ER y flujos de atención
