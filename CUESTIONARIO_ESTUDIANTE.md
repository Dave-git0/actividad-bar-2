# Cuestionario de la actividad

## Parte 1: Reconocimiento de errores

### 1. ¿Qué errores visuales identificaste al abrir por primera vez el sitio web?

Identifiqué que algunas secciones no tenían el diseño correcto, el menú responsive no funcionaba, los filtros de la carta no respondían y algunos estilos de las tarjetas no se aplicaban correctamente.

---

### 2. ¿Qué errores aparecieron en la consola del navegador?

La consola mostró errores relacionados con elementos `null` en JavaScript porque algunos selectores no coincidían con los nombres reales de las clases e identificadores en HTML.

---

### 3. ¿Qué diferencia hay entre un error de HTML, un error de CSS y un error de JavaScript?

- Un error de HTML afecta la estructura o el contenido del sitio.
- Un error de CSS afecta el diseño visual y la apariencia.
- Un error de JavaScript afecta la funcionalidad e interactividad del sitio.

---

### 4. ¿Por qué una imagen puede no cargar aunque el archivo exista dentro del proyecto?

Porque la ruta escrita en el atributo `src` puede estar incorrecta o el nombre del archivo no coincide exactamente con el archivo real.

---

### 5. ¿Qué puede pasar si el nombre de una clase en HTML no coincide con el selector escrito en CSS?

Los estilos no se aplican porque CSS no encuentra el elemento correcto dentro del HTML.

---

## Parte 2: Diagnóstico técnico

### 6. ¿Qué herramienta del navegador usaste para revisar los errores?

Utilicé la consola del navegador, el inspector de elementos y la pestaña Network.

---

### 7. ¿Cómo verificaste si una ruta de imagen, CSS o JavaScript estaba bien escrita?

Revisé la estructura de carpetas del proyecto y confirmé que las rutas coincidieran exactamente con los nombres reales de archivos y carpetas.

---

### 8. ¿Cómo comprobaste si los estilos CSS se estaban aplicando correctamente?

Usé el inspector del navegador para revisar si las clases y reglas CSS aparecían activas sobre los elementos.

---

### 9. ¿Qué significa que JavaScript devuelva un error relacionado con `null`?

Significa que JavaScript intentó acceder a un elemento HTML que no existe o que no fue encontrado con el selector usado.

---

### 10. ¿Por qué es importante revisar los identificadores `id`, las clases y los atributos `data-*`?

Porque JavaScript y CSS dependen de esos nombres para encontrar elementos y aplicar funcionalidades o estilos correctamente.

---

## Parte 3: Corrección y pruebas

### 11. Describe tres errores que corregiste y explica cómo los solucionaste.

1. Corregí la clase `hero__contnet` por `hero__content` para que los estilos del hero funcionaran.
2. Corregí `drink-cardd` por `drink-card` en CSS para que las tarjetas mostraran correctamente su diseño.
3. Corregí `max-widh` por `max-width` en la media query para que el diseño responsive funcionara en móviles.

---

### 12. ¿Qué pruebas realizaste después de corregir el código?

Probé la navegación, el menú responsive, los filtros de categorías, el formulario y el diseño en distintos tamaños de pantalla.

---

### 13. ¿Cómo verificaste que el formulario de reservas funcionaba correctamente?

Ingresé datos válidos e inválidos para comprobar que las validaciones y mensajes de confirmación funcionaran correctamente.

---

### 14. ¿Qué comprobaste en la versión responsive o en pantalla pequeña?

Comprobé que las columnas se reorganizaran correctamente, que el menú responsive funcionara y que el contenido fuera legible en celular.

---

### 15. ¿Qué evidencia demuestra que el sitio quedó funcionando mejor que al inicio?

El sitio carga correctamente los estilos, los filtros funcionan, el formulario valida datos y el diseño responsive se adapta correctamente en móviles.

---

## Parte 4: Reflexión

### 16. ¿Cuál fue el error más difícil de encontrar? ¿Por qué?

El error más difícil fue el relacionado con `null` en JavaScript porque varios selectores tenían nombres diferentes entre HTML, CSS y JS.

---

### 17. ¿Qué aprendiste sobre la relación entre HTML, CSS y JavaScript?

Aprendí que HTML estructura el contenido, CSS diseña la apariencia y JavaScript agrega funcionalidad. Los tres deben estar correctamente conectados para que el sitio funcione bien.

---

### 18. ¿Por qué es importante documentar los errores y soluciones?

Porque facilita el mantenimiento del proyecto y ayuda a identificar rápidamente problemas similares en el futuro.

---

### 19. ¿Qué buenas prácticas aplicarías en tu próximo proyecto web?

- Mantener nombres organizados y consistentes.
- Revisar rutas cuidadosamente.
- Probar cambios constantemente.
- Usar herramientas del navegador.
- Validar el diseño responsive desde el inicio.

---

### 20. ¿Cómo puede ayudarte esta actividad cuando desarrolles un proyecto real?

Me ayuda a mejorar mi capacidad de diagnóstico, corrección de errores y organización del código en proyectos web reales.