https://github.com/nuxt/nuxt.js/issues/2890

### Store.js
```javascript
const httpModule = require("http");
const state = {
  notices:[
    {id:1, title:"게시물 제목1", content:"게시물 내용 조금", notice:"에 공감이 표시 되었습니다."}
  ], 
};

const mutations = {
  setNotices: function (state, data) {
      state.notices = data;
  }
};

const actions = {
  getNotices({ commit }) {
      httpModule.request({
      url: "https://jsonplaceholder.typicode.com/posts",
      method: "GET"
  }).then((response) => {

      var data = response.content.toJSON();
      console.log("성공");
      commit('setNotices', data);

    }, (e) => {
  });
  }
};


export default {
  state,
  mutations,
  actions,
};

```

### Component.vue
```html
<template>
  	<ScrollView>
        <StackLayout class="home-panel" paddingTop="0">
          <!-- On Android the card view plugin requires adding an external library
              therefore it can't be demoed on Playground. You will have to download this project
              and build it locally to try it on Android -->
        <CardView v-for="item in notices" class="card" elevation="0">
        	<StackLayout>
	            <StackLayout class="card-layout" padding="20 50">
      					<Label class="h3" :text="item.title"/>
      					<Label class="body" textWrap="true" :text="item.content" />
      					<Label class="body" textWrap="true" :text="item.notice"/>
	            </StackLayout>
	            <StackLayout class="hr-light" backgroundColor="#00b5ff"/>
        	</StackLayout>
        </CardView>
        </StackLayout>
  	</ScrollView>
</template>

<script>
export default {
    created(){
      this.$store.dispatch('getNotices')
    },
    computed: {
        notices() {
          return this.$store.state.timeline.notices;
        },
    },
}
</script>
```