# Vue 2 与 Vue 3 面经：40 道常见面试题

> **怎么用**：先遮住答案，用一句话回答题目，再用一个项目场景解释原因。时间紧就看第 1 题的对照表，接着做最后 4 道现场题。
>
> **版本约定**：Vue 2 以 2.6 / 2.7 为主，Vue 3 示例默认使用组合式 API。只有特定小版本才支持的写法会单独标出。代码片段相互独立。

## 目录

| 题号 | 主题 | 典型追问 |
| --- | --- | --- |
| 01–04 | [一、版本差异与基础](#一版本差异与基础) | Vue 2 能用组合式 API 吗？ |
| 05–11 | [二、响应式与侦听器](#二响应式与侦听器) | 为什么值变了，页面没变？ |
| 12–16 | [三、生命周期与更新时机](#三生命周期与更新时机) | 为什么读到的是旧 DOM？ |
| 17–22 | [四、组件通信与封装](#四组件通信与封装) | 为什么按钮点击一次却提交两次？ |
| 23–28 | [五、模板与渲染原理](#五模板与渲染原理) | 列表重排时，哪一行需要移动？ |
| 29–32 | [六、状态管理与路由](#六状态管理与路由) | 详情页切换 ID，为什么没重新请求？ |
| 33–36 | [七、项目实战与迁移](#七项目实战与迁移) | 如何处理搜索竞态、列表卡顿和内存泄漏？ |
| 37–40 | [八、现场读码与手写题](#八现场读码与手写题) | 先预测输出，再动手改代码 |

## 一、版本差异与基础

### 01. Vue 2 和 Vue 3 的核心区别是什么？

**口述版**：我会从响应式、渲染和组件开发三个方面说。Vue 2 主要拦截已存在属性的读写，Vue 3 用代理拦截对象操作，所以新增字段、数组下标赋值都更自然。渲染上，Vue 3 编译器会标记动态部分，让运行时少做比较。开发上，Vue 3 可以按业务功能组织逻辑，同时保留了选项式 API。

| 对比项 | Vue 2 | Vue 3 |
| --- | --- | --- |
| 应用入口 | `new Vue(...).$mount('#app')` | `createApp(App).mount('#app')` |
| 全局能力 | `Vue.use`、`Vue.component`、`Vue.prototype` | `app.use`、`app.component`、`app.config.globalProperties`，按应用隔离 |
| 对象响应式 | `Object.defineProperty`，数组另做处理 | `reactive` 使用 `Proxy`，`ref` 通过 `.value` 追踪 |
| 组件逻辑 | 常用 Options API，2.7 内置 Composition API | 两种 API 都支持，常用 `<script setup>` |
| 组件模板 | 普通组件要求单根节点 | 支持多根节点（Fragment） |
| 组件默认 `v-model` | `value` + `input` | `modelValue` + `update:modelValue` |
| 同节点指令优先级 | `v-for` 高于 `v-if` | `v-if` 高于 `v-for` |
| 销毁 / 卸载钩子 | `beforeDestroy`、`destroyed` | `beforeUnmount`、`unmounted` |
| 常用生态搭配 | Vue Router 3、Vuex 3 | Vue Router 4、Pinia，也可用 Vuex 4 |

**追问：用了 `<script setup>` 就一定是 Vue 3 吗？** 不一定。[Vue 2.7](https://v2.vuejs.org/v2/guide/migration-vue-2-7.html) 已回移组合式 API 和 `<script setup>`，但底层仍然是 Vue 2 的响应式系统。反过来，Vue 3 项目也完全可以继续写 `data` 和 `methods`。

### 02. 什么是 MVVM？双向绑定和响应式是一回事吗？

以搜索框为例，Model 是关键词等数据，View 是输入框和结果列表，ViewModel 是连接两者的组件逻辑。

- **数据到视图**：把 `keyword` 改为空字符串，Vue 更新输入框。这里依靠响应式追踪和渲染。
- **视图到数据**：用户输入触发事件，事件处理函数把新值写回 `keyword`。这里依靠事件监听。

`v-model` 把两个方向的代码放在一起。只写 `:value="keyword"` 时，用户虽然能打字，但不会自动改写 `keyword`。所以，**响应式解决“数据变了怎么通知视图”，双向绑定还要约定“谁把输入写回数据”**。

### 03. Vue 2 组件的 data 为什么必须是函数？

同一个组件可以产生多个实例。每个实例调用一次 `data()` 并拿到新对象，状态才不会串。比如页面有两个购物车计数器，点左边不应该让右边也加一。

```js
const shared = { count: 0 }

// 反例：即使写成函数，返回同一个对象仍然会共享状态
const BadCounter = { data: () => shared }

// 每次调用都创建新对象
const Counter = { data: () => ({ count: 0 }) }
```

**边界**：Vue 2 的根实例可以直接接收对象。Vue 3 的 `data` 选项统一使用函数。组合式 API 里也有同样的作用域问题：在 `setup()` 内创建的 ref 属于各自实例，在模块顶层创建的 ref 则会被导入方共享。

### 04. Options API、Composition API 怎么选？为什么不用 mixin？

选项式 API 按 `data / computed / methods` 分类，小组件通常很直观。组合式 API 可以把同一功能的状态、派生值、请求和清理放在一起。比如订单页可分成 `useOrderSearch()`、`useSelection()`，不必在多个选项里来回找同一段业务。

| 面试追问 | 回答要点 |
| --- | --- |
| mixin 有什么问题？ | 多个 mixin 会把属性合到同一实例，容易重名，也难一眼看出来源。组合式函数显式传参、显式返回，调用处还能改名 |
| `setup()` 里能用 `this` 吗？ | 不能靠 `this` 访问组件实例。用参数接收 props、上下文，用闭包访问状态 |
| `<script setup>` 是什么？ | 单文件组件的编译语法糖，顶层绑定可直接用于模板。其主体随组件实例执行，不是模块只执行一次 |
| 组合式 API 一定更快吗？ | 不能这样推断。它首先解决代码组织与复用问题，实际性能看依赖、更新范围和渲染成本 |

参考：[组合式 API 常见问答](https://cn.vuejs.org/guide/extras/composition-api-faq.html) · [组合式函数](https://cn.vuejs.org/guide/reusability/composables.html)

## 二、响应式与侦听器

### 05. Vue 2 如何实现响应式？哪些修改不会触发更新？

初始化时，`Observer` 遍历对象已有属性，用 `Object.defineProperty` 定义 getter 和 setter。组件渲染时，读取属性会让当前渲染 `Watcher` 订阅对应的 `Dep`；属性写入新值后，`Dep` 通知订阅者，渲染任务进入更新队列。

假设已经在 `data()` 中声明了 `user: {}` 和 `rows: ['A', 'B']`：

| 操作 | 问题 | Vue 2 写法 |
| --- | --- | --- |
| `this.user.age = 18` | 新字段没有预先定义 setter | `this.$set(this.user, 'age', 18)` |
| `delete this.user.age` | 删除属性不会调用 setter | `this.$delete(this.user, 'age')` |
| `this.rows[0] = 'C'` | Vue 2 没有给数组每个索引设置拦截 | `this.rows.splice(0, 1, 'C')` 或 `this.$set(this.rows, 0, 'C')` |
| `this.rows.length = 0` | 直接修改长度不会通知依赖 | `this.rows.splice(0)` 或 `this.rows = []` |

**追问：为什么 `push` 可以？** Vue 2 包装了 `push`、`pop`、`shift`、`unshift`、`splice`、`sort`、`reverse`。这些方法执行后会通知依赖，插入的新对象也会被观察。不能笼统地说“Vue 2 监听不了数组”。

还有两个边界：根级响应式字段应提前在 `data` 声明；如果数组元素是已观察的对象，改它**已有的响应式字段**，例如 `rows[0].name`，与替换 `rows[0]` 不是同一件事。

参考：[Vue 2 响应式原理](https://v2.vuejs.org/v2/guide/reactivity.html) · [数组方法源码](https://github.com/vuejs/vue/blob/v2.7.16/src/core/observer/array.ts)

### 06. Vue 3 为什么用 Proxy？用了 Proxy 就不会丢响应式了吗？

`Proxy` 拦截的是对象操作。通过代理读取属性时，Vue 记录当前副作用依赖哪些对象的哪些键；写入、新增或删除时，再找到受影响的副作用。常用 `track` 和 `trigger` 概括这两步。Vue 3 也对 `Map`、`Set` 等集合做了专门处理。

```js
import { reactive } from 'vue'

const raw = { count: 0 }
const state = reactive(raw)
console.log(state === raw) // false

raw.count++        // 改了底层值，但绕过代理，不会主动通知视图
state.count++      // 通过代理写入，能通知读取了 count 的订阅者
state.label = '新' // 新增属性也能被拦截
```

**追问：读取 `state.count` 会不会自动订阅所有地方？** 不会。要在依赖收集期间读取，例如模板渲染、计算属性求值或 `watchEffect` 执行时。普通的 `console.log` 不会自己变成订阅者。

参考：[深入响应式系统](https://cn.vuejs.org/guide/extras/reactivity-in-depth.html)

### 07. ref、reactive、shallowRef 怎么选？

| API | 适合的场景 | 易错点 |
| --- | --- | --- |
| `ref` | 数字、布尔值、会整体替换的接口结果 | JS 中读写 `.value`；普通对象作为值时，默认也会深层响应 |
| `reactive` | 字段经常原地修改的表单、筛选条件 | 只能接收对象类型。把局部变量重新指向另一个代理，不会通知原代理的订阅者 |
| `shallowRef` | 大型不可变数据、外部库管理的实例 | 对普通对象只追踪 `.value` 这一层，改内部字段不会自动触发更新 |

**追问：模板里永远不用写 `.value` 吗？** 顶层 ref 在模板表达式里通常自动解包，深层 `reactive` 对象的普通属性也会解包。但响应式数组和 `Map` 里的 ref 元素不会这样解包，比如 JS 中要读 `reactive([ref(1)])[0].value`。

### 08. 为什么解构后页面不更新？Vue 3.5 以后修好了吗？

从代理上取出基本类型，相当于把当时的值赋给局部变量。以后读这个变量，不再经过代理。要保留与源属性的连接，可以用 `toRef`、`toRefs` 或 getter。

```js
import { reactive, toRef, watch } from 'vue'

const state = reactive({ page: 1 })
const { page } = state
const linkedPage = toRef(state, 'page')

watch(() => state.page, value => console.log('当前页', value))
state.page++
console.log(page, linkedPage.value) // 1 2
```

**两个例外要分清**：

- 解构出的是嵌套代理对象时，修改该对象内部字段仍可能响应；但父对象换掉该字段后，局部变量仍指向旧对象。
- Vue **3.5+** 对同一个 `<script setup>` 内直接从 `defineProps()` 解构的变量有编译转换。不是所有解构都变成响应式了。要侦听解构出的 `id`，仍写 `watch(() => id, callback)`，不要传当前值。

参考：[响应式基础](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html) · [响应式 Props 解构](https://cn.vuejs.org/guide/components/props.html#reactive-props-destructure)

### 09. computed、methods 和 watch 有什么区别？

面试时用一个购物车就能讲清楚：

| 需求 | 选择 | 原因 |
| --- | --- | --- |
| 数量和单价算总价 | `computed` | 派生值按响应式依赖缓存，依赖没变时重复读取可复用结果 |
| 给不同商品格式化价格 | `methods` 或普通函数 | 可以传参，每次调用执行，模板重渲染时可能再次调用 |
| 收货地址变化后重新请求运费 | `watch` | 执行副作用，可拿到新旧值并清理上一次请求 |

**追问：`computed(() => Date.now())` 会走时吗？** 不会。时间流逝不是响应式依赖。用定时器更新一个 ref，再用计算属性格式化它，并在离开时清理定时器。

**追问：能在 computed 里排序吗？** 可以返回排序结果，但不要在 getter 里用 `items.value.sort(...)` 改原数组。可以用 `[...items.value].sort(...)`，让派生过程没有副作用。[计算属性与缓存](https://cn.vuejs.org/guide/essentials/computed.html)

### 10. watch 和 watchEffect 的依赖收集有什么区别？

- `watch(source, callback)` 只跟踪指定来源。默认懒执行，想在创建时先跑一次可加 `immediate: true`。回调里额外读取的字段不会自动加入来源。
- `watchEffect(fn)` 默认立即执行，自动跟踪执行期间同步读到的响应式数据，不直接提供新旧值。异步函数只收集第一次 `await` 之前读到的依赖。

比如筛选列表时，关键词和页码变化要请求，切换主题不应请求。要明确边界就写 `watch([keyword, page], loadList)`。如果用 `watchEffect`，又在同步部分读了主题来打印日志，切换主题也可能重新请求。

### 11. watch 为什么没监听到 push？deep 为什么拿不到旧对象？

先问清 **watch 的第一个参数是什么**。假设 `const state = reactive({ rows: [{ name: 'A' }] })`，下面几种写法并不等价：

| Vue 3 写法 | 换掉 `state.rows` | 原地 `push` | 修改行内 `name` |
| --- | --- | --- | --- |
| `watch(() => state.rows, cb)` | 触发 | 不触发 | 不触发 |
| `watch(() => state.rows, cb, { deep: 1 })`（3.5+） | 触发 | 触发 | 不触发 |
| `watch(() => state.rows, cb, { deep: true })` | 触发 | 触发 | 触发 |
| `watch(state.rows, cb)` | 不跟随替换 | 触发 | 触发 |

最后一行直接侦听的是传入的那个响应式数组，默认深层侦听。换数组后，它仍然绑定旧数组；表中的后两列指修改原来传入的数组。

`deep` 负责遍历收集依赖，**不会为你保存历史快照**。同一对象内部变更时，`newValue === oldValue` 可能是 `true`。只想比较名字，直接侦听 `() => state.rows.map(row => row.name)`，比深度侦听整棵对象树再做全量复制更有针对性。

参考：[Vue 3 侦听器](https://cn.vuejs.org/guide/essentials/watchers.html) · [数组侦听的迁移差异](https://v3-migration.vuejs.org/breaking-changes/watch.html)

## 三、生命周期与更新时机

### 12. 生命周期有哪些？请求接口应该放在 created 还是 mounted？

| 阶段 | Vue 2 选项式 | Vue 3 组合式 | 适合做什么 |
| --- | --- | --- | --- |
| 初始化 | `beforeCreate` → `created` | 通常在 `setup()` 中写初始化逻辑 | 初始化状态，发起不依赖 DOM 的请求 |
| 挂载 | `beforeMount` → `mounted` | `onBeforeMount` → `onMounted` | 挂载后获取元素、初始化图表 |
| 更新 | `beforeUpdate` → `updated` | `onBeforeUpdate` → `onUpdated` | 对比更新前后的 DOM，避免在更新后无条件改状态 |
| 缓存切换 | `activated`、`deactivated` | `onActivated`、`onDeactivated` | 恢复或暂停轮询 |
| 卸载 | `beforeDestroy` → `destroyed` | `onBeforeUnmount` → `onUnmounted` | 清理定时器、监听和外部实例 |

**回答重点**：在纯客户端页面，普通接口不必等 DOM，可以在 Vue 2 的 `created` 或 Vue 3 的 `setup` 阶段发起。需要元素尺寸的图表初始化放在挂载后。如果请求跟路由参数走，用一次 `immediate` 侦听同时处理首次加载和参数变化，避免再在 `mounted` 请求一次。

**追问：`setup` 等于 `created` 吗？** 不等于。Vue 3 混用两套 API 时，`setup()` 比选项式的 `beforeCreate` 还早。组合式 API 没有 `onCreated`。

### 13. 父子组件的生命周期执行顺序是什么？

以普通同步父子组件为例，不含异步组件、缓存和过渡。下面用 Vue 3 的选项式钩子名：

```text
首次挂载：
父 beforeCreate → 父 created → 父 beforeMount
→ 子 beforeCreate → 子 created → 子 beforeMount
→ 子 mounted → 父 mounted

父改了传给子的 prop，父子都需要更新：
父 beforeUpdate → 子 beforeUpdate → 子 updated → 父 updated

整棵子树卸载：
父 beforeUnmount → 子 beforeUnmount → 子 unmounted → 父 unmounted
```

**反问自己**：子组件只改了自己的局部计数，父组件一定执行 `updated` 吗？不一定。父组件没有依赖这个状态，也没有其他更新原因，就不需要跟着渲染。

参考：[选项式生命周期](https://cn.vuejs.org/api/options-lifecycle.html) · [组合式生命周期](https://cn.vuejs.org/api/composition-api-lifecycle.html)

### 14. 为什么数据改了，DOM 还是旧的？nextTick 做了什么？

**改状态是同步的，Vue 更新 DOM 通常是批量异步的。** 同一轮同步代码连续修改一个组件依赖的状态，Vue 会把重复的组件更新任务合并，避免每赋值一次就改一次 DOM。

```vue
<script setup>
import { ref, nextTick } from 'vue'

const editing = ref(false)
const input = ref(null)

async function edit() {
  editing.value = true
  // 此时 v-if 对应的输入框可能还没创建
  await nextTick()
  input.value?.focus()
}
</script>

<template>
  <button @click="edit">编辑</button>
  <input v-if="editing" ref="input" />
</template>
```

Vue 2 实例里对应 `await this.$nextTick()`。要先触发状态变更，再等待刷新。[nextTick](https://cn.vuejs.org/api/general.html#nexttick) 等的是 Vue 的 DOM 更新，不保证网络请求、图片加载、CSS 动画或浏览器绘制已经完成。

### 15. watch 的 flush 有哪些值？和 nextTick 怎么选？

| Vue 3 选项 | 数据变更后的回调时机 | 适用场景 |
| --- | --- | --- |
| `pre`（默认） | 父组件更新后（如果有），当前组件 DOM 更新前 | 请求数据、同步业务状态 |
| `post` | 当前组件 DOM 更新后 | 每次列表变化后读滚动高度 |
| `sync` | 变更时同步执行，不做批量合并 | 少量必须立即同步的简单状态，不适合频繁写入的数组 |

**选法**：只在这一次点击展开后聚焦，事件函数里 `await nextTick()` 更直接。无论哪里改了消息列表，都要在更新后滚到底部，用 `watch(() => messages.value.length, scrollToBottom, { flush: 'post' })`。如果同长度替换也要滚动，就不能只侦听长度。

### 16. KeepAlive 缓存的是什么？为什么页面切走了还在轮询？

缓存的是**组件实例及其状态**。普通动态组件被切走时通常会卸载；被 `KeepAlive` 缓存时只是失活，所以只在 `unmounted` 清定时器不够。

- `include / exclude` 按组件名称筛选，不是按 URL 匹配。`max` 限制缓存实例数，超出时淘汰最近最少使用的实例。
- `onActivated` 在首次挂载和每次恢复时执行，适合启动轮询。不要同时在 `onMounted` 再启动一份。
- `onDeactivated` 在进入缓存和卸载时执行，适合暂停轮询；清理函数应允许重复调用。

**追问：为什么缓存越来越多？** 检查是否用 `route.fullPath` 做组件的 key。即使只是查询参数变了，也可能为同一个页面生成不同缓存实例。[KeepAlive 生命周期](https://cn.vuejs.org/guide/built-ins/keep-alive.html)

## 四、组件通信与封装

### 17. Vue 组件通信有哪些方式？怎么选？

先判断谁拥有状态、谁需要修改它，再决定通信方式。

| 场景 | 选法 | 示例 |
| --- | --- | --- |
| 父传子 | props | 列表把一行数据传给订单卡片 |
| 子通知父 | `$emit` / `defineEmits` | 卡片通知父组件删除某个订单 |
| 父子约定可编辑值 | 组件 `v-model` | 输入框、弹窗开关 |
| 兄弟组件共享 | 状态提升到最近公共父组件 | 筛选栏改变条件，表格刷新 |
| 祖先传给深层后代 | `provide / inject` | 表单向任意层级的表单项提供校验上下文 |
| 跨路由共享业务状态 | Vuex / Pinia | 当前用户、购物车 |
| 父调用子组件的命令 | 模板 ref + 公开方法 | `focus()`、`validate()` |

**追问：子组件 emit 的事件能被祖父直接听到吗？** 组件事件不会像 DOM 事件一样冒泡，需要中间组件转发或换一种通信方式。深层依赖注入时，Vue 3 可提供 ref 和修改函数，让写操作留在提供方。[组件事件](https://cn.vuejs.org/guide/components/events.html) · [依赖注入](https://cn.vuejs.org/guide/components/provide-inject.html)

### 18. 子组件为什么不应该修改 props？编辑弹窗怎么做取消？

父组件拥有数据，子组件接收输入并通知修改意图。直接给 prop 重新赋值违反单向数据流；修改对象 prop 的内部字段虽然往往能生效，却会提前污染父组件状态。

例如用户还没点保存，列表里的姓名就跟着弹窗变了。解法是**打开时创建草稿，取消时丢弃，保存时提交**：

```js
// Vue 3 <script setup>，只复制表单要编辑的字段
import { ref } from 'vue'

const props = defineProps({ user: { type: Object, required: true } })
const emit = defineEmits(['save'])
const draft = ref(null)

function openEditor() {
  const { id, name, address } = props.user
  draft.value = { id, name, address: { city: address?.city ?? '' } }
}

function cancel() {
  draft.value = null
}

function save() {
  emit('save', draft.value)
}
```

只写 `{ ...props.user }` 是浅拷贝，`address` 仍会共享。也不要无条件深度侦听 props 并覆盖草稿，否则后台刷新可能抹掉用户正在输入的内容。

### 19. v-model 的原理是什么？Vue 2 和 Vue 3 怎么写？

要先区分**原生表单控件**和**自定义组件**。原生文本框主要是 `value` + `input`，复选框和单选框是 `checked` + `change`，下拉框是 `value` + `change`。原生指令还处理输入法组合等细节。

父组件同样写 `<SearchBox v-model="keyword" />`，组件默认协议却不同：

```vue
<!-- Vue 2 默认展开；可通过组件的 model 选项改名 -->
<SearchBox :value="keyword" @input="keyword = $event" />

<!-- Vue 3 默认展开 -->
<SearchBox :modelValue="keyword" @update:modelValue="keyword = $event" />
```

Vue 3 可用多个带参数的绑定，例如 `<Editor v-model:title="title" v-model:open="visible" />`。其中 `v-model:open` 对应 `open` 和 `update:open`，也就是 Vue 2 中 `:open.sync` 常用的那套约定。Vue 3.4+ 可以在子组件用 `defineModel('open')` 声明。

参考：[表单绑定](https://cn.vuejs.org/guide/essentials/forms.html) · [Vue 2 自定义事件](https://v2.vuejs.org/v2/guide/components-custom-events.html) · [Vue 3 组件 v-model](https://cn.vuejs.org/guide/components/v-model.html)

### 20. 默认插槽、具名插槽、作用域插槽有什么区别？

默认和具名解决“放在哪里”，作用域插槽解决“父组件写的模板如何用到子组件的数据”。两者可以组合。比如表格负责遍历每一行，调用方决定状态列怎么显示：

```vue
<!-- 子组件 OrderTable.vue，位于每行内部 -->
<slot name="status" :row="row" />

<!-- 父组件 -->
<OrderTable :rows="orders">
  <template #status="{ row }">
    {{ row.paid ? '已支付' : '待支付' }}
  </template>
</OrderTable>
```

插槽内容写在父组件，默认使用父作用域。这里能用 `row`，是因为子组件像调用函数一样把它作为参数传进来。Vue 3 中插槽统一通过 `$slots` 上的函数访问。[插槽与渲染作用域](https://cn.vuejs.org/guide/components/slots.html)

### 21. Vue 3 封装按钮，为什么点一次触发两次 click？

假设父组件写 `<BaseButton @click="submit" />`，子组件以原生 `button` 为单根节点，自己又在点击时执行 `$emit('click')`，却没声明 `emits`。这时父监听器可能既透传到了原生按钮，又收到了组件发出的事件。

**两种修法选一个**：

1. 只做样式包装，就让原生监听器透传，不再手动转发。
2. 想定义组件事件，就声明 `emits: ['click']` 或 `defineEmits(['click'])`，再明确触发一次。

**迁移追问**：Vue 2 的 `$listeners` 在 Vue 3 合入 `$attrs`，`class`、`style` 也在其中。多根节点组件要明确透传目标；外层是容器、内层才是输入框时，可用 `inheritAttrs: false`，再在输入框上写 `v-bind="$attrs"`。[透传 Attributes](https://cn.vuejs.org/guide/components/attrs.html)

### 22. 父组件通过 ref 为什么拿不到子组件的方法？

排查两个问题：**实例是否存在，方法是否公开**。挂载前或 `v-if` 为假时，模板 ref 可能为 `null`。Vue 3 的 `<script setup>` 组件还默认不公开内部绑定，要显式声明对外接口：

```vue
<script setup>
import { ref } from 'vue'

const field = ref(null)
function focus() {
  field.value?.focus()
}
defineExpose({ focus })
</script>

<template>
  <input ref="field" />
</template>
```

父组件拿到实例后可以调用 `child.value?.focus()`。适合公开聚焦、校验等命令，不必把整个表单内部状态暴露给父组件。[模板引用](https://cn.vuejs.org/guide/essentials/template-refs.html)

## 五、模板与渲染原理

### 23. v-if 和 v-show 怎么选？为什么不要把 v-if、v-for 写在同一节点？

`v-if` 初次为假时不创建对应分支，切换时会创建或销毁分支里的组件；`v-show` 初始就渲染，通过切换 CSS 的 `display` 控制显示，实例仍在。

- 很少打开、初始化很重的弹窗，优先考虑 `v-if`。
- 频繁切换、需要保留输入状态的面板，可考虑 `v-show`。隐藏不等于停止请求和定时器。

同节点时，Vue 2 先处理 `v-for`，Vue 3 先处理 `v-if`。因此 `v-if="row.visible"` 在 Vue 3 可能根本拿不到本节点的循环变量 `row`。按行过滤，用 `computed` 算出可见行；控制整个列表是否展示，把条件提到外层。[指令优先级变化](https://v3-migration.vuejs.org/breaking-changes/v-if-v-for.html)

### 24. 从模板到页面经历了什么？虚拟 DOM 一定更快吗？

1. **编译**：模板解析成语法树，经转换和代码生成得到渲染函数。使用构建工具的单文件组件通常在构建期完成。
2. **挂载**：执行渲染函数，读取响应式数据，得到描述界面的 VNode 树，并创建真实 DOM。
3. **更新**：相关依赖变化后调度渲染，生成新的 VNode，与旧树比较，把必要的差异应用到真实 DOM。

虚拟 DOM 也有创建对象和比较的成本。已知只需要改某个元素的文本时，直接改 DOM 完全可能更快。虚拟 DOM 的价值是让开发者声明目标状态，由框架统一处理复杂更新。

### 25. key 有什么用？为什么不能总用 index？

`key` 用来标记同级节点的身份。列表可重排时，优先用稳定、同级唯一的业务 ID。它关系到**哪个旧组件实例应该继续代表哪条数据**。

假设 A、B 两行各有一个保存在行组件内部的备注框，用户给 A 输入了“加急”，随后在头部插入 X：

| key 方案 | 插入前 | 插入后 | 结果 |
| --- | --- | --- | --- |
| 下标 | `0:A, 1:B` | `0:X, 1:A, 2:B` | 原来属于 A 的实例现在展示 X，局部备注可能串行 |
| 业务 ID | `A:A, B:B` | `X:X, A:A, B:B` | X 创建新实例，A 的备注仍跟着 A |

不重排且没有局部状态的简单静态列表，用下标风险较低。每次渲染都用随机数做 key 更糟：身份持续变化，组件反复重建，焦点和输入状态都可能丢失。

### 26. Vue 2 和 Vue 3 的列表 Diff 算法有什么不同？

以同层、有稳定 key 的列表为例：

- **Vue 2**：[双端比较](https://github.com/vuejs/vue/blob/v2.7.16/src/core/vdom/patch.ts)。比较旧头和新头、旧尾和新尾，再尝试旧头和新尾、旧尾和新头的交叉匹配；都没命中时，再借助 key 到旧下标的映射查找。
- **Vue 3**：[带 key 的子节点更新](https://github.com/vuejs/core/blob/v3.5.13/packages/runtime-core/src/renderer.ts)。先同步相同前缀和后缀。若中间两边都有剩余，建立新 key 到下标的映射，记录可复用节点的旧位置。发现相对顺序变化时，用最长递增子序列（LIS）找出可保留相对位置的节点，再从后向前插入或移动其余节点。

**手推一次**：旧列表 `[A, B, C, D, E]` 变为 `[A, D, B, C, E]`。

1. 头尾 A、E 已匹配，中间从 `[B, C, D]` 变为 `[D, B, C]`。
2. 按新顺序写出它们在旧中间段的位置（从 1 起）：`[3, 1, 2]`。
3. LIS 是 `[1, 2]`，对应 B、C。保留它们，只把 D 移到 B 前面。

**容易答错**：不是每次更新都要算 LIS。只在尾部追加数据，前缀匹配完直接挂载新增节点即可。节点“不移动”也不代表它的属性或内容不用更新。

### 27. Vue 3 除了 Diff，还做了哪些渲染优化？

看这段模板：`<section><h2>订单</h2><span :class="status">详情</span></section>`。真正随状态变化的是 `span` 的 class。

- **静态内容缓存**：静态标题可以复用，不必每次都重新创建、比较。
- **Patch Flag**：编译器能给动态 class 打标记，更新时针对 class 检查，不必对全部属性做通用比较。
- **Block Tree**：结构稳定的区块记录动态后代，更新时可以跳过大量静态节点。

这几个优化利用了模板在编译期提供的信息。它们减少的是运行时需要检查的内容，不代表 Vue 2 完全没有静态优化，也不代表 Vue 3 不再需要 Diff。[渲染机制](https://cn.vuejs.org/guide/extras/rendering-mechanism.html)

### 28. Teleport、KeepAlive、Suspense 分别解决什么问题？

| 组件 | 解决的问题 | 典型误区 |
| --- | --- | --- |
| [Teleport](https://cn.vuejs.org/guide/built-ins/teleport.html) | 弹窗渲染到 `body` 等目标位置，避开祖先的裁剪和层叠限制 | 改变真实 DOM 位置，不改变逻辑父子关系，props 和注入依旧有效 |
| [KeepAlive](https://cn.vuejs.org/guide/built-ins/keep-alive.html) | 切换回来时保留组件实例和局部状态 | 不等于缓存接口结果，也不会自动暂停业务任务 |
| [Suspense](https://cn.vuejs.org/guide/built-ins/suspense.html) | 协调异步 `setup`、异步组件等依赖，等待时展示后备内容 | 不会自动等待 `mounted` 中发起的所有请求；官方仍标注为实验性功能 |

## 六、状态管理与路由

### 29. 什么时候需要状态库？Vuex 和 Pinia 有什么区别？

单个弹窗的开关放在组件里，兄弟组件共享筛选条件可以先提升到父组件。多个无直接关系的页面都要读取和修改购物车，并且希望统一处理业务规则时，再引入 store。

| 维度 | Vuex 3 / 4 | Pinia |
| --- | --- | --- |
| 状态和派生值 | `state`、`getters` | 选项式用 `state`、`getters`；组合式 store 中可用 `ref`、`computed` |
| 修改状态 | `commit` 提交同步 mutation | 可直接修改、用 `$patch` 批量修改，或放进 action |
| 异步操作 | `dispatch` action，完成后提交 mutation | action 可以异步，也可以直接改状态 |
| 组织方式 | 单一 store 下划分 modules，可使用命名空间 | 按业务定义多个独立 store |

**追问：为什么从 Pinia 解构后总价不更新？** 直接解构基本类型会拿到当前值。状态和 getter 用 `storeToRefs`，action 则可直接解构：

```js
import { storeToRefs } from 'pinia'

const cart = useCartStore()
const { items, total } = storeToRefs(cart)
const { checkout } = cart
```

参考：[Vuex Action](https://vuex.vuejs.org/zh/guide/actions.html) · [Pinia 与 Vuex 的区别](https://pinia.vuejs.org/zh/introduction.html) · [解构 Store](https://pinia.vuejs.org/zh/core-concepts/)

### 30. 从 /users/1 切换到 /users/2，为什么 mounted 没有再执行？

两个地址匹配相同的 `/users/:id` 路由组件时，路由器通常会复用原实例。URL 改了，不代表组件重新挂载。

```js
// Vue 3 + Vue Router 4，loadUser 接收用户 ID
import { watch } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
watch(() => route.params.id, id => loadUser(id), { immediate: true })
```

Vue 2 项目可侦听 `'$route.params.id'`。需要在导航确认前决定是否允许切换时，用 `beforeRouteUpdate` 或 `onBeforeRouteUpdate`。只有确实想重置整个页面的局部状态时，才考虑给路由组件换 key。[响应路由参数变化](https://router.vuejs.org/zh/guide/essentials/dynamic-matching.html)

### 31. 路由守卫有哪些？登录跳转为什么会死循环？

- **全局**：`beforeEach` 常做登录判断；`beforeResolve` 在导航确认前、异步路由组件解析后运行；`afterEach` 适合埋点，不能取消导航。
- **路由独享**：`beforeEnter` 适合进入某条路由前检查。仅同一路由参数变化时，不会重新触发它。
- **组件内**：`beforeRouteEnter`、`beforeRouteUpdate`、`beforeRouteLeave`。例如编辑页离开前提示尚未保存。

```js
// Vue Router 4：明确放行登录页，避免登录页再次重定向到自己
router.beforeEach(to => {
  if (to.name === 'login') return true
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

Vue Router 3 常见的 `next` 写法要保证每条执行路径只调用一次，重定向后别再执行末尾的 `next()`。路由守卫只能控制前端导航，接口仍要由服务端鉴权。[导航守卫](https://router.vuejs.org/zh/guide/advanced/navigation-guards.html)

### 32. hash 和 history 有什么区别？为什么线上刷新会 404？

| 模式 | URL 示例 | 刷新时发生什么 |
| --- | --- | --- |
| hash | `/#/orders/42` | `#` 后面的片段不发给服务器，服务器收到的是 `/` |
| HTML5 history | `/orders/42` | 浏览器直接请求该路径，服务器若只按静态文件查找就可能返回 404 |

**为什么站内点击能打开？** 站内跳转由已加载的前端路由处理；刷新时，前端代码还没运行。部署单页应用时，应让前端页面路径回退到应用入口 `index.html`，再由前端路由匹配。不要把 API 和缺失的 JS、CSS 也回退成 HTML，前端还应有未匹配路由的 404 页面。[不同的历史记录模式](https://router.vuejs.org/zh/guide/essentials/history-mode.html)

## 七、项目实战与迁移

### 33. 搜索框先搜 A 再搜 AB，为什么最后显示的是 A？

请求发出的顺序不保证返回顺序。A 比 AB 晚完成，就可能把新结果覆盖掉。**防抖减少请求次数，取消或忽略过期请求才解决结果错乱**。

```js
import { ref, watch } from 'vue'

const keyword = ref('')
const rows = ref([])
const loading = ref(false)
const error = ref(null)

watch(keyword, async (value, _, onCleanup) => {
  const query = value.trim()
  error.value = null
  if (!query) {
    rows.value = []
    loading.value = false
    return
  }

  const controller = new AbortController()
  const { signal } = controller
  // 新一轮侦听开始前或侦听停止时，取消这一轮
  onCleanup(() => controller.abort())
  loading.value = true

  try {
    const res = await fetch('/api/search?q=' + encodeURIComponent(query), { signal })
    if (!res.ok) throw new Error('HTTP ' + res.status)
    const data = await res.json()
    if (!signal.aborted) rows.value = data.items
  } catch (err) {
    if (!signal.aborted) error.value = err
  } finally {
    // 旧请求也会走 finally，不能让它关掉新请求的加载状态
    if (!signal.aborted) loading.value = false
  }
})
```

**追问**：如果请求库不支持取消，可以给每次搜索分配递增序号，只允许最新序号写入结果、错误和加载状态。清空输入时也要让旧序号失效。上例使用回调第三个参数 `onCleanup`；Vue 3.5+ 也能用 `onWatcherCleanup`，后者必须在同步阶段注册，不能等第一次 `await` 之后再调用。[侦听器副作用清理](https://cn.vuejs.org/guide/essentials/watchers.html#side-effect-cleanup)

### 34. 首页慢、万行表格卡，分别怎么优化？

先区分首屏加载慢、交互更新慢，还是滚动时掉帧。三种问题要看的证据不一样。

| 现象 | 先查什么 | 针对性改法 | 如何验证 |
| --- | --- | --- | --- |
| 首页白屏久 | Network 请求瀑布、首屏 JS 下载和执行、关键接口耗时 | 路由按需加载，推迟非首屏图表，独立请求并行 | 相同网络条件下对比首屏传输量、LCP、关键接口完成时间 |
| 一万行表格滚动掉帧 | DOM 节点数、布局和绘制耗时 | 分页或虚拟列表，只渲染可视区和缓冲区 | 对比 DOM 数、滚动时长任务和帧耗时 |
| 选中一行却整表更新 | Vue Devtools 查看哪些行重渲染 | 给每行传稳定的布尔值 `active`，别把一直变化的 `activeId` 传给所有行 | 切换选中项时，检查是否主要只有新旧两行更新 |
| 输入一个字就卡 | 深度侦听、全量过滤排序、重复请求 | 缩小依赖范围，缓存派生值；输入防抖；必要时服务端筛选 | 对比输入到结果展示的延迟及请求次数 |

**项目怎么讲**：用“复现条件 → 证据 → 改动 → 同条件复测”回答。比如“我录了一次点击选中行的性能时间线，发现耗时在所有行重渲染，而不是接口返回。改成传 `active` 后，再看组件更新记录确认更新范围缩小了”。没有测过的数据不要编百分比。[Vue 性能优化指南](https://cn.vuejs.org/guide/best-practices/performance.html)

### 35. 页面反复进出越来越卡，怎么排查内存泄漏？

1. **复现**：在同一路径反复进入和退出，观察一次操作是否触发多份事件、请求或计时器。先确认页面是卸载了还是被缓存了。
2. **取证**：用浏览器 Memory 面板对比多轮操作、回收后的堆快照，查找持续增加的组件、已脱离文档的 DOM 和保留它们的引用链。单次内存上涨不能证明泄漏。
3. **按资源清理**：`clearInterval`，用相同函数引用 `removeEventListener`，取消订阅或请求，调用图表实例的销毁方法。Vue 2 常在 `beforeDestroy` 清理，Vue 3 可用 `onBeforeUnmount` 或 `onUnmounted`。
4. **复测**：重复相同操作，确认监听器数量不再增长，已关闭页面没有继续发请求。

**追问：watch 要自己停吗？** 在 Vue 3 的 `setup` 中同步创建、绑定到组件实例的侦听器会在卸载时停止。若在 `setTimeout` 等异步回调里创建，不能依赖自动清理，要保存并调用返回的停止函数。被 `KeepAlive` 缓存的页面失活不是卸载，暂停逻辑见第 16 题。

### 36. 让你把一个 Vue 2 老项目迁到 Vue 3，怎么做？

Vue 2 已于 **2023-12-31** [结束官方维护](https://v2.vuejs.org/eol/)。迁移的首要目标是业务行为等价，不要求同时把所有组件重写成组合式 API。

1. **盘点依赖**：确认浏览器要求、构建工具、UI 组件库、路由、状态库和自研插件是否兼容。依赖 Vue 2 私有 VNode 字段的组件要单独验证。
2. **建立回归基线**：先覆盖登录跳转、列表筛选、表单校验、弹窗保存、缓存页返回等主路径。记录构建体积与首屏指标，保留可回滚版本。
3. **选迁移路径**：小项目可直接升级；大项目可评估 [迁移构建 `@vue/compat`](https://v3-migration.vuejs.org/migration-build.html)，按组件消除兼容警告。它不是所有老依赖都能运行的保证。
4. **先改公共层，再迁业务页**：入口、路由、插件、表单组件优先。选项式组件可先保留，Vuex 也可以先升到 4，避免把框架升级、状态库替换和业务重构绑在同一次发布。
5. **验证与切换**：移除兼容开关后重新跑回归，分批发布，观察前端错误、关键操作成功率和性能，异常时回滚。

| 容易漏的改动 | 回归时重点看什么 |
| --- | --- |
| `value/input`、`.sync` 改为新的 `v-model` 协议 | 父组件赋值能回显，用户输入能回传，取消不污染原值 |
| `$listeners`、`.native`、`emits` 和 `$attrs` | 包装组件的事件没有丢失，也没有重复触发 |
| `beforeDestroy/destroyed` 改为卸载钩子 | 离开页面后轮询、监听都停止 |
| 移除过滤器、实例 `$on/$off/$once` | 格式化改为函数或计算属性；事件总线按实际数据流替换 |
| 同节点 `v-if/v-for`、数组侦听变化 | 条件行仍正确显示，增删数组仍能触发依赖逻辑 |

完整清单：[Vue 3 不兼容变更](https://v3-migration.vuejs.org/breaking-changes/)

## 八、现场读码与手写题

### 37. Vue 2 直接改数组下标，再 push 一次，页面会显示什么？

假设组件已经挂载，模板是 `<p>{{ rows.join(',') }}</p>`，初始 `rows: ['A', 'B']`。下面的代码在组件方法里执行，期间没有其他更新：

```js
this.rows[0] = 'X'
await this.$nextTick()
console.log(this.$el.textContent)

this.rows.push('C')
await this.$nextTick()
console.log(this.$el.textContent)
```

<details>
<summary>展开答案：区分数据变化和触发渲染</summary>

第一次是 `A,B`，第二次是 `X,B,C`。

赋值已经改变了数组，但这次下标写入没有通知渲染 Watcher。`$nextTick` 只是等待更新，不会强制创建一次渲染。后来的 `push` 通知了依赖，渲染时读到的自然就是包括 X 在内的完整新数组。

把第一行换成 `this.$set(this.rows, 0, 'X')`，第一次就能看到 `X,B`。

</details>

### 38. Vue 3 连续自增两次，下面的日志顺序是什么？

假设这是一个已挂载组件的 `<script setup>`，模板只有 `<p ref="el">{{ count }}</p>`。首次触发 `run()`：

```js
import { ref, watch, nextTick } from 'vue'

const count = ref(0)
const el = ref(null)

watch(count, n => console.log('pre', n, el.value.textContent))
watch(count, n => console.log('post', n, el.value.textContent), { flush: 'post' })

async function run() {
  count.value++
  count.value++
  console.log('sync', count.value, el.value.textContent)
  await nextTick()
  console.log('tick', count.value, el.value.textContent)
}
```

<details>
<summary>展开答案：每行最后一个数字来自 DOM</summary>

```text
sync 2 0
pre 2 0
post 2 2
tick 2 2
```

同步代码里状态已经变为 2，DOM 仍是 0。两次修改被批量处理，默认侦听器在当前组件 DOM 更新前执行，post 侦听器在之后执行。等待本次刷新完成，`nextTick` 后面的代码才继续。

**加问**：把第一个侦听器设为 `flush: 'sync'` 呢？它会在两次赋值时分别执行，先后看到 1 和 2，且这两次都早于 `console.log('sync', ...)`。

</details>

### 39. 手写一个支持 v-model 的开关，父组件在两个版本里都不改调用方式

要求：父组件写 `<BaseSwitch v-model="enabled" />`。子组件使用原生复选框，不维护第二份状态。父组件把 `enabled` 重置为 `false` 时，界面也要复位。

<details>
<summary>展开答案：Vue 2、Vue 3 和 defineModel 三种写法</summary>

**Vue 2：**

```vue
<template>
  <input type="checkbox" :checked="value" @change="$emit('input', $event.target.checked)" />
</template>

<script>
export default {
  props: { value: Boolean }
}
</script>
```

**Vue 3：**

```vue
<script setup>
defineProps({ modelValue: Boolean })
const emit = defineEmits(['update:modelValue'])
</script>

<template>
  <input
    type="checkbox"
    :checked="modelValue"
    @change="emit('update:modelValue', $event.target.checked)"
  />
</template>
```

**Vue 3.4+ 简写：**

```vue
<script setup>
const enabled = defineModel({ type: Boolean, required: true })
</script>

<template>
  <input type="checkbox" v-model="enabled" />
</template>
```

关键是分清两层约定：底层复选框读取 `checked`、监听 `change`，外层组件按各自版本的 `v-model` 协议收发**布尔值**，不是把整个 DOM 事件传给父组件。

</details>

### 40. 手写 useDebouncedValue，如何避免组件卸载后定时器仍执行？

要求：接收一个 ref，初始值立即可用；连续输入时，停止 300 毫秒后才更新返回值。新输入到来和组件卸载时都要清理旧定时器。

<details>
<summary>展开答案：用一次侦听器清理处理两种情况</summary>

```js
import { ref, watch } from 'vue'

// 在组件 setup 阶段同步调用，source 是文本输入对应的 ref
export function useDebouncedValue(source, delay = 300) {
  const result = ref(source.value)

  watch(source, (value, _, onCleanup) => {
    const timer = setTimeout(() => {
      result.value = value
    }, delay)
    onCleanup(() => clearTimeout(timer))
  })

  return result
}
```

用法：`const query = useDebouncedValue(keyword)`。输入框继续绑定 `keyword`，请求逻辑改为侦听 `query`，不要把输入框本身绑到延迟值上。

**自测**：初始值为空；第 0 毫秒输入 A，第 100 毫秒输入 AB。此后约 300 毫秒才应看到 AB，不应出现中间值 A。若在第 200 毫秒卸载，返回值不应再改变。

侦听器再次执行前会清理旧定时器；组件卸载时，绑定到组件的侦听器停止，也会执行清理。防抖不能撤销已经发出的请求，仍要考虑第 33 题的竞态。

</details>
