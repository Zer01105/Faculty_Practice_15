<template>
  <div class="container mt-5">
    <h1 class="text-center mb-4">Моя коллекция книг</h1>

    <div class="row mb-4">
      <div class="col-lg-8 mx-auto">
        <form @submit.prevent="addBook" class="card p-3 shadow-sm">
          <div class="mb-3">
            <input
              v-model="newBook.title"
              type="text"
              class="form-control"
              placeholder="Название книги"
              required
            >
          </div>

          <div class="mb-3">
            <input
              v-model="newBook.description"
              type="text"
              class="form-control"
              placeholder="Описание"
              required
            >
          </div>

          <div class="mb-3">
            <input
              v-model="newBook.image"
              type="text"
              class="form-control"
              placeholder="Ссылка на фото"
              required
            >
          </div>

          <div class="d-flex gap-2">
            <button class="btn btn-primary" type="submit">
              Добавить
            </button>

            <select v-model="sortType" class="form-select">
              <option value="new">Сначала новые</option>
              <option value="old">Сначала старые</option>
              <option value="az">По названию А-Я</option>
              <option value="za">По названию Я-А</option>
            </select>
          </div>
        </form>
      </div>
    </div>

    <div class="row">
      <div
        v-for="book in sortedBooks"
        :key="book.id"
        class="col-md-6 col-lg-4 mb-4"
      >
        <div class="card h-100 shadow-sm">
          <img
            :src="book.image"
            class="card-img-top"
            alt="Обложка книги"
            style="height: 300px; object-fit: cover;"
          >

          <div class="card-body d-flex flex-column">
            <h5 class="card-title">{{ book.title }}</h5>
            <p class="card-text">{{ book.description }}</p>

            <button
              @click="removeBook(book.id)"
              class="btn btn-danger mt-auto"
            >
              Удалить
            </button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="sortedBooks.length === 0" class="alert alert-secondary text-center">
      Пока нет книг в коллекции
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const books = ref([])

const newBook = ref({
  title: '',
  description: '',
  image: ''
})

const sortType = ref('new')

const addBook = () => {
  books.value.push({
    id: Date.now(),
    title: newBook.value.title,
    description: newBook.value.description,
    image: newBook.value.image
  })

  newBook.value = {
    title: '',
    description: '',
    image: ''
  }
}

const removeBook = (id) => {
  books.value = books.value.filter(book => book.id !== id)
}

const sortedBooks = computed(() => {
  const arr = [...books.value]

  if (sortType.value === 'new') {
    return arr.sort((a, b) => b.id - a.id)
  }

  if (sortType.value === 'old') {
    return arr.sort((a, b) => a.id - b.id)
  }

  if (sortType.value === 'az') {
    return arr.sort((a, b) => a.title.localeCompare(b.title, 'ru'))
  }

  if (sortType.value === 'za') {
    return arr.sort((a, b) => b.title.localeCompare(a.title, 'ru'))
  }

  return arr
})
</script>