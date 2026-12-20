# Financial Research and Decision Intelligence

Diseñado y desarrollado por **Lucas Guinnot Cumplido**

GitHub: [https://github.com/Lucasssgnc](https://github.com/Lucasssgnc) · LinkedIn: [https://www.linkedin.com/in/lucas-guinnot-cumplido-0b4263329/](https://www.linkedin.com/in/lucas-guinnot-cumplido-0b4263329/)

**Idioma:** [English](README.md) · [Español](README.es.md)

## Abrir el caso de estudio

**[Abrir el portfolio publicado en GitHub Pages](https://lucasssgnc.github.io/financial-research-case-study/es/)**

**Diagramas interactivos de Archify**

- [Arquitectura del ecosistema](https://lucasssgnc.github.io/financial-research-case-study/es/diagrams/ecosystem.html)
- [Ciclo de vida de los datos financieros](https://lucasssgnc.github.io/financial-research-case-study/es/diagrams/data-flow.html)
- [Evaluación de decisiones y controles de riesgo](https://lucasssgnc.github.io/financial-research-case-study/es/diagrams/decision-controls.html)
- [Estado de integración de Trading Agent e Investment Hub](https://lucasssgnc.github.io/financial-research-case-study/es/diagrams/integration-status.html)

Este caso de estudio, orientado a selección y utilizable en local, presenta dos sistemas complementarios: Trading Agent, un motor determinista de investigación y simulación financiera, e Investment Hub, una aplicación autenticada de inteligencia de inversión. Son dos módulos técnicos, **no una única plataforma integrada en operación**.

## Abrir en local

Abre `es/index.html` en un navegador moderno. La página usa CSS y JavaScript locales. Cada diagrama Archify también cuenta con una vista HTML independiente y una vista previa SVG traducida en `es/diagrams/`. La exportación PNG se puede generar desde los controles del visor interactivo en español. No se necesita conexión a API privadas. El selector mantiene el idioma elegido mediante las rutas de cada página, sin depender del almacenamiento del navegador.

## Límites técnicos

- La ruta M1 documentada de Trading Agent utiliza un fixture sintético, ejecución simulada y un adaptador determinista que declara que no usa IA. La adquisición de proveedores y las capacidades de calidad de datos son independientes de esa reproducción.
- Investment Hub incluye límites de acceso autenticado y de inteligencia estructurada. La ruta Daily Briefing inspeccionada transforma contenido estructurado proporcionado; no demuestra generación de texto mediante LLM.
- Existe código de publicador/receptor de Broker Lab, pero el trabajo de recepción en Hub no está confirmado, las copias actuales de contratos V1/V2 difieren y no se ha verificado un despliegue activo ni una conexión de producción. Estado operativo de integración: **DISCONNECTED**.
- Se inspeccionaron las definiciones de pruebas, pero no se ejecutaron para este caso de estudio. No se afirma rentabilidad, trading autónomo rentable, fiabilidad en producción ni integración activa.

