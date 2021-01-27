Ik heb een component waarin ik de image verander door middel van buttons. Button A veranderd Image A en Button B veranderd Image B. De button die ik gebruik is ook component deze kun je hier lezen: Button.vue

De img tag laat de afbeelding zien die op dat moment wordt geklikt bij `v-btn`. Eerst kijkt die naar of `image` op null staat. Wanneer er wordt geklikt op bijvoorbeeld `showBrand()` dan wordt `image` gezet naar de tweede afbeelding in de array. Want `this.image = this.images[1]`. Als laatst krijgt de afbeelding de id waarbij die afbeelding hoort. 

In deze component verander ik de state op basis op welke button is geklikt. Standaard staat de afbeelding op de eerste in de array. Met de knoppen verander ik de index van de array.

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
        this.showColor(),
        this.showBrand()
    },
    methods: {
        showColor(){
            this.image = this.images[0];
        },
        showBrand(){
            this.image = this.images[1];
        },
    }
};
</script>
```

### Bronnen

- [https://learnvue.co/2020/12/how-to-use-lifecycle-hooks-in-vue3/#mounting](https://learnvue.co/2020/12/how-to-use-lifecycle-hooks-in-vue3/#mounting)