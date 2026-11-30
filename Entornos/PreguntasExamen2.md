    # Apuntes de Entornos de Desarrollo
## Refactorización, Clean Code, documentación, análisis estático y seguridad

**Guía de estudio desarrollada — actualización: 25 de noviembre de 2026**

Estos apuntes responden a las 14 preguntas propuestas. Cada apartado define los conceptos principales, explica su utilidad, señala límites y contiene ejemplos, principalmente en Java. El objetivo no es memorizar reglas aisladas, sino comprender por qué ayudan a mantener un proyecto software durante años.

> **Idea central:** un código mantenible no es simplemente un código que funciona hoy. Es un código cuyo comportamiento se puede comprender, probar, modificar y desplegar con un riesgo razonable.

## Índice

1. [Refactorización y deuda técnica](#1-impacto-de-la-refactorización-en-la-reducción-de-deuda-técnica)
2. [Javadoc y documentación externa](#2-javadoc-vs-documentación-externa)
3. [Patrones de refactorización y patrones GoF](#3-patrones-de-refactorización-vs-patrones-de-diseño)
4. [Herramientas de análisis estático](#4-herramientas-de-análisis-estático-de-código)
5. [Refactorización y testing](#5-refactorización-y-testing)
6. [Optimización y profiling](#6-optimización-prematura-vs-optimización-necesaria)
7. [Pattern Matching en Java 14 y posteriores](#7-pattern-matching-en-java-14-y-versiones-posteriores)
8. [Taxonomía de code smells de Fowler y Beck](#8-code-smells-y-maintainability)
9. [Clean Code en equipos distribuidos](#9-clean-code-en-equipos-distribuidos)
10. [Documentation as Code](#10-documentación-como-código)
11. [Refactorización de código heredado](#11-refactorización-de-código-heredado-legacy-code)
12. [Metodologías ágiles y refactorización](#12-metodologías-ágiles-y-refactorización)
13. [Magic Numbers y programación defensiva](#13-magic-numbers-y-programación-defensiva)
14. [Clean Code y seguridad](#14-clean-code-y-seguridad)
15. [Resumen de conceptos clave](#15-resumen-de-conceptos-clave)
16. [Fuentes y lecturas recomendadas](#16-fuentes-y-lecturas-recomendadas)

---

# 1. Impacto de la refactorización en la reducción de deuda técnica

## 1.1. Conceptos base

**Refactorizar** consiste en modificar la estructura interna de un programa sin alterar su comportamiento observable. Se cambia cómo está organizado el código, no lo que el sistema ofrece a sus usuarios. Martin Fowler describe la refactorización como una sucesión de transformaciones pequeñas que preservan el comportamiento; hacerlas en pasos reducidos disminuye el riesgo y permite mejorar el diseño de forma gradual [1].

**Clean Code (código limpio)** es código que resulta fácil de leer, entender, probar y modificar. Suele tener nombres expresivos, métodos con una responsabilidad clara, pocas duplicaciones, dependencias controladas y un nivel de abstracción coherente. No significa que el código tenga pocas líneas a cualquier precio: significa que cada parte comunica una intención y evita complejidad innecesaria.

**Deuda técnica** es el coste futuro que aparece cuando se elige o se mantiene una solución que dificulta cambios posteriores. Puede surgir por prisas, requisitos cambiantes, falta de conocimiento, decisiones arquitectónicas incorrectas o ausencia de mantenimiento. Como una deuda financiera, puede acumular intereses: una modificación que antes llevaba una hora puede necesitar varios días porque hay duplicación, dependencias ocultas o pruebas insuficientes.

## 1.2. ¿Cómo ayuda la refactorización continua?

La refactorización continua evita que los pequeños defectos de diseño se conviertan en un problema estructural. Por ejemplo, si tres servicios repiten la misma validación de un código postal, una modificación futura tendría que aplicarse en tres lugares. Extraer esa regla a un componente común reduce la duplicación y el riesgo de que las implementaciones diverjan.

También reduce el coste de comprender el sistema. Un método de 150 líneas con muchas condiciones obliga a reconstruir mentalmente su lógica. Dividirlo en métodos con nombres claros permite localizar el comportamiento que hay que cambiar. Del mismo modo, extraer una clase cuando existen varias responsabilidades separa cambios que evolucionan por motivos distintos.

La práctica más segura consiste en refactorizar en pasos pequeños, ejecutar las pruebas entre pasos y evitar mezclar una reestructuración extensa con un cambio funcional grande. De ese modo, si aparece un error, es más fácil identificar qué transformación lo introdujo.

## 1.3. Métricas para observar el impacto

Ninguna métrica aislada demuestra que el diseño sea bueno. Conviene comparar tendencias antes y después, sobre todo en el código nuevo o modificado:

| Métrica | Qué indica | Cómo interpretarla |
|---|---|---|
| **Code smells** | Número de problemas de mantenibilidad detectados por reglas de análisis. | Interesa reducir los nuevos olores y evitar que el total crezca sin control. |
| **Deuda técnica estimada** | Esfuerzo aproximado para corregir problemas detectados. | Sirve para observar tendencia, no como una medición exacta en horas reales. |
| **Technical Debt Ratio** | Relación entre el coste estimado de corrección y el tamaño/coste de desarrollo. | Una tendencia descendente puede indicar que el mantenimiento no está generando deuda al mismo ritmo. |
| **Complejidad ciclomática** | Número de caminos lógicos independientes aproximado. | Valores elevados suelen requerir más casos de prueba y dificultan la comprensión. |
| **Complejidad cognitiva** | Dificultad estimada para seguir el flujo de control. | Profundas anidaciones y condiciones difíciles aumentan el esfuerzo mental. |
| **Duplicación** | Porcentaje o cantidad de bloques repetidos. | Menos duplicación reduce el número de lugares donde se debe cambiar una regla. |
| **Cobertura de pruebas** | Parte del código o de las condiciones ejecutada por tests. | Es útil junto a la calidad de las assertions; no prueba por sí sola que los tests detecten errores. |
| **Defectos y regresiones** | Incidencias detectadas tras cambios o despliegues. | Conviene relacionarlas con los cambios realizados y con la gravedad, no solo contar bugs. |
| **Tiempo de cambio** | Tiempo desde que se empieza una modificación hasta que está lista. | Puede revelar si el código se vuelve más fácil de modificar. |
| **Rework / retrabajo** | Tiempo invertido en corregir una solución o rehacer cambios. | Una reducción sostenida puede ser señal de menos fricción técnica. |

SonarQube, por ejemplo, ofrece medidas de mantenibilidad, fiabilidad, seguridad, cobertura, complejidad ciclomática y cognitiva, duplicación y deuda técnica; además, permite separar el código total del código nuevo [2].

### Ejemplo práctico

Un equipo observa que un módulo tiene complejidad elevada, duplicación del 18 % y numerosos *code smells*. Refactoriza validaciones repetidas, divide métodos grandes y añade pruebas de regresión. Durante los siguientes sprints compara complejidad, duplicación, incidencias y tiempo medio de cambio. Si esas medidas mejoran sin empeorar el comportamiento ni la entrega de funcionalidades, hay evidencias de que la refactorización está reduciendo fricción y deuda técnica.

**Cuidado:** no conviene perseguir un objetivo arbitrario como “bajar todas las clases de 200 líneas”. Las métricas son indicadores para encontrar zonas que merecen revisión, no reglas absolutas. Reducir el número de líneas puede incluso empeorar el diseño si se fragmenta el código sin criterio.

---

# 2. Javadoc vs. documentación externa

## 2.1. Conceptos base

**Documentación de código** explica cómo utilizar, comprender o mantener una parte del programa. En Java, **Javadoc** es la herramienta que genera documentación HTML a partir de comentarios estructurados colocados junto a clases, interfaces, métodos, constructores y campos. Reconoce etiquetas como `@param`, `@return`, `@throws`, `@since` y `@deprecated` [3].

La **documentación externa** está fuera de los comentarios del código. Puede incluir un `README.md`, guías de instalación, manuales de usuario, diagramas de arquitectura, decisiones técnicas, tutoriales y procedimientos operativos. Herramientas como Confluence, GitBook o un sitio generado con MkDocs sirven para organizar y publicar ese contenido.

## 2.2. Javadoc: ventajas y desventajas

**Ventajas:**

- Está junto al elemento que describe; el desarrollador puede consultarlo desde el IDE.
- Puede generarse automáticamente y publicarse como documentación de API.
- Facilita documentar contratos: parámetros, valores devueltos, excepciones, restricciones y ejemplos de uso.
- Los cambios de firma y la documentación pueden realizarse en el mismo cambio de código.

**Desventajas:**

- No es adecuado para explicar procesos de negocio extensos, arquitectura completa o procedimientos de despliegue.
- Puede repetir información evidente por el nombre del método y quedarse desactualizado.
- Si se comenta cada línea sin aportar intención, genera ruido y hace más difícil localizar la información útil.
- No sustituye a pruebas ni a un contrato realmente definido en el código.

### Ejemplo de Javadoc útil

```java
/**
 * Calcula el precio final después de aplicar un descuento válido.
 *
 * @param subtotal importe antes del descuento; no puede ser negativo
 * @param porcentaje descuento entre 0 y 100, ambos inclusive
 * @return importe final, redondeado a dos decimales
 * @throws IllegalArgumentException si algún argumento está fuera de rango
 */
public BigDecimal calcularPrecio(BigDecimal subtotal, BigDecimal porcentaje) {
    // Implementación
}
```

Este comentario aporta contrato y restricciones. En cambio, escribir `// Suma a y b` encima de `a + b` normalmente no aporta información.

## 2.3. Documentación externa: ventajas y desventajas

**Ventajas:** permite explicar el contexto del sistema, diagramas, flujos completos, configuración, decisiones, tutoriales, resolución de incidencias y procedimientos que afectan a varios módulos. También es más cómoda para lectores que no necesitan conocer el código fuente.

**Desventajas:** puede separarse del ciclo de cambios del código. Si el manual está en una plataforma distinta, alguien puede modificar una API sin actualizar la guía. También puede duplicar información y crear versiones contradictorias.

## 2.4. ¿Cuándo conviene cada enfoque?

| Necesidad | Enfoque recomendado | Ejemplo |
|---|---|---|
| Explicar parámetros, retorno y excepciones de una API Java | Javadoc | Documentar `FacturaService.calcularTotal()`. |
| Explicar cómo arrancar el proyecto | README o guía de instalación | Requisitos de Java, comando Maven y variables de entorno. |
| Explicar la arquitectura general | Documentación externa | Diagrama de módulos y comunicación entre servicios. |
| Describir una decisión técnica y sus alternativas | ADR (Architecture Decision Record) | Por qué se eligió PostgreSQL frente a otra base de datos. |
| Explicar una operación para usuarios finales | Manual externo | Cómo solicitar una devolución. |
| Documentar un método público de una biblioteca | Javadoc | API publicada para otros equipos. |

**Conclusión:** Javadoc y documentación externa no compiten. Se complementan. Javadoc documenta principalmente el contrato de la API; la documentación externa explica el sistema, el contexto, su uso y su operación. Es recomendable mantener ambas cerca del flujo de desarrollo y revisarlas con cada cambio relevante.

---

# 3. Patrones de refactorización vs. patrones de diseño

## 3.1. Conceptos base

Un **patrón de refactorización** es una transformación concreta que mejora la estructura del código sin alterar su comportamiento observable. Ejemplos: `Extract Method`, `Rename Method`, `Move Method`, `Extract Class` o `Replace Conditional with Polymorphism`.

Un **patrón de diseño GoF** (Gang of Four) es una solución de diseño reutilizable para un problema habitual de organización y colaboración entre objetos. Los 23 patrones clásicos se agrupan en:

- **Creacionales:** cómo crear objetos (Factory Method, Abstract Factory, Builder, Singleton, Prototype).
- **Estructurales:** cómo componer objetos y clases (Adapter, Decorator, Facade, Composite, Proxy, Bridge, Flyweight).
- **De comportamiento:** cómo colaboran y distribuyen responsabilidades (Strategy, Observer, State, Command, Iterator, Template Method, Mediator, Memento, Visitor, Chain of Responsibility, Interpreter).

## 3.2. Diferencia principal

La refactorización describe **cómo transformar** código que ya existe. Un patrón GoF describe **una estructura de diseño** que puede resolver un problema recurrente. Refactorizar no obliga a introducir un patrón GoF. Muchas mejoras se completan con nombres adecuados, métodos pequeños y clases con responsabilidades claras.

## 3.3. Cómo se complementan

Las refactorizaciones permiten llegar gradualmente a una estructura donde un patrón de diseño tiene sentido. Por ejemplo:

1. Un método contiene un `switch` enorme según el tipo de pago.
2. Se aplica `Extract Method` para aislar el cálculo de cada tipo.
3. Se detecta que cada algoritmo representa una variante intercambiable.
4. Puede aplicarse `Replace Conditional with Polymorphism` y organizar cada algoritmo detrás de una interfaz común.
5. El diseño resultante puede ser el patrón **Strategy**.

### Ejemplo: de condicional a Strategy

**Antes:**

```java
public BigDecimal calcularEnvio(String tipo, BigDecimal peso) {
    if (tipo.equals("EXPRESS")) {
        return peso.multiply(new BigDecimal("4.50"));
    }
    if (tipo.equals("STANDARD")) {
        return peso.multiply(new BigDecimal("1.80"));
    }
    throw new IllegalArgumentException("Tipo desconocido");
}
```

**Después, usando una estrategia:**

```java
interface CalculadorEnvio {
    BigDecimal calcular(BigDecimal peso);
}

final class EnvioExpress implements CalculadorEnvio {
    public BigDecimal calcular(BigDecimal peso) {
        return peso.multiply(new BigDecimal("4.50"));
    }
}

final class EnvioEstandar implements CalculadorEnvio {
    public BigDecimal calcular(BigDecimal peso) {
        return peso.multiply(new BigDecimal("1.80"));
    }
}
```

Un componente selecciona la estrategia adecuada y delega en ella. Añadir otra modalidad ya no exige ampliar el mismo condicional. La refactorización concreta puede incluir `Extract Method`, `Extract Class`, `Move Method` y la sustitución del condicional por polimorfismo.

## 3.4. No aplicar patrones por obligación

Un patrón GoF añade abstracciones y relaciones. Si solo existe una variante sencilla y no se espera que cambie, introducir cinco interfaces y varias fábricas puede empeorar la comprensión. Los patrones sirven para resolver fuerzas de diseño concretas, no para demostrar sofisticación.

**Idea para el examen:** las refactorizaciones son las herramientas para mejorar la estructura; los patrones GoF son soluciones de diseño que pueden aparecer como resultado de esa mejora. Se complementan, pero no son lo mismo.

---

# 4. Herramientas de análisis estático de código

## 4.1. ¿Qué es el análisis estático?

El **análisis estático** examina el código sin tener que ejecutar el programa. Utiliza reglas, inspecciones sintácticas, análisis de tipos, flujo de datos y, en algunos casos, análisis del bytecode para localizar defectos potenciales, malas prácticas, riesgos de seguridad y problemas de estilo.

Un **code smell** es una señal de que el diseño puede ser problemático, aunque no demuestra automáticamente que exista un bug. Una herramienta puede señalar un método excesivamente largo, una variable sin utilizar, una condición sospechosa o una posible fuga de recursos. El desarrollador debe valorar el contexto.

## 4.2. Herramientas principales

| Herramienta | Enfoque | Qué puede detectar | Ejemplo de acción |
|---|---|---|---|
| **SonarQube** | Plataforma de análisis y calidad del proyecto. | Bugs potenciales, vulnerabilidades, *code smells*, complejidad, duplicación y métricas de calidad. | Crear una *Quality Gate* que impida integrar código nuevo con determinadas incidencias críticas. |
| **PMD** | Analizador estático basado en reglas. | Código muerto, variables sin uso, métodos complejos, malas prácticas y patrones de código sospechosos. | Revisar un método con demasiadas decisiones o un `switch` problemático. |
| **Checkstyle** | Convenciones y estilo Java. | Nombres, espacios, imports, llaves, longitud, formato y reglas de Javadoc. | Corregir nombres que no siguen la convención del equipo o formato inconsistente. |
| **SpotBugs** | Análisis de bytecode para encontrar errores probables. | Problemas como comparaciones incorrectas, usos inseguros de recursos, errores de concurrencia o patrones propensos a fallos. | Investigar una comparación sospechosa de referencias o un recurso que no se cierra. |
| **IntelliJ IDEA** | Inspecciones y refactorizaciones en el IDE. | Código inalcanzable, condiciones redundantes, problemas de nullabilidad, usos no válidos y oportunidades de simplificación. | Aplicar `Rename`, `Extract Method`, `Inline` o una corrección rápida propuesta por el IDE. |

SonarQube mide, entre otras cosas, complejidad ciclomática y cognitiva, cobertura, duplicación, incidencias y deuda técnica [2]. PMD mantiene reglas específicas para Java y agrupa reglas de buenas prácticas, documentación y errores potenciales [4]. Checkstyle verifica convenciones de estilo y estructura [5]. SpotBugs analiza bytecode para buscar patrones de bugs [6]. IntelliJ IDEA integra inspecciones y refactorizaciones para trabajar sobre el código desde el editor [7].

## 4.3. ¿Cómo automatizan la detección?

1. El analizador recibe el código fuente o los archivos compilados.
2. Aplica reglas predefinidas o configuradas por el equipo.
3. Identifica construcciones sospechosas y calcula medidas.
4. Genera incidencias con ubicación, explicación, severidad y, según la herramienta, una corrección posible.
5. El equipo revisa y corrige las incidencias pertinentes.

Por ejemplo, si se detecta que un método tiene muchas ramas y anidaciones, una posible solución será extraer métodos, simplificar condiciones o dividir responsabilidades. Sin embargo, no todas las herramientas pueden determinar automáticamente la mejor refactorización; muchas se limitan a señalar el problema y explicar la regla.

## 4.4. Integración en el flujo de trabajo y CI/CD

La combinación habitual es:

- **IDE:** inspecciones rápidas mientras se escribe el código.
- **Pre-commit o build local:** formatter, Checkstyle o PMD para evitar errores repetidos.
- **Pull request:** análisis automático y revisión del equipo.
- **CI/CD:** ejecución reproducible del análisis y publicación de resultados.
- **Quality Gate:** reglas mínimas antes de integrar o desplegar, especialmente sobre código nuevo.

Conviene ajustar las reglas al lenguaje y al proyecto, evitar alertas irrelevantes y revisar los falsos positivos. Si la herramienta genera cientos de avisos que nadie atiende, deja de ser útil. Es preferible empezar con reglas importantes, controlar el código nuevo y aumentar progresivamente el nivel de exigencia.

---

# 5. Refactorización y Testing

## 5.1. Conceptos base

**Testing** es el proceso de ejecutar o analizar el software para comprobar que cumple los resultados esperados. Una **prueba unitaria** verifica una unidad pequeña, normalmente un método o clase, de manera aislada. Una **prueba de regresión** vuelve a comprobar comportamientos que funcionaban anteriormente para detectar si un cambio los ha roto.

Una **suite de tests** es el conjunto organizado de pruebas automáticas del proyecto. Puede contener pruebas unitarias, de integración y de extremo a extremo. Para refactorizar con seguridad es especialmente útil disponer de pruebas que describan el comportamiento observable del código afectado.

## 5.2. ¿Por qué probar antes de refactorizar?

La refactorización promete conservar el comportamiento. Sin pruebas, el desarrollador no dispone de una señal rápida y repetible para comprobar esa promesa. Un cambio aparentemente estructural podría modificar el tratamiento de valores nulos, el orden de operaciones, el redondeo de importes o una excepción esperada.

Los tests actúan como una red de seguridad. Antes de cambiar la estructura, se registra el comportamiento importante; después de cada transformación, se ejecutan las pruebas. Si alguna falla, se investiga antes de continuar. Esto no garantiza ausencia total de defectos, pero reduce el riesgo de cambiar accidentalmente el resultado.

## 5.3. Concepto de Refactoring Safely

**Refactoring Safely** significa refactorizar mediante pasos pequeños, verificables y de riesgo controlado. Un procedimiento recomendable es:

1. Identificar el comportamiento y la zona que se quiere mejorar.
2. Comprobar que existen pruebas relevantes; si no, crear pruebas de caracterización.
3. Ejecutar la suite para conocer el estado inicial.
4. Aplicar una transformación pequeña, por ejemplo `Rename Method` o `Extract Method`.
5. Volver a ejecutar los tests y revisar el diff.
6. Repetir el proceso y guardar cambios en commits pequeños.

### Ejemplo

Una función calcula el total de una factura y aplica descuentos, impuestos y gastos de envío. Antes de dividirla, se crean pruebas con una factura normal, una factura sin descuento, un importe límite y un caso de datos inválidos. Después se extraen métodos como `calcularDescuento()` y `calcularImpuestos()`. Las pruebas permiten comprobar que los importes siguen siendo iguales.

## 5.4. Qué deben comprobar las pruebas

Los tests deben centrarse en el contrato y el resultado observable, no en cada detalle interno. Si una refactorización cambia el nombre de un método privado o extrae una clase auxiliar, no debería ser necesario modificar todos los tests si el comportamiento público permanece igual.

Es importante cubrir:

- Casos normales y casos límite.
- Valores nulos, vacíos o fuera de rango cuando proceda.
- Excepciones y errores esperados.
- Reglas de negocio relevantes.
- Interacciones externas importantes, mediante pruebas de integración cuando corresponda.

**Limitación:** las pruebas solo protegen los comportamientos que realmente comprueban. Una suite con muchas pruebas débiles puede dar una falsa sensación de seguridad. La calidad de los casos y de las assertions importa tanto como su cantidad.

---

# 6. Optimización prematura vs. optimización necesaria

## 6.1. Conceptos base

**Optimizar** es modificar un programa para mejorar una característica de rendimiento, como el tiempo de respuesta, el uso de memoria, el consumo de CPU, el rendimiento por segundo o la latencia.

**Optimización prematura** consiste en complicar o ajustar el código antes de disponer de evidencias de que esa parte constituye un problema real. Donald Knuth popularizó la advertencia de que la optimización prematura puede ser perjudicial: dedicar esfuerzo a partes no críticas puede aumentar la complejidad y dificultar la depuración y el mantenimiento [8]. La cita no significa que el rendimiento no importe; significa que debe optimizarse con datos.

Un **cuello de botella** es el recurso o parte del sistema que limita el rendimiento global. Puede ser CPU, memoria, acceso a disco, red, base de datos, bloqueos o un servicio externo.

## 6.2. ¿Cuándo es necesario optimizar?

Es razonable optimizar cuando existe un requisito de rendimiento incumplido o una medición muestra una degradación relevante. Algunos ejemplos:

- Una API tarda 2,5 segundos cuando el objetivo acordado es responder en menos de 300 ms.
- Una consulta realiza miles de accesos repetidos a la base de datos.
- El proceso consume tanta memoria que provoca pausas frecuentes de garbage collection.
- Un servicio no soporta el volumen de peticiones previsto.

Antes de modificar el código hay que definir qué significa mejorar: p95 de latencia, throughput, uso de memoria, tiempo de inicio o coste de infraestructura.

## 6.3. Profiling: localizar el cuello de botella

**Profiling** es la medición sistemática del comportamiento de una aplicación mientras trabaja. Un profiler permite observar qué métodos consumen CPU, qué objetos se asignan, dónde se producen esperas y qué recursos se utilizan.

Procedimiento recomendado:

1. **Reproducir una carga realista:** utilizar datos y volumen similares a producción.
2. **Medir una línea base:** registrar latencia media y percentiles, throughput, CPU, memoria y errores.
3. **Perfilar:** recopilar muestras o eventos para saber dónde se consume el tiempo.
4. **Identificar la causa:** distinguir CPU, I/O, red, sincronización, consultas o garbage collection.
5. **Cambiar una cosa cada vez:** evitar introducir muchas optimizaciones simultáneamente.
6. **Medir de nuevo:** comparar con la línea base y comprobar que no se ha empeorado otra característica.

En Java puede utilizarse **Java Flight Recorder (JFR)** y analizar la grabación con Java Mission Control. Oracle documenta que JFR permite investigar ejecución de código, bloqueos, operaciones de entrada/salida, conexiones de red y garbage collection [9]. También pueden emplearse profilers del IDE, async-profiler o métricas de la plataforma.

### Ejemplo práctico

Una página tarda mucho en mostrar una lista de pedidos. El profiler revela que el tiempo no está en el cálculo Java, sino en una consulta ejecutada una vez por cada pedido: el conocido problema N+1. Optimizar operaciones aritméticas del método no ayudaría. La solución adecuada sería cambiar la estrategia de acceso a datos, por ejemplo cargando los elementos relacionados en una consulta o usando una operación por lotes.

**Conclusión:** primero se mide, después se identifica la causa y finalmente se optimiza. La solución debe mejorar una métrica relevante sin sacrificar innecesariamente legibilidad, corrección o facilidad de mantenimiento.

---

# 7. Pattern Matching en Java 14 y versiones posteriores

## 7.1. Concepto base

**Pattern Matching** (emparejamiento de patrones) permite comprobar si un valor encaja con una forma o tipo y, si coincide, extraer sus componentes o enlazarlos a variables. Reduce conversiones explícitas, variables temporales y bloques `if` o `switch` anidados.

En versiones antiguas de Java era habitual comprobar un tipo con `instanceof`, realizar un casting y guardar el resultado:

```java
if (obj instanceof String) {
    String texto = (String) obj;
    System.out.println(texto.toUpperCase());
}
```

Con pattern matching para `instanceof`:

```java
if (obj instanceof String texto) {
    System.out.println(texto.toUpperCase());
}
```

La variable `texto` solo está disponible en las rutas donde el compilador puede demostrar que la comprobación ha tenido éxito. Esto evita repetir el cast y reduce posibles errores.

## 7.2. Evolución por versiones

La evolución más importante hasta Java 27 es la siguiente [10]:

| Versión | Evolución | Estado |
|---|---|---|
| **Java 14** | Pattern Matching para `instanceof` (JEP 305). | Vista previa (*preview*). |
| **Java 15** | Segunda vista previa de `instanceof`. | Preview. |
| **Java 16** | Pattern Matching para `instanceof` (JEP 394). | Definitivo. |
| **Java 17** | Pattern Matching para `switch` (JEP 406). | Primera preview. |
| **Java 18–20** | Revisiones de pattern `switch` y record patterns. | Preview. |
| **Java 21** | Pattern Matching para `switch` (JEP 441) y Record Patterns (JEP 440). | Definitivos. |
| **Java 22** | Unnamed Variables and Patterns (JEP 456). | Definitivo. |
| **Java 23–27** | Pattern matching para tipos primitivos en `instanceof` y `switch`. | Sigue siendo preview en Java 27 (JEP 532, quinta preview). |

Una característica **preview** puede cambiar entre versiones y exige habilitar opciones especiales del compilador y de la JVM. No debe confundirse con una característica definitiva. A fecha de estos apuntes, Java 27 es la versión publicada más reciente y la ampliación de patrones para tipos primitivos continúa en preview [10][11].

## 7.3. Pattern Matching en switch

El `switch` tradicional selecciona ramas según valores constantes. El `switch` con patrones también puede seleccionar por tipo o estructura del dato. Por ejemplo, permite clasificar diferentes clases que implementan una interfaz.

```java
sealed interface Figura permits Circulo, Rectangulo { }
record Circulo(double radio) implements Figura { }
record Rectangulo(double ancho, double alto) implements Figura { }

static double area(Figura figura) {
    return switch (figura) {
        case Circulo c -> Math.PI * c.radio() * c.radio();
        case Rectangulo r -> r.ancho() * r.alto();
    };
}
```

En este ejemplo, el compilador puede comprobar que se cubren las alternativas conocidas de la jerarquía si está correctamente cerrada, por ejemplo con una interfaz `sealed` y sus subtipos permitidos. Esto hace que el `switch` sea más expresivo y ayuda a detectar cuándo falta tratar un caso.

## 7.4. Record Patterns y patrones anidados

Los **record patterns** permiten comprobar el tipo de un `record` y extraer sus componentes en una sola expresión:

```java
record Punto(int x, int y) { }
record Circulo(Punto centro, int radio) { }

static void mostrar(Object objeto) {
    if (objeto instanceof Circulo(Punto(int x, int y), int radio)) {
        System.out.println("Centro=" + x + "," + y + "; radio=" + radio);
    }
}
```

Esto resulta útil al trabajar con datos estructurados. Se puede descomponer un objeto anidado sin encadenar varias comprobaciones y conversiones.

## 7.5. Guardas, null y patrones sin nombre

Las guardas con `when` permiten añadir una condición a un patrón:

```java
static String clasificar(Object valor) {
    return switch (valor) {
        case String s when s.isBlank() -> "Texto vacío";
        case String s -> "Texto: " + s;
        case Integer n when n > 0 -> "Entero positivo";
        case Integer n -> "Entero no positivo";
        case null -> "Sin valor";
        default -> "Otro tipo";
    };
}
```

El orden importa: un patrón general no debe colocarse antes de otro más específico si lo hace inalcanzable. Además, es recomendable tratar explícitamente `null` cuando el dominio lo requiera.

Desde Java 22 se pueden usar patrones o variables sin nombre con `_` cuando el valor no se necesita. Por ejemplo, en un `record PuntoColor(Punto punto, String color)`, se podría extraer solo el punto y omitir el color:

```java
if (objeto instanceof PuntoColor(Punto(int x, int y), _)) {
    System.out.println(x + "," + y);
}
```

## 7.6. ¿Mejora la legibilidad y la mantenibilidad?

**Sí, normalmente**, porque reduce código repetitivo, evita casts, comunica directamente los tipos tratados y favorece comprobaciones exhaustivas. Un `switch` sobre una jerarquía sellada puede avisar de que falta contemplar un subtipo al añadir uno nuevo.

Pero no convierte automáticamente cualquier lógica en código limpio. Un `switch` con decenas de patrones y condiciones de negocio complejas puede seguir siendo difícil de mantener. Si las variantes contienen comportamientos que deben evolucionar de forma independiente, puede ser más adecuado utilizar polimorfismo o Strategy. Pattern matching es especialmente útil cuando se necesita inspeccionar datos de una jerarquía conocida; no sustituye al diseño orientado a objetos en todos los casos.

---

# 8. Code Smells y maintainability

## 8.1. Conceptos base

**Code Smell** significa literalmente “olor de código”: una característica que sugiere que puede existir un problema de diseño o mantenimiento. No es necesariamente un error de ejecución. Un método largo puede funcionar perfectamente, pero resulta más difícil de comprender, probar y modificar.

**Maintainability (mantenibilidad)** es la facilidad con la que un equipo puede comprender, corregir, adaptar, ampliar y probar un sistema. Depende de la estructura, la claridad, la modularidad, la documentación, la calidad de las pruebas y el conocimiento disponible.

Martin Fowler y Kent Beck catalogan 24 *bad smells* en la segunda edición de *Refactoring: Improving the Design of Existing Code* [12]. La lista debe entenderse como un conjunto de señales para orientar la revisión, no como una checklist que deba eliminarse siempre de forma mecánica.

## 8.2. Catálogo de los 24 code smells

| Nº | Code smell | Definición y ejemplo | Impacto sobre la mantenibilidad / posible respuesta |
|---:|---|---|---|
| 1 | **Mysterious Name (nombre misterioso)** | Nombres como `x1`, `doIt()` o `data2` no expresan intención. | Cada lector debe investigar qué significa. Aplicar `Rename Variable`, `Rename Method` o `Rename Class`. |
| 2 | **Duplicated Code (código duplicado)** | La misma regla aparece en dos o más métodos. | Un cambio debe repetirse en varios lugares y pueden divergir. Extraer método o mover comportamiento a un componente común. |
| 3 | **Long Function (función larga)** | Un método mezcla validación, cálculo, persistencia y presentación. | Aumenta el esfuerzo para seguir el flujo y probar ramas. Aplicar `Extract Method` o dividir responsabilidades. |
| 4 | **Long Parameter List (lista larga de parámetros)** | Un método recibe muchos parámetros relacionados. | Es difícil recordar el orden y el significado; aumenta el acoplamiento. Introducir un objeto parámetro o agrupar datos coherentes. |
| 5 | **Global Data (datos globales)** | Varios módulos acceden a variables globales o estado compartido. | El origen de un cambio resulta difícil de localizar y los tests interfieren entre sí. Encapsular estado e inyectar dependencias. |
| 6 | **Mutable Data (datos mutables)** | Un objeto cambia de estado desde muchos puntos. | Puede haber efectos secundarios inesperados y errores difíciles de reproducir. Reducir mutabilidad, encapsular cambios y usar objetos inmutables cuando sea posible. |
| 7 | **Divergent Change (cambio divergente)** | Una clase cambia por motivos distintos, como modificar reglas fiscales y formato de informes. | Una clase acumula responsabilidades y razones de cambio. Separar responsabilidades en módulos o clases diferentes. |
| 8 | **Shotgun Surgery (cirugía de escopeta)** | Un cambio pequeño obliga a modificar muchas clases dispersas. | El cambio es lento y aumenta el riesgo de olvidar algún punto. Reunir la lógica relacionada y revisar la distribución de responsabilidades. |
| 9 | **Feature Envy (envidia de funcionalidades)** | Un método utiliza más datos y métodos de otra clase que de la suya. | La responsabilidad puede estar en el lugar equivocado. Aplicar `Move Method` hacia la clase cuyos datos utiliza. |
| 10 | **Data Clumps (grupos de datos)** | Los mismos datos aparecen juntos en varios métodos, por ejemplo calle, ciudad y código postal. | Se repiten parámetros y reglas de validación. Crear un objeto que represente ese grupo, como `Direccion`. |
| 11 | **Primitive Obsession (obsesión por tipos primitivos)** | Se representan conceptos del dominio con `String`, `int` o `double` sin abstracción: `String estado`, `int moneda`. | Se pierden reglas y validaciones propias del concepto. Usar `enum`, clases de valor o tipos específicos. |
| 12 | **Repeated Switches (switch repetidos)** | La misma selección por tipo se repite en distintas partes del sistema. | Añadir un nuevo tipo obliga a modificar muchos `switch`. Considerar polimorfismo, Strategy o State. |
| 13 | **Loops (bucles)** | Bucles complejos que combinan filtrado, transformación y acumulación de datos. | Cuesta detectar la intención y las operaciones realizadas. En casos adecuados, usar operaciones de colección o pipelines (`filter`, `map`, `reduce`); no convertir todo bucle en streams por obligación. |
| 14 | **Lazy Element (elemento perezoso)** | Clase, método o módulo que apenas aporta comportamiento. | Añade estructura y navegación sin una responsabilidad real. Integrarlo en otro elemento o eliminarlo si no tiene valor. |
| 15 | **Speculative Generality (generalidad especulativa)** | Se crea una abstracción para posibles necesidades futuras que aún no existen. | Añade complejidad y caminos que el equipo debe mantener sin beneficio actual. Simplificar y aplicar YAGNI: no construir lo que no se necesita. |
| 16 | **Temporary Field (campo temporal)** | Un atributo solo tiene sentido durante algunas operaciones y queda vacío o inválido el resto del tiempo. | El estado de la clase es difícil de entender. Extraer un objeto de cálculo o mover el dato a un contexto específico. |
| 17 | **Message Chains (cadena de mensajes)** | Una línea navega por muchos objetos: `pedido.getCliente().getDireccion().getCiudad()`. | El consumidor conoce demasiados detalles internos y queda acoplado a la estructura. Encapsular la consulta o proporcionar una operación de mayor nivel. |
| 18 | **Middle Man (intermediario)** | Una clase delega casi todo a otra y no añade valor propio. | Multiplica saltos y dificulta encontrar la lógica real. Eliminar el intermediario o asignarle una responsabilidad auténtica. |
| 19 | **Insider Trading (intercambio excesivo de información interna)** | Clases o módulos conocen demasiados detalles privados de otros componentes. | Aumenta el acoplamiento y dificulta cambios independientes. Encapsular, reducir exposición y mover comportamiento relacionado. |
| 20 | **Large Class (clase grande)** | Una clase acumula muchos campos, métodos y responsabilidades. | Puede tener múltiples razones de cambio y ser difícil de probar. Aplicar `Extract Class`, separar responsabilidades y revisar cohesión. |
| 21 | **Alternative Classes with Different Interfaces (clases alternativas con interfaces distintas)** | Dos clases hacen prácticamente lo mismo, pero exponen métodos diferentes. | Los clientes deben conocer diferencias artificiales. Unificar nombres y contratos, o extraer una interfaz común cuando proceda. |
| 22 | **Data Class (clase de datos)** | Una clase contiene campos y getters/setters, pero casi no tiene comportamiento. | La lógica acaba dispersa en clases consumidoras. Considerar mover métodos junto a los datos, respetando si la clase debe ser solo un DTO. |
| 23 | **Refused Bequest (herencia rechazada)** | Una subclase hereda métodos o propiedades que no tienen sentido para ella. | La jerarquía no representa bien la relación entre tipos. Sustituir herencia por composición o replantear la jerarquía. |
| 24 | **Comments (comentarios)** | Comentarios que compensan nombres o estructuras confusas, o que repiten lo que el código ya expresa. | Pueden ocultar un diseño poco claro y quedar desactualizados. Mejorar nombres y estructura; conservar comentarios que expliquen el motivo, una restricción o una decisión no evidente. |

## 8.3. Relaciones entre smells

Algunos olores suelen aparecer en pareja:

- **Divergent Change** y **Shotgun Surgery:** en el primero, una clase cambia por demasiados motivos; en el segundo, un único motivo obliga a tocar demasiadas clases.
- **Message Chains** y **Middle Man:** una cadena expone demasiados detalles; un intermediario excesivo oculta demasiado mediante delegaciones inútiles.
- **Large Class**, **Long Function** y **Duplicated Code:** suelen revelar responsabilidades mal separadas o falta de abstracciones útiles.

## 8.4. ¿Deben eliminarse todos?

No. Un *smell* es una pista, no una sentencia. Una clase de datos puede ser correcta si es un DTO que transporta información. Un bucle simple puede ser más claro que un stream complejo. Una abstracción pequeña puede ser necesaria por motivos arquitectónicos aunque parezca un intermediario.

La decisión debe considerar la frecuencia de cambio, la complejidad del dominio, los riesgos y el valor real de la transformación. La mantenibilidad mejora cuando se corrigen los problemas que dificultan cambios reales, no cuando se persigue una estética uniforme.

---

# 9. Clean Code en equipos distribuidos

## 9.1. Conceptos base

Un **equipo distribuido** trabaja desde diferentes ciudades, países o zonas horarias y se comunica en gran medida mediante herramientas digitales. Esto reduce las oportunidades de resolver dudas de forma espontánea y hace más importante que el código, las decisiones y los procesos sean comprensibles sin depender de explicaciones orales.

Aplicar **Clean Code** en estos equipos significa acordar convenciones y automatizar su aplicación para que el estilo no dependa de las preferencias individuales. El objetivo es reducir fricción en la lectura y en las revisiones, no imponer una única forma de pensar.

## 9.2. Prácticas recomendadas

1. **Guía de estilo compartida:** definir nombres, formato, estructura de paquetes, tratamiento de excepciones, logging y convenciones de tests.
2. **Formateo automático:** usar un formatter común y una configuración versionada para evitar debates sobre espacios o saltos de línea.
3. **Análisis estático en CI:** ejecutar Checkstyle, PMD, SonarQube u otras reglas acordadas en cada pull request.
4. **Code review asíncrono:** describir el propósito del cambio, contexto, riesgos, pruebas ejecutadas y decisiones pendientes en la propia solicitud.
5. **Nombres y documentación claros:** utilizar nombres que se entiendan sin conocer al autor y documentar decisiones que no resulten obvias.
6. **Definition of Done:** incluir pruebas, análisis estático, revisión y actualización de documentación cuando corresponda.
7. **Pequeños cambios:** los pull requests pequeños son más fáciles de revisar a distancia y reducen el coste de coordinar a varias zonas horarias.
8. **Acuerdos arquitectónicos:** registrar decisiones relevantes en ADRs para evitar que el conocimiento quede en conversaciones privadas.

## 9.3. Herramientas que ayudan

- **Git:** historial, ramas y revisión de cambios.
- **Pull requests:** comentarios asociados a líneas concretas y aprobación antes de integrar.
- **Formatter y linter:** aplican automáticamente el formato y las reglas.
- **CI/CD:** comprueba que el código cumple las reglas en un entorno común.
- **Wiki o documentación versionada:** conserva arquitectura, estándares y procedimientos.
- **Plantillas de PR e issue:** recuerdan qué información debe incluir cada cambio.

### Ejemplo

Un equipo de Madrid, Ciudad de México y Varsovia acuerda usar un formatter Java, una configuración común de Checkstyle y una plantilla de pull request. Cada PR debe explicar el problema, la solución, el impacto y los tests ejecutados. De esta manera, una persona puede revisar el cambio cuando se conecta, sin depender de que el autor esté disponible en ese mismo horario.

## 9.4. Consistencia sin burocracia

No todas las decisiones necesitan una reunión ni una regla automática. Es conveniente automatizar lo objetivo —formato, imports, nombres y comprobaciones repetibles— y dejar la revisión humana para aspectos de diseño, legibilidad y requisitos. Las reglas deben ser conocidas, justificadas y revisables.

---

# 10. Documentación como código

## 10.1. Concepto base

**Documentation as Code (DaC)** es la práctica de tratar la documentación como parte del producto software: se escribe en formatos mantenibles, se almacena en control de versiones y se revisa mediante procesos similares a los del código. Esto permite que la documentación cambie junto a la funcionalidad y tenga historial, responsables y revisiones.

No significa que toda la documentación deba estar en comentarios dentro del código. Significa que las guías, diagramas, ejemplos y procedimientos pueden gestionarse con disciplina de ingeniería.

## 10.2. Ventajas

- El historial de Git permite saber quién modificó un documento y por qué.
- Las pull requests permiten revisar documentación junto con el cambio funcional.
- Se pueden ejecutar comprobaciones automáticas, como revisar enlaces, construir el sitio o validar ejemplos.
- Las ramas permiten preparar documentación para una versión futura.
- Se reducen las diferencias entre lo que hace el software y lo que explica el manual.

## 10.3. Herramientas habituales

| Herramienta | Qué hace | Cuándo conviene |
|---|---|---|
| **Docsify** | Genera un sitio de documentación a partir de Markdown y lo presenta en el navegador. No necesita generar previamente páginas HTML estáticas: carga y procesa los documentos de forma dinámica. | Proyectos pequeños o medianos que necesitan publicar documentación Markdown de manera sencilla. |
| **MkDocs** | Generador de sitios estáticos orientado a documentación. Usa archivos Markdown y configuración YAML; permite temas, extensiones y despliegue en distintos alojamientos. | Manuales técnicos versionados en el repositorio y documentación de proyectos. |
| **GitBook** | Plataforma para crear y publicar documentación, con editor visual y sincronización con repositorios Git. | Equipos que quieren combinar una experiencia editorial con un flujo Git y publicación de guías o referencias. |
| **README.md** | Documento inicial del repositorio. | Presentar propósito, requisitos, instalación, ejecución y enlaces esenciales. |
| **Javadoc** | Genera documentación de API Java desde comentarios estructurados. | Bibliotecas y contratos de clases o métodos públicos. |

MkDocs utiliza Markdown como formato fuente y una configuración YAML para construir un sitio estático [13]. Docsify presenta directamente los ficheros Markdown sin tener que construir previamente un conjunto de páginas HTML estáticas [14]. GitBook ofrece sincronización con repositorios Git para permitir flujos de trabajo de documentación como código [15].

## 10.4. Estructura de ejemplo

```text
proyecto/
├── README.md
├── mkdocs.yml
├── docs/
│   ├── index.md
│   ├── instalacion.md
│   ├── arquitectura.md
│   ├── api.md
│   ├── operaciones/
│   │   ├── despliegue.md
│   │   └── incidencias.md
│   └── decisiones/
│       ├── 0001-base-de-datos.md
│       └── 0002-autenticacion.md
└── src/
    └── ...
```

## 10.5. ¿Cómo mantenerla actualizada?

- Incluir actualización de documentación en la definición de terminado cuando el cambio la afecte.
- Revisar los enlaces y construir el sitio en CI.
- Mantener ejemplos ejecutables o comprobarlos cuando sea viable.
- Asignar responsables a guías críticas.
- Evitar duplicar la misma explicación en cinco páginas.
- Separar hechos estables de detalles que cambian por versión.

**Ejemplo:** al añadir una nueva variable de configuración a una API, la misma pull request actualiza el código, el README de instalación y la guía de despliegue. La revisión verifica los tres elementos antes de integrar el cambio.

---

# 11. Refactorización de código heredado (Legacy Code)

## 11.1. Conceptos base

**Legacy Code (código heredado)** suele referirse a código difícil de modificar con seguridad porque carece de pruebas, tiene dependencias fuertes o su comportamiento no está bien documentado. No tiene por qué ser antiguo: un programa reciente sin tests también puede ser código heredado en el sentido utilizado por Michael Feathers.

El principal problema es circular: para cambiar el código con seguridad necesitamos pruebas, pero para escribir pruebas quizá tengamos que modificar el código y romper dependencias. Feathers propone introducir puntos de separación y trabajar mediante pasos pequeños [16].

Una **seam (costura o punto de separación)** es un lugar en el que se puede alterar el comportamiento de un programa sin modificar directamente el código de ese lugar. Por ejemplo, sustituir una dependencia mediante una interfaz, un parámetro o una sobrescritura controlada.

## 11.2. Caracterization Tests

Una **prueba de caracterización** registra lo que el sistema hace actualmente, incluso si ese comportamiento parece extraño. No afirma que el comportamiento sea correcto desde el punto de vista del negocio; documenta lo que existe para poder detectar cambios accidentales.

Ejemplo: una función antigua calcula el descuento de una factura. Antes de modificarla, se ejecuta con varios valores y se guardan los resultados esperados. Si una refactorización cambia uno de esos resultados, el test avisa y el equipo decide si el cambio era intencionado o accidental.

## 11.3. Sprout Method

El **Sprout Method** consiste en añadir la nueva funcionalidad en un método nuevo, separado y testeable, y llamar a ese método desde el código antiguo en el punto adecuado. Se evita reescribir de golpe una función compleja que no tiene tests.

### Ejemplo

Una función heredada procesa pedidos y contiene cien líneas difíciles de modificar. Se necesita añadir una validación del límite de crédito. En vez de insertar más condiciones dentro del método gigante, se crea `validarLimiteCredito(pedido)`, se prueba de forma independiente y se añade una llamada en el punto donde debe ejecutarse.

```java
public void procesarPedido(Pedido pedido) {
    // Lógica heredada que se intenta tocar lo mínimo.
    validarLimiteCredito(pedido); // nueva lógica aislada y testeada
    // Continúa el procesamiento existente.
}

void validarLimiteCredito(Pedido pedido) {
    if (pedido.total().compareTo(pedido.cliente().limiteCredito()) > 0) {
        throw new LimiteCreditoExcedidoException();
    }
}
```

**Ventaja:** el código nuevo se puede probar con facilidad. **Límite:** la parte antigua sigue sin estar cubierta; el Sprout Method no convierte automáticamente todo el método heredado en código seguro.

## 11.4. Wrap Method

El **Wrap Method** añade comportamiento antes o después de un método existente sin introducir toda la nueva lógica dentro de su implementación. Habitualmente se renombra la implementación antigua y se crea un método con el nombre original que coordina la llamada al método antiguo y al nuevo comportamiento.

### Ejemplo conceptual

```java
public void guardarPedido(Pedido pedido) {
    validarPedido(pedido);       // comportamiento nuevo
    guardarPedidoAnterior(pedido); // implementación existente encapsulada
    publicarEvento(pedido);      // comportamiento nuevo posterior
}

private void guardarPedidoAnterior(Pedido pedido) {
    // Código original de persistencia.
}
```

La idea es mantener el comportamiento anterior encapsulado y añadir la nueva responsabilidad alrededor. Hay que tener cuidado con el orden, las excepciones y los efectos secundarios: ejecutar la publicación antes de que la transacción se confirme podría producir inconsistencias.

## 11.5. Otras técnicas útiles

- **Sprout Class:** colocar la nueva responsabilidad en una clase separada y testeable.
- **Wrap Class:** envolver una clase heredada para añadir comportamiento o adaptar su interfaz; suele relacionarse con Decorator o Adapter.
- **Extract Interface:** definir una interfaz pequeña para poder sustituir una dependencia concreta.
- **Parameterize Constructor:** recibir la dependencia por constructor en lugar de crearla internamente.
- **Introduce Seam:** localizar un punto donde un colaborador pueda sustituirse por un doble de prueba.
- **Strangler Fig:** migrar progresivamente una aplicación antigua desviando funcionalidades concretas a una implementación nueva.

## 11.6. Estrategia recomendada

1. Elegir una zona pequeña que vaya a cambiar.
2. Entender su comportamiento y sus dependencias.
3. Crear pruebas de caracterización si es posible.
4. Introducir una seam para aislar servicios externos, reloj, base de datos o sistema de archivos.
5. Escribir la nueva lógica fuera del bloque más peligroso (Sprout o Wrap).
6. Añadir pruebas y migrar progresivamente.
7. Eliminar código antiguo solo cuando se haya comprobado que no se utiliza.

**Conclusión:** no es necesario limpiar todo el sistema heredado antes de entregar una mejora. Es más realista crear zonas nuevas, testeables y separadas, y ampliar gradualmente el área que puede modificarse con seguridad.

---

# 12. Metodologías ágiles y refactorización

## 12.1. Conceptos base

**Scrum** organiza el trabajo en Sprints de duración fija, con un objetivo y un incremento potencialmente entregable. El equipo selecciona trabajo, lo desarrolla, inspecciona resultados y adapta su planificación.

**Kanban** gestiona el flujo continuo de trabajo mediante visualización, límites al trabajo en curso, políticas explícitas y revisión del flujo. Su objetivo es mejorar la entrega y el funcionamiento del sistema de trabajo.

La **refactorización** es una actividad técnica que puede formar parte del trabajo necesario para entregar una funcionalidad, corregir un defecto o reducir un riesgo. No tiene por qué ser una fase independiente al final del proyecto.

## 12.2. Cómo integrarla en Scrum

En Scrum, la refactorización puede incorporarse al trabajo de cada Sprint. Por ejemplo, una historia para añadir pagos con tarjeta puede incluir la separación de la lógica de pagos, la creación de pruebas y la eliminación de duplicación que impide introducir la nueva modalidad.

También puede haber elementos explícitos en el Product Backlog para problemas técnicos que no están asociados a una funcionalidad visible, como actualizar una biblioteca, dividir un módulo o reducir deuda de una zona crítica. El equipo debe explicar el riesgo o el beneficio para que el Product Owner pueda priorizarlo.

La **Definition of Done** (Definición de Terminado) establece las condiciones de calidad que debe cumplir un incremento. Puede incluir pruebas, revisión, análisis estático, documentación y ausencia de defectos críticos. Scrum.org describe la Definition of Done como una descripción formal del estado del incremento cuando alcanza las medidas de calidad requeridas [17].

## 12.3. Cómo integrarla en Kanban

En Kanban, las tareas de refactorización se visualizan en el tablero junto con las demás. Pueden existir clases de servicio o tipos de trabajo específicos, límites WIP y políticas para reservar capacidad a mantenimiento o calidad.

Ejemplo de flujo: `Pendiente → Análisis → En desarrollo → Revisión → Pruebas → Hecho`. Una tarea de refactorización debe cumplir los mismos criterios acordados para revisión y pruebas, sin quedar escondida como trabajo invisible.

## 12.4. ¿Es viable dedicar tiempo explícito a refactorizar en los Sprints?

Sí. Es viable y, en proyectos con vida prolongada, suele ser necesario. El equipo puede reservar capacidad de forma periódica o registrar tareas de refactorización en el backlog. La cantidad debe basarse en el estado del producto, el riesgo y el coste de mantenimiento, no en un porcentaje universal.

No obstante, separar siempre la refactorización en un “Sprint de limpieza” puede ser contraproducente: durante ese periodo no se entrega valor funcional y es posible que las mejoras se acumulen de nuevo. Suele ser mejor mejorar el diseño cerca del código que se está modificando, sin descuidar tareas técnicas más amplias que necesiten planificación específica.

### Ejemplo

Para añadir un nuevo tipo de informe, el equipo necesita modificar una clase de 800 líneas que mezcla datos, cálculos y formato. Decide dedicar parte de la tarea a extraer el cálculo en un servicio testeable. El trabajo se incluye en la estimación de la historia porque es necesario para implementar la funcionalidad de forma segura.

**Idea clave:** en Agile la calidad técnica no es una actividad opcional posterior a la entrega. La refactorización forma parte del mantenimiento continuo y de la capacidad del equipo para seguir entregando valor.

---

# 13. Magic Numbers y programación defensiva

## 13.1. Conceptos base

Un **Magic Number** (número mágico) es un valor numérico escrito directamente en el código cuyo significado no resulta evidente. Por ejemplo, `if (edad >= 18)` tiene un significado relativamente claro, pero `if (estado == 4)` puede no explicar qué representa el número 4.

La **programación defensiva** consiste en diseñar el software para detectar o controlar entradas inesperadas, estados inválidos y fallos de dependencias, sin asumir que todos los datos serán siempre correctos. No implica llenar el programa de comprobaciones redundantes, sino validar los límites de confianza y mantener invariantes importantes.

## 13.2. Estrategias para eliminar Magic Numbers

### A. Usar constantes con nombre

```java
private static final int EDAD_MINIMA_LEGAL = 18;

if (edad >= EDAD_MINIMA_LEGAL) {
    permitirAcceso();
}
```

El nombre aporta intención, permite reutilizar el valor y facilita cambiarlo en un único lugar. En Java, las constantes compartidas suelen declararse con `static final` si realmente son valores de clase.

### B. Usar enums para conjuntos cerrados de opciones

```java
enum EstadoPedido {
    PENDIENTE,
    PAGADO,
    ENVIADO,
    CANCELADO
}

if (pedido.getEstado() == EstadoPedido.PAGADO) {
    prepararEnvio();
}
```

Un `enum` es preferible a códigos como `1`, `2`, `3` cuando representan un conjunto fijo de estados. Evita valores inválidos y mejora la legibilidad.

### C. Usar tipos de dominio

Si el número representa una unidad o concepto especializado, puede convenir un objeto de valor, por ejemplo `PorcentajeDescuento`, `DistanciaKm` o `PlazoDias`. Así se pueden centralizar las validaciones y evitar mezclar magnitudes incompatibles.

### D. Configuración externa

Un valor debe estar en un archivo de configuración, variable de entorno o servicio de configuración cuando pueda cambiar entre entornos o deba ajustarse sin recompilar el programa.

Ejemplo: URL de una API, tamaño máximo de carga, número de reintentos o límite de conexiones. No es necesario recompilar para usar valores diferentes en desarrollo, pruebas y producción.

## 13.3. ¿Cuándo usar configuración externa?

Conviene usarla cuando:

- El valor cambia según el entorno: desarrollo, preproducción y producción.
- Operaciones necesita modificarlo sin generar una nueva versión.
- Es una política configurable, como un timeout o límite de peticiones.
- El valor puede variar durante la vida del servicio y no forma parte de las reglas inmutables del dominio.

No conviene externalizar todo. Una regla estructural del dominio, como que un mes tiene doce meses, no debería estar en un fichero editable por despliegue. Tampoco se deben almacenar secretos sensibles en archivos versionados; deben utilizarse gestores de secretos o mecanismos seguros de configuración.

## 13.4. Validación defensiva

Los valores configurables también necesitan validación:

```java
if (timeoutSegundos <= 0 || timeoutSegundos > 120) {
    throw new IllegalArgumentException("Timeout fuera de rango");
}
```

La validación debe realizarse en límites de confianza: datos recibidos de usuarios, servicios externos, ficheros, variables de entorno o bases de datos. Es preferible utilizar listas permitidas (*allowlists*), validar tipo, longitud y rango, y rechazar entradas inválidas antes de usarlas.

**Conclusión:** sustituir valores sin significado por constantes, enums o tipos de dominio mejora la legibilidad y reduce errores. La configuración externa debe reservarse para decisiones que realmente necesitan variar por entorno u operación, y siempre debe validarse.

---

# 14. Clean Code y seguridad

## 14.1. Conceptos base

La **seguridad del software** consiste en proteger la confidencialidad, integridad y disponibilidad de la información y de los servicios. Una **vulnerabilidad** es un defecto que puede ser aprovechado para producir un comportamiento no autorizado o dañino.

Clean Code y seguridad están relacionados porque un código claro y modular permite revisar mejor las operaciones sensibles, entender los flujos de datos y localizar las validaciones. Sin embargo, un código limpio no garantiza que sea seguro: la seguridad requiere controles específicos, bibliotecas adecuadas, pruebas, configuración correcta y revisión de amenazas.

## 14.2. Cómo ayudan los principios de Clean Code

- **Nombres claros:** hacen más visible si una función valida, autoriza, cifra, consulta o modifica datos. Un método llamado `validarPermisoDeAdmin()` comunica mejor su propósito que `check1()`.
- **Métodos pequeños y una responsabilidad:** permiten revisar por separado la autenticación, autorización, validación y acceso a datos.
- **Código expresivo:** reduce condiciones ambiguas que pueden ocultar errores de lógica.
- **Encapsulación:** limita los puntos desde los que se puede modificar información sensible.
- **Dependencias explícitas:** facilitan sustituir servicios externos, auditar su uso y probar controles de seguridad.
- **Manejo coherente de errores:** evita que excepciones filtren detalles internos o que un fallo de seguridad termine concediendo acceso.

## 14.3. Ejemplo: evitar SQL Injection

**Código inseguro:**

```java
String sql = "SELECT * FROM usuarios WHERE nombre = '" + nombre + "'";
Statement st = connection.createStatement();
ResultSet rs = st.executeQuery(sql);
```

Si `nombre` contiene texto malicioso, puede alterar la consulta. El problema no se soluciona renombrando variables ni dividiendo el método; hace falta una medida de seguridad específica.

**Código mejorado con consulta parametrizada:**

```java
String sql = "SELECT * FROM usuarios WHERE nombre = ?";
PreparedStatement ps = connection.prepareStatement(sql);
ps.setString(1, nombre);
ResultSet rs = ps.executeQuery();
```

El parámetro se trata como dato y no como parte ejecutable de la consulta. La legibilidad también ayuda a reconocer la separación entre la consulta y la entrada del usuario.

## 14.4. Prácticas de seguridad que deben acompañar a Clean Code

1. **Validar entradas en el servidor:** comprobar tipo, formato, longitud y rango de los datos no confiables.
2. **Codificar las salidas según el contexto:** HTML, JavaScript, URL o SQL necesitan tratamientos diferentes; no existe una limpieza universal.
3. **Usar consultas parametrizadas:** evitar concatenar datos no confiables en sentencias SQL.
4. **Aplicar autenticación y autorización:** comprobar quién es el usuario y qué operaciones puede realizar; ocultar un botón en la interfaz no basta.
5. **Principio de mínimo privilegio:** conceder a cada componente únicamente los permisos imprescindibles.
6. **Gestionar errores de forma segura:** no revelar contraseñas, tokens, consultas o trazas internas a usuarios finales.
7. **Proteger secretos:** no guardar credenciales en el repositorio ni imprimirlas en los logs.
8. **Registrar eventos importantes:** sin exponer información sensible y evitando la inyección de logs.
9. **Mantener dependencias actualizadas:** revisar vulnerabilidades conocidas en bibliotecas externas.
10. **Probar controles de seguridad:** incluir pruebas de autorización, validaciones, entradas malformadas y casos de abuso.

OWASP recomienda validar entradas no confiables, usar listas permitidas, validar tipos y rangos, y aplicar codificación de salida según el contexto [18]. Su guía de revisión de código seguro incluye, entre otras prácticas, consultas parametrizadas, controles de autenticación y gestión de errores [19].

## 14.5. ¿Puede el código limpio prevenir vulnerabilidades?

Puede ayudar a prevenir algunas vulnerabilidades indirectamente porque facilita identificar errores y revisar zonas delicadas. También puede reducir fallos derivados de condiciones confusas, responsabilidades mezcladas o validaciones duplicadas. Pero no reemplaza las medidas de seguridad.

Por ejemplo, un método pequeño y bien nombrado que construye una consulta SQL puede seguir siendo vulnerable si concatena la entrada del usuario. Para evitarlo necesita utilizar parámetros. De igual manera, un sistema perfectamente formateado puede tener un control de autorización incorrecto.

**Conclusión:** Clean Code facilita escribir y auditar código seguro, pero no es por sí mismo una defensa contra ataques. La seguridad debe formar parte del diseño, implementación, revisión, pruebas y despliegue.

---

# 15. Resumen de conceptos clave

| Concepto | Definición breve | Qué recordar |
|---|---|---|
| Refactorización | Cambiar la estructura interna sin cambiar el comportamiento observable. | Pasos pequeños y pruebas frecuentes. |
| Deuda técnica | Coste futuro producido por decisiones que dificultan cambios. | Se acumula y genera intereses en forma de más esfuerzo. |
| Clean Code | Código fácil de comprender, probar y modificar. | Claridad, nombres, cohesión y simplicidad. |
| Javadoc | Documentación de API Java generada desde comentarios estructurados. | Contratos de métodos, parámetros, retornos y excepciones. |
| Documentación externa | Guías de uso, arquitectura, instalación y operaciones. | Complementa Javadoc; no lo sustituye. |
| Patrón de refactorización | Transformación concreta que mejora la estructura. | Extract Method, Rename, Move Method. |
| Patrón GoF | Solución de diseño reutilizable para problemas frecuentes. | Strategy, Factory, Observer, Decorator, etc. |
| Análisis estático | Inspección del código sin ejecutarlo. | Detecta señales; el equipo decide qué corregir. |
| Prueba de regresión | Verifica que comportamientos anteriores siguen funcionando. | Red de seguridad para refactorizar. |
| Profiling | Medición detallada del rendimiento en ejecución. | Medir antes de optimizar. |
| Pattern Matching | Comprobar patrones y extraer valores de forma segura. | Menos casts y condicionales repetitivos. |
| Code Smell | Señal de posible problema de diseño. | Pista, no prueba de que exista un defecto. |
| Documentation as Code | Gestionar documentación con flujos de ingeniería y control de versiones. | Revisar y publicar documentación junto al código. |
| Legacy Code | Código difícil de cambiar con seguridad, a menudo por falta de tests. | Caracterization tests, seams, Sprout y Wrap. |
| Magic Number | Valor literal cuyo significado no es evidente. | Constantes, enums y tipos de dominio. |
| Programación defensiva | Controlar entradas y estados inesperados en límites relevantes. | Validar datos no confiables y fallar de forma segura. |

## Preguntas de repaso rápido

1. ¿Cuál es la diferencia entre refactorizar y añadir una funcionalidad nueva?
2. ¿Por qué una caída de *code smells* no demuestra por sí sola que se haya reducido toda la deuda técnica?
3. ¿Qué información debe ir en Javadoc y cuál en una guía de arquitectura?
4. ¿Cómo puede una refactorización llevar a aplicar el patrón Strategy?
5. ¿Qué diferencia hay entre PMD, Checkstyle y SpotBugs?
6. ¿Por qué una suite de tests permite refactorizar en pasos pequeños?
7. ¿Qué debe hacerse antes de optimizar un método que parece lento?
8. ¿Qué características de Pattern Matching quedaron definitivas en Java 21?
9. ¿Por qué un Data Class no siempre es un problema?
10. ¿Qué ventajas ofrece Docs as Code al actualizar una API?
11. ¿Qué diferencia hay entre Sprout Method y Wrap Method?
12. ¿Cómo puede formar parte la refactorización de un Sprint?
13. ¿Cuándo debería un valor estar en configuración externa?
14. ¿Por qué Clean Code facilita la seguridad, pero no la garantiza?

---

# 16. Fuentes y lecturas recomendadas

Las fuentes se han seleccionado para respaldar los conceptos y las características técnicas descritas. En particular, la tabla de evolución de Java se basa en la documentación oficial de Oracle correspondiente a Java 27, disponible en noviembre de 2026.

1. **Martin Fowler — Refactoring: Improving the Design of Existing Code.** Explicación de la refactorización como transformaciones pequeñas que preservan el comportamiento.  
   https://martinfowler.com/books/refactoring.html
2. **SonarSource — Understanding measures and metrics (SonarQube 2026.1).** Métricas de calidad, complejidad, cobertura, duplicación, mantenibilidad y código nuevo.  
   https://docs.sonarsource.com/sonarqube-server/2026.1/user-guide/code-metrics/metrics-definition
3. **Oracle — The `javadoc` Command (JDK 25).** Generación de documentación HTML desde comentarios de Java.  
   https://docs.oracle.com/en/java/javase/25/docs/specs/man/javadoc.html
4. **PMD — Java Rules.** Catálogo de reglas para análisis estático de Java.  
   https://pmd.github.io/pmd/pmd_rules_java.html
5. **Checkstyle — Standard Checks.** Reglas de estilo, nombres, estructura, imports y documentación.  
   https://checkstyle.org/checks
6. **SpotBugs — Find Bugs in Java Programs.** Análisis estático de bytecode para identificar patrones de errores.  
   https://spotbugs.github.io/
7. **JetBrains — IntelliJ IDEA Code Editing / Refactorings.** Inspecciones, ayudas y refactorizaciones integradas en el IDE.  
   https://www.jetbrains.com/help/idea/code-editing.html
8. **Engineering at Meta — The Mature Optimization Handbook.** Contexto de la cita de Donald Knuth sobre optimización prematura.  
   https://engineering.fb.com/2013/11/12/core-infra/the-mature-optimization-handbook/
9. **Oracle — Troubleshoot Performance Issues Using Flight Recorder (JDK 25).** Profiling de CPU, bloqueos, I/O, red y garbage collection.  
   https://docs.oracle.com/en/java/javase/25/troubleshoot/troubleshoot-performance-issues-using-jfr.html
10. **Oracle — Java Language Changes by Release (JDK 27).** Evolución oficial de características del lenguaje Java, incluidos patrones y versiones preview.  
    https://docs.oracle.com/en/java/javase/27/language/java-language-changes-release.html
11. **Oracle — JDK 27 Release Notes.** Características de Java 27 y estado preview de patrones para tipos primitivos.  
    https://www.oracle.com/java/technologies/javase/27-relnote-issues.html
12. **Martin Fowler y Kent Beck — Refactoring, 2nd Edition, capítulo 3: Bad Smells in Code.** Taxonomía de los 24 code smells.  
    https://www.informit.com/articles/article.aspx?p=2952392&seqNum=18
13. **MkDocs — Project Documentation with Markdown.** Documentación basada en Markdown y generación de sitios estáticos.  
    https://www.mkdocs.org/
14. **Docsify — Documentation Site Generator.** Presentación dinámica de ficheros Markdown como sitio de documentación.  
    https://docsify.js.org/
15. **GitBook — Documentation.** Publicación de documentación y sincronización con repositorios Git.  
    https://gitbook.com/docs/
16. **Michael C. Feathers — Working Effectively with Legacy Code.** Técnicas para trabajar con código sin pruebas, incluida la introducción de nuevas funcionalidades con Sprout y Wrap.  
    https://www.oreilly.com/library/view/working-effectively-with/0131177052/toc.html
17. **Scrum.org — Scrum Glossary: Definition of Done.** Condiciones de calidad del incremento.  
    https://www.scrum.org/Resources/Scrum-Glossary
18. **OWASP — Secure Coding Practices Quick Reference Guide.** Validación, codificación de salida, autenticación, control de acceso, errores y protección de datos.  
    https://owasp.github.io/www-project-secure-coding-practices-quick-reference-guide/stable/en/02-checklist/
19. **OWASP — Secure Code Review Cheat Sheet.** Pautas de revisión de validación, SQL, autenticación, sesiones y errores.  
    https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html

---

**Fin de los apuntes.**
