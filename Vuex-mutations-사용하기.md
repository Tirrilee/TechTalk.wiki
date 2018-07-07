## Overview
Mutations 이란 Vuex의 데이터 값을 변경하는 로직들을 의미한다. 앞서 사용한 getters와의 차이점은
1. 인자를 받아 Vuex에 넘겨줄 수 있고
2. computed가 아닌 methods에 등록

뒤에 나오게 될 Actions 와의 차이점은
1. Mutations는 동기적 로직을 정의
2. Actions는 비동기적 로직을 정의

### store.js
```javascript
...
export const store = new Vuex.Store({
  state: {
    products:[
    	{name:'사과', price:5000},
    	{name:'바나나', price:4000},
    	{name:'포도', price:6000}
    ]
  },
  getters:{
  	saleProducts:state => {
  		var saleProducts = state.products.map( product => {
  			return {
  				name:"**"+product.name+"**",
  				price:product.price/2
  			}
  		});
  	return saleProducts;
  	}
  },
  mutations:{
    reducePrice:state => {
      state.products.forEach(product => {
        product.price -= 1;
      })
    }
  }
})
```

### component.js
```javascript
<template>
  <div class="container">
    <app-search></app-search>
    <ul>
      <li v-for="product in saleProducts">
        <span class="name">{{ product.name }}</span>
        <span class="price">{{ product.price }}</span>
      </li>
    </ul>
    <button v-on:click="reducePrice">Reduce Price</button>
  </div>
</template>

<script>
import SearchBar from '../components/shelter/SearchBar'

export default {
  computed:{
    saleProducts(){
      return this.$store.getters.saleProducts;
    }
  },
  methods:{
    reducePrice:fuction(){
      this.$store.commit('reducePrice');
    }
  },
  components: {
    'app-search': SearchBar,
  }
}
</script>
```