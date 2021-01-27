De gestapelde staafdiagram haal ik op in een component zodat ik deze kan gebruiken in `Main.vue`  en zo minder code heb staan in `Main.vue`.

Met `v-bind` kan ik HTML attributen verbinden met javascript. In `data()` geef ik in aan `stackedChart` de naam van de afbeelding in een string. Zo kan ik deze gebruiken om de afbeelding op te halen met het goede pad naar de afbeelding. 

```jsx
<template>
        <!-- https://stackoverflow.com/questions/48847644/how-to-bind-img-src-to-data-in-vue -->
        <img v-bind:src="require('../../public/'+ stackedChart)">
</template>

<script>
export default {
    name: "StackedBarchart",
    data(){
        return{
            stackedChart: "stacked-barchart.png"
        }
    }
}
</script>
```

### Bronnen

- [https://masteringjs.io/tutorials/vue/bind](https://masteringjs.io/tutorials/vue/bind)