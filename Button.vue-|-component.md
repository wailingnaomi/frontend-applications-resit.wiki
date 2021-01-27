In `Button.vue` maak ik een button aan die in een div zit. Deze button krijgt een slot tag zodat wanneer er niks wordt ingevuld, BTN staat. De knop component gebruik ik in `ChangeChart.vue` om de afbeeldingen te wisselen op basis van op welke knop er is geklikt. 

Met `props` geef ik aan dat `onClick` een functie moet zijn en deze verplicht is. Wanneer ik geen functie meegeef aan de knop, krijg ik een error. 

```jsx
<template>
<div>
 <button @click="onClick">
        <slot> BTN </slot>
    </button>
</div>
   
</template>

<script>
export default {
    name: "Button",
    props: {
        onClick: {
            type: Function,
            required: true,
        }
    },    
   
}
</script>

<style scoped>
    button{
        margin: 0 1em 0 0;
        padding: .5em;
        width: 10em;
        display: flex;
        flex: column;
        justify-content: center;
        align-items: center;
        background-color: #CCCCCC;
        border-style: none;
        cursor: pointer;

    }

</style>
```

## Hoe ziet dit eruit?

Door de component in een zelfgemaakte tag te stoppen, kan ik deze zo gebruiken hoe ik hem wil. De knop heb ik dus `v-btn` genoemd. Vervolgens geef ik `v-btn` `@click="showColor"` zodat ik de functie kan gebruiken die ik wil (want ik ben verplicht om een functie te gebruiken). `mounted()` zorgt ervoor dat ik de functie kan gebruiken om de DOM te manipuleren. Daarna heb ik een `methods` waar ik de functies maak. 

En zo krijgen de knoppen hun eigen functie zodat de afbeelding veranderd op basis van op welke knop er is geklikt. 

```jsx
<template>
    <div>
        <v-btn v-if="image" :key="image.id" @click="showColor" :src="image.src">Kleuren</v-btn>  
        <v-btn v-if="image" :key="image.id" @click="showBrand" :src="image.src">Automerken </v-btn>
    </div>
        
    <img v-if="image" :key="image.id" :src="image.src">
</template>

<script>
import Button from './Button'

export default {
    name: "ChangeChart",
    components: {
        'v-btn' :  Button,
    },
    data(){
        // https://stackoverflow.com/questions/61728016/vue-js-change-image-src-with-a-click
        return{
            image: null,
            images: [{
                id: 1,
                src: "barchart-color.png", // https://www.reddit.com/r/vuejs/comments/a5m0xg/quick_question_using_vuecli_3_absolute_path_to/
                alt: "Een staafdiagram over kleuren"
            },
            {
                id: 2,
                src: "barchart-brand.png",
                alt: "Een staafdiagram over automerken"
            }
            ]
        }
    },
    // vue calls the mounted() hook when your component is added to the dom, i can now use the functions
    mounted(){
        this.showBrand(),
        this.showColor()
        
    },
    methods: {
        showBrand(){
            this.image = this.images[1];
        },
          showColor(){
            this.image = this.images[0];
        },
    }
};
</script>
```