---
name: 'neal-pe-landing'
description: 'Úsala al crear, editar o revisar la landing o cualquier página de la marca NEAL.PE (estilo retro pixel) en Astro.'
---

# Landing NEAL.PE

## Prioridad

Esta skill y la imagen de referencia mandan sobre cualquier otra skill de diseño. Lo que el usuario pida en el chat manda sobre esta skill. Si el usuario adjunta la imagen de referencia, compárala con cada sección. Las medidas y fuentes son estimaciones tomadas de un boceto de 1024 x 1536 px.

## Reglas de contenido

- Todo en español.
- Nada de testimonios, cifras, clientes, precios ni enlaces inventados. Si falta un dato, pregunta. Mientras no haya respuesta, omite ese bloque.
- Datos confirmados por el usuario, se pueden publicar: +5 años de experiencia, +20 proyectos desarrollados, clientes en Perú y EE. UU.
- WhatsApp: 942 768 787. Enlace: https://wa.me/51942768787
- Instagram: neal.pe. Enlace: https://www.instagram.com/neal.pe (va en la franja de contacto).
- Los proyectos de muestra llevan la etiqueta DEMO y nunca se presentan como proyectos reales.
- Una acción principal: contactar por WhatsApp.

## Colores

| Uso                           | Valor   |
| ----------------------------- | ------- |
| Fondo crema                   | #FCF5EE |
| Texto y bordes                | #000000 |
| Amarillo principal            | #FEF207 |
| Amarillo de acento (detalles) | #FFBF00 |
| Morado barra de ventana       | #7D7AE3 |
| Lila fondo de ilustración     | #DFD9FD |
| Tarjeta Desarrollo Web        | #FDD7B0 |
| Tarjeta Automatización        | #D8CBEB |
| Tarjeta Diseño                | #CBE2CD |
| Tarjeta Estrategia            | #ABC2F5 |
| Demo Rejuvena                 | #EDB595 |
| Demo Akari                    | #2D5496 |
| Demo Automotriz               | #2D2C52 |
| Franja de contacto            | #35335D |

El amarillo no se usa como color de letra sobre crema porque se lee mal. Resalta con fondo amarillo y texto negro. Sobre morado oscuro sí puede ir texto amarillo.

## Tipografía

- Títulos: Pixelify Sans 700.
- Textos, menú y botones: Manrope 500 y 700.

| Elemento                                    | Escritorio               | Celular |
| ------------------------------------------- | ------------------------ | ------- |
| Título principal                            | 48 px, interlineado 1.15 | 36 px   |
| Título de sección                           | 36 px                    | 30 px   |
| Título de tarjeta                           | 20 px                    | 20 px   |
| Párrafo                                     | 18 px                    | 16 px   |
| Texto de tarjeta                            | 16 px                    | 16 px   |
| Menú y botones                              | 16 px, 700               | 16 px   |
| Antetítulo en mayúsculas con barra amarilla | 14 px, 700               | 14 px   |

## Forma

- Ancho máximo 1100 px, margen lateral 24 px (16 px en celular).
- Espacios: 8, 16, 24, 32, 48, 64 px.
- Bordes negros de 2 px (3 px en la ventana del hero).
- Sombra dura sin difuminado: 4px 4px 0 en botones y tarjetas, 8px 8px 0 en la ventana.
- Radio 8 px en botones y 12 px en tarjetas, con esquinas de aspecto pixelado.
- Iconos Phosphor.

## Botones

- Principal: fondo amarillo, texto negro, borde y sombra, icono a un lado.
- Secundario: fondo crema, mismo borde y sombra.
- Al pasar el cursor sube 2 px. Al presionar baja y pierde la sombra. Foco visible con teclado.
- Menú y filtros: grupo de botones pegados; el activo va en amarillo.

## Secciones en orden

1. Barra (fija al bajar): logo NEAL.PE, menú (Inicio, Servicios, Proyectos, Sobre mí, Contacto), acceso a WhatsApp. El selector claro y oscuro se quitó por decisión del usuario (no le gustó su diseño); puede volver más adelante.
2. Hero: antetítulo DESARROLLO DIGITAL. Título "Ideas digitales que hacen crecer tu negocio." con "tu negocio." resaltado e icono de cursor. Texto "Diseño, desarrollo y tecnología para convertir tus ideas en productos reales, útiles y con impacto." Botones "Contáctame por WhatsApp" y "Ver proyectos". A la derecha, ventana retro "neal.pe" con ilustración y globo "Hola, soy Deyvi 👋".
3. Servicios: título "Soluciones digitales de principio a fin." y texto "Te ayudo a crear, automatizar y potenciar tu negocio con tecnología." Cuatro tarjetas con icono y flecha:
   - Desarrollo Web: Páginas y sistemas a medida, rápidos y seguros.
   - Automatización e IA: Procesos más eficientes con herramientas de inteligencia artificial.
   - Diseño Digital (UI/UX): Interfaces modernas, claras y enfocadas en resultados.
   - Estrategia Digital: Ideas, tecnología y datos para hacer crecer tu negocio.
