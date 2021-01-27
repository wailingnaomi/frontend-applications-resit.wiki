Om met Vue te werken, installeer je eerst Vue door in de terminal `npm install vue` in de command line in te tikken. Vervolgen ga ik  Vue CLI installeren om een project mee te bouwen.

## Vue CLI

Vue CLI is een systeem waarmee je snel een Vue project mee kan opztten. Dit systeem installeer je ook door `npm install -g @vue/cli` in de command line te doen. 

Nu kan ik gaan werken met Vue. Om te beginnen maak ik een project aan door `vue create 'project-naam'` in te voeren in de terminal. Zo wordt een standaard Vue template gegeven waar ik in kan werken. 

## Lifecycle

In `main.js` import ik `createApp` zodat ik Vue creëer. Ik import vervolgens `App.vue` om deze in de HTML te laten renderen door de id te pakken met app. 

```jsx
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

`App.vue` is de pagina die rendert in de html met de id app. Alle componenten die we in dit bestand zetten, wordt geladen in de browser.