<template>
  <div class="notice-page">
    <div class="notice-container">
      <h1>📢 공지사항</h1>
      <p class="subtitle">무비데이 스튜디오의 새소식과 안내를 확인하세요.</p>

      <!-- 카테고리 필터 -->
      <div class="category-tabs">
        <button :class="{ active: selectedCategory === '' }" @click="selectedCategory = ''; fetchNotices()">전체</button>
        <button :class="{ active: selectedCategory === '공지' }" @click="selectedCategory = '공지'; fetchNotices()">공지</button>
        <button :class="{ active: selectedCategory === '이벤트' }" @click="selectedCategory = '이벤트'; fetchNotices()">이벤트</button>
        <button :class="{ active: selectedCategory === '업데이트' }" @click="selectedCategory = '업데이트'; fetchNotices()">업데이트</button>
      </div>

      <!-- 관리자: 글쓰기 버튼 -->
      <div v-if="isAdmin" class="admin-actions">
        <router-link to="/notices/write" class="btn-write">✍️ 새 공지 작성</router-link>
      </div>

      <!-- 목록 -->
      <div class="notice-list">
        <div v-if="notices.length === 0" class="empty-state">등록된 공지사항이 없습니다.</div>

        <router-link
          v-for="notice in notices"
          :key="notice.id"
          :to="'/notices/' + notice.id"
          class="notice-item"
        >
          <div class="notice-meta">
            <span class="badge" :class="'badge-' + categoryClass(notice.category)">{{ notice.category }}</span>
            <span v-if="notice.pinned" class="pin-badge">📌 고정</span>
          </div>
          <h3 class="notice-title">{{ notice.title }}</h3>
          <div class="notice-info">
            <span>{{ formatDate(notice.inputDt) }}</span>
            <span>조회 {{ notice.viewCount }}</span>
          </div>
        </router-link>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'NoticeListView',
  data() {
    return {
      notices: [],
      selectedCategory: '',
      isAdmin: false
    }
  },
  mounted() {
    this.isAdmin = sessionStorage.getItem('userRole') === 'ADMIN';
    this.fetchNotices();
  },
  methods: {
    async fetchNotices() {
      try {
        let url = `${import.meta.env.VITE_API_BASE_URL}/api/notices`;
        if (this.selectedCategory) {
          url += '?category=' + encodeURIComponent(this.selectedCategory);
        }
        const res = await fetch(url);
        this.notices = await res.json();
      } catch (e) {
        console.error('공지사항 로딩 실패:', e);
      }
    },
    formatDate(dt) {
      if (!dt) return '';
      return dt.substring(0, 10);
    },
    categoryClass(category) {
      if (category === '공지') return 'notice';
      if (category === '이벤트') return 'event';
      return 'update';
    }
  }
}
</script>

<style scoped>
.notice-page { padding: 40px 20px 80px; min-height: 80vh; }
.notice-container { max-width: 800px; margin: 0 auto; }
.notice-container h1 { font-size: 28px; color: var(--studio-ink); margin-bottom: 8px; }
.subtitle { color: var(--studio-muted); font-size: 14px; margin-bottom: 30px; }

.category-tabs { display: flex; gap: 10px; margin-bottom: 24px; flex-wrap: wrap; }
.category-tabs button { padding: 8px 18px; border-radius: 20px; border: 1px solid var(--studio-border); background: transparent; color: var(--studio-muted); font-size: 13px; cursor: pointer; transition: all 0.2s; }
.category-tabs button.active { background: linear-gradient(135deg, var(--studio-accent), var(--studio-accent)); color: #fff; border-color: transparent; }

.admin-actions { margin-bottom: 20px; }
.btn-write { display: inline-block; text-decoration: none; padding: 10px 20px; background: linear-gradient(45deg, #ff4e50, #f9d423); color: #000; font-size: 14px; font-weight: bold; border-radius: 8px; transition: transform 0.2s; }
.btn-write:hover { transform: scale(1.03); }

.notice-list { display: flex; flex-direction: column; gap: 12px; }
.notice-item { display: block; text-decoration: none; padding: 20px 24px; background: var(--studio-border); border: 1px solid var(--studio-border); border-radius: 12px; transition: all 0.2s; }
.notice-item:hover { background: var(--studio-border); border-color: rgba(102,126,234,0.4); transform: translateY(-2px); }

.notice-meta { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; }
.badge { padding: 3px 10px; border-radius: 12px; font-size: 11px; font-weight: 600; }
.badge-notice { background: rgba(102,126,234,0.2); color: var(--studio-accent); }
.badge-event { background: rgba(255,78,80,0.2); color: #ff4e50; }
.badge-update { background: rgba(249,212,35,0.2); color: #7b541b; }
.pin-badge { font-size: 11px; color: #7b541b; }

.notice-title { font-size: 16px; color: var(--studio-ink); margin: 0 0 10px 0; font-weight: 600; }
.notice-info { display: flex; gap: 16px; font-size: 12px; color: var(--studio-muted); }

.empty-state { text-align: center; padding: 60px 0; color: var(--studio-muted); font-size: 14px; }

@media (max-width: 768px) {
  .notice-container h1 { font-size: 22px; }
  .notice-item { padding: 16px; }
}
</style>
