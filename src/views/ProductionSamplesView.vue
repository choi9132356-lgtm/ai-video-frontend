<script setup>
import { computed, ref } from 'vue'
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

const groupIndex = ref(0)
const itemIndex = ref(0)
const currentGroup = computed(() => groups[groupIndex.value])
const currentItem = computed(() => currentGroup.value.items[itemIndex.value])
const imageUrl = computed(() => `/wedding-film/${currentItem.value[0]}`)

function selectGroup(index) {
  if (groupIndex.value === index) return
  groupIndex.value = index
  itemIndex.value = 0
}

function move(step) {
  const count = currentGroup.value.items.length
  itemIndex.value = (itemIndex.value + step + count) % count
}
</script>

<template>
  <main class="samples">
    <h1>디즈니 스타일 제작 샘플</h1>
    <p>식전영상에 사용한 장면과 제작 과정에서 만든 캐릭터보드, 시나리오를 볼 수 있어요.</p>
    <div class="sample-tabs" aria-label="제작 샘플 분류" role="group">
      <button v-for="(group, index) in groups" :key="group.title" type="button"
        :aria-pressed="groupIndex === index" @click="selectGroup(index)">
        {{ group.title }}
      </button>
    </div>
    <section class="sample-carousel" :aria-label="currentGroup.title"
      @keydown.left.prevent="move(-1)" @keydown.right.prevent="move(1)">
      <a class="sample-image" :href="imageUrl" target="_blank" rel="noopener noreferrer"
        :aria-label="currentItem[1] + ' 크게 보기'">
        <img :src="imageUrl" :alt="currentItem[1]" decoding="async" />
      </a>
      <div class="sample-controls">
        <button type="button" aria-label="이전 이미지" @click="move(-1)">←</button>
        <span aria-live="polite">{{ currentItem[1] }} · {{ itemIndex + 1 }} / {{ currentGroup.items.length }}</span>
        <button type="button" aria-label="다음 이미지" @click="move(1)">→</button>
      </div>
    </section>
  </main>
</template>

<style scoped>
.samples { width: min(100% - 40px, 76rem); margin: 0 auto; padding: clamp(36px, 6vw, 84px) 0; }
h1 { margin: 0; font-size: clamp(2rem, 5vw, 4rem); letter-spacing: -0.055em; }
p { color: #695157; line-height: 1.65; word-break: keep-all; }
.sample-tabs { display: flex; flex-wrap: wrap; gap: 10px; margin: 24px 0 16px; }
.sample-tabs button, .sample-controls button { border: 1px solid var(--studio-border); background: var(--studio-surface); color: var(--studio-accent); font: inherit; font-weight: 700; cursor: pointer; }
.sample-tabs button { border-radius: 999px; padding: 9px 15px; }
.sample-tabs button[aria-pressed="true"] { color: white; background: var(--studio-accent); border-color: var(--studio-accent); }
.sample-image { display: block; overflow: hidden; border: 1px solid var(--studio-border); border-radius: 14px; cursor: zoom-in; }
.sample-image:hover, .sample-image:focus-visible { border-color: var(--studio-accent); }
.sample-image img { display: block; width: 100%; height: clamp(200px, 60vh, 600px); object-fit: contain; background: var(--studio-soft); }
.sample-controls { display: grid; grid-template-columns: 44px minmax(0, 1fr) 44px; align-items: center; gap: 12px; max-width: 32rem; margin: 16px auto 0; text-align: center; }
.sample-controls button { width: 44px; height: 44px; border-radius: 50%; font-size: 20px; }
.sample-controls button:hover { background: var(--studio-tint); }
</style>
