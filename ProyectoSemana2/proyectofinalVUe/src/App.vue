<template>
  <div id="app">
    <h1>Mi Lista de Tareas</h1>

    <!-- Formulario para añadir nuevas tareas -->
    <form @submit.prevent="addTask">
      <input
        v-model="newTask"
        placeholder="Añadir una nueva tarea"
      >
      <button>Añadir</button>
    </form>

    <!-- Lista de tareas -->
    <ul>
      <li v-for="(task, index) in tasks" :key="index" :class="{ completed: task.done }">
        <span @click="toggleTaskStatus(task)">
          {{ task.text }}
        </span>
        <button @click="removeTask(index)">Eliminar</button>
      </li>
    </ul>

    <!-- Propiedad computada que muestra el estado de las tareas -->
    <p>
      <strong>Resumen:</strong>
      {{ tasksSummary }}
    </p>

  </div>
</template>

<script>
export default {
  data() {
    return {
      newTask: '',
      // Las tareas se cargarán desde localStorage o será un array vacío
      tasks: []
    };
  },
  // `created` es un hook del ciclo de vida que se ejecuta cuando la instancia de Vue es creada.
  created() {
    // Al cargar la app, intentamos obtener las tareas de localStorage.
    const savedTasks = localStorage.getItem('tasks');
    if (savedTasks) {
      this.tasks = JSON.parse(savedTasks);
    }
  },
  computed: {
    // Propiedad computada para mostrar el resumen de tareas
    tasksSummary() {
      const total = this.tasks.length;
      const completed = this.tasks.filter(task => task.done).length;
      const pending = total - completed;
      return `${completed} completadas, ${pending} pendientes.`;
    }
  },
  watch: {
    // Observador que reacciona a los cambios en la lista de tareas
    tasks: {
      handler(newTasks) {
        // Guardamos la lista actualizada en localStorage
        localStorage.setItem('tasks', JSON.stringify(newTasks));
        console.log('Tareas guardadas en localStorage!');
      },
      // `deep: true` es necesario para que el watcher detecte cambios dentro de los objetos del array.
      deep: true
    }
  },
  methods: {
    addTask() {
      if (this.newTask.trim() === '') return;
      this.tasks.push({ text: this.newTask, done: false });
      this.newTask = '';
    },
    removeTask(index) {
      this.tasks.splice(index, 1);
    },
    toggleTaskStatus(task) {
      task.done = !task.done;
    }
  }
};
</script>

<style>
#app {
  max-width: 500px;
  margin: 40px auto;
  font-family: sans-serif;
}
form {
  display: flex;
  margin-bottom: 20px;
}
input {
  flex-grow: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
button {
  padding: 10px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  margin-left: 10px;
  cursor: pointer;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
}
li.completed span {
  text-decoration: line-through;
  color: #999;
}
li span {
  cursor: pointer;
}
li button {
  background-color: #e74c3c;
  font-size: 12px;
  padding: 5px 8px;
}
</style>