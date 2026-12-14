# IES FRANCISCO DE GOYA

**NOMBRE:** Martin Taboada

**CURSO:** DAM 2

## **Fundamentos de IA en el Desarrollo de Software:**    **Aplicación de los cinco principios de Prompt Engineering en Android**

### **1. Prompt anotado con los cinco principios**

> **\[CONTEXTO\]** Estoy desarrollando una aplicación nativa en Android usando Java 17 (minSdk 24, targetSdk 34) con ViewBinding habilitado y arquitectura MVVM. Ya tengo creada la clase modelo `Tarea` (con los campos privados `int id`, `String titulo`, `String descripcion`, `boolean completada` y `LocalDate fechaCreacion`, con sus getters y setters correspondientes) y el layout XML `item_tarea.xml` que contiene un `MaterialCardView` raíz con id `cardTarea`, y tres `TextView` con ids `tvTitulo`, `tvDescripcion` y `tvFecha`.
>
> Necesito implementar la clase `TareaAdapter` que extienda de `ListAdapter<Tarea, TareaAdapter.TareaViewHolder>` para gestionar una lista de tareas en un `RecyclerView`. Al hacer clic sobre un ítem, debe notificarse a la Activity/Fragment mediante una interfaz listener para marcar la tarea como completada. Además, el fondo de `cardTarea` debe cambiar dinámicamente: verde suave (`#E8F5E9`) si `completada` es `true`, y blanco (`#FFFFFF`) si es `false`.
>
> **\[CHAIN-OF-THOUGHT\]** Antes de escribir el código, razona paso a paso: primero explica brevemente cómo vas a estructurar el `DiffUtil.ItemCallback` para comparar ítems y contenidos, luego cómo gestionarás el evento de clic de forma segura usando `getAdapterPosition()`, y finalmente cómo aplicarás el cambio de color sin que el reciclaje de vistas provoque errores visuales.
>
> **\[FEW-SHOT\]** Sigue exactamente este estilo de firma para la interfaz de clic y el constructor del adaptador:
>
> ```java
> public interface OnTareaClickListener {
>     void onTareaClick(Tarea tarea);
> }
> 
> public TareaAdapter(OnTareaClickListener listener) {
>     super(DIFF_CALLBACK);
>     this.listener = listener;
> }
> ```
>
> **\[RESTRICCIONES\]** 
> * Usa estrictamente Java (no Kotlin).
> * Utiliza ViewBinding (`ItemTareaBinding`) dentro del `ViewHolder`; no uses `findViewById`.
> * No uses `notifyDataSetChanged()` en ninguna parte del código.
> * No inventes librerías externas ni métodos en la clase `Tarea` que no hayan sido mencionados.
> * Usa `Color.parseColor()` o `ContextCompat.getColor()` evitando métodos deprecados.
>
> **\[FORMATO\]** Entrega primero el razonamiento breve en 3 puntos y después el código completo de `TareaAdapter.java` en un único bloque de código Java listo para copiar y pegar, con comentarios Javadoc solo en la clase principal y en el `DiffUtil`.

---

### **2. Respuesta obtenida del modelo**

**Razonamiento previo:**
1. **`DiffUtil.ItemCallback`:** Implementaremos `areItemsTheSame` comparando el identificador único (`id`) de ambas tareas, y `areContentsTheSame` verificando si han cambiado el título, la descripción, la fecha o el estado `completada` para disparar las animaciones solo cuando haya cambios reales.
2. **Gestión segura del clic:** Configuraremos el `OnClickListener` en el constructor del `TareaViewHolder` en lugar de hacerlo en `onBindViewHolder` para evitar crear objetos innecesarios al hacer scroll. Comprobaremos que `getBindingAdapterPosition() != RecyclerView.NO_POSITION` antes de invocar al listener.
3. **Control del reciclaje de vistas:** En el método `bind`, evaluaremos siempre ambas ramas (`if (tarea.isCompletada()) ... else ...`) para asignar el color de fondo de `cardTarea`, evitando que vistas recicladas conserven el color verde de una tarea anterior.

**Código generado (`TareaAdapter.java`):**

