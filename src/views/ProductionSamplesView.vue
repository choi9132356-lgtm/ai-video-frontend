<script setup>
import { weddingScenes } from '../data/weddingScenes.js'

const groups = [
  {
    title: '식전영상 장면',
    items: weddingScenes
  },
  {
    title: '캐릭터보드와 시나리오',
    items: [
      ['character-board.png', '신랑·신부 캐릭터보드'],
      ['booth-groom.png', '후드 차림 캐릭터보드'],
      ['booth-bride.png', '베이지 가디건 캐릭터보드'],
      ['home-bride.png', '그레이 블라우스 캐릭터보드'],
      ['home-groom.png', '니트 차림 캐릭터보드'],
      ['stage-groom.png', '검은 정장 캐릭터보드'],
      ['stage-bride.png', '핑크 재킷 캐릭터보드'],
      ['storyboard.png', '웨딩 시나리오보드']
    ]
  }
]
</script>

<template>
  <main class="samples">
    <h1>디즈니 스타일 제작 샘플</h1>
    <p>식전영상에 사용한 장면과 제작 과정에서 만든 캐릭터보드, 시나리오를 볼 수 있어요.</p>
    <section v-for="group in groups" :key="group.title">
      <h2>{{ group.title }}</h2>
      <div class="sample-grid">
        <a v-for="[file, label] in group.items" :key="file" :href="`/wedding-film/${file}`"
          target="_blank" rel="noopener noreferrer" :aria-label="label + ' 크게 보기'">
          <img :src="`/wedding-film/${file}`" alt="" loading="lazy" decoding="async" />
          <span>{{ label }} <span aria-hidden="true">↗</span></span>
        </a>
      </div>
    </section>
  </main>
</template>

<style scoped>
.samples { width: min(100% - 40px, 76rem); margin: 0 auto; padding: clamp(36px, 6vw, 84px) 0; }
h1 { margin: 0; font-size: clamp(2rem, 5vw, 4rem); letter-spacing: -0.055em; }
p { color: #d5c9be; line-height: 1.65; word-break: keep-all; }
section { margin-top: clamp(32px, 6vw, 72px); }
.sample-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr)); gap: 16px; }
a { overflow: hidden; border: 1px solid #ffffff32; border-radius: 14px; color: inherit; text-decoration: none; }
a:hover, a:focus-visible { border-color: #f8e9d5; }
img { display: block; width: 100%; aspect-ratio: 16 / 9; object-fit: contain; background: #211e1d; }
a > span { display: flex; justify-content: space-between; padding: 14px; }
</style>
