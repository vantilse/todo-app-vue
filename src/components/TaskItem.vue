<template>
  <div class="task-item">
    <header>
      <h3>{{ task.title }}</h3>
    </header>
    
    <main>
      <p>{{ task.text }}</p>
    </main>
    
    <footer>
      <button @click="completeTask" class="complete-btn">Выполнено</button>
      <button @click="deleteTask" class="delete-btn">Удалить</button>
    </footer>
  </div>
</template>

<script setup lang="ts">
interface Task {
  id: number;
  title: string;
  text: string;
  completed?: boolean;
}

const props = defineProps<{
  task: Task;
}>();

const emit = defineEmits(['complete', 'delete']);

function completeTask() {
  emit('complete', props.task.id);
}

function deleteTask() {
  emit('delete', props.task.id);
}
</script>

<style scoped>
.task-item {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
  margin-bottom: 12px;
  background-color: #f9f9f9;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.task-item header h3 {
  margin: 0 0 8px 0;
  color: #333;
}

.task-item main p {
  margin: 0 0 12px 0;
  color: #666;
  line-height: 1.4;
}

.task-item footer {
  display: flex;
  gap: 8px;
}

.complete-btn {
  background-color: #4CAF50;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}

.complete-btn:hover {
  background-color: #45a049;
}

.delete-btn {
  background-color: #f44336;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}

.delete-btn:hover {
  background-color: #da190b;
}
</style>