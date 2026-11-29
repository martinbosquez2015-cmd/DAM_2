# IES FRANCISCO DE GOYA

**NOMBRE:** Martin Taboada

**CURSO:** DAM 2

##  **Ampliación de entornos de desarrollo:**  **Auditoría, Perfilado y Refactorización**


### __1. Resumen ejecutivo__

Se diagnosticó y optimizó `ProcesadorFacturacion` sobre un dataset de **50.000 pedidos** y **10.000 clientes**, reduciendo drásticamente el tiempo de ejecución y la memoria asignada, y manteniendo la salida textual **100 % idéntica** (`equals == true`).

### __2. Hallazgos del análisis estático__

![alt text](image.png)
![alt text](image-1.png)

* **Problemas detectados:** variable sin usar, concatenación de `String` dentro de un bucle, condición booleana redundante (`esVip == true`), importación sin usar y búsqueda lineal anidada.

* **Nota sobre herramientas:** dado que SonarQube for IDE no señalaba todos los problemas (como la búsqueda lineal anidada detectada por las inspecciones del propio IDE), se combinaron ambas fuentes para el diagnóstico.


### __3. Diagnóstico con Profiler (Antes vs. Después)__

* **CPU (Antes):**

![alt text](image-8.png)
![alt text](image-9.png)

  
  El mayor consumo de CPU se concentraba en el bucle anidado de comprobación de clientes VIP y en las operaciones repetitivas de parseo y concatenación por cada pedido.

* **Memoria (Antes):**
![alt text](image-7.png)

  La mayor asignación de memoria provenía de concatenar cadenas (`String`) en cada iteración del bucle y de los objetos intermedios generados durante el procesamiento.

* **Resultado impreso (Antes):**

![alt text](image-13.png)  

* **Después (CPU, Memoria y Perfilado):**
 ![alt text](image-10.png)
![alt text](image-11.png)
![alt text](image-12.png) 
  
  
  Al sustituir la búsqueda lineal por `HashSet` ($O(1)$ promedio) y usar `StringBuilder`, caen tanto el tiempo de CPU como el volumen de asignaciones en el *heap*.

  * **Resultado impreso (Después):**
   ![alt text](image-14.png) 

### __4. Refactorizaciones aplicadas__

* Extracción de constantes (`DESCUENTO_VIP`, `UMBRAL_IMPORTE`) y eliminación de variables e importaciones sin usar.

* Reemplazo de la búsqueda lineal en lista por `HashSet` ($O(1)$ promedio) y de la concatenación de `String` por `StringBuilder`.

* Extracción de métodos auxiliares (`calcularImporteFinal`, `appendLineaPedido`) para mejorar la legibilidad y reducir la complejidad ciclomática del método principal.

### __5. Tabla comparativa de métricas__

| Métrica Evaluada | Versión Inicial | Versión Optimizada | Mejora (%) | Herramienta del IDE utilizada | 
| ----- | ----- | ----- | ----- | ----- | 
| Tiempo de ejecución (ms) | 9317.30 | 475.25 | 94.90 %  | Benchmark / Profiler del IDE | 
| Memoria máxima asignada (MB) | 185.82 | 47.53 | 74.42 %  | VisualVM / Profiler del IDE | 
| Nº de *Warnings / Code Smells* | 5 | 0 | 100.00 % | SonarQube for IDE + Inspecciones IDE | 
| Complejidad ciclomática del método principal | 6 | 3 | 50.00 %  | Cálculo estructural (SonarQube / IDE) | 

*(Cálculo aplicado:* $\frac{\text{Inicial} - \text{Optimizado}}{\text{Inicial}} \times 100$ *en métricas donde un menor valor indica mejora).*

### __6. Verificación funcional__

Se comprobó con aserción/comparación directa que la cadena devuelta por la versión optimizada es idéntica a la de la versión original.



