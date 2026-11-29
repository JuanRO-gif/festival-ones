Creo que está todo en su sitio aunque el orden del contenido de index.html no lo tenía
claro. Los encabezamientos y secciones deberían estar bien de todas formas, igual falta 
algún parrafo de contenidos.md que no estaba especificado por las pautas de la
práctica guiada.

No tenía claro si el "pie" era solo para index.html o para donde así que ante la duda 
se lo he puesto igual a todas las páginas

class="cabecera-hero" ha sido situada en el primer <h1> de la cabecera de index.html para
preservar la imagen de la portada manteniendo class="cabecera-sitio" en <header> sin 
que tenga conflicto.

:target { scroll-margin-top: 6rem; } cambiado a 10rem. No se en que momento la cabecera quiza
es más grande de lo que debería. Tiene buen aspecto y asumo que he seguido todos los pasos
pero 6rem no es suficiente.

cabecera-hero ahora es adecuadamente la primera section en body en index. De momento 
dejamos cabecera-hero como en la unidad 10, solo por estética.

Para que el menú de navegación funcione en escritorio utilizamos 

 
.menu-movil::details-content {
        display: contents;
        content-visibility: visible;
}

dentro de @media (min-width: 56rem) además de todo lo demás. Es algo distinto pero mantiene 
el menú de escritorio visible y el de móvil desplegable pero sin abrirlo nada más entrar.
Con ello no hay menu desplegable escritorio.

Está en github aquí:

https://juanro-gif.github.io/festival-ones/

He tenido que hacer el repositorio público pero creo que nadie de clase sabe de mi cuenta 
en GitHub.

Ahora hay video en Galeria. Por ver como funcionaba.

Movimiento reducido y modo oscuro ahora funcionan.