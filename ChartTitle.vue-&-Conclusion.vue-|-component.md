Elke afbeelding / grafiek heeft een titel en een conclusie. Dus heb ik componenten gemaakt voor de twee dingen. Met de slot tag kan ik een tekst plaatsen die er automatisch zal staan wanneer ik de component leeg laat. Dit is een default tekst.

`ChartTitle.vue`

```jsx
<template>
    <h3>
        <slot>Zet hier je titel</slot>
    </h3>
</template>

<script>
export default {
    name: "ChartTitle"
}
</script>

<style scoped>
h3{
        margin: 2em 0;
    }
</style>
```

`Conclusion.vue`

```jsx
<template>
    <section>
        <p>
            <slot> Zet hier je conclusie </slot>
        </p>
    </section>
</template>

<script>
export default {
    name: "Conclusion",
}
</script>
```

Deze componenten gebruik ik in `Main.vue` zoals volgt:

```jsx
<template>
    <h1>Wat voor personenauto zien we het meest in Nederland?</h1>

    <Introduction />

    <section>   
        <chart-title>In de grafiek hieronder kun je zien welke kleuren en automerken populair zijn onder personenauto’s in Nederland.</chart-title>
        <ChangeChart />
        <Info />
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