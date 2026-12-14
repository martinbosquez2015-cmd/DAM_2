# Apuntes para el examend e hilos



## Estudio del Sábado

### Apuntes dados por gemini de los primeros ejercicios planteados para resolver

#### Procesos:

A) Lanzar un proceso hijo, pasarle datos por su entrada y leer su salida

```java
import java.io.File;
import java.io.InputStream;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.util.Scanner;

public class EjemploPadreStreams {
    public static void main(String[] args) {
        File dirHijo = new File("../ProyectoHijo/bin"); // Ajusta según dónde esté compilado el hijo
        ProcessBuilder pb = new ProcessBuilder("java", "paquete.ClaseHija");
        pb.directory(dirHijo);

        try {
            Process p = pb.start(); // Arranca el proceso hijo

            // 1. Enviar línea por la entrada estándar del hijo (imprescindible "\n" y flush())
            try (OutputStream os = p.getOutputStream()) {
                String mensaje = "texto de prueba\n";
                os.write(mensaje.getBytes(StandardCharsets.UTF_8));
                os.flush();
            }

            // 2. Leer salida estándar del hijo antes o después de esperar
            try (InputStream is = p.getInputStream();
                 Scanner sc = new Scanner(is, StandardCharsets.UTF_8)) {
                while (sc.hasNextLine()) {
                    System.out.println("Hijo dice: " + sc.nextLine());
                }
            }

            // 3. Esperar a que termine y recoger el código de salida (0 = OK, != 0 = error)
            int exitCode = p.waitFor();
            System.out.println("Código de salida: " + exitCode);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```


B) Proceso hijo leyendo de System.in y saliendo con un código concreto

```java

import java.util.Scanner;

public class EjemploHijoSalida {
    public static void main(String[] args) {
        int codigoSalida = 0; // Buena práctica: un único punto de salida al final

        try (Scanner sc = new Scanner(System.in)) {
            if (!sc.hasNextLine()) {
                codigoSalida = -1;
            } else {
                String linea = sc.nextLine().trim();
                if (linea.isEmpty()) {
                    codigoSalida = -1;
                } else {
                    System.out.println("Recibido: " + linea);
                    codigoSalida = 0;
                }
            }
        } catch (Exception e) {
            codigoSalida = -2;
        }

        System.exit(codigoSalida); // Devuelve el código al proceso padre
    }
}

```
#### Hilos

A) Diferencia entre Runnable y Thread, y entre start() y run()

```java

public class EjemploRunnableBasico implements Runnable {
    private final String nombre;

    public EjemploRunnableBasico(String nombre) {
        this.nombre = nombre;
    }

    @Override
    public void run() {
        try {
            System.out.println(nombre + " empieza (estado actual del hilo: " + Thread.currentThread().getState() + ")"); //[cite: 71, 86]
            Thread.sleep(500); // Pasa temporalmente a TIMED_WAITING[cite: 70, 87]
            System.out.println(nombre + " termina.");
        } catch (InterruptedException e) {
            // Si el hilo es interrumpido mientras duerme o espera, salta InterruptedException[cite: 101]
            Thread.currentThread().interrupt();
            System.out.println(nombre + " fue interrumpido.");
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread h1 = new Thread(new EjemploRunnableBasico("Hilo-1"));
        Thread h2 = new Thread(new EjemploRunnableBasico("Hilo-2"));

        // Aquí h1 está en estado NEW antes de start()[cite: 70]
        h1.start(); // Inicia ejecución concurrente[cite: 87]
        h2.start();

        h1.join(); // El hilo main espera a que h1 termine antes de seguir[cite: 92]
        h2.join(); // El hilo main espera a que h2 termine antes de seguir[cite: 92]

        System.out.println("Ambos hilos han finalizado.");
    }
}

```

B) Interrumpir un hilo desde otro (interrupt() y isAlive())

```java

// Si tienes una referencia Thread trabajador:
if (trabajador.isAlive()) { // Comprueba si el hilo sigue vivo
    trabajador.interrupt(); // Solicita interrumpir el hilo (provocará InterruptedException si está en sleep/wait/join)
}

```

### Ejercicio 1 planteado:

     Programa hijo (ValidadorPalabra): Lee una línea desde System.in. Si la línea está vacía (tras trim()), sale con código -1. Si tiene menos de 5 caracteres, imprime "CORTA" por System.out y sale con código 1. Si tiene 5 o más caracteres, imprime "VALIDA" por System.out y sale con código 0.  
    Programa padre (LanzadorPalabra): Pide una palabra por consola al usuario, lanza ValidadorPalabra usando ProcessBuilder, le envía la palabra por getOutputStream(), lee lo que imprima el hijo por getInputStream(), espera con waitFor() y muestra tanto el código de salida como un mensaje final indicando si fue válida, corta o errónea. 

### Ejercicio 2 planteado:

    Crea una clase que implemente Runnable simulando una tarea que tarda 3000 ms (Thread.sleep(3000)) en completar una descarga, imprimiendo "Descarga iniciada" al empezar y "Descarga completada" si termina sin ser interrumpida.   
    En el main, arranca el hilo con start(), espera un máximo de 1500 ms usando hilo.join(1500) y, si al pasar ese tiempo el hilo sigue vivo (hilo.isAlive()), llámalo con hilo.interrupt() para cancelar la descarga e imprime "Tiempo agotado: descarga cancelada" dentro del catch (InterruptedException) del hilo.  

### Resolución del ejercicio 1

```java

```

### Resolución del ejercicio 2

```java

```

