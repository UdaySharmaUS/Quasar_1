<template>
  <li class="task-item">
    <strong>{{index}} -> {{ task.name }}</strong> (ID: {{ task.Id }}) - {{ task.Company }}
  </li>
</template>

<script>
export default {
  name: 'Task',
  props: {
    task: Object,
    index: Number
  }
}
</script>

<style scoped>
.task-item {
  list-style: none;
  padding: 10px;
  margin: 8px 0;
  background: #f2f2f2;
  border-radius: 8px;
}
</style>
