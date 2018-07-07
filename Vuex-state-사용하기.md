## Overview
state를 사용하여 데이터 바인딩을 할 때 methods와 computed 속성에 따른 차이를 알아보려고 한다.

- methods
    - onclick과 같은 함수에 사용한다.

- computed
    - 계산된 값을 바인딩 하는데 사용한다.
## methods 속성

### store.js
```javascript
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export const store = new Vuex.Store({
  state: {
    period: ''
  }
})
```
### child.js
```javascript
<template>
  <div id="filter-by-period" class="mt-2">
    <button type="button" @click="temporary">일시</button>
    <button type="button" @click="shortTerm">단기</button>
    <button type="button" @click="longTerm">중장기</button>
  </div>
</template>

<script>
export default {
  name: 'FilterByPeriod',
  methods: {
    temporary () {
      this.$store.state.period = '일시'
    },
    shortTerm () {
      this.$store.state.period = '단기'
    },
    longTerm () {
      this.$store.state.period = '중장기'
    }
  }
}
</script>
```

### parents.js
```javascript
<template>
  <div class="container">
    <app-search></app-search>
    <app-filter-by-period></app-filter-by-period>
    <div><br> Parents counter : {{ this.$store.state.period }} <br></div>
  </div>
</template>

<script>
import SearchBar from '../components/shelter/SearchBar'
import FilterByPeriod from '../components/shelter/FilterByPeriod'

export default {
  components: {
    'app-search': SearchBar,
    'app-filter-by-period': FilterByPeriod
  }
}
</script>
```

## computed 속성

### store.js
```javascript
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export const store = new Vuex.Store({
  state: {
    products:[
    	{name:'사과', price:5000},
    	{name:'바나나', price:4000},
    	{name:'포도', price:6000}
    ]
  }
})
```

### component.js
```javascript
<template>
  <div class="container">
    <app-search></app-search>
    <app-filter-by-period></app-filter-by-period>
    <div><br> Parents counter : {{ this.$store.state.period }} <br></div>
    <ul>
      <li v-for="product in products">
        <span class="name">{{ product.name }}</span>
        <span class="price">{{ product.price }}</span>
      </li>
    </ul>
  </div>
</template>

<script>
import SearchBar from '../components/shelter/SearchBar'
import FilterByPeriod from '../components/shelter/FilterByPeriod'

export default {
  computed:{
    products(){
      return this.$store.state.products;
    }
  },
  components: {
    'app-search': SearchBar,
    'app-filter-by-period': FilterByPeriod
  }
}
</script>
```