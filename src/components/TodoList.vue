<template>
<div>
  <div v-for="(t,index) in todos" v-bind:key="t.id" class="card mt-2">
    <div class="card-body p-2 d-flex align-items-center">
      <div class="form-check flex-grow-1">
      <input class="form-check-input" type="checkbox" :value="t.completed" @change="toggleTodo(index)">
      <!-- <label class="form-check-label" :style="t.completed ? todoStyle : {}">{{ t.subject }}</label> -->
      <!-- 클래스바인딩 -->
      <label class="form-check-label" :class="{ todo: t.completed }">{{ t.subject }}</label>
      </div>
      <div><button class="btn btn-danger btn-sm" @click="deleteTodo(index)">Delete</button></div>
    </div>
  </div>
</div>
</template>

<script>
export default {
  setup (props, { emit }) {
    const toggleTodo = (index) => {
      emit('toggle-todo', index)
    }

    const deleteTodo = (index) => {
      emit('delete-todo', index)
    }

    return {
      toggleTodo,
      deleteTodo
    }
  },
  props: {
    todos: {
      type: Array,
      required: true
    }
  },
  emits: ['toggle-todo', 'delete-todo']
}
</script>

<style>

</style>