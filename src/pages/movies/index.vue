<script setup lang="ts">
import { ref, useTemplateRef, onMounted } from 'vue'
import TheLoader from '@/components/TheLoader.vue'
import TheButton from '@/components/TheButton.vue'
import { RouterLink } from 'vue-router'

export interface ResponseData {
  Search: Movie[]
  totalResults: string
  Response: string
}
export interface Movie {
  Title: string
  Year: string
  imdbID: string
  Type: string
  Poster: string
}

const movies = ref<Movie[]>([])
const isLoading = ref(false)
const searchText = ref('')
const hasSearched = ref(false)
const inputRef = useTemplateRef('abc')

onMounted(function () {
  inputRef.value?.focus()
})

async function fetchMovies() {
  if (isLoading.value || !searchText.value.trim()) return
  isLoading.value = true
  await new Promise(resolve => setTimeout(resolve, 2000))
  const response = await fetch(`https://omdbapi.com/?apikey=9d38c929&s=` + searchText.value)
  const data = await response.json()
  movies.value = data.Search ?? []
  hasSearched.value = true
  isLoading.value = false
}

// https://localhost:5173/movies
// https://localhost:5173/movies/tt19273122
// https://localhost:5173/dashboard/posts/12345
</script>

<template>
  <h1 class="title">영화 검색</h1>
  <p class="subtitle">제목으로 찾고, 포스터를 눌러 상세 정보를 확인하세요.</p>

  <form class="search" @submit.prevent="fetchMovies">
    <label class="sr-only" for="movie-search">검색할 영화 제목</label>
    <input
      id="movie-search"
      ref="abc"
      v-model="searchText"
      type="search"
      placeholder="예: Interstellar"
      autocomplete="off">
    <TheButton :loading="isLoading">검색</TheButton>
  </form>

  <div v-if="isLoading" class="state">
    <TheLoader />
    <p>영화를 찾는 중입니다.</p>
  </div>

  <ul v-else-if="movies.length" class="grid">
    <li v-for="movie in movies" :key="movie.imdbID">
      <RouterLink class="card" :to="'/movies/' + movie.imdbID">
        <img
          v-if="movie.Poster !== 'N/A'"
          class="poster"
          :src="movie.Poster"
          alt=""
          @error="movie.Poster = 'N/A'">
        <span v-else class="poster poster-empty">포스터 없음</span>
        <span class="card-title">{{ movie.Title }}</span>
        <span class="card-year">{{ movie.Year }}</span>
      </RouterLink>
    </li>
  </ul>

  <p v-else-if="hasSearched" class="state">
    검색 결과가 없습니다. 다른 제목으로 검색해 보세요.
  </p>
  <p v-else class="state">
    보고 싶은 영화 제목을 입력하고 검색을 눌러 보세요.
  </p>
</template>

<style scoped>
.title {
  margin: 0;
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: #16181d;
}
.subtitle {
  margin: 6px 0 20px;
  font-size: 14px;
  color: #5b6270;
}
.search {
  display: flex;
  gap: 8px;
  max-width: 480px;
  margin-bottom: 28px;
}
.search input {
  flex: 1;
  height: 32px;
  padding: 0 12px;
  border: 1px solid #d3d8de;
  border-radius: 5px;
  font-size: 14px;
  color: #16181d;
}
.search input::placeholder {
  color: #98a0ac;
}
.search input:focus-visible {
  border-color: #007bff;
  outline: 2px solid rgb(0 123 255 / 0.25);
  outline-offset: 0;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 24px 20px;
  margin: 0;
  padding: 0;
  list-style: none;
}
.card {
  display: grid;
  gap: 2px;
  color: inherit;
  text-decoration: none;
}
.poster {
  display: block;
  width: 100%;
  aspect-ratio: 2 / 3;
  margin-bottom: 10px;
  border-radius: 8px;
  background-color: #eceff2;
  object-fit: cover;
  transition: transform 0.2s, box-shadow 0.2s;
}
.poster-empty {
  display: grid;
  place-content: center;
  font-size: 13px;
  color: #98a0ac;
}
.card:hover .poster {
  transform: translateY(-4px);
  box-shadow: 0 10px 24px rgb(22 24 29 / 0.18);
}
.card-title {
  font-size: 14px;
  font-weight: 600;
  line-height: 1.4;
  color: #16181d;
  overflow: hidden;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
}
.card-year {
  font-size: 12px;
  color: #5b6270;
}
.state {
  display: grid;
  justify-items: center;
  gap: 12px;
  padding: 56px 0;
  font-size: 14px;
  color: #5b6270;
}
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}
@media (prefers-reduced-motion: reduce) {
  .poster {
    transition: none;
  }
  .card:hover .poster {
    transform: none;
  }
}
</style>
