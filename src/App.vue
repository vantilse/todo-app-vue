<template>
  <div class="app">
    <header class="app-header">
      <h1>Список дел</h1>
      <p>Всего задач: {{ tasksCount }}</p>
    </header>

    <main class="app-main">
      <div class="tasks-list">
        <div class="task-item" v-for="task in tasks" :key="task.id">
          <header>
            <h3>{{ task.title }}</h3>
          </header>
          <main>
            <p>{{ task.text }}</p>
          </main>
          <footer>
            <button @click="completeTask(task.id)" class="complete-btn">Выполнено</button>
            <button @click="deleteTask(task.id)" class="delete-btn">Удалить</button>
          </footer>
        </div>
      </div>

      <div v-if="tasks.length === 0" class="empty-state">
        <p>Задач пока нет. Добавьте первую задачу!</p>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

interface Task {
  id: number;
  title: string;
  text: string;
  completed?: boolean;
}

const tasks = ref<Task[]>([
  { 
    id: 1, 
    title: 'Изучить Vue 3', 
    text: 'Освоить основы Vue 3, композиционный API и реактивность' 
  },
  { 
    id: 2, 
    title: 'Создать ToDo приложение', 
    text: 'Разработать приложение списка дел на Vue + TypeScript' 
  },
  { 
    id: 3, 
    title: 'Изучить Vite', 
    text: 'Понять преимущества Vite перед другими сборщиками' 
  },
  { 
    id: 4, 
    title: 'Деплой проекта', 
    text: 'Выложить готовый проект на GitHub Pages' 
  }
]);

const tasksCount = computed(() => {
  return `${tasks.value.length}`;
});

function completeTask(taskId: number) {
  const task = tasks.value.find(t => t.id === taskId);
  if (task) {
    task.completed = true;
    alert(`Задача "${task.title}" выполнена!`);
  }
}

function deleteTask(taskId: number) {
  const taskIndex = tasks.value.findIndex(t => t.id === taskId);
  if (taskIndex !== -1) {
    const taskTitle = tasks.value[taskIndex].title;
    tasks.value.splice(taskIndex, 1);
    alert(`Задача "${taskTitle}" удалена!`);
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f5f5f5;
  color: #333;
}

.app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.app-header {
  text-align: center;
  margin-bottom: 30px;
  padding-bottom: 20px;
  border-bottom: 2px solid #e0e0e0;
}

.app-header h1 {
  color: #2c3e50;
  margin-bottom: 10px;
  font-size: 2.5rem;
}

.app-header p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

.tasks-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.task-item {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 16px;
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

.empty-state {
  text-align: center;
  padding: 40px;
  color: #7f8c8d;
  font-size: 1.2rem;
}
</style>