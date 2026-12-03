<template>
    <div class="gallery-container">
        <div class="gallery-header">
            <span class="eyebrow">PORTFOLIO</span>
            <h2>작업 <span>갤러리</span></h2>
            <p>Movie Day Studio가 직접 제작한 AI 영상 · 이미지 작업물을 만나보세요.</p>
        </div>

        <!-- 카테고리 필터 -->
        <div class="filter-group">
            <button
                v-for="cat in categories"
                :key="cat"
                :class="['filter-btn', { active: currentCat === cat }]"
                :aria-pressed="currentCat === cat"
                @click="selectCategory(cat)"
            >{{ cat }}</button>
        </div>

        <section v-if="activeItem" class="gallery-carousel" aria-label="갤러리 이미지"
            @keydown.left.prevent="move(-1)" @keydown.right.prevent="move(1)">
            <button type="button" class="gallery-image" :aria-label="activeItem.title + ' 크게 보기'"
                @click="openLightbox(activeItem)">
                <img :src="activeItem.src" :alt="activeItem.title" draggable="false" />
            </button>
            <div class="gallery-controls">
                <button type="button" aria-label="이전 이미지" :disabled="filteredItems.length < 2" @click="move(-1)">←</button>
                <span aria-live="polite">{{ activeItem.title }} · {{ activeIndex + 1 }} / {{ filteredItems.length }}</span>
                <button type="button" aria-label="다음 이미지" :disabled="filteredItems.length < 2" @click="move(1)">→</button>
            </div>
        </section>
        <div v-else class="empty-state">
            아직 등록된 작업물이 없습니다. 🖼️
        </div>

        <!-- 라이트박스 (크게 보기) -->
        <div v-if="selected" class="lightbox" @click.self="closeLightbox">
            <button class="lb-close" @click="closeLightbox">✕</button>
            <div class="lb-content">
                <img :src="selected.src" :alt="selected.title" />
                <div class="lb-info">
                    <h3>{{ selected.title }}</h3>
                    <span class="lb-cat">{{ selected.category }}</span>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
    import { weddingScenes } from '../data/weddingScenes.js'

    export default {
      name: 'GalleryView',
      data() {
        return {
          currentCat: '전체',
          activeIndex: 0,
          selected: null,
          // 🖼️ 작업물 목록 — 새 이미지는 public/gallery/ 에 넣고 아래에 한 줄 추가하세요.
          //    src 는 public 폴더 기준 절대경로('/gallery/파일명')로 작성합니다.
          items: [
            ...weddingScenes.map(([file, title]) => ({
              src: `/wedding-film/${file}`,
              title,
              category: '디즈니'
            })),
            { src: '/gallery/disney_1.jpeg', title: '디즈니 스타일 1', category: '디즈니' },
            { src: '/gallery/disney_2.jpeg', title: '디즈니 스타일 2', category: '디즈니' },
            { src: '/gallery/disney_3.jpeg', title: '디즈니 스타일 3', category: '디즈니' },
            { src: '/gallery/disney_4.jpeg', title: '디즈니 스타일 4', category: '디즈니' },
            { src: '/gallery/disney_5.jpeg', title: '디즈니 스타일 5', category: '디즈니' },
            { src: '/gallery/disney_6.jpg', title: '디즈니 스타일 6', category: '디즈니' },
            { src: '/gallery/disney_7.jpg', title: '디즈니 스타일 7', category: '디즈니' },
            { src: '/gallery/disney_8.jpg', title: '디즈니 스타일 8', category: '디즈니' },
            { src: '/gallery/disney_9.jpg', title: '디즈니 스타일 9', category: '디즈니' },
            { src: '/gallery/disney_10.jpg', title: '디즈니 스타일 10', category: '디즈니' },
            { src: '/gallery/disney_11.jpg', title: '디즈니 스타일 11', category: '디즈니' },
            { src: '/gallery/disney_12.jpg', title: '디즈니 스타일 12', category: '디즈니' },
            { src: '/gallery/disney_13.jpg', title: '디즈니 스타일 13', category: '디즈니' },
            { src: '/gallery/disney_14.jpg', title: '디즈니 스타일 14', category: '디즈니' },
            { src: '/gallery/disney_15.jpg', title: '디즈니 스타일 15', category: '디즈니' },
            { src: '/gallery/disney_16.jpg', title: '디즈니 스타일 16', category: '디즈니' },
            { src: '/gallery/disney_17.jpg', title: '디즈니 스타일 17', category: '디즈니' },
            { src: '/gallery/disney_18.jpg', title: '디즈니 스타일 18', category: '디즈니' },
            { src: '/gallery/disney_19.jpg', title: '디즈니 스타일 19', category: '디즈니' },
            { src: '/gallery/disney_20.jpg', title: '디즈니 스타일 20', category: '디즈니' },
            { src: '/gallery/ghibli_1.jpg', title: '지브리 스타일 1', category: '지브리' },
            { src: '/gallery/ghibli_2.png', title: '지브리 스타일 2', category: '지브리' },
            { src: '/gallery/ghibli_3.png', title: '지브리 스타일 3', category: '지브리' },
            { src: '/gallery/ghibli_4.png', title: '지브리 스타일 4', category: '지브리' },
            { src: '/gallery/ghibli_5.png', title: '지브리 스타일 5', category: '지브리' },
            { src: '/gallery/ghibli_6.jpg', title: '지브리 스타일 6', category: '지브리' },
            { src: '/gallery/ghibli_7.jpg', title: '지브리 스타일 7', category: '지브리' },
            { src: '/gallery/ghibli_8.png', title: '지브리 스타일 8', category: '지브리' },
            { src: '/gallery/ghibli_9.png', title: '지브리 스타일 9', category: '지브리' },
            { src: '/gallery/ghibli_10.png', title: '지브리 스타일 10', category: '지브리' },
            { src: '/gallery/cinematic_1.jpg', title: '시네마틱 1', category: '시네마틱' },
            { src: '/gallery/cinematic_2.jpg', title: '시네마틱 2', category: '시네마틱' },
            { src: '/gallery/cinematic_3.jpg', title: '시네마틱 3', category: '시네마틱' },
            { src: '/gallery/cinematic_4.jpg', title: '시네마틱 4', category: '시네마틱' },
            { src: '/gallery/cinematic_5.jpg', title: '시네마틱 5', category: '시네마틱' },
            { src: '/gallery/cinematic_6.jpg', title: '시네마틱 6', category: '시네마틱' },
            { src: '/gallery/cinematic_7.jpg', title: '시네마틱 7', category: '시네마틱' },
            { src: '/gallery/cinematic_8.jpg', title: '시네마틱 8', category: '시네마틱' },
            { src: '/gallery/cinematic_9.jpg', title: '시네마틱 9', category: '시네마틱' },
            { src: '/gallery/cinematic_10.jpg', title: '시네마틱 10', category: '시네마틱' },
            { src: '/gallery/intro_1.jpg', title: '인트로 1', category: '인트로' },
            { src: '/gallery/intro_2.jpg', title: '인트로 2', category: '인트로' },
            { src: '/gallery/intro_3.jpg', title: '인트로 3', category: '인트로' },
            { src: '/gallery/intro_4.jpg', title: '인트로 4', category: '인트로' },
            { src: '/gallery/intro_5.png', title: '인트로 5', category: '인트로' },
            { src: '/gallery/intro_6.png', title: '인트로 6', category: '인트로' },
            { src: '/gallery/intro_7.png', title: '인트로 7', category: '인트로' },
            { src: '/gallery/intro_8.png', title: '인트로 8', category: '인트로' },
            { src: '/gallery/intro_9.jpg', title: '인트로 9', category: '인트로' },
            { src: '/gallery/intro_10.jpg', title: '인트로 10', category: '인트로' },
          ]
        }
      },
      computed: {
        categories() {
          const set = new Set(this.items.map(i => i.category));
          return ['전체', ...set];
        },
        filteredItems() {
          if (this.currentCat === '전체') return this.items;
          return this.items.filter(i => i.category === this.currentCat);
        },
        activeItem() {
          return this.filteredItems[this.activeIndex];
        }
      },
      methods: {
        selectCategory(category) {
          if (this.currentCat === category) return;
          this.currentCat = category;
          this.activeIndex = 0;
        },
        move(step) {
          const count = this.filteredItems.length;
          if (count < 2) return;
          this.activeIndex = (this.activeIndex + step + count) % count;
        },
        openLightbox(item) {
          this.selected = item;
          document.body.style.overflow = 'hidden';
        },
        closeLightbox() {
          this.selected = null;
          document.body.style.overflow = '';
        }
      },
      beforeUnmount() {
        document.body.style.overflow = '';
      }
    }
