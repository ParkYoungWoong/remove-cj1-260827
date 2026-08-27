<script setup lang="ts">
import { ref } from 'vue'
import { useRoute, RouterLink } from 'vue-router'
import TheLoader from '@/components/TheLoader.vue'

export interface Movie {
  Title: string
  Year: string
  Rated: string
  Released: string
  Runtime: string
  Genre: string
  Director: string
  Writer: string
  Actors: string
  Plot: string
  Language: string
  Country: string
  Awards: string
  Poster: string
  Ratings: Rating[]
  Metascore: string
  imdbRating: string
  imdbVotes: string
  imdbID: string
  Type: string
  DVD: string
  BoxOffice: string
  Production: string
  Website: string
  Response: string
}

export interface Rating {
  Source: string
  Value: string
}

const route = useRoute()
const movieId = route.params.movieId
const movie = ref<Movie | null>(null)
const isLoading = ref(true)

async function fetchMovieDetails() {
  await new Promise(resolve => setTimeout(resolve, 2000))
  const response = await fetch(`https://omdbapi.com/?apikey=9d38c929&i=` + movieId)
  const data = await response.json()
  movie.value = data.Response === 'False' ? null : data
  isLoading.value = false
}
fetchMovieDetails()
</script>

<template>
  <div v-if="isLoading" class="state">
    <TheLoader />
    <p>영화 정보를 불러오는 중입니다.</p>
  </div>

  <template v-else-if="movie">
    <RouterLink class="back" to="/movies">검색 결과로 돌아가기</RouterLink>
    <article class="detail">
      <img
        v-if="movie.Poster !== 'N/A'"
        class="poster"
        :src="movie.Poster"
        :alt="`${movie.Title} 포스터`"
        @error="movie.Poster = 'N/A'">
      <div v-else class="poster poster-empty">포스터 없음</div>

      <div class="info">
        <h1>{{ movie.Title }}</h1>
        <ul class="meta">
          <li>{{ movie.Year }}</li>
          <li v-if="movie.Runtime !== 'N/A'">{{ movie.Runtime }}</li>
          <li v-if="movie.Rated !== 'N/A'">{{ movie.Rated }}</li>
          <li v-if="movie.Genre !== 'N/A'">{{ movie.Genre }}</li>
        </ul>
        <p v-if="movie.imdbRating !== 'N/A'" class="rating">
          IMDb <strong>{{ movie.imdbRating }}</strong> / 10
        </p>
        <p class="plot">{{ movie.Plot }}</p>
        <dl class="credits">
          <dt>감독</dt>
          <dd>{{ movie.Director }}</dd>
          <dt>출연</dt>
          <dd>{{ movie.Actors }}</dd>
        </dl>
      </div>
    </article>
  </template>

  <div v-else class="state">
    <p>영화 정보를 찾을 수 없습니다.</p>
    <RouterLink class="back" to="/movies">검색 결과로 돌아가기</RouterLink>
  </div>
</template>

<style scoped>
.detail {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 40px;
  align-items: start;
  margin-top: 16px;
}
.poster {
  width: 100%;
  aspect-ratio: 2 / 3;
  border-radius: 10px;
  background-color: #eceff2;
  object-fit: cover;
}
.poster-empty {
  display: grid;
  place-content: center;
  font-size: 13px;
  color: #98a0ac;
}
.back {
  font-size: 13px;
  color: #007bff;
  text-decoration: none;
}
.back:hover {
  text-decoration: underline;
}
.info h1 {
  margin: 0;
  font-size: 32px;
  font-weight: 700;
  line-height: 1.25;
  letter-spacing: -0.02em;
  color: #16181d;
}
.meta {
  display: flex;
  flex-wrap: wrap;
  gap: 4px 18px;
  margin: 10px 0 0;
  padding: 0;
  list-style: none;
  font-size: 14px;
  color: #5b6270;
}
.rating {
  margin: 16px 0 0;
  font-size: 14px;
  color: #5b6270;
}
.rating strong {
  font-size: 20px;
  color: #16181d;
}
.plot {
  margin: 20px 0 0;
  max-width: 62ch;
  font-size: 15px;
  line-height: 1.7;
  color: #34383f;
}
.credits {
  display: grid;
  grid-template-columns: 56px 1fr;
  gap: 8px 16px;
  margin: 24px 0 0;
  font-size: 14px;
  line-height: 1.6;
}
.credits dt {
  color: #98a0ac;
}
.credits dd {
  margin: 0;
  color: #34383f;
}
.state {
  display: grid;
  justify-items: center;
  gap: 12px;
  padding: 56px 0;
  font-size: 14px;
  color: #5b6270;
}
@media (max-width: 720px) {
  .detail {
    grid-template-columns: 1fr;
    gap: 24px;
    max-width: 320px;
  }
  .info h1 {
    font-size: 24px;
  }
}
</style>
