# 🏝️ Proyecto: Loopstudios Landing Page

Este proyecto consiste en el desarrollo de la **landing page de Loopstudios** utilizando **Astro** y **Tailwind CSS**.  
El objetivo es aplicar los conocimientos sobre **componentes de Astro**, **maquetación**, **estilos responsivos** y **utilidades CSS** para construir un diseño limpio, moderno y adaptable a diferentes dispositivos.

---

## 📖 Descripción general

### 🧩 Vista previa del proyecto
Agrega aquí una **captura de pantalla** del resultado final de tu landing page.  

![Vista previa del proyecto](![alt text](image.png))

---

### 🔗 Enlaces del proyecto

- **Repositorio en GitHub:** [Agrega aquí la URL de tu repositorio](https://github.com/axelaaronpalacioz-star/loopstudios-landing-page-main)
- **Sitio desplegado (opcional):** [Agrega aquí la URL del proyecto desplegado, si usaste Vercel o Netlify](https://axelaaronpalacioz-star.github.io/loopstudios-landing-page-main/)

---

## 🧠 Proceso de desarrollo

### 🛠️ Tecnologías utilizadas
Lista las herramientas y tecnologías que utilizaste en el proyecto. Por ejemplo:

- [Astro](https://astro.build)
- [Tailwind CSS](https://tailwindcss.com/)
- HTML5 semántico
- Diseño responsivo (Mobile-first)
- Componentes de Astro reutilizables
- Interacciones con JavaScript (opcional para el toggle del menú móvil)

---

### 💡 Lo que aprendí
Durante el desarrollo del proyecto reforcé mis conocimientos en Astro, especialmente en el uso de componentes reutilizables y la integración con Tailwind CSS.
La importancia de estructurar correctamente los archivos estáticos en la carpeta public/.

---
const base = import.meta.env.BASE_URL;
---

<section class="relative w-[80%] my-20 mx-auto">

  <img src={`${base}/images/desktop/image-interactive.jpg`} 
  alt="VR Experience" class="lg:w-1/2 w-full block lg:ml-[100px]" />

  <div class="lg:absolute mt-20 lg:mt-0 lg:top-[80%] lg:left-[65%] lg:-translate-x-1/2 
  lg:-translate-y-1/2 bg-white lg:p-8 wlg:-[40%] lg:z-20">

    <h2 class="text-[2rem] mb-8 text-black ml-[70px]">THE LEADER IN INTERACTIVE VR</h2>
    <p class="text-[#808080] leading-loose">
      Founded in 2011, Loopstudios has been producing world-class virtual
      reality projects for some of the best companies around the globe. Our
      award-winning creations have transformed businesses through digital
      experiences that bind to their brand.
    </p>
  </div>
</section>


---

### 🚀 Áreas de mejora

Menciona aquí los aspectos que podrías mejorar o seguir practicando en futuros proyectos.

Mejorar las transiciones del menú móvil para hacerlo más fluido.
Implementar animaciones suaves con Framer Motion o CSS transitions.
Optimizar las imágenes para mejorar el rendimiento en dispositivos móviles.
Explorar la integración de Astro Islands para agregar interactividad sin recargar la página 

---

### 📚 Recursos útiles

Incluye los enlaces, documentación o tutoriales que te ayudaron a completar este proyecto.

**Ejemplo:**
- [Documentación de Astro](https://docs.astro.build)  
- [Guía oficial de Tailwind CSS](https://tailwindcss.com/docs)  
- [MDN Web Docs - HTML y CSS](https://developer.mozilla.org/es/)  
- [Guía de diseño responsivo](https://web.dev/responsive-web-design-basics/)  

---

### 👩‍💻 Autor

- **Nombre completo: axel aaron palacios hernandez 
- **Carrera: TICs
- **Grupo:**  
- **Correo institucional: 23150311@aguascalientes.tecnm.mx  

---

### ✨ Reflexión final

Comparte brevemente tu experiencia durante el desarrollo del proyecto.  
Puedes responder a preguntas como:

Desarrollar esta landing page fue una experiencia muy enriquecedora.
Lo más desafiante fue lograr que el menú móvil y las imágenes de fondo dinámicas funcionaran correctamente con Astro y Tailwind.
Disfruté mucho la parte de maquetación y diseño responsive, ya que pude comprobar cómo Tailwind simplifica la estructura y reduce el CSS manual.
Aprendí a manejar mejor la configuración de rutas estáticas en Astro y la integración con entornos de despliegue como Vercel.
En futuros proyectos planeo seguir mejorando mis habilidades en interactividad y animaciones, para lograr experiencias más completas y profesionales.