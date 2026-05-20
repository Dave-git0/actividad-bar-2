# Plantilla de bitácora de corrección

Nombre del estudiante: Juan David Rodriguez Garcia  
Fecha: 19/05/2026  
Grupo: __________________  
Proyecto: Lúmina Rooftop Bar  

| N.º | Archivo | Error encontrado | Diagnóstico o causa probable | Corrección aplicada | Prueba realizada | Resultado |
|---:|---|---|---|---|---|---|
| 1 | index.html | Enlace de navegación hacia `#reservass` | El ID no existía en la sección de reservas | Se corrigió a `#reservas` | Se probó el enlace del menú | Navegación funcionando |
| 2 | index.html | Clase `hero__contnet` mal escrita | CSS no encontraba el selector correcto | Se cambió por `hero__content` | Se recargó la página | Diseño del hero corregido |
| 3 | index.html | ID `menú` diferente al enlace `#menu` | La navegación no llevaba a la sección correcta | Se cambió el ID a `menu` | Se probó el botón “Ver carta” | Navegación funcional |
| 4 | styles.css | Variable inexistente `--accent-gold` | El hover del menú no aplicaba color | Se reemplazó por `--gold` | Se pasó el cursor sobre el menú | Color hover funcionando |
| 5 | styles.css | Clase `.drink-cardd` incorrecta | Las tarjetas no recibían estilos | Se corrigió a `.drink-card` | Se revisó la sección de carta | Tarjetas estilizadas correctamente |
| 6 | styles.css | Media query escrita como `max-widh` | El responsive no funcionaba | Se corrigió a `max-width` | Se redujo el tamaño de pantalla | Diseño responsive funcional |
| 7 | app.js | Selector `.nav-toggle` inexistente | JavaScript devolvía error `null` | Se cambió por `.menu-toggle` | Se abrió el menú móvil | Menú responsive funcionando |
| 8 | app.js | ID `#reservaForm` incorrecto | El formulario no era detectado | Se cambió por `#reserva-form` | Se envió el formulario | Validación funcionando |

## Reflexión final

1. ¿Qué error fue más difícil de corregir?

El error más difícil fue el relacionado con `null` en JavaScript porque varios nombres de clases e identificadores no coincidían entre HTML, CSS y JS.

---

2. ¿Qué aprendiste al revisar la consola del navegador?

Aprendí que la consola ayuda a detectar rápidamente errores de sintaxis, elementos inexistentes y problemas de JavaScript.

---

3. ¿Qué harías diferente en un próximo proyecto?

Mantendría nombres más organizados y consistentes, probaría el proyecto constantemente y revisaría mejor las rutas y selectores antes de avanzar.