## Overview
- 실제 SearchBar 태그가 있지만 기능적인 문제가 있어.. 자체 개발진행
- TextField, Button을 FlexboxLayout으로 감싼 형태의 컴포넌트

### Install Icon Plugin
- 아이콘을 사용하기 위해 [링크](https://nativescript-vue.org/blog/using-fonticons/)를 참고하자

```bash
$ npm install nativescript-fonticon --save
```
### Component.vue
```javescript
<template>
	<AbsoluteLayout>
		<Mapbox
			width="100%" height="100%" top="0" left="0"
			class='map-box'
	        accessToken="your.accessToken"
	        mapStyle="streets"
	        latitude="37.49794199999999"
	        longitude="127.02762099999995"
	        hideCompass="true"
	        zoomLevel="13"
	        showUserLocation="false"
	        disableZoom="false"
	        disableRotation="false"
	        disableScroll="false"
	        disableTilt="false"
	        (mapReady)="onMapReady($event)">
	    </Mapbox>
	    <FlexboxLayout 
	    	class="search-bar" 
	    	width="94%" height="50" top="3%" left="3%"
	    	>
	    	<Label class="fa" :text="'fa-search' | fonticon" />
	    	<Label class="fa">{{'fa-search' | fonticon}}</Label>
	    	<TextField 
	    		:text="searchValue" 
	    		borderBottomColor="#FFF0"
	    		hint="Search hint" 
	    		returnKeyType="search"
	    		/>
		</FlexboxLayout>
	</AbsoluteLayout>
</template>

<style scoped>
	.search-bar{
		background-color: #FFF;
		width: 94%;
		margin-top: 3%;
		margin-left: 3%;
		margin-right: 3%;
	}
</style>
```
