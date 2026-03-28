# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)


## Overview

### Screenshot

![](./ScreenshotFrontend Mentor Recipe page.png)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid
- Mobile-first workflow



### What I learned

Esta experiencia me permitio aprender mas sobre el uso de HTML semantico utilizando etiquetas como main, section y article use mas las custom properties y empece a utilizar un poco de CSS Grid para el diseño de la tabla que pide este ejercicio puse en practica empezar a diseñar como Mobile-firts y use los media queries solo para que el diseño se adapte a Desktop y me tome el atrevimiento de colocar un pequeño script de JavaScript para que al dar click a los ingredientes se le dibuje una linea en medio para marcarlo como usado o conseguido y ese mismo metodo lo use para las instrucciones capture las clases de los contenedores y con una funcion encapsule el codigo para que puede usarse en las dos secciones dentro de la funcion se seleccionan los elementos se guardan en una variable como array para posteriormente iterarlo con un bucle for para asignarles el evento a cada elemento.



```html
 <article class="ingredientes">
        <h2>Ingredients</h2>
      <ul>
        <li><span>2-3 large eggs</span></li>
        <li><span>Salt, to taste</span></li>
        <li><span>Pepper, to taste</span></li>
        <li><span>1 tablespoon of butter or oil</span></li>
        <li><span>Optional fillings: cheese, diced vegetables, cooked meats, herbs</span></li>
      </ul>
     </article>
  
    <article class="instrucciones">
      <h2>Instructions</h2>

    <ol>
      <li><p><strong>Beat the eggs:</strong> In a bowl, beat the eggs with a pinch of salt and pepper until they are well mixed. 
  You can add a tablespoon of water or milk for a fluffier texture.</p></li>
      <li><p><strong>Heat the pan:</strong> Place a non-stick frying pan over medium heat and add butter or oil.</p></li>
      <li><p><strong>Cook the omelette:</strong> Once the butter is melted and bubbling, pour in the eggs. Tilt the pan to ensure 
  the eggs evenly coat the surface.</p></li>
      <li><p><strong>Add fillings (optional):</strong> When the eggs begin to set at the edges but are still slightly runny in the 
  middle, sprinkle your chosen fillings over one half of the omelette.</p></li>
      <li><p><strong>Fold and serve:</strong> As the omelette continues to cook, carefully lift one edge and fold it over the 
  fillings. Let it cook for another minute, then slide it onto a plate.</p></li>
      <li><p><strong>Enjoy:</strong> Serve hot, with additional salt and pepper if needed.</p></li>
    </ol>
    </article>

    <div class="nutricion">

          <h2 id="uno">Nutrition</h2>


        <p>The table below shows nutritional values per serving without the additional fillings.</p>

        <article class="tabla-nutricion">

          <span>Calories</span> 

          <span><strong>277kcal</strong></span>

          <span>Carbs</span> 

          <span><strong>0g</strong></span>

          <span>Protein</span> 

          <span><strong>20g</strong></span>

          <span>Fat</span>

          <span><strong>22g</strong></span>
          
        </article>

        </div>
```

```css
.tabla-nutricion{
    width: 200px;
    margin-top: 10px;
    margin: 10px 0;
   
    display: grid;
    grid-template-columns: 2fr 1fr;
    padding-left: 20px;
    font-family: var(--font-family-textos);
}

.tachado{
    text-decoration: line-through;
    text-decoration-color: red;         
    text-decoration-thickness: 1.5px;
}
```
```js
   const ingredientes = document.querySelector(".ingredientes");
    const instrucciones= document.querySelector(".instrucciones");

    function tacharListas(array) {
      const lista = array.querySelectorAll("li");
      for (let i = 0; i < lista.length; i++) {
        lista[i].addEventListener("click",()=>{
        lista[i].classList.toggle("tachado");
      });  
    }
    }

    tacharListas(ingredientes);
    tacharListas(instrucciones);
```


### Continued development

Me costo trabajo empezar con Mobile-First tengo que practicar mas porque empiezo con un ancho especifico pero despues lei que usando el width al 100% y un max-width ya estableciendo un ancho especifico es una mejor forma de hacerlo.

## Author

- Frontend Mentor - [@chris91-ctrl](https://www.frontendmentor.io/profile/chris91-ctrl)




