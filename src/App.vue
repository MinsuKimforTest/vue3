<template>
<div class="container">
  <h4>count: {{count}}</h4>
  <h4>double count computed : {{doubleCountComputed}}</h4>
  <h4>double count computed : {{doubleCountComputed}}</h4>
  <h4>double count method : {{doubleCountMethod()}}</h4>
  <h4>double count method : {{doubleCountMethod()}}</h4>
  <button @click="count++">Add One</button>
  <h2>To-Do List</h2>
  <TodoSimpleFormVue @add-todo="addTodo" />
  <div v-if="!todos.length">추가된 Todo가 없습니다.</div>
  <TodoListVue :todos="todos" @toggle-todo="toggleTodo" @delete-todo="deleteTodo" />
</div>
</template>

<script>
import { ref, reactive, computed } from 'vue'
import TodoSimpleFormVue from './components/TodoSimpleForm.vue'
import TodoListVue from './components/TodoList.vue'

export default {
  components: {
    TodoSimpleFormVue,
    TodoListVue
  },
  setup () {
    const toggle = ref(false)
    const todos = ref([])
    const todoStyle = { textDecoration: 'line-through', color: 'gray' }

    const name2 = reactive({
      minsu: 'minsu is good people'
    })

    const addTodo = (todo) => {
      console.log(todo)
      todos.value.push(todo)
    }

    const toggleTodo = (index) => {
      console.log(todos.value[index])
      todos.value[index].completed = !todos.value[index].completed
      console.log(todos.value[index])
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

    const count = ref(1)
    const doubleCountComputed = computed(() => {
      console.log('computed')
      return count.value * 2
    })

    const doubleCountMethod = () => {
      console.log('method')
      return count.value * 2
    }

    return {
      updateName2,
      addTodo,
      todos,
      onToggle,
      todoStyle,
      deleteTodo,
      toggleTodo,
      count,
      doubleCountComputed,
      doubleCountMethod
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