```java
package com.ejemplo.gestortareas.ui.adapter;

import android.graphics.Color;
import android.view.LayoutInflater;
import android.view.ViewGroup;
import androidx.annotation.NonNull;
import androidx.recyclerview.widget.DiffUtil;
import androidx.recyclerview.widget.ListAdapter;
import androidx.recyclerview.widget.RecyclerView;
import com.ejemplo.gestortareas.databinding.ItemTareaBinding;
import com.ejemplo.gestortareas.model.Tarea;
import java.time.format.DateTimeFormatter;
import java.util.Objects;

/**
 * Adaptador para gestionar y mostrar objetos Tarea en un RecyclerView
 * utilizando ListAdapter y DiffUtil para animaciones eficientes.
 */
public class TareaAdapter extends ListAdapter<Tarea, TareaAdapter.TareaViewHolder> {

    private final OnTareaClickListener listener;

    public interface OnTareaClickListener {
        void onTareaClick(Tarea tarea);
    }

    public TareaAdapter(OnTareaClickListener listener) {
        super(DIFF_CALLBACK);
        this.listener = listener;
    }

    /**
     * Callback de DiffUtil para calcular diferencias entre listas de tareas
     * en segundo plano y animar únicamente los elementos modificados.
     */
    private static final DiffUtil.ItemCallback<Tarea> DIFF_CALLBACK = new DiffUtil.ItemCallback<Tarea>() {
        @Override
        public boolean areItemsTheSame(@NonNull Tarea oldItem, @NonNull Tarea newItem) {
            return oldItem.getId() == newItem.getId();
        }

        @Override
        public boolean areContentsTheSame(@NonNull Tarea oldItem, @NonNull Tarea newItem) {
            return oldItem.isCompletada() == newItem.isCompletada()
                    && Objects.equals(oldItem.getTitulo(), newItem.getTitulo())
                    && Objects.equals(oldItem.getDescripcion(), newItem.getDescripcion())
                    && Objects.equals(oldItem.getFechaCreacion(), newItem.getFechaCreacion());
        }
    };

    @NonNull
    @Override
    public TareaViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        ItemTareaBinding binding = ItemTareaBinding.inflate(
                LayoutInflater.from(parent.getContext()),
                parent,
                false
        );
        return new TareaViewHolder(binding);
    }

    @Override
    public void onBindViewHolder(@NonNull TareaViewHolder holder, int position) {
        holder.bind(getItem(position));
    }

    class TareaViewHolder extends RecyclerView.ViewHolder {

        private final ItemTareaBinding binding;
        private final DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");

        public TareaViewHolder(@NonNull ItemTareaBinding binding) {
            super(binding.getRoot());
            this.binding = binding;

            binding.getRoot().setOnClickListener(v -> {
                int position = getBindingAdapterPosition();
                if (position != RecyclerView.NO_POSITION && listener != null) {
                    listener.onTareaClick(getItem(position));
                }
            });
        }

        public void bind(Tarea tarea) {
            binding.tvTitulo.setText(tarea.getTitulo());
            binding.tvDescripcion.setText(tarea.getDescripcion());
            
            if (tarea.getFechaCreacion() != null) {
                binding.tvFecha.setText(tarea.getFechaCreacion().format(formatter));
            } else {
                binding.tvFecha.setText("");
            }

            if (tarea.isCompletada()) {
                binding.cardTarea.setCardBackgroundColor(Color.parseColor("#E8F5E9"));
            } else {
                binding.cardTarea.setCardBackgroundColor(Color.parseColor("#FFFFFF"));
            }
        }
    }
}
```

---

### **3. Evaluación crítica del resultado**

**- ¿Compilaría sin modificaciones?**

**Casi directamente, pero requiere ajustar los `import` del paquete.** Como en el prompt no especifiqué el nombre exacto de mi paquete raíz (por ejemplo, `com.martin.misTareas`), el modelo se inventó `com.ejemplo.gestortareas`. Quitando la declaración del paquete y ajustando las rutas de importación de `Tarea` e `ItemTareaBinding` en Android Studio, el código compila sin errores de sintaxis ni problemas de tipos. También acierta al usar `getBindingAdapterPosition()` en lugar de `getAdapterPosition()`, que está deprecado en versiones recientes de `RecyclerView`.

**- ¿Respetó todas las restricciones que indicaste?**

**Sí, respetó el 100% de las restricciones.** Escribió todo en Java 17, utilizó `ItemTareaBinding` sin recurrir a `findViewById`, delegó la actualización en `ListAdapter` y `DiffUtil` evitando por completo `notifyDataSetChanged()`, no añadió librerías externas y respetó exactamente la firma de la interfaz `OnTareaClickListener` y del constructor que le pasé en el ejemplo *Few-Shot*. Además, usó `setCardBackgroundColor` específico de `MaterialCardView` gracias a que se lo detallé en el contexto.

**- ¿Qué tuviste que modificar y por qué?**

Tuve que hacer **dos pequeños ajustes** antes de dejarlo definitivo en el proyecto:
1. **Ruta del paquete e imports:** Cambié `com.ejemplo.gestortareas` por el paquete real de mi aplicación para que Android Studio localizara el archivo generado de ViewBinding (`ItemTareaBinding`) y la clase `Tarea`.
2. **Instancia del `DateTimeFormatter`:** En el código generado, el modelo declaró `private final DateTimeFormatter formatter = ...` como atributo dentro de `TareaViewHolder`. Aunque funciona, eso crea una instancia nueva del formateador por cada ViewHolder que infla el `RecyclerView`. Lo moví como `private static final` a nivel de la clase `TareaAdapter` para ahorrar memoria y evitar instanciaciones repetidas innecesarias.