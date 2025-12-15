# Aplicación de Planificación Inteligente de Rutas Moteras

Este repositorio contiene el desarrollo del **Trabajo de Fin de Grado (TFG)** del ciclo formativo de **Desarrollo de Aplicaciones Multiplataforma (DAM)**.

El proyecto consiste en el diseño y desarrollo de una **aplicación móvil** orientada a motoristas, cuyo objetivo principal es la **planificación de rutas personalizadas** teniendo en cuenta las preferencias del usuario y las características del recorrido.

La aplicación permitirá generar rutas optimizadas en función de criterios como el tipo de carretera, la duración del trayecto, el nivel de experiencia del motorista o el interés por paisajes y puntos de interés. Para ello, se integrarán servicios de mapas, geolocalización y un **sistema de recomendación** que facilitará una experiencia de uso más personalizada.

Este proyecto se plantea como una solución práctica, realista y alineada con las competencias adquiridas durante el ciclo formativo, poniendo especial énfasis en la organización del desarrollo, la calidad del código y la usabilidad de la aplicación.

# RA2 – Definición, análisis y viabilidad del proyecto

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

1. **Análisis de requisitos**, donde se definirán las funcionalidades principales y secundarias de la aplicación.
2. **Diseño del sistema**, incluyendo la arquitectura general, los flujos de navegación y el diseño de la interfaz.
3. **Desarrollo de la aplicación móvil**, implementando la lógica de negocio y la interacción con el usuario.
4. **Integración de servicios de mapas y rutas**, encargada del cálculo y visualización de recorridos.
5. **Implementación del sistema de recomendación**, orientado a la personalización de las rutas.
6. **Pruebas y validación**, verificando el correcto funcionamiento del sistema.
7. **Documentación final**, donde se recogerá todo el proceso de desarrollo y las decisiones tomadas.

Estas fases permiten una planificación ordenada y facilitan el control del progreso del proyecto.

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

Para la correcta ejecución del proyecto se han identificado las siguientes actividades:

- Investigación y análisis funcional del sistema.
- Diseño de la arquitectura de la aplicación.
- Diseño de la experiencia de usuario y las pantallas principales.
- Desarrollo del frontend de la aplicación móvil.
- Integración de APIs externas para mapas y rutas.
- Desarrollo del sistema de recomendación.
- Pruebas funcionales y de usabilidad.
- Corrección de errores y mejoras.
- Elaboración de la documentación técnica y funcional.

Estas actividades cubren todas las etapas necesarias para obtener un producto funcional.

---

## f) Previsión de los recursos materiales y personales necesarios

### Recursos materiales

- Ordenador personal para el desarrollo del proyecto.
- Dispositivo móvil Android para pruebas reales.
- Conexión a Internet.
- Herramientas de desarrollo y control de versiones.
- Servicios externos de mapas y geolocalización.

### Recursos personales

- El alumno, que asume las funciones de análisis, diseño, desarrollo, pruebas y documentación del proyecto.

El proyecto se desarrolla de forma individual, lo que facilita la toma de decisiones y la coherencia del desarrollo.

---

## g) Identificación de las necesidades de financiación

Las necesidades de financiación del proyecto son mínimas, ya que:

- Se utilizan herramientas de desarrollo gratuitas o con licencias educativas.
- El desarrollo se realiza con recursos propios.
- Los servicios externos utilizados cuentan con planes gratuitos o de bajo coste.
- No se requiere inversión en hardware adicional.

Por tanto, el proyecto resulta económicamente viable y adecuado al contexto académico en el que se desarrolla.

---

## 🛠️ Tecnologías previstas

Para el desarrollo del proyecto se prevé el uso de las siguientes tecnologías y herramientas:

### Aplicación móvil
- **Android nativo**  
- **Kotlin** como lenguaje principal
- Arquitectura basada en buenas prácticas (MVVM u otra similar)
- Diseño de interfaces orientado a la usabilidad

### Mapas y geolocalización
- APIs de mapas y cálculo de rutas
- Uso de GPS para localización del usuario
- Representación visual de rutas y puntos de interés

### Backend y lógica de negocio
- Servicios web para la gestión de datos de rutas y preferencias
- Persistencia de datos de usuario
- Comunicación cliente-servidor mediante APIs REST

### Sistema de recomendación
- Algoritmos de recomendación sencillos basados en preferencias del usuario
- Sistemas de puntuación o reglas de decisión
- Posible evolución hacia técnicas básicas de inteligencia artificial

### Herramientas de desarrollo
- **Android Studio**
- **Git y GitHub** para control de versiones
- Herramientas de documentación en Markdown
- Emuladores y dispositivos físicos para pruebas
