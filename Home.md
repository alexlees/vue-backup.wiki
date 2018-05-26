# vue-backup
***
> A vue backup component
一个Vue回到顶部组件

***
## Build Setup

``` bash
# install dependencies
npm i vue-backup -s
yarn add vue-backup
```
***
## Usage
```javascript
// main.js
// global init component
import Vue from 'vue'
import backUp from 'vue-backup'

Vue.use(backUp) // 全局安装 默认组件名称 v-backup

new Vue({
  el: '#app',
  components: { App },
  template: '<App/>'
})
// local init component
// app.vue
import { backToUp } from 'vue-backup'

export default {
  name: 'App',
  components: {
    [backToUp.name]: backToUp // 局部安装 推荐使用该形式 使用组件默认名称
  }
}
```

```html
// app.vue
<template>
  <div id="app">
    <someThingYourComponents/>
    <v-backup icon="rocket" :scrollDuration="1000"/>
  </div>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>

</style>

```

***

## props
| name | desc | type | default | required |
| :--: | :--: | ---: | :-----: | :------: |
| scrollY | 控制backUp出现时机(>=500) | Number | 500 | false |
| scrollDuration | 控制backUp向上动画时长(ms) | Number | 0 | false |
| className | 覆盖backUp样式 | String | '' | false |
| icon | 内部icon切换 | String | 'default' | false |

***

## slot
| name | desc | info |
| :--: | :--: | ---: |
| default | icon插槽 | 不传递会使用组件默认icon |

***

## Event
| name | desc | param |
| :--: | :--: | ---: |
| scrollTop | 回到顶部触发 | true |

***

## TODO
- [ x ] 自定义icon(slot 实现)
- [ x ] 覆盖样式(props 实现)
- [ x ] 滚动到顶部 触发事件

***

## Change

* 新增props icon 用于使用内部icon 'default' | 'fold' | 'rocket'
* 组件改名 从backUp 到 v-backup
## [Github](https://github.com/alexlees)