4. Proyectos: título "Trabajos destacados". Tarjetas DEMO:
   - 01 Rejuvena, medicina estética: Web, Reserva de citas. https://rejuvena.neal.pe
   - 02 Akari, shawarma en Trujillo: Web, Carta, Pedidos por WhatsApp. https://akari.neal.pe
     Automotriz Plus queda fuera hasta que tenga enlace.
     Filtros solo para categorías que tengan proyectos.
     Las tarjetas van en un carrusel (desliza, flechas y contador) con botón para ver 2 grandes o 4 compactas en la misma fila. Las tarjetas "Pronto" 03 a 06 son espacios reservados sin enlace: se reemplazan por proyectos reales, nunca se inventan.
5. Cómo trabajo: pasos confirmados por el usuario.
6. Sobre mí: foto de Deyvi (public/profile-98.webp, 96 x 128 px, se muestra al doble y con píxeles nítidos) dentro de un arco lila sobre el fondo pixel amarillo, "Hola, soy Deyvi 👋" y "Desarrollador, creador digital y apasionado por la tecnología. Ayudo a negocios a materializar sus ideas con soluciones digitales reales." Lista de datos confirmados.
7. Preguntas frecuentes: solo con respuestas del usuario.
8. Franja de contacto: logo, "¿Tienes una idea o proyecto?", "Hablemos y hagámoslo realidad." y botón "Contáctame por WhatsApp".
9. Pie de página (componente Pie.astro): fondo crema con borde superior negro de 2 px. Tres columnas: logo NEAL.PE con el texto del hero; "Navegación" con los mismos enlaces del menú; "Contacto" con WhatsApp 942 768 787 e Instagram @neal.pe. Los títulos de columna usan el antetítulo con barra amarilla. Abajo, separada por una línea discontinua: "© año NEAL.PE. Todos los derechos reservados." (año automático) y botón secundario "Volver arriba" con flecha. En tableta, logo arriba y dos columnas; en celular, el botón va a todo el ancho sobre el copyright. Sin datos nuevos: ni correo, ni dirección, ni redes no confirmadas.
10. Pantalla de carga (Carga.astro): ventana retro con título "cargando" y el símbolo N del logo y, a su lado y fijo desde el inicio, el nombre NEAL.PE, barra de 14 bloques amarillos y texto "Cargando…". Los bloques nacen en la diagonal del logo y la diagonal se consume; el cursor de la marca avanza empujando la barra y hace clic al llegar al 100%; debajo, una línea "Dato:" que rota solo entre datos confirmados (+5 años de experiencia, +20 proyectos desarrollados, clientes en Perú y EE. UU.); al final quedan solo las piezas de los lados. Dura ~1,2 s, sale una vez por visita (sessionStorage; con ?carga en la dirección se fuerza), no se muestra con movimiento reducido y se cierra con cortina por el centro.

## Imágenes

El usuario tiene el logo original; pídelo. No tiene las ilustraciones: usa un espacio reservado del mismo tamaño hasta que las entregue. No recortes el boceto para producción.

- public/logo.svg: logo.
- public/hero.png: ilustración pensativa con reloj, proporción 3:2, mínimo 1200 px de ancho.
- public/sobre-mi.png: ilustración de perfil, fondo transparente.
- Portadas de demos y adornos pixel (destellos, cursor, auto, plato).
  Toda imagen lleva texto alternativo.

## Celular

- Diseña desde 360 px, sin desplazamiento horizontal.
- Menú desplegable con botón; no ocultes los enlaces sin reemplazo.
- Hero en una columna: texto, botones, ventana. El globo no tapa la cara.
- Servicios y proyectos en una columna (dos en tableta).
- Botones y filtros con al menos 44 px de alto; botones principales a todo el ancho.

## Forma de trabajo

Astro, un componente por sección en src/components. Construye una sección por vez y espera aprobación. Revisa en celular y escritorio antes de entregar.

## Datos pendientes de preguntar

Si Akari y Rejuvena son clientes reales o demos; pasos de trabajo; precios, plazos y soporte; correo; colores del modo oscuro; archivo del logo e ilustraciones.

## Tema oscuro (inactivo)

El botón selector se quitó y la web se muestra siempre en claro. Quedan las variables de rol en global.css y la paleta oscura definida en `:root[data-tema="dark"]`, sin usarse, para reactivarla más adelante: haría falta un botón nuevo (diseño por definir con el usuario) que ponga `data-tema` en `<html>`, y un script en la cabecera de Base.astro que lo aplique antes de pintar. No escribas colores a mano en los componentes.

| Rol | Claro | Oscuro |
| --- | --- | --- |
| --lienzo (fondo de página) | #FCF5EE | #000000 |
| --superficie (menú, tarjetas, ventanas, globos) | #FCF5EE | #111111 |
| --tinta (texto) | #000000 | #FCF5EE |
| --linea (bordes y rayas) | #000000 | #FCF5EE |
| --sombra-color | #000000 | #FCF5EE (una sombra negra no se ve sobre negro) |

- No cambian en ningún tema: amarillos, morado de ventana, lila, tarjetas pastel, portadas de proyectos y franja de contacto (#35335D).
- Texto sobre amarillo o sobre pasteles: siempre var(--negro) (el resaltado, botones principales, menú activo, números, checks). Texto sobre morado oscuro: var(--crema).
- Para reactivarlo: el atributo es data-tema="light|dark" en <html>; antes se guardaba en localStorage ("tema") y, sin elección, se seguía el del sistema.
- Si agregas un componente, usa --lienzo, --superficie, --tinta, --linea y --sombra-color; nunca var(--negro) ni var(--crema) para fondos, textos o bordes generales.
