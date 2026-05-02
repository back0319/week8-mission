<script setup>
import { ref } from "vue";

const props = defineProps({
  movies: {
    type: Array,
    required: true,
  },
});
const emit = defineEmits(["add-movie"]);

const title = ref("");
const rating = ref("");

const handleSubmit = () => {
  if (!title.value.trim() || rating.value === "" || rating.value === null) {
    alert("제목과 평점을 모두 입력해주세요.");
    return;
  }
  const newTitle = title.value.trim();
  const isDuplicate = props.movies.some((m) => m.title === newTitle);
  if (isDuplicate) {
    alert("이미 등록된 영화 제목입니다.");
    return;
  }
  const ratingNum = parseFloat(rating.value);
  if (ratingNum < 0 || ratingNum > 10) {
    alert("평점은 0에서 10 사이로 입력해주세요.");
    return;
  }
  emit("add-movie", { title: newTitle, rating: ratingNum });
  title.value = "";
  rating.value = "";
};
</script>

<template>
  <div class="form-wrap">
    <h3>🎬 영화 등록</h3>
    <div class="form-row">
      <input v-model="title" type="text" placeholder="영화 제목" class="form-input" />
      <input v-model="rating" type="number" placeholder="평점 (0~10)" min="0" max="10" step="0.1" class="form-input rating-input" />
      <button class="add-btn" @click="handleSubmit">등록</button>
    </div>
  </div>
</template>

<style scoped>
.form-wrap {
  background: #fff;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 30px;
}
h3 {
  margin: 0 0 16px 0;
  color: #2c3e50;
  font-size: 1.1rem;
}
.form-row {
  display: flex;
  gap: 10px;
  align-items: center;
}
.form-input {
  padding: 10px 14px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 0.95rem;
  flex: 1;
}
.rating-input {
  min-width: 200px;
  max-width: 220px;
  flex: none;
}
.add-btn {
  padding: 10px 20px;
  background-color: #2ecc71;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  white-space: nowrap;
}
.add-btn:hover {
  opacity: 0.85;
}
</style>