</script>

<style scoped>
    .gallery-container {
      padding: 50px 20px 70px;
      max-width: 1200px;
      margin: 0 auto;
      width: 100%;
      box-sizing: border-box;
    }
    .gallery-header { text-align: center; margin-bottom: 40px; }
    .gallery-header .eyebrow {
      display: inline-block; font-size: 13px; font-weight: 700; letter-spacing: 0.1em;
      color: #8f3e55; background: #fae6e8; border: 1px solid #e9c1c8;
      padding: 6px 16px; border-radius: 50px; margin-bottom: 18px;
    }
    .gallery-header h2 { font-size: 34px; font-weight: 800; margin-bottom: 14px; }
    .gallery-header h2 span { background: #8f3e55; -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .gallery-header p { color: #695157; font-size: 15px; max-width: 520px; margin: 0 auto; line-height: 1.6; }

    /* 카테고리 필터 */
    .filter-group { display: flex; justify-content: center; gap: 10px; flex-wrap: wrap; margin-bottom: 36px; }
    .filter-btn {
      background: #fffdfb; color: #695157; border: 1px solid #ead7d2;
      padding: 9px 20px; border-radius: 50px; font-size: 14px; font-weight: 600; cursor: pointer;
      transition: all 0.2s;
    }
    .filter-btn:hover { color: #8f3e55; border-color: #b76e80; }
    .filter-btn.active { background: #8f3e55; color: #fff; border-color: transparent; }

    .gallery-carousel { max-width: 58rem; margin: 0 auto; }
    .gallery-image { display: block; width: 100%; padding: 0; border: 1px solid #ead7d2; border-radius: 16px; overflow: hidden; background: #fffdfb; cursor: zoom-in; }
    .gallery-image img { display: block; width: 100%; height: clamp(210px, 62vh, 640px); object-fit: contain; }
    .gallery-controls { display: grid; grid-template-columns: 44px minmax(0, 1fr) 44px; align-items: center; gap: 12px; max-width: 32rem; margin: 16px auto 0; text-align: center; }
    .gallery-controls button { width: 44px; height: 44px; border: 1px solid #d6b2ba; border-radius: 50%; color: #70384a; background: #fffdfb; font-size: 20px; cursor: pointer; }
    .gallery-controls button:hover:not(:disabled) { background: #f8e0df; color: #502e38; }
    .gallery-controls button:disabled { opacity: 0.4; cursor: default; }

    .empty-state { text-align: center; color: #695157; padding: 80px 20px; font-size: 16px; }

    /* 라이트박스 */
    .lightbox {
      position: fixed; inset: 0; z-index: 1000;
      background: rgba(0,0,0,0.88); backdrop-filter: blur(4px);
      display: flex; align-items: center; justify-content: center; padding: 40px;
    }
    .lb-close {
      position: absolute; top: 24px; right: 30px; background: none; border: none;
      color: #fff; font-size: 34px; cursor: pointer; line-height: 1;
    }
    .lb-content { max-width: 90vw; max-height: 88vh; text-align: center; }
    .lb-content img { max-width: 100%; max-height: 78vh; border-radius: 12px; box-shadow: 0 20px 60px rgba(0,0,0,0.6); }
    .lb-info { color: #fff; margin-top: 16px; }
    .lb-info h3 { color: #fff; font-size: 20px; margin: 0 0 6px; }
    .lb-cat { color: #8f3e55; font-size: 13px; font-weight: 600; }

    @media (max-width: 560px) {
      .gallery-header h2 { font-size: 26px; }
    }
</style>
