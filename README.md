# - Aplicación de Planificación Inteligente de Rutas Moteras

Este repositorio contiene el desarrollo del **Trabajo de Fin de Grado (TFG)** del ciclo formativo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**.

El proyecto consiste en el diseño y desarrollo de una **aplicación móvil** orientada a motoristas, cuyo objetivo principal es la **planificación de rutas personalizadas** teniendo en cuenta las preferencias del usuario y las características del recorrido.

La aplicación permitirá generar rutas optimizadas en función de criterios como el tipo de carretera, la duración del trayecto, el nivel de experiencia del motorista o el interés por paisajes y puntos de interés. Para ello, se integrarán servicios de mapas, geolocalización y un **sistema de recomendación** que facilitará una experiencia de uso más personalizada.

Este proyecto se plantea como una solución práctica, realista y alineada con las competencias adquiridas durante el ciclo formativo, poniendo especial énfasis en la organización del desarrollo, la calidad del código y la usabilidad de la aplicación.

---

## - Vista previa / Concepto visual de la aplicación

A continuación se muestra una imagen representativa del concepto visual de la aplicación, utilizada como referencia inicial para el diseño de la interfaz y la experiencia de usuario.

> *La imagen es orientativa y podrá evolucionar a lo largo del desarrollo del proyecto. (si no se ve, contactar conmigo)*

![Concepto visual de la aplicación de rutas moteras](https://www.figma.com/make/Y5uzF4RXnYS0wwQJC9Pnpp/Interfaz-M%C3%B3vil-Rutas-Motera?node-id=0-1&t=zEVcOAdeprdFgsNB-1)

---

# - RA2 – Definición, análisis y viabilidad del proyecto

## a) Recopilación de información relativa a los aspectos del proyecto

Para el desarrollo de este Trabajo de Fin de Grado se ha realizado una fase previa de recopilación y análisis de información con el objetivo de definir correctamente el alcance y las características del proyecto.

En primer lugar, se han analizado diferentes aplicaciones de planificación de rutas existentes en el mercado, tales como Google Maps, Calimoto o Kurviger, prestando especial atención a las funcionalidades que ofrecen a los usuarios motoristas. Este análisis ha permitido identificar carencias en cuanto a personalización, adaptación al perfil del usuario y aprovechamiento de criterios específicos como la preferencia por carreteras secundarias o rutas más técnicas.

Además, se ha recopilado información sobre las necesidades habituales de los motoristas, teniendo en cuenta aspectos como:
- Tipo de carretera preferida (curvas, carreteras secundarias, evitar autopistas).
- Duración aproximada de la ruta.
- Interés por paisajes o puntos de interés.
- Nivel de experiencia del usuario.
- Uso recreativo frente a desplazamientos funcionales.

Por otro lado, se ha llevado a cabo una investigación sobre las tecnologías necesarias para el desarrollo del proyecto, incluyendo:
- Sistemas de geolocalización mediante GPS.
- APIs de mapas y cálculo de rutas.
- Arquitecturas de aplicaciones móviles.
- Sistemas de recomendación y personalización mediante algoritmos sencillos.

Toda esta información ha servido como base para definir un proyecto coherente, alineado con necesidades reales y técnicamente asumible dentro del marco del ciclo formativo.

---

## b) Estudio de viabilidad técnica del proyecto

Tras el análisis inicial, se concluye que el proyecto es técnicamente viable. El desarrollo de la aplicación se apoya en tecnologías ampliamente utilizadas y bien documentadas, lo que reduce la complejidad técnica y los posibles riesgos durante la implementación.

La aplicación se plantea como una solución móvil, lo que permite aprovechar:
- La capacidad de los dispositivos actuales para la geolocalización.
- La integración directa con servicios de mapas.
- La ejecución local de algoritmos de personalización.

El sistema de recomendación se implementará de forma sencilla, utilizando reglas de decisión, sistemas de puntuación o aprendizaje básico a partir de las preferencias del usuario, sin necesidad de grandes volúmenes de datos ni infraestructuras avanzadas.

Asimismo, el alcance del proyecto se ha definido de forma realista, priorizando la funcionalidad y la estabilidad frente a la complejidad excesiva. Esto garantiza que el desarrollo pueda completarse dentro del tiempo establecido para el TFG.

---

## c) Identificación de las fases del proyecto

El proyecto se estructura en una serie de fases que permiten una organización progresiva del trabajo:

1. **Análisis de requisitos**
2. **Diseño del sistema**
3. **Desarrollo de la aplicación móvil**
4. **Integración de servicios de mapas y rutas**
5. **Implementación del sistema de recomendación**
6. **Pruebas y validación**
7. **Documentación final**

---

## d) Establecimiento de los objetivos del proyecto

### Objetivo general

Desarrollar una aplicación móvil que permita a los motoristas planificar rutas personalizadas, adaptadas a sus preferencias y orientadas a mejorar la experiencia de conducción.

### Objetivos específicos

- Integrar un sistema de mapas con geolocalización en tiempo real.
- Permitir al usuario definir preferencias de ruta.
- Generar rutas alternativas en función de dichas preferencias.
- Aplicar un sistema de recomendación que mejore progresivamente las sugerencias.
- Diseñar una interfaz clara, intuitiva y fácil de usar.
- Garantizar un funcionamiento estable y eficiente de la aplicación.

---

## e) Determinación de las actividades necesarias para el desarrollo del proyecto

- Investigación y análisis funcional del sistema.
- Diseño de la arquitectura de la aplicación.
- Diseño de la experiencia de usuario.
- Desarrollo del frontend móvil.
- Integración de APIs externas.
- Desarrollo del sistema de recomendación.
- Pruebas y mejoras.
- Documentación técnica y funcional.

---

## f) Previsión de los recursos materiales y personales necesarios

### Recursos materiales
- Ordenador personal.
- Dispositivo móvil Android.
- Conexión a Internet.
- Herramientas de desarrollo y control de versiones.
- Servicios de mapas y geolocalización.

### Recursos personales
- El alumno como responsable del desarrollo completo del proyecto.

---

## g) Identificación de las necesidades de financiación

Las necesidades de financiación del proyecto son mínimas, ya que se utilizan herramientas gratuitas, recursos propios y servicios con planes gratuitos o de bajo coste.

---

## - Tecnologías previstas

### Aplicación móvil
- **Android nativo**
- **Kotlin**
- Arquitectura MVVM
- Interfaces centradas en la usabilidad

### Mapas y geolocalización
- APIs de mapas y rutas
- GPS
- Visualización de recorridos y puntos de interés

### Backend y lógica de negocio
- Servicios web
- Persistencia de datos
- APIs REST

### Sistema de recomendación
- Reglas de decisión
- Sistemas de puntuación
- Evolución hacia IA básica

### Herramientas de desarrollo
- **Android Studio**
- **Git / GitHub**
- Markdown
- Emuladores y dispositivos físicos
