<script setup>
import { computed, ref } from 'vue'

const screens = [
  { file: 'cover', label: '청첩장 표지' },
  { file: 'greeting', label: '초대 인사말' },
  { file: 'film', label: '초대 영상' },
  { file: 'ceremony', label: '예식 안내와 달력' },
  { file: 'gallery', label: '웨딩 사진 갤러리' },
  { file: 'location', label: '오시는 길' },
  { file: 'closing', label: '마무리 인사와 공유' }
]
const index = ref(0)
const current = computed(() => screens[index.value])
const imageUrl = computed(() => `/invitation/${current.value.file}.png`)

function move(step) {
  index.value = (index.value + step + screens.length) % screens.length
}
</script>

<template>
  <main class="invitation-page">
    <h1>모바일 청첩장</h1>
    <p>결혼 소식을 하객에게 전할 모바일 청첩장을 제작해 드립니다. 청첩장만 따로 주문할 수 있어요.</p>
    <p class="price">10,000원</p>
    <div class="actions">
      <a
        class="sample-link"
        href="https://invite.movieday.co.kr/w/f9e4b88d-69c0-494d-b825-a7090dbbe9d5"
        target="_blank"
        rel="noopener noreferrer"
      >
        청첩장 샘플 보기
      </a>
      <a
        class="contact-link"
        href="https://open.kakao.com/o/sIMtr0Ci"
        target="_blank"
        rel="noopener noreferrer"
      >
        카카오톡으로 청첩장 주문 문의
      </a>
    </div>
    <section class="invitation-gallery" aria-labelledby="invitation-gallery-title">
      <h2 id="invitation-gallery-title">청첩장 화면 미리보기</h2>
      <div class="gallery-controls">
        <button type="button" @click="move(-1)" aria-label="이전 화면">←</button>
        <span aria-live="polite">{{ current.label }} · {{ index + 1 }} / {{ screens.length }}</span>
        <button type="button" @click="move(1)" aria-label="다음 화면">→</button>
      </div>
      <a class="screen-link" :href="imageUrl" target="_blank" rel="noopener noreferrer" :aria-label="current.label + ' 이미지 크게 보기'">
        <img :src="imageUrl" :alt="current.label" />
      </a>
    </section>
  </main>
</template>

<style scoped>
.invitation-page {
  max-width: 44rem;
  margin: 0 auto;
  padding: clamp(3rem, 8vw, 6rem) 1.5rem;
  text-align: center;
}

h1 {
  font-size: clamp(2rem, 6vw, 3.5rem);
  margin: 0 0 1rem;
}

p {
  line-height: 1.7;
  margin: 0 0 1.75rem;
  word-break: keep-all;
}

.price {
  font-size: 1.75rem;
  font-weight: 700;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.75rem;
}

.contact-link,
.sample-link {
  display: inline-block;
  padding: 0.85rem 1.25rem;
  border-radius: 0.75rem;
  font-weight: 700;
  text-decoration: none;
}

.invitation-gallery {
  margin-top: 3.5rem;
  padding: 1.5rem 1rem;
  border-radius: 20px;
  background: #211d1c;
}

.invitation-gallery h2 {
  margin: 0 0 1rem;
}

.gallery-controls {
  display: grid;
  grid-template-columns: 44px minmax(0, 1fr) 44px;
  align-items: center;
  gap: 10px;
  max-width: 28rem;
  margin: 0 auto 1rem;
}

.gallery-controls button {
  min-height: 44px;
  border: 1px solid #ad9386;
  border-radius: 50%;
  background: transparent;
  color: #fff6e9;
  font-size: 1.2rem;
  cursor: pointer;
}

.screen-link {
  display: flex;
  justify-content: center;
  min-height: min(65vh, 620px);
  align-items: center;
}

.screen-link img {
  display: block;
  max-width: 100%;
  max-height: min(65vh, 620px);
  border-radius: 10px;
}

.contact-link {
  background: #fbb474;
  color: #18121f;
}

.sample-link {
  border: 1px solid currentColor;
  color: inherit;
}
</style>
