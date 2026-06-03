# ♾️ DevSecOps Mastery Path

<p align="center">
  <img src="https://img.shields.io/badge/Culture-DevSecOps-orange?style=for-the-badge&logo=infinity" alt="DevSecOps">
  <img src="https://img.shields.io/badge/Verified--Badges-6%2B%20Credly-blue?style=for-the-badge&logo=credly" alt="Credly Badges">
  <img src="https://img.shields.io/badge/Security-Shift--Left-green?style=for-the-badge" alt="Shift Left">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Block_1-Linux_%26_Infra_Sec-007acc?style=flat-square&logo=linux" alt="Block 1: Linux & Infra">
  <img src="https://img.shields.io/badge/Block_2-AppSec_%26_APIs-31711F?style=flat-square&logo=owasp" alt="Block 2: AppSec & APIs">
  <img src="https://img.shields.io/badge/Block_3-Threat_Mgmt_%26_Compliance-D14624?style=flat-square&logo=ibm" alt="Block 3: Threat Management & Compliance">
</p>

> **Ruta de Formación Técnica y Aplicación Práctica:** Un ecosistema diseñado para integrar la seguridad de manera nativa en el ciclo de vida del desarrollo de software (SDLC), consolidando la transición desde la ciberseguridad tradicional hacia una cultura DevSecOps sólida e incremental.

El objetivo principal de este proyecto es construir un **Perfil DevSecOps Fortalecido**, validado mediante la resolución de laboratorios prácticos de explotación/mitigación, despliegues de desarrollo seguro y el respaldo de **más de 6 insignias digitales verificadas** de las plataformas líderes en la industria.

---

## Resultados Esperados

Trayecto diseñado para consolidar una evolución técnica medible al finalizar los 3 meses, alcanzando dos hitos clave:

### 1. Reforzamiento de Aprendizaje de Alto Nivel
El conocimiento teórico no se queda en las plataformas; se transfiere directamente a la práctica en este repositorio a través de proyectos *Open Source*. Al concluir la ruta, el portafolio y los conocimientos se consolidarán con:
* **Estrategia Shift-Left Real:** Capacidad demostrada para identificar, explotar y parchar vulnerabilidades críticas en código y APIs antes de su despliegue.
* **Infraestructura Endurecida:** Laboratorios documentados de *hardening* de contenedores y configuración de entornos bajo arquitecturas de red seguras.
* **Criterio de Arquitectura Defensiva:** Dominio de los fundamentos para diseñar software bajo la mentalidad de *Seguridad por Diseño* y principios *Zero Trust*.

### 2. Validación y Gratificación Curricular 
Cada bloque completado no solo representa horas de laboratorio, sino un respaldo institucional verificado por los líderes de la industria tecnológica:
* **Cisco & RangeForce** avalando la seguridad en sistemas operativos, redes defensivas y orquestación base.
* **PortSwigger & APIsec University** certificando el dominio avanzado en el análisis de vulnerabilidades web (OWASP Top 10) y pruebas de penetración en endpoints.
* **IBM & Fortinet** consolidando el perfil en el manejo de eventos críticos (SIEM), criptografía aplicada y seguridad perimetral.

---

## Arquitectura Estructural del Código

```text
.
├── .github/
│   └── workflows/
│       ├── linting.yml           # Calidad y validación de sintaxis Markdown
│       ├── truffleshog.yml       # Escaneo automatizado en busca de fugas de secretos
│       └── deploy.yml            # Pipeline CI/CD para publicar el portafolio en GitHub Pages
│
├── docs/                         # Base de Conocimiento (Docs as Code)
│   ├── assets/                   # Diagramas de red, topologías y evidencias visuales
│   ├── threat-modeling.md        # Modelado de amenazas bajo el framework STRIDE
│   ├── compliance-map.md         # Mapeo de controles técnicos (ISO 27001 / NIST / OWASP)
│   └── vuln-journal/             # Bitácora técnica y reportes detallados de vulnerabilidades
│       └── README.md             # Índice y estándar de reporte (Condición/Impacto/Remediación)
│
├── labs/                         # Entorno Práctico Modular (Gimnasio Técnico)
│   ├── 01-infra/                 # Redes, Linux Hardening y Docker Componentes
│   │   ├── cisco/                # Prácticas de direccionamiento, rutas y capturas Wireshark
│   │   └── rangeforce/           # Evidencias de laboratorios CLI, Nmap y contenedores
│   │
│   ├── 02-appsec/                # Seguridad en Aplicaciones y APIs (Mapeo OWASP)
│   │   ├── portswigger/          # Explotación controlada del OWASP Top 10 Web con Burp Suite
│   │   └── apisec-university/    # Análisis de fallos de autorización y lógica en endpoints
│   │
│   └── 03-secops/                # Pentesting Avanzado de APIs y Gobernanza
│       ├── jwt-oauth/            # Pruebas de manipulación de tokens y sesiones
│       ├── ibm-governance/       # Notas técnicas sobre gestión de eventos (SIEM) e incidentes
│       └── fortinet-ztna/        # Diseños e implementaciones basadas en Zero Trust
│
├── components/                   # Artefactos de Ingeniería Reutilizables (Código Real)
│   ├── docker-hardened/          # Arquitectura de microservicios aislada y endurecida (Compose)
│   └── pipeline-automation/      # Scripts locales para integración de escáneres estáticos (SAST/SCA)
│
├── .gitignore                    # Exclusión de archivos locales, entornos (.env) y temporales
├── LICENSE                       # Licencia del proyecto (MIT Open Source)
└── README.md                     # Contexto global del proyecto