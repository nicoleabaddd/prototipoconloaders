# App de Notas Rápidas 

Una app simple para crear y gestionar notas con feedback visual inmediato.

## ¿Qué hace?

Esta app te deja crear notas rápidas y verlas al instante. Incluye efectos visuales para que sepas qué está pasando en cada momento.

## Características

### 1. Skeleton Loaders
Cuando abres la app, verás unos placeholders animados mientras "cargan" las notas. Duran 2-3 segundos y tienen un efecto de pulse.


### 2. Estado Vacío
Si no tienes notas guardadas, verás una pantalla amigable con:
- Un emoji 📄
- Mensaje motivador
- Botón para crear tu primera nota


### 3. Crear Nota (Optimistic UI)
Al agregar una nota:
- Aparece inmediatamente (optimistic)
- Se simula una petición de 2 segundos
- 50% de probabilidad de éxito/fallo
- Si funciona: aparece botón "Deshacer" por 4 segundos
- Si falla: se borra y muestra error


### 4. Borrar Nota con Errores
Al borrar:
- Se elimina al instante
- Simula petición de 1.5 segundos
- 50% de probabilidad de error
- Si falla: restaura la nota + botón "Reintentar"



## Cómo ejecutar

1. Descarga el archivo HTML
2. Ábrelo en tu navegador
3. Listo, ya funciona

No necesitas instalar nada. Es HTML puro.

## Estructura del código

- **HTML**: Todo en un solo archivo
- **CSS**: Estilos inline, colores planos (#d4a373, #ef7b85)
- **JavaScript**: Vanilla JS, sin librerías

## Estados de la app

- **Loading**: Skeleton loaders animados
- **Empty**: Pantalla cuando no hay notas
- **Success**: Notas cargadas y funcionando
- **Error**: Mensajes rojos con opción de reintentar
- **Optimistic**: Notas con opacidad reducida mientras se confirman

## Detalles técnicos

- Probabilidad de error: 50% (Math.random())
- Skeleton duration: 2.5 segundos
- Nota optimistic: 2 segundos
- Borrar nota: 1.5 segundos
- Toast de deshacer: 4 segundos
- Mensaje de error: 5 segundos

## Colores usados

- naranja apagado: `#d4a373` (botones principales)
- Sombra Rosa: `#ef7b85` (errores y borrar)
- Gris claro: `#f5f5f5` (fondo)
- Blanco: `#ffffff` (tarjetas)
- Negro: `#333` (textos)