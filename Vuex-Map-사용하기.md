## Overview
map을 사용해서 Getters와  Actions를 좀 더 쉽게 불러올 수 있다.

### component.js
```javascript
<template>
  <div class="container">
    <app-search></app-search>
    <app-filter-by-period></app-filter-by-period>
    <div><br> Parents counter : {{ this.$store.state.period }} <br></div>
    <ul>
      <li v-for="product in saleProducts">
        <span class="name">{{ product.name }}</span>
        <span class="price">{{ product.price }}</span>
      </li>
    </ul>
    <button v-on:click="reducePrice(4)">
      Reduce Price
    </button>
  </div>
</template>

<script>
import SearchBar from '../components/shelter/SearchBar'
import { mapActions } from 'vuex'
import { mapGetters } from 'vuex'

export default {
  computed:{
    products(){
      return this.$store.state.products;
    },
    ...mapGetters([
      'reduceProuducts'
    ])
  },
  methods:{
    ...mapActions([
      'reducePrice'
    ])
  },
  components: {
    'app-search': SearchBar,
  }
}
</script>
```