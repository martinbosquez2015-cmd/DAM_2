# <center> **Entornos de Desarrollo:**</center>    <center>    **Explorador de Tokens** </center>

### **1. Predicción y comprobación de tokens**

<div align="justify">

Tras probar los fragmentos en el tokenizador de OpenAI bajo el modo cl100k_base, estos son los resultados comparados con lo que intuía antes de comprobarlo:

</div>

| **Fragmento** | **Tu predicción** | **Tokens reales** |
| :--- | :---: | :---: |
| `public class Main {}` | 4 | **4**  |
| `NullPointerException` | 1 | **3**  |
| `List<Map<String, Object>>` | 5 | **7**  |
| `@SpringBootApplication` | 2 | **4**  |
| `// Este método calcula el área del círculo` | 8 | **11**  |
| `// This method calculates the circle area` | 8 | **7** |



<div align="justify">


### **2. Respuestas breves**
- **¿Qué tipo de identificadores consumen más tokens? ¿Por qué crees que es así?**  
  Los nombres largos en *camelCase*/*PascalCase* o en español (ej. `obtenerFacturacionTrimestralCliente`). Al basarse en subpalabras frecuentes, términos en inglés como `Exception` suelen ser un token, mientras que nombres largos o poco comunes se parten en más piezas.

- **¿Por qué los comentarios en español "cuestan" más que en inglés?**  
 El tokenizador está entrenado sobre todo en inglés, donde palabras como method o area tienen token propio. En español (y más con tildes, como método o círculo) se dividen en más fragmentos, elevando el coste.

- **Si un modelo tiene un límite de 4.000 tokens de entrada y una línea de código típica de tu proyecto ocupa 3 tokens de media, ¿cuántas líneas aproximadas puedes enviar?**  
  Teóricamente entran ~**1.333 líneas** ($4.000 / 3$), pero en la práctica unas 1.150–1.250, restando el prompt y el margen de salida.

</div>