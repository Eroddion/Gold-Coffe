# ☕ Gold Coffe — Cafetería de Especialidad

Sitio web responsivo para **Gold Coffe**, una cafetería de especialidad y panadería artesanal. El proyecto está diseñado con HTML5 semántico, CSS3 moderno (variables CSS, Grid y Flexbox) y JavaScript puro (Vanilla JS) enfocado en la experiencia de usuario, accesibilidad y personalización visual.

🔗 **Repositorio:** [Eroddion/Gold-Coffe](https://github.com/Eroddion/Gold-Coffe)

---

## Características principales

* **Diseño Responsivo y Semántico:** Estructura adaptada a dispositivos móviles, tabletas y escritorio mediante CSS Grid y Flexbox.
* **Menú Desplegable Interactivo (Croissant):** Botón accesible en la barra de navegación que despliega opciones rápidas, controles de tema y tipografía.
* **Ventana Modal Multipanel:** Cuadro emergente dinámico que permite consultar el **Menú**, la **Lista de precios** por tamaño (Chico, Mediano, Grande) y el **Formulario de reserva** sin recargar la página.
* **Modo Claro / Modo Oscuro con Transición Suave:** Interruptor animado con persistencia en `localStorage` y un script preventivo en el `<head>` para evitar el destello claro (*FOUC*) al recargar la página.
* **Selector de 6 Tipografías:** Permite alternar en bucle entre 6 combinaciones de fuentes de Google Fonts (*Original, Clásica, Moderna, Cursiva, Digital y Redonda*), guardando la preferencia del usuario.
* **Contadores de Ofertas en Tiempo Real:** Dos temporizadores sincronizados con la hora local del dispositivo que calculan el tiempo restante de la *Promoción de Oro* activa y el inicio de la próxima ventana promocional.
* **Validación Inteligente de Horarios en Reservas:** Verifica automáticamente si el día elegido corresponde a horario entre semana (`07:00 – 21:00`) o fin de semana (`08:00 – 22:00`), bloqueando horas fuera de servicio y mostrando una alerta preventiva si faltan 90 minutos o menos para el cierre.
* **Accesibilidad:** Soporte para navegación con teclado (`Escape` para cerrar modales/menús), atributos ARIA (`aria-expanded`, `aria-live`, `role="dialog"`) y respeto por la preferencia del sistema `prefers-reduced-motion`.

---

## Tecnologías utilizadas

* **HTML5** (Estructura semántica y formularios accesibles)
* **CSS3** (Custom Properties, Grid, Flexbox, animaciones `@keyframes` y diseño responsivo)
* **JavaScript (ES6+)** (Manipulación del DOM, `localStorage`, manejo de fechas/horas y validación de formularios)
* **Google Fonts** (Tipografías dinámicas)

---

## 📂 Estructura del proyecto

```text
Gold-Coffe/
├── index.html          # Estructura principal, modales y lógica en JavaScript
├── styles.css          # Estilos, temas claro/oscuro, fuentes y media queries
├── README.md           # Documentación del proyecto
└── images/             # Recursos gráficos e ilustraciones
    ├── logo.svg
    ├── hero.svg
    ├── espresso.png
    ├── latte.png
    ├── coldbrew.png
    ├── croissant.png
    └── shop.png
```

---

## Cómo visualizarlo

1. **En local:** Descarga o clona este repositorio y abre el archivo `index.html` directamente en tu navegador web favorito.
   ```bash
   git clone https://github.com/Eroddion/Gold-Coffe.git
   ```
2. **En línea (GitHub Pages):** Puedes activar GitHub Pages desde `Settings > Pages` seleccionando la rama `main` y la carpeta raíz `/(root)`.

---

## 📄 Licencia

Proyecto integrador desarrollado con fines educativos y de portafolio. © 2026 **Gold Coffe**.
