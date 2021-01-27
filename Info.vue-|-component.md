Bij elke grafiek heb ik een disclaimer nodig over "overig", dus heb ik deze disclaimer in een component gezet waardoor ik deze meerdere keren kan gebruiken.

```jsx
<template>
    <div>
        <p>
            Overig: automerken die een waarde hadden van minder dan 5
        </p>
    </div>
</template>

<script>
export default {
    name: "Info"
}
</script>

<style scoped>
    div{
        margin-top: 1em ;
        width: 100%;
        height: 100%;
        padding: .5em;
        background-color: #CCCCCC;
    }

    div p{
        color: #333;
        font-size: 12px;
    }
</style>
```
In `Main.vue`
```jsx
<template>
    <h1>Wat voor personenauto zien we het meest in Nederland?</h1>

    <Introduction />

    <section>   
        <chart-title>In de grafiek hieronder kun je zien welke kleuren en automerken populair zijn onder personenauto’s in Nederland.</chart-title>
        <ChangeChart />
    </section>
    
    <conclusion>
        We zien dat een <strong>grijze</strong> gekleurde auto een favoriet is bij personenauto’s en voor de automerken is dat de <strong>volkswagen</strong>. Erg interessant, niet? De vraag is nu; is een grijze volkswagen de auto die je het meest ziet in Nederland?
    </conclusion>
   
   <section>
        <chart-title>Bekijk hier per automerk hoe de kleuren zijn verdeeld</chart-title>
        <StackedBarchart />
        <Info />
   </section>
    
    <conclusion>
        Uit de grafiek kunnen we lezen dat de <strong>grijze</strong> (25) <strong> volkswagen</strong> inderdaad een populaire personenauto is. De vraag die we hebben gesteld; is de grijze volkswagen de personenauto die we het meest zien in Amsterdam? is dus beantwoord met een dikke ja.
    </conclusion>
</template>

<script>
import Introduction from './Introduction';
import ChartTitle from './ChartTitle';
import ChangeChart from './ChangeChart';
import Info from './Info'
import StackedBarchart from './StackedBarchart';
import Conclusion from './Conclusion';

export default {
    name: "Main",
    components: {
        Introduction,
        'chart-title' : ChartTitle,
        ChangeChart,
        Info,
        StackedBarchart,
        'conclusion' : Conclusion
    },
};
</script>
```

In `ChangeChart.vue`

```jsx
<template>
    <div>
        <v-btn v-if="image" :key="image.id" @click="showColor" :src="image.src">Kleuren</v-btn>  
        <v-btn v-if="image" :key="image.id" @click="showBrand" :src="image.src">Automerken </v-btn>
    </div>
    <Info />
    <img v-if="image" :key="image.id" :src="image.src">
</template>

<script>
import Button from './Button'
import Info from './Info'

export default {
    name: "ChangeChart",
    components: {
        'v-btn' :  Button,
        Info
    },
```