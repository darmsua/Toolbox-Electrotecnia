# Toolbox Electrotecnia

Herramientas docentes de electrotecnia para Formación Profesional: esquemas unifilares y cálculos de baja tensión según el REBT, y centros de transformación. Cada aplicación es un único archivo HTML que funciona en el navegador, también sin conexión a Internet.

**Usar en línea:** https://darmsua.github.io/Toolbox-Electrotecnia/

## Aplicaciones

| Archivo | Aplicación | Contenido |
|---|---|---|
| `index.html` | Toolbox Electrotecnia | Página de inicio de la suite |
| `ct.html` | Centros de Transformación | Esquemas unifilares de CT, maniobras, órdenes de trabajo, averías y modo examen |
| `bt.html` | Unifilares BT · Vivienda | Cuadro general de mando y protección y circuitos de la ITC-BT-25 |
| `ed.html` | Unifilares BT · Edificios | CGP, LGA, centralización de contadores, derivaciones individuales y cuadros de servicios generales y garaje |
| `in.html` | Unifilares BT · Industria | Instalaciones industriales y CPD: transformador o red, cuadro general y subcuadros, motores, SAI, compensación, instalaciones de seguridad |

Funciones comunes de las apps de baja tensión:
- cálculo y comprobación de secciones, caída de tensión y protecciones;
- tubos, canales y bandejas (ITC-BT-21);
- tabla de intensidades admisibles editable;
- envolvente recomendada de cuadros;
- listado de materiales;
- informes en PDF, Excel y DXF;
- modo examen con código del profesor.

## Uso

1. Descarga el repositorio (botón **Code › Download ZIP**) o la última versión publicada en **Releases**.
2. Abre `index.html` con Chrome, Edge o Firefox.

Cada aplicación guarda el trabajo en el navegador del equipo. Para entregarlo o cambiar de equipo, usa **Menú › Archivo › Exportar…** e **Importar…** (archivo JSON).

## Avisos

Son herramientas didácticas simplificadas: **no sustituyen al proyecto ni a la normativa**. Contrasta siempre los resultados con el REBT, las normas UNE citadas y los catálogos de los fabricantes.

Para avisar de un error o proponer una mejora, abre una incidencia en [Issues](https://github.com/darmsua/Toolbox-Electrotecnia/issues).

## Autoría y licencia

- Inspirador: **David Alberto de Armas Suárez** (conecta3@hotmail.com) · CIFP César Manrique (Tenerife)
- Propulsada por Claude.ai · *boosted by Claude.ai*
- Licencia: [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). Puedes compartir y adaptar esta obra para cualquier fin, incluso comercial, siempre que cites la autoría. Texto completo en `LICENSE`.

Componentes de terceros incluidos en `vendor/`:
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, licencia MIT.
- Tipografía [Barlow](https://github.com/jpt/barlow), SIL Open Font License 1.1.
