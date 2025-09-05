<template>
<!-- <div v-show="toggle">true</div>
<div v-show="!toggle">false</div>
<button @click="onToggle">Click</button>

<div v-if="toggle">true</div>
<div v-else>false</div>
<button @click="onToggle">Click</button> -->
<div class="container">
  <h2>To-Do List</h2>
  <TodoSimpleForm />
  <form @submit.prevent="onSubmit">
    <div class="d-flex">
      <div class="flex-grow-1 mr-2">
    <input class="form-control" type="text" v-model="todo" placeholder="Type new to-do">
    </div>
    <div>
      <button class="btn btn-primary" type="submit">ADD</button>
    </div>
    </div>
    <div v-show="hasError" style="color:red">This Field cannot be empty</div>
  </form>
  <div v-if="!todos.length">추가된 Todo가 없습니다.</div>
  <div v-for="(t,index) in todos" v-bind:key="t.id" class="card mt-2">
    <div class="card-body p-2 d-flex align-items-center">
      <div class="form-check flex-grow-1">
      <input class="form-check-input" type="checkbox" v-model="t.completed">
      <!-- <label class="form-check-label" :style="t.completed ? todoStyle : {}">{{ t.subject }}</label> -->
      <!-- 클래스바인딩 -->
      <label class="form-check-label" :class="{ todo: t.completed }">{{ t.subject }}</label>
      </div>
      <div><button class="btn btn-danger btn-sm" @click="deleteTodo(index)">Delete</button></div>
    </div>
  </div>
</div>

  <!-- <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/about">About</router-link>
  </nav> -->
  <router-view/>
</template>

<script>
import { ref, reactive } from 'vue'
import TodoSimpleFormVue from './components/TodoSimpleForm.vue'

export default {
  components: {
    TodoSimpleFormVue
  },
  setup () {
    const toggle = ref(false)
    const todo = ref('')
    const todos = ref([])
    const hasError = ref(false)
    const todoStyle = { textDecoration: 'line-through', color: 'gray' }

    const name2 = reactive({
      minsu: 'minsu is good people'
    })

    const greeting = (todo) => {
      return 'Hello, ' + todo
    }

    const consoleLog = () => {
      // console.log('hello world')
      todo.value = 'MINSUzzzz'
    }

    const updateName = (e) => {
      console.log(e.target.value)
      console.log(e)
      todo.value = e.target.value
    }

    const onSubmit = (e) => {
      if (todo.value === '') {
        hasError.value = true
      } else {
        hasError.value = false
        todos.value.push({
          id: Date.now(),
          subject: todo.value,
          completed: false
        })
      }
      todo.value = ''
    }

    const onToggle = () => {
      toggle.value = !toggle.value
    }

    const updateName2 = () => {
      name2.minsu = 'minsu is bad person'
    }

    const deleteTodo = (index) => {
      todos.value.splice(index, 1)
      console.log('delete todo')
      console.log(index)
    }

    return {
      todo,
      name2,
      greeting,
      consoleLog,
      updateName,
      updateName2,
      onSubmit,
      todos,
      toggle,
      onToggle,
      hasError,
      todoStyle,
      deleteTodo
    }
  }
}
</script>

<style>
.todo {
  color: grey;
  text-decoration: line-through;
}

.name {
  color: red;
}
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
}

nav {
  padding: 30px;
}

nav a {
  font-weight: bold;
  color: #2c3e50;
}

nav a.router-link-exact-active {
  color: #42b983;
}
</style>
