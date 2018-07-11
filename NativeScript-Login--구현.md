## Overview
NativeScript Vue에서 Vuex를 사용하여 간단하게 로그인 기능을 구현했다.

#### 템플릿
```html
<template>
  <Page actionBarHidden="true">
  	<FlexboxLayout class="page">
  		<StackLayout class="form">
  			<Image class="logo" src="~/images/logo.png" />
          	<Label class="header" text="APP NAME" />

          	<StackLayout class="input-field" marginBottom="25">
	            <TextField class="input" 
	            v-model="email"
	            hint="카카오계정(이메일)" 
	            keyboardType="email" 
	            autocorrect="false" 
	            autocapitalizationType="none" 
	            returnKeyType="next" 
	            fontSize="18" />
	            <StackLayout class="hr-light" />
          	</StackLayout>

          	<StackLayout class="input-field" marginBottom="25">
	            <TextField 
	            v-model="password"
	            ref="password" 
	            class="input" 
	            hint="비밀번호(4-16자리)" 
	            secure="true" 
	            returnKeyType="done" 
	            fontSize="18" />
	            <StackLayout class="hr-light" />
          	</StackLayout>
          	<Button 
          	text="카카오톡으로 로그인하기" 
          	@tap="submit" 
          	class="btn btn-primary m-t-20" />
  		</StackLayout>
  	</FlexboxLayout>
  </Page>
</template>
```
#### Vuex 모듈
```javascript
const httpModule = require("http");
const router = require("../../router/index")

const state = {
  email:'',
  password:''
};


const mutations = {

  setEmail:(state, payload) => {
    state.email = payload;
  },
  setPassword:(state, payload) => {
    state.password = payload;
  },
  submit(state) {
    
    httpModule.request({
      url: "https://httpbin.org/post",
      method: "POST",
      headers: { "Content-Type": "application/json" },
      content: JSON.stringify({
          username: state.email,
          password: state.password
      })
    }).then((response) => {
      const result = response.content.toJSON();
      const str = response.content.toString();
      console.log(result);

      router.replace('/tab');
      return alert({
        title: "로그인 성공!",
        okButtonText: "확인",
        message: str
      })
    }, (e) => {
      return alert(e)
    });
  }
};

const actions = {
  submit:(context) => {
    setTimeout(function(){
      context.commit('submit')
    }, 100)
  },
};

export default {
  state,
  mutations,
  actions,
};

```
#### 스크립트
```html
<script>
import { mapActions } from 'vuex'
import { mapState } from 'vuex'

export default {
  	computed:{
      	email: {
			get(){
				return this.$store.state.user.email;
			},
			set(payload){
				this.$store.commit('setEmail', payload);
			}
	    },
	    password:{
	    	get(){
	    		return this.$store.state.user.password;
	    	},
	    	set(payload){
	    		this.$store.commit('setPassword', payload)
	    	}
	    }
  	},
  	methods: mapActions([
      'submit',
    ]),
}
</script>
```

#### 정리
아직 Login API를 만들지 않아서 에러에 대한 적용은 하지 않은 상태이다.