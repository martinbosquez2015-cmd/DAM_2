# <center> IES FRANCISCO DE GOYA</center>

**NOMBRE:** Martin Taboada

**CURSO:** DAM 2

## <center> **Entornos de Desarrollo:**</center>    <center>      **El Coste del Contexto** </center>

### **1. Preparación y código base utilizado**

<div align="justify">

Para llevar a cabo esta prueba se ha tomado como base el código de la aplicación Android `SmartCalc` (escrito en Kotlin, con alrededor de 200 líneas entre la lógica de negocio de `MotorCalculadora` y la vista de `MainActivity`). Dentro del proyecto, la consulta se centra en el método `deleteLast()`, el cual presenta un bug menor cuando el número introducido en pantalla es negativo y tiene un solo dígito (por ejemplo, `"-5"`): al borrar el último carácter, `currentInput` se queda únicamente con el signo `"-"` suelto en lugar de restablecerse a `"0"`.

**Consulta formulada en las tres variantes:**

</div>

> *"¿Qué hace el método `deleteLast` y cómo podrías mejorarlo?"*

**Fragmento del método analizado (Variante A):**

```kotlin
fun deleteLast() {
    if (hasError) {
        clear()
        return
    }
    if (currentInput.length > 1) {
        currentInput = currentInput.dropLast(1)
    } else {
        currentInput = "0"
    }
}
```

**Firma del método (Variante C):**

```kotlin
fun deleteLast()
```

---

### **2. Tabla comparativa de los tres resultados**

| **Criterio evaluado** | **Variante A: Solo el método (11 líneas)** | **Variante B: Código completo de SmartCalc (~200 líneas)** | **Variante C: Solo la firma (1 línea)** |
| :--- | :--- | :--- | :--- |
| **¿Respondió correctamente a la pregunta?** | **Sí, aunque de forma parcial.** Explicó bien el funcionamiento lineal del método (comprueba `hasError`, llama a `clear()` o recorta el último carácter con `dropLast(1)`) y detectó el bug del signo negativo suelto (`"-"`). Sin embargo, sus propuestas de mejora se quedaron en lo superficial. | **Sí, de forma completa y mucho más precisa.** Además de explicar el método y detectar el bug del signo `"-"` suelto, entendió exactamente cómo repercute ese fallo en `setOperator()` y `calculate()` al intentar convertir `"-"` con `toDouble()`, y ajustó la solución a la arquitectura real de la app. | **No.** Al recibir únicamente la firma sin cuerpo ni contexto, no pudo explicar qué hace el método realmente; se limitó a adivinar que probablemente borra el último elemento de una lista, un texto o una pila de historial. |
| **¿Qué información usó el modelo que solo podía saber gracias al contexto?** | El uso de la bandera booleana `hasError`, la llamada interna al método `clear()`, el manejo de la cadena `currentInput` y la función `dropLast(1)` propia de Kotlin. | Conoció el propósito completo de la clase `MotorCalculadora`, el tipo y los valores iniciales de `currentInput` (`"0"`) y `isNewOperation`, cómo se captura `NumberFormatException` en `setOperator()` y `calculate()`, y cómo `MainActivity` invoca `deleteLast()` desde `btnDel` para refrescar la UI con `updateUI()`. | Únicamente el nombre de la función en inglés (`deleteLast`), la palabra clave `fun` de Kotlin y que no recibe parámetros ni devuelve ningún valor explícito (`Unit`). |
| **¿Inventó o asumió algo que no aparecía en el código enviado?** | **Sí.** Asumió que `currentInput` solo podía contener números válidos y no sabía si `clear()` reseteaba también otras variables de estado ni cómo se mostraba ese valor en la interfaz. | **No.** Al tener tanto `MotorCalculadora` como `MainActivity` dentro de su ventana de contexto, todas sus sugerencias respetaron las propiedades privadas existentes (`currentInput`, `hasError`, `isNewOperation`) sin inventar métodos ni atributos externos. | **Sí, prácticamente todo.** Asumió desde cero el dominio del problema (llegó a sugerir código para borrar el último nodo de una lista enlazada o el último registro de un repositorio) y propuso mejoras sobre una lógica inexistente. |

---
<div align="justify">


### **3. Conclusión**

Tras comparar las tres ejecuciones y revisar cómo gestionan los modelos de lenguaje la tokenización y su ventana de contexto, la **Variante B (el código completo de `SmartCalc`)** es la que ofrece la **mejor relación calidad/tokens** para resolver problemas reales de desarrollo, aunque con un matiz importante respecto a la relevancia del código enviado.

Por un lado, la **Variante C** apenas gasta tokens, pero resulta inútil para depurar o refactorizar código existente: como un LLM trabaja prediciendo continuaciones probables, al no darle implementación rellena el vacío inventando escenarios que no tienen nada que ver con una calculadora. Por otro lado, la **Variante A** consume muy pocos tokens y sirve para pillar errores locales evidentes —como comprobar que `currentInput.dropLast(1) == "-"` para devolver `"0"`—, pero se pierde cómo interactúa ese estado con el resto de la clase (por ejemplo, que tras pulsar `calculate()` con `isNewOperation = true`, pulsar `deleteLast()` sigue borrando dígito a dígito el resultado anterior en lugar de limpiarlo si así se deseara).

Finalmente, la **Variante B** aporta todo el contexto necesario para que el modelo entienda el flujo completo entre `MotorCalculadora` y `MainActivity` sin hacer suposiciones. Como unas 200 líneas de código suponen un volumen de tokens bastante moderado que no satura la ventana de atención del modelo, entregar la clase completa garantiza una respuesta mucho más fiable. Eso sí, si el proyecto creciera mucho más, lo más eficiente sería enviar `MotorCalculadora` entera y omitir `MainActivity`, ya que la vista solo contiene listeners repetitivos y no aporta lógica adicional al cálculo.


</div>