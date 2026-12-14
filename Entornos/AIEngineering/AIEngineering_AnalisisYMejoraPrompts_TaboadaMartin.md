# <center> IES FRANCISCO DE GOYA</center>

**NOMBRE:** Martin Taboada

**CURSO:** DAM 2

## <center> **Entornos de Desarrollo:**</center>    <center>   **Análisis y mejora de prompts para desarrollo**</center> 

### __Prompt A: "Arregla este código." *[200 líneas pegadas sin contexto adicional]*__
<div align="justify">

*(Nota: Para este caso se toma como base el código de la aplicación Android `SmartCalc` en Kotlin compuesto por las clases `MotorCalculadora` y `MainActivity`, que suman unas 200 líneas. El proyecto donde se encuentran las líneas de código se puede apreciar en [github](https://github.com/martinbosquez2015-cmd/SmartCalc)).*

**- (a) Principios que se están ignorando:**

* **Dar contexto explícito:** Pegar las dos clases juntas (`MotorCalculadora` y `MainActivity`) sin explicar el proyecto, la versión de Kotlin o Android, ni cuál es el fallo concreto obliga al modelo a adivinar qué se considera un error. Por ejemplo, en `MotorCalculadora`, si el usuario pulsa `deleteLast()` sobre un número negativo de un solo dígito (como `"-5"`), el resultado queda en `"-"` suelto, o si pulsa `calculate()` tras una división por cero, `expression` muestra `"5.0 ÷ 0.0 ="` mientras `currentInput` devuelve `"Error: Div por 0"`. Sin especificar qué comportamiento falla, el asistente puede ponerse a tocar la interfaz en `MainActivity` en lugar de revisar la lógica del motor.
* **Minimizar y acotar el contexto (evitar ruido y saturación):** Enviar `MainActivity` completa cuando el problema está aislado en la lógica de negocio de `MotorCalculadora` introduce tokens innecesarios que dispersan la atención del modelo y aumentan el riesgo de recibir cambios no deseados en el `ViewBinding` o los listeners de la vista.
* **Especificar formato y restricciones:** No aclara si se busca únicamente localizar el bug, obtener el método corregido o reescribir las dos clases enteras.

**- (b) Prompt reescrito:**
</div>


> "Estoy desarrollando una calculadora básica en Android nativo con Kotlin (minSdk 24) utilizando `ViewBinding` en la vista y una clase separada `MotorCalculadora` para la lógica de estado. En `MotorCalculadora`, cuando el número en pantalla es negativo de un solo dígito (por ejemplo, `"-5"`) y el usuario pulsa el botón de borrar (`deleteLast()`), `currentInput` se queda con el signo `"-"` suelto, provocando que `toDouble()` falle o tome `0.0` al operar después. Además, tras una división por cero en `calculate()`, `hasError` pasa a `true` pero el flujo no queda bloqueado de forma consistente si se pulsa `toggleSign()`. 
> Analiza únicamente los métodos `deleteLast()`, `calculate()` y `toggleSign()` de `MotorCalculadora` (adjuntos a continuación, omitiendo `MainActivity` porque la vista funciona bien). Indica qué está fallando en cada caso límite y devuélveme solo esos tres métodos corregidos en Kotlin, manteniendo los nombres de propiedades actuales (`currentInput`, `hasError`) y sin añadir dependencias externas. "

---

### **Prompt B: "Haz que la aplicación sea más rápida."**

**- (a) Principios que se están ignorando:**
<div align="justify">


* **Dar contexto explícito:** No especifica el lenguaje, el tipo de aplicación (móvil, web, escritorio, API), la arquitectura ni qué parte concreta va lenta (carga inicial, consultas a base de datos, renderizado de listas o consumo de memoria).
* **Descomponer problemas complejos (Problema $\rightarrow$ Escenario $\rightarrow$ Solución):** Es una orden demasiado general. Al no aportar código ni métricas de rendimiento, el modelo solo puede responder con recomendaciones genéricas que probablemente no apliquen al proyecto real.

**- (b) Prompt reescrito:**

</div>


> "Tengo un endpoint REST en Spring Boot 3.2 con Java 21 que tarda alrededor de 4 segundos en responder cuando consulta un listado de 10.000 clientes en PostgreSQL usando Spring Data JPA. 
>
> Te adjunto el código de `ClienteController`, `ClienteService` y `ClienteRepository` (con datos anonimizados). Analiza el flujo siguiendo esta estructura: qué cuello de botella ocurre (por ejemplo, consultas N+1 o falta de paginación), en qué escenario se manifiesta y cómo solucionarlo. Propón el código optimizado manteniendo JPA y sin cambiar la estructura de respuesta JSON del endpoint. "

---

### **Prompt C: "Escribe tests para mi clase UserService."**

**- (a) Principios que se están ignorando:**
<div align="justify">


* **Dar contexto explícito:** No adjunta la implementación de `UserService` ni indica qué librerías de testing utiliza el proyecto (JUnit 4 o JUnit 5, Mockito, AssertJ). Sin el código fuente, el modelo inventará métodos y dependencias que no existen.
* **Definir casos límite y comportamiento esperado:** No detalla qué escenarios deben validarse (registro correcto, correo duplicado, parámetros nulos, usuario inexistente).
* **Enseñar el formato con un ejemplo (*Few-shot prompting*):** No muestra la convención de nombres ni la estructura que siguen los tests del resto del repositorio.
</div>


**- (b) Prompt reescrito:**

> "Necesito pruebas unitarias para la siguiente clase `UserService` en Java 17 utilizando JUnit 5 y Mockito para simular la dependencia `UserRepository`. 
>
> Sigue exactamente esta convención de nomenclatura y estructura AAA (Arrange-Act-Assert) para cada método de prueba:
> ```java
> @Test
> void registrarUsuario_CuandoEmailYaExiste_LanzaEmailDuplicadoException() { ... }
> ``` 
>
> Cubre tanto el caso de éxito al dar de alta un usuario válido como los casos límite: email ya registrado, contraseña vacía y objeto `User` nulo. Devuelve únicamente el código de la clase `UserServiceTest` listo para compilar, sin explicaciones previas. 
---

### **Prompt D: "Explícame los streams de Java."**

<div align="justify">


**- (a) Principios que se están ignorando:**

* **Especificar formato y alcance:** Pedir una explicación abierta sin marcar extensión ni profundidad suele generar respuestas interminables llenas de teoría interna que no se necesita en ese momento.
* **Dar contexto explícito:** No indica el nivel técnico de quien pregunta ni el objetivo práctico para el que necesita usar la herramienta.

**- (b) Prompt reescrito:**

</div>

> "Soy estudiante de 2º de DAM y ya manejo con soltura los bucles tradicionales, las colecciones (`List`, `Map`) y las expresiones lambda básicas en Java 17. 
>
> Explícame de forma práctica cómo encadenar operaciones intermedias (`filter`, `map`, `sorted`) y terminales (`toList`, `forEach`) con la API Stream. Usa un único ejemplo claro sobre una lista de objetos `Producto` (con atributos `nombre`, `categoria` y `precio`), evita entrar en streams paralelos o detalles internos de la JVM y limita la respuesta a tres párrafos cortos más el bloque de código comentado. "

---

### **Prompt E: "Haz un CRUD."**
<div align="justify">


**- (a) Principios que se están ignorando:**

* **Dar contexto explícito:** Es una petición totalmente incompleta: no indica el lenguaje de programación, la entidad a gestionar, el tipo de aplicación (consola, API REST, Android) ni si lleva persistencia en base de datos o en memoria.
* **Especificar arquitectura, restricciones y manejo de errores:** No aclara qué patrones seguir, qué dependencias se permiten ni cómo debe reaccionar el código cuando se intenta consultar o borrar un registro que no existe.

**- (b) Prompt reescrito:**

</div>

> "Implementa un CRUD en Java 21 para gestionar una entidad `Libro` (campos: `Long id`, `String titulo`, `String autor` y `int anioPublicacion`). 
>
> Desarrolla únicamente la clase `LibroService` almacenando los registros en un `HashMap<Long, Libro>` en memoria, sin usar Spring, bases de datos ni librerías externas. Debe incluir métodos para crear, buscar por `id`, listar todos, actualizar y eliminar. Si se intenta obtener, actualizar o borrar un `id` inexistente, lanza `NoSuchElementException`; si se intenta crear un libro nulo o con título en blanco, lanza `IllegalArgumentException`. Entrega solo las clases `Libro` y `LibroService`. "