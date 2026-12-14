# <center> IES FRANCISCO DE GOYA</center>

**NOMBRE:** Martin Taboada

**CURSO:** DAM 2

## <center> **Entornos de Desarrollo:**</center>  <center> **El experimento del factorial**</center>

### **1. Resultados de las ejecuciones**

<div align="justify">

Se ha enviado exactamente el mismo prompt (*"Escribe una función Java que calcule el factorial de un número entero."*) en cinco conversaciones limpias distintas, sin historial previo ni restricciones adicionales, obteniendo los siguientes resultados:
</div>

| **Ejecución** | **Recursiva / Iterativa** | **Maneja negativos** | **Maneja factorial(0)** | **Tipo de retorno (int/long/BigInteger)** | **Incluye comentarios** | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **1** | Iterativa | Sí (`IllegalArgumentException`) | Sí (devuelve `1`) | `long` | Sí | 
| **2** | Recursiva | No (provoca `StackOverflowError` si se pasa negativo) | Sí (caso base `n == 0`) | `int` | No | 
| **3** | Iterativa | Sí (`IllegalArgumentException`) | Sí (devuelve `1`) | `long` | No | 
| **4** | Recursiva | Sí (`IllegalArgumentException`) | Sí (caso base `n <= 1`) | `long` | Sí | 
| **5** | Iterativa | No (el bucle no entra y devuelve `1`) | Sí (devuelve `1`) | `int` | Sí | 

### **2. Reflexión sobre los resultados**

**- ¿Alguna implementación sería incorrecta en un caso de uso real?**

<div align="justify">

Sí, concretamente las ejecuciones **2 y 5** darían problemas serios en producción porque no validan la entrada de números negativos. Por ejemplo, si se integra la función de la **Ejecución 2** en un backend o una calculadora donde un usuario introduce un `-5` por error, al ser recursiva sin comprobación previa, el método se llamará a sí mismo infinitamente (`-5`, `-6`, `-7`...) hasta tumbar el hilo con un `StackOverflowError`. Por otro lado, la **Ejecución 5** es incluso más traicionera porque no lanza ningún error: si le pasas `-5`, el bucle `for (int i = 1; i <= n; i++)` directamente no se ejecuta y la función devuelve `1`, dando un dato matemático falso como si fuera válido.

</div>

<div align="justify">


**- Si hubieran pedido `factorial(20)`, ¿qué implementaciones fallarían silenciosamente y por qué?**



Fallarían silenciosamente las ejecuciones **2 y 5**, que son las que utilizan `int` como tipo de retorno. El factorial de 20 es `2.432.902.008.176.640.000`, una cifra que cabe en un `long` (cuyo máximo ronda los $9 \times 10^{18}$), pero que supera por muchísimo el límite de un `int` en Java ($2.147.483.647$). Como Java no lanza excepción por desbordamiento aritmético (*integer overflow*) en operaciones normales con `int`, el valor da la vuelta y acaba devolviendo un número negativo o totalmente erróneo sin avisar, rompiendo la lógica del programa sin que nadie se entere a primera vista.

**- ¿Cuántas variantes habrían desaparecido si hubieras especificado los requisitos en el prompt?**

Prácticamente todas las diferencias estructurales habrían desaparecido. Al dejar el prompt tan abierto, el modelo tiene que rellenar los huecos tirando de probabilidad, por eso va alternando entre bucles y recursividad o entre `int` y `long`. Si desde el principio se hubiera especificado algo como: *"Hazlo de forma iterativa, usando `long`, lanzando `IllegalArgumentException` para negativos y sin comentarios"*, las cinco ejecuciones habrían sido casi idénticas en lógica y comportamiento, variando como mucho algún nombre de variable local. Esto demuestra que la variabilidad de un LLM se controla acotando bien los requisitos antes de generar código, y no confiando en que el modelo adivine qué caso límite nos importa.

</div>