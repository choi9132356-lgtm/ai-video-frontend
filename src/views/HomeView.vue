<script setup>
import { computed, ref } from 'vue'

const styles = [
  { key: 'disney', name: '디즈니 스타일', image: '/wedding-film/scene-sample.png' },
  { key: 'ghibli', name: '지브리 스타일', image: '/ghibli.png' },
  { key: 'cinematic', name: '시네마틱 실사', image: '/cinematic.jpg' }
]
const scenes = [
  ['living-room', '거실에서 마주 보는 두 사람'],
  ['photo-booth', '네 컷 사진'],
  ['stage', '무대 위의 순간'],
  ['hotel', '호텔 로비에서의 인사'],
  ['workshop', '작업실 풍경']
]
const slides = [
  ...scenes.map(([file, label]) => ({
    ...styles[0], image: `/wedding-film/${file}.png`, label
  })),
  ...styles.slice(1)
]
const activeIndex = ref(0)
const activeStyle = computed(() => slides[activeIndex.value])

function move(step) {
  activeIndex.value = (activeIndex.value + step + slides.length) % slides.length
}
</script>

<template>
  <main class="studio-home">
    <section class="studio-hero" aria-label="웨딩 영상 스타일">
      <Transition name="poster">
        <img :key="activeStyle.image" :src="activeStyle.image" alt="" class="hero-poster" />
      </Transition>
      <div class="hero-copy">
        <h1>우리의 이야기를<br />한 편의 영화로.</h1>
        <p>식전영상부터 프로포즈, 환갑 축하 영상까지. 소중한 사람과의 이야기를 디즈니 스타일 애니메이션으로 만듭니다.</p>
        <div class="hero-actions">
          <RouterLink class="studio-button" to="/showcase">영상 샘플 보기 ↗</RouterLink>
          <RouterLink
            class="studio-button secondary"
            :to="{ path: '/order', query: { style: activeStyle.key } }"
          >{{ activeStyle.name }}로 주문하기</RouterLink>
        </div>
      </div>
      <div class="poster-navigation">
        <RouterLink
          :to="{ path: '/order', query: { style: activeStyle.key } }"
          aria-live="polite"
        >{{ activeStyle.label || activeStyle.name }} ↗</RouterLink>
        <button type="button" aria-label="이전 스타일" @click="move(-1)">←</button>
        <button type="button" aria-label="다음 스타일" @click="move(1)">→</button>
      </div>
    </section>

    <section class="studio-section">
      <h2>영상 스타일 고르기</h2>
      <div class="style-grid">
        <RouterLink
          v-for="style in styles"
          :key="style.key"
          :to="{ path: '/order', query: { style: style.key } }"
          class="style-tile"
        >
          <img :src="style.image" alt="" loading="lazy" />
          <span>{{ style.name }} <span aria-hidden="true">↗</span></span>
        </RouterLink>
      </div>
    </section>

    <section class="studio-section invitation-feature">
      <div>
        <h2>디즈니 모바일 청첩장</h2>
        <p>신랑·신부의 사진을 바탕으로 두 사람을 닮은 디즈니 스타일 캐릭터를 만들어요. 두 사람이 주인공인 맞춤 애니메이션과 예식 안내를 청첩장 링크 하나에 담아 하객에게 전할 수 있어요.</p>
        <p class="invitation-price">청첩장 단독 주문 10,000원</p>
        <RouterLink class="studio-button" to="/invitation">청첩장 보기 ↗</RouterLink>
      </div>
      <RouterLink class="invitation-cover" to="/invitation">
        <img src="/invitation/cover.png" alt="모바일 청첩장 표지 샘플 보기" width="810" height="1388" loading="lazy" />
      </RouterLink>
    </section>
  </main>
</template>

<style scoped>
.studio-home { padding: clamp(14px, 3vw, 42px); }
.studio-hero {
  position: relative;
  isolation: isolate;
  min-height: clamp(510px, 68vw, 740px);
  display: flex;
  flex-direction: column;
  justify-content: end;
  overflow: hidden;
  border-radius: 24px;
  background: #493a37; color: #fff;
}
.studio-hero::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  background: linear-gradient(80deg, #101011e8, #10101164 62%, transparent),
    linear-gradient(0deg, #101011c9, transparent 55%);
}
.hero-poster { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; z-index: -2; }
.poster-enter-active, .poster-leave-active { transition: opacity 450ms ease; }
.poster-enter-from, .poster-leave-to { opacity: 0; }
.hero-copy { padding: clamp(24px, 6vw, 88px); padding-bottom: 32px; }
.hero-copy h1 { margin: 0; font-size: clamp(2.6rem, 7vw, 6rem); line-height: 1.07; letter-spacing: -0.065em; }
.hero-copy p, .invitation-feature p { line-height: 1.65; word-break: keep-all; }
.hero-copy p { max-width: 32rem; color: #f5ebe1; margin: 1.25rem 0 1.75rem; }
.hero-actions { display: flex; flex-wrap: wrap; gap: 12px; }
.studio-button { display: inline-block; padding: 12px 18px; border: 1px solid #f8e9d5; border-radius: 8px; background: #f8e9d5; color: #1d1917; font-weight: 750; text-decoration: none; }
.studio-button.secondary { color: #fff; background: #1118; border-color: #fff8; }
.poster-navigation { display: flex; align-items: center; gap: 8px; justify-content: end; padding: 0 clamp(24px, 6vw, 88px) 24px; }
.poster-navigation a { color: #fff; text-decoration: none; margin-right: 10px; }
.poster-navigation button { height: 44px; width: 44px; border: 1px solid #fff8; border-radius: 50%; background: #1119; color: white; font-size: 20px; cursor: pointer; }
.poster-navigation button:hover { background: #fff; color: #111; }
.studio-section { max-width: 84rem; margin: clamp(44px, 7vw, 100px) auto; }
.studio-section h2 { margin: 0 0 18px; font-size: clamp(1.6rem, 4vw, 2.5rem); letter-spacing: -0.05em; }
.style-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 16px; }
.style-tile { overflow: hidden; border: 1px solid #ead7d2; border-radius: 14px; background: #fffdfb; color: #502e38; text-decoration: none; }
.style-tile img { width: 100%; aspect-ratio: 16 / 10; object-fit: cover; display: block; }
.style-tile > span { display: flex; justify-content: space-between; padding: 16px; }
.style-tile:hover { border-color: #b76e80; }
.invitation-feature { display: grid; grid-template-columns: 1fr minmax(160px, 28%); align-items: center; gap: clamp(20px, 5vw, 64px); padding: clamp(24px, 5vw, 60px); border-radius: 16px; background: #f8e0df; color: #502e38; }
.invitation-feature h2, .invitation-feature p { margin: 0; }
.invitation-feature h2 { margin-bottom: 12px; }
.invitation-feature .invitation-price { margin-top: 12px; font-weight: 750; }
.invitation-feature .studio-button { margin-top: 16px; background: #8f3e55; color: white; border-color: #8f3e55; }
.invitation-cover { display: block; width: min(100%, 240px); justify-self: center; }
.invitation-cover img { display: block; width: 100%; height: auto; border-radius: 12px; }
@media (max-width: 640px) {
  .style-grid { grid-template-columns: 1fr; }
  .poster-navigation { justify-content: start; }
  .invitation-feature { grid-template-columns: 1fr; }
}
@media (prefers-reduced-motion: reduce) {
  .poster-enter-active, .poster-leave-active { transition: none; }
}
</style>
