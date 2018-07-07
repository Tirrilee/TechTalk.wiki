# Vuex 시작하기

## state

### store.js
```vue
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export const store = new Vuex.Store({
  state: {
    period: ''
  }
})
```