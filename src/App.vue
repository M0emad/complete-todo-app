<script setup>
import { ref, onMounted, computed, watch } from "vue";

let todos = ref([]);
const name = ref("");

const input_content = ref("");
const input_category = ref(null);

const todos_asc = computed(() =>
  [...todos.value].sort((a, b) => b.created_at - a.created_at),
);

const completedCount = computed(
  () => todos.value.filter((todo) => todo.done).length,
);
const canAddTodo = computed(
  () => input_content.value.trim().length > 0 && input_category.value !== null,
);

const today = computed(() =>
  new Intl.DateTimeFormat("en", {
    weekday: "long",
    month: "short",
    day: "numeric",
  }).format(new Date()),
);

const addTodo = () => {
  if (input_content.value.trim() === "" || input_category.value === null) {
    return;
  }

  todos.value.push({
    content: input_content.value,
    category: input_category.value,
    done: false,
    created_at: new Date().getTime(),
  });
  input_content.value = "";
  input_category.value = null;
};
const removeTodo = (todo) => {
  todos.value = todos.value.filter((t) => t !== todo);
};
watch(
  todos,
  (newValue) => {
    localStorage.setItem("todos", JSON.stringify(newValue)) || [];
  },
  { deep: true },
);

watch(name, (newValue) => {
  localStorage.setItem("name", newValue);
});
onMounted(() => {
  name.value = localStorage.getItem("name") || "";
  todos.value = JSON.parse(localStorage.getItem("todos")) || [];
});
</script>

<template>
  <main class="app">
    <header class="topbar">
      <div class="brand" aria-label="Planly">
        <span class="brand-mark">P</span>
        <span>Planly</span>
      </div>
      <p class="today">{{ today }}</p>
    </header>

    <div class="workspace">
      <section class="greeting" aria-labelledby="greeting-title">
        <p class="eyebrow">MY DAY</p>
        <h1 id="greeting-title">
          <span>Good to see you,</span>
          <input
            type="text"
            aria-label="Your name"
            placeholder="friend"
            v-model="name"
          />
        </h1>
      </section>

      <section class="create-todo" aria-labelledby="create-title">
        <div class="section-heading">
          <h2 id="create-title">Create a task</h2>
          <span class="task-count">{{ todos.length }} total</span>
        </div>

        <form @submit.prevent="addTodo">
          <label class="task-input">
            <span class="sr-only">Task description</span>
            <input
              type="text"
              placeholder="What needs to get done?"
              v-model="input_content"
            />
          </label>

          <div class="category-row">
            <div class="options" aria-label="Task category">
              <label>
                <input
                  type="radio"
                  name="category"
                  value="business"
                  v-model="input_category"
                />
                <span class="category-card">
                  <span class="category-icon business-icon" aria-hidden="true">
                    <svg viewBox="0 0 24 24">
                      <path d="M9 6V4h6v2m-9 4h12M5 8h14v10H5z" />
                    </svg>
                  </span>
                  <span>
                    <strong>Work</strong>
                    <small>Projects & tasks</small>
                  </span>
                </span>
              </label>

              <label>
                <input
                  type="radio"
                  name="category"
                  value="personal"
                  v-model="input_category"
                />
                <span class="category-card">
                  <span class="category-icon personal-icon" aria-hidden="true">
                    <svg viewBox="0 0 24 24">
                      <path
                        d="M12 21s-7-4.35-7-10a4 4 0 0 1 7-2.65A4 4 0 0 1 19 11c0 5.65-7 10-7 10z"
                      />
                    </svg>
                  </span>
                  <span>
                    <strong>Personal</strong>
                    <small>Life & wellbeing</small>
                  </span>
                </span>
              </label>
            </div>

            <button class="add-todo" type="submit" :disabled="!canAddTodo">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12 5v14M5 12h14" />
              </svg>
              Add task
            </button>
          </div>
        </form>
      </section>

      <section class="todo-list" aria-labelledby="todo-title">
        <div class="section-heading">
          <h2 id="todo-title">Today</h2>
          <div class="progress" aria-label="Task completion">
            <span>{{ completedCount }} of {{ todos.length }} done</span>
            <span class="progress-track">
              <span
                :style="{
                  width: todos.length
                    ? `${(completedCount / todos.length) * 100}%`
                    : '0%',
                }"
              ></span>
            </span>
          </div>
        </div>

        <div v-if="todos.length" class="list">
          <article
            v-for="todo in todos_asc"
            :key="todo.created_at"
            class="todo-item"
            :class="{ done: todo.done }"
          >
            <label class="todo-check">
              <input type="checkbox" v-model="todo.done" />
              <span class="checkmark" aria-hidden="true">
                <svg viewBox="0 0 24 24"><path d="m5 12 4 4 10-10" /></svg>
              </span>
              <span class="sr-only">Mark task complete</span>
            </label>

            <div class="todo-content">
              <input
                type="text"
                aria-label="Task description"
                v-model="todo.content"
              />
              <span class="category-pill" :class="todo.category">
                {{ todo.category === "business" ? "Work" : "Personal" }}
              </span>
            </div>

            <button
              class="delete"
              type="button"
              :aria-label="`Delete ${todo.content}`"
              @click="removeTodo(todo)"
            >
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <path d="M4 7h16M9 7V4h6v3m-8 0 1 13h8l1-13M10 11v5M14 11v5" />
              </svg>
              <span>Delete</span>
            </button>
          </article>
        </div>

        <div v-else class="empty-state">
          <span class="empty-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24">
              <path d="M8 3h8l1 3h3v15H4V6h3l1-3zm0 8 2 2 6-6" />
            </svg>
          </span>
          <h3>Your day is clear</h3>
          <p>Add a task above and make progress one step at a time.</p>
        </div>
      </section>
    </div>
  </main>
</template>
