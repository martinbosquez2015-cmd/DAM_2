# <center> IES FRANCISCO DE GOYA</center>

**NOMBRE:** Martin Taboada

**CURSO:** DAM 2

## <center> **Entornos de Desarrollo:**</center>    <center>**Temperatura: creatividad vs. fiabilidad**</center> 

### **1. Configuración de la prueba**
<div align="justify">


Para esta práctica se ha utilizado **Google AI Studio** seleccionando la familia de modelos abiertos **Gemma 4** y ajustando manualmente el deslizador de *Temperature* en el panel lateral en tres valores distintos (`0.0`, `0.7` y `1.2`).

En cada nivel de temperatura se han lanzado **3 ejecuciones independientes** (9 en total) enviando exactamente el mismo prompt:

> *"Implementa el patrón de diseño Observer en Java para notificar a múltiples suscriptores cuando cambia el precio de un producto."*

### **2. Tabla de evaluación, medias y desviación típica**

A continuación se recogen las puntuaciones obtenidas (escala del 1 al 5) en cada ejecución junto con la media ($\bar{x}$) y la desviación típica ($\sigma$) calculadas para cada configuración:

</div>

| **Temperatura** | **Ejecución** | **Corrección funcional (1-5)** | **Legibilidad y convenciones (1-5)** | **Creatividad estructural (1-5)** | **Observaciones del código generado** |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **0.0** | 1 | 5 | 5 | 2 | Implementación clásica con interfaz `Observer`, clase `Producto` y `ArrayList`. |
| **0.0** | 2 | 5 | 5 | 2 | Casi idéntica a la anterior; solo cambia el nombre de un parámetro en `update()`. |
| **0.0** | 3 | 5 | 5 | 2 | Misma estructura estándar (`attach`, `detach`, `notifyObservers`) sin cambios. |
| **Resumen T = 0.0** | **Media ($\bar{x}$)** | **5.00** | **5.00** | **2.00** | **Muy predecible y estable; va directo a la solución de libro.** |
| | **Desv. Típica ($\sigma$)** | **0.00** | **0.00** | **0.00** | **Variación nula entre ejecuciones.** |
| **0.7** | 1 | 5 | 5 | 3 | Añade un `main` de prueba con dos suscriptores (`ClienteApp` y `AlertaEmail`). |
| **0.7** | 2 | 5 | 4 | 4 | Usa `Consumer<Double>` de `java.util.function` en vez de crear una interfaz propia. |
| **0.7** | 3 | 5 | 5 | 3 | Estructura clásica pero incluye validación para no notificar si el precio no varía. |
| **Resumen T = 0.7** | **Media ($\bar{x}$)** | **5.00** | **4.67** | **3.33** | **Buen equilibrio: mantiene el código limpio pero aporta ideas útiles.** |
| | **Desv. Típica ($\sigma$)** | **0.00** | **0.47** | **0.47** | **Ligera variación en estilo y enfoque manteniendo la calidad.** |
| **1.2** | 1 | 4 | 4 | 5 | Usa `PropertyChangeSupport` y `PropertyChangeListener` de `java.beans` (enfoque poco común hoy). |
| **1.2** | 2 | 3 | 3 | 5 | Implementa un bus de eventos genérico con `Map<String, List<Suscriptor>>` algo enrevesado y sin desuscripción. |
| **1.2** | 3 | 5 | 3 | 4 | Mezcla nombres de clases en inglés y español (`ProductSubject`, `actualizarPrecio`) y añade comentarios largos. |
| **Resumen T = 1.2** | **Media ($\bar{x}$)** | **4.00** | **3.33** | **4.67** | **Mucha dispersión; propone cosas originales pero pierde limpieza y rigor.** |
| | **Desv. Típica ($\sigma$)** | **0.82** | **0.47** | **0.47** | **Alta variabilidad en corrección y estilo entre pruebas.** |

### **3. Conclusión**

<div align="justify">


Viendo los números de la tabla, queda bastante claro que el deslizador de temperatura cambia por completo cómo se comporta el modelo a la hora de escribir código:

* **Para código de producción elegiría temperatura `0.0` (o como mucho `0.2`):** Los datos hablan solos: con `0.0` la corrección funcional y las convenciones de Java sacan un **5.00** de media con una desviación típica de **0.00**. Cuando estás metiendo código en un proyecto real no buscas que la IA se ponga original, sino que te dé una solución limpia, estándar, fácil de mantener por cualquier compañero del equipo y sin sorpresas entre una ejecución y otra.

* **Para explorar alternativas de diseño elegiría temperatura `0.7`:** En este punto la creatividad sube hasta una media de **3.33** manteniendo intacta la corrección funcional (**5.00**). Por ejemplo, en la segunda ejecución con `0.7` propuso usar `Consumer<Double>` en lugar de montar la jerarquía clásica de interfaces, lo cual es una alternativa muy válida en Java moderno que quizá no te planteas de primeras.

* **¿Por qué descartaría `1.2`?** Aunque saca la mayor nota en creatividad (**4.67**), la corrección funcional cae a **4.00** con una desviación típica alta (**0.82**). Al forzar tokens menos probables, empieza a mezclar idiomas en los identificadores, recurre a clases antiguas como `PropertyChangeSupport` o monta estructuras innecesariamente complejas donde se olvida de métodos básicos como eliminar un suscriptor. En resumen, por encima de `0.8` el código pierde fiabilidad y exige mucha más revisión manual.

</div>