# Documentación de la Animación de Inicio - El Barcito

Esta animación proporcinona una entrada premium y dinámica al Menú Digital. A continuación se detalla la tecnología, el proceso de conversión y la lógica de implementación.

## 1. Tecnología Utilizada

La animación está construida utilizando tecnologías web estándar para garantizar compatibilidad y rendimiento:

- **HTML5 Canvas API**: El núcleo de la animación. Permite dibujar miles de "partículas" (píxeles) individualmente a altas velocidades (60 FPS).
- **React (Hooks)**: Utilizado para orquestar el ciclo de vida de la animación (cuándo empieza, cuándo termina y cuándo se oculta el componente).
- **JavaScript (Vanilla)**: Se usa para los cálculos matemáticos de física y partículas.
- **Tailwind CSS**: Para el estilo visual del contenedor (fades, fondos y posicionamiento).

## 2. Conversión del Logo a Datos (`logo_data.js`)

En lugar de mostrar una imagen estática, el sistema "lee" la imagen del logo y la convierte en una nube de puntos.

1. **Carga en Memoria**: El script carga la imagen `logo_new.png` en un canvas invisible.
2. **Escaneo de Píxeles**: Utiliza la función `getImageData` para obtener la información de cada píxel (Rojo, Verde, Azul y Transparencia).
3. **Filtrado de Transparencia**: El script ignora los píxeles transparentes y solo guarda aquellos que forman parte del logo (usando un umbral o *threshold*).
4. **Almacenamiento de Coordenadas**: Por cada píxel visible, se guarda su posición original `(x, y)` y su color. Estos datos se pasan a la animación como el "destino" final de cada partícula.

> [!TIP]
> Para mejorar el rendimiento, se utiliza un parámetro llamado `gap` (espacio), que permite saltar píxeles y reducir la carga de procesamiento sin perder la forma del logo.

## 3. Lógica de la Animación (`SplashScreen`)

La animación es una simulación de física simple integrada en el componente `SplashScreen` dentro de `index.html`.

### El Efecto de "Unión"
- **Estado Inicial**: Cada partícula comienza en una posición aleatoria fuera de la pantalla o dispersa por toda el área.
- **Interpolación y Física**: En cada cuadro de la animación (*frame*), se calcula la distancia entre la posición actual de la partícula y su "hogar" (la posición original en el logo).
- **Aceleración y Fricción**: Se aplica una fuerza de atracción hacia el destino y una fuerza de fricción para evitar que las partículas reboten infinitamente. Esto crea ese efecto suave y orgánico de "ensamblaje".

```javascript
// Ejemplo simplificado de la lógica de movimiento
const dx = p.x - p.currX; // Distancia en X
const dy = p.y - p.currY; // Distancia en Y
p.vx = (p.vx + dx * 0.05) * 0.85; // Aceleración + fricción
p.currX += p.vx; // Actualización de posición
```

## 4. Integración en la Página

La animación se integra de la siguiente manera:

1. **Prioridad de Carga**: El archivo `logo_data.js` se carga en el `<head>` para que la lógica de extracción esté lista de inmediato.
2. **Componente Splash**: El componente `SplashScreen` se renderiza antes que el menú principal.
3. **Mantenimiento de Estado**: React controla una variable `showSplash`. Cuando la animación termina (después de ~3.5 segundos), se activa un efecto de desvanecimiento (*fade-out*) y se cambia el estado para mostrar el Menú Digital.
4. **Sistema de Fallback**: Si el dispositivo del usuario no soporta Canvas o la imagen no carga, el código detecta el error y muestra automáticamente el logo estático con un efecto de pulso, asegurando que el usuario nunca se quede en una pantalla negra.

---
*Documentación creada por Antigravity para El Barcito.*
