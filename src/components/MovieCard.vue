<script setup>
import { ref } from "vue";

const props = defineProps({
  movie: {
    type: Object,
    required: true,
  },
});
const emit = defineEmits(["like-movie", "delete-movie", "update-movie"]);

const isEditing = ref(false);
const editTitle = ref("");
const editRating = ref("");

const startEdit = () => {
  editTitle.value = props.movie.title;
  editRating.value = props.movie.rating;
  isEditing.value = true;
};

const saveEdit = () => {
  if (!editTitle.value.trim() || editRating.value === "" || editRating.value === null) {
    alert("제목과 평점을 모두 입력해주세요.");
    return;
  }
  const ratingNum = parseFloat(editRating.value);
  if (ratingNum < 0 || ratingNum > 10) {
    alert("평점은 0에서 10 사이로 입력해주세요.");
    return;
  }
  emit("update-movie", {
    id: props.movie.id,
    title: editTitle.value.trim(),
    rating: ratingNum,
  });
  isEditing.value = false;
};
</script>

<template>
  <div class="card">
    <div class="poster-area">
      <img :src="movie.poster" :alt="movie.title" class="poster" />
    </div>
    <div class="content-area">
      <template v-if="isEditing">
        <input v-model="editTitle" type="text" class="edit-input" />
        <input v-model="editRating" type="number" min="0" max="10" step="0.1" class="edit-input" />
      </template>
      <template v-else>
        <h3>{{ movie.title }}</h3>
        <p class="rating">평점: ⭐ {{ movie.rating }} / 10</p>
        <p class="likes">❤️ 좋아요: {{ movie.likes }}</p>
      </template>

      <div class="btn-group">
        <template v-if="isEditing">
          <button class="btn save-btn" @click="saveEdit">저장</button>
        </template>
        <template v-else>
          <button class="btn like-btn" @click="$emit('like-movie', movie.id)">👍 추천</button>
          <button class="btn edit-btn" @click="startEdit">✏️ 수정</button>
          <button class="btn del-btn" @click="$emit('delete-movie', movie.id)">🗑 삭제</button>
        </template>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s ease;
}
.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
}
.poster-area {
  position: relative;
  width: 100%;
  height: 300px;
}
.poster {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.content-area {
  padding: 20px;
  text-align: center;
}
h3 {
  margin: 0 0 10px 0;
  color: #2c3e50;
  font-size: 1.4rem;
}
.rating {
  font-weight: 600;
  color: #f39c12;
  margin: 5px 0;
}
.likes {
  font-weight: 600;
  color: #e74c3c;
  margin: 5px 0 20px 0;
}
.edit-input {
  width: 100%;
  padding: 8px 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
  text-align: center;
  box-sizing: border-box;
}
.btn-group {
  display: flex;
  gap: 8px;
  justify-content: center;
  margin-top: 12px;
}
.btn {
  padding: 9px 12px;
  cursor: pointer;
  border: none;
  border-radius: 6px;
  font-weight: bold;
  font-size: 0.85rem;
  transition: opacity 0.2s;
  flex: 1;
}
.btn:hover {
  opacity: 0.8;
}
.like-btn {
  background-color: #3498db;
  color: white;
}
.edit-btn {
  background-color: #f39c12;
  color: white;
}
.del-btn {
  background-color: #e74c3c;
  color: white;
}
.save-btn {
  background-color: #2ecc71;
  color: white;
}
</style>
