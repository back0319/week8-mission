<script setup>
import { ref, computed } from "vue";
import MovieCard from "./components/MovieCard.vue";
import AddMovieForm from "./components/AddMovieForm.vue";

const movies = ref([
  { id: 1, title: "인셉션", rating: 9.5, likes: 0, poster: "https://picsum.photos/seed/inception/300/450" },
  { id: 2, title: "어바웃 타임", rating: 9.2, likes: 0, poster: "https://picsum.photos/seed/abouttime/300/450" },
  { id: 3, title: "다크 나이트", rating: 9.2, likes: 0, poster: "https://picsum.photos/seed/darknight/300/450" },
  { id: 4, title: "기생충", rating: 8.9, likes: 0, poster: "https://picsum.photos/seed/parasite/300/450" },
]);

const nextId = ref(5);
const sortKey = ref("rating");

const sortedMovies = computed(() => {
  return [...movies.value].sort((a, b) => b[sortKey.value] - a[sortKey.value]);
});

const handleLike = (targetId) => {
  const movie = movies.value.find((m) => m.id === targetId);
  if (movie) movie.likes++;
};

const handleDelete = (targetId) => {
  movies.value = movies.value.filter((m) => m.id !== targetId);
};

const handleAdd = ({ title, rating }) => {
  movies.value.push({
    id: nextId.value++,
    title,
    rating,
    likes: 0,
    poster: `https://picsum.photos/seed/${nextId.value}/300/450`,
  });
};

const handleUpdate = ({ id, title, rating }) => {
  const movie = movies.value.find((m) => m.id === id);
  if (movie) {
    movie.title = title;
    movie.rating = rating;
  }
};
</script>

<template>
  <div class="container">
    <h2>🎬 영화 리스트</h2>

    <div class="sort-bar">
      <button :class="['sort-btn', { active: sortKey === 'rating' }]" @click="sortKey = 'rating'">
        평점 높은 순
      </button>
      <button :class="['sort-btn', { active: sortKey === 'likes' }]" @click="sortKey = 'likes'">
        좋아요 많은 순
      </button>
    </div>

    <AddMovieForm :movies="movies" @add-movie="handleAdd" />

    <main class="movie-grid">
      <MovieCard
        v-for="m in sortedMovies"
        :key="m.id"
        :movie="m"
        @like-movie="handleLike"
        @delete-movie="handleDelete"
        @update-movie="handleUpdate"
      />
    </main>
  </div>
</template>

<style scoped>
.container {
  padding: 40px;
  font-family: sans-serif;
  max-width: 1000px;
  margin: 0 auto;
  background-color: #f8f9fa;
  min-height: 100vh;
}
h2 {
  text-align: center;
  margin-bottom: 24px;
  color: #34495e;
  font-weight: 800;
}
.sort-bar {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 24px;
}
.sort-btn {
  padding: 10px 20px;
  border: 2px solid #bdc3c7;
  border-radius: 20px;
  background: #fff;
  color: #7f8c8d;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s;
}
.sort-btn.active {
  background-color: #3498db;
  border-color: #3498db;
  color: #fff;
}
.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 25px;
}
</style>
