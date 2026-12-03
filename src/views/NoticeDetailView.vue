<template>
  <div class="notice-detail-page">
    <div class="notice-detail-container" v-if="notice">
      <!-- 뒤로가기 -->
      <router-link to="/notices" class="back-link">← 목록으로</router-link>

      <!-- 헤더 -->
      <div class="detail-header">
        <span class="badge" :class="'badge-' + categoryClass(notice.category)">{{ notice.category }}</span>
        <span v-if="notice.pinned" class="pin-badge">📌 고정</span>
      </div>
      <h1>{{ notice.title }}</h1>
      <div class="detail-meta">
        <span>{{ formatDate(notice.inputDt) }}</span>
        <span v-if="notice.modifyDt">· 수정 {{ formatDate(notice.modifyDt) }}</span>
        <span>· 조회 {{ notice.viewCount }}</span>
      </div>

      <!-- 이미지 -->
      <div v-if="notice.imageUrl" class="detail-image">
        <img :src="getFullImageUrl(notice.imageUrl)" :alt="notice.title" />
      </div>

      <!-- 본문 -->
      <div class="detail-content" v-html="formattedContent"></div>

      <!-- 관리자 버튼 -->
      <div v-if="isAdmin" class="admin-btns">
        <router-link :to="'/notices/write?edit=' + notice.id" class="btn-edit">✏️ 수정</router-link>
        <button @click="handleDelete" class="btn-delete">🗑️ 삭제</button>
      </div>
    </div>

    <div v-else class="loading">불러오는 중...</div>
  </div>
</template>

<script>
export default {
  name: 'NoticeDetailView',
  data() {
    return {
      notice: null,
      isAdmin: false
    }
  },
  computed: {
    formattedContent() {
      if (!this.notice || !this.notice.content) return '';
      // 줄바꿈을 <br>로 변환
      return this.notice.content.replace(/\n/g, '<br>');
    }
  },
  mounted() {
    this.isAdmin = sessionStorage.getItem('userRole') === 'ADMIN';
    this.fetchNotice();
  },
  methods: {
    getFullImageUrl(url) {
      if (!url) return '';
      if (url.startsWith('http')) return url;
      return `${import.meta.env.VITE_API_BASE_URL}${url}`;
    },
    async fetchNotice() {
      try {
        const id = this.$route.params.id;
        const res = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/notices/${id}`);
        if (!res.ok) throw new Error('Not found');
        this.notice = await res.json();
      } catch (e) {
        alert('공지사항을 찾을 수 없습니다.');
        this.$router.push('/notices');
      }
    },
    async handleDelete() {
      if (!confirm('정말 삭제하시겠습니까?')) return;
      try {
        await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/notices/${this.notice.id}`, { method: 'DELETE' });
        alert('삭제되었습니다.');
        this.$router.push('/notices');
      } catch (e) {
        alert('삭제 실패');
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
.notice-detail-page { padding: 40px 20px 80px; min-height: 80vh; }
.notice-detail-container { max-width: 800px; margin: 0 auto; }

.back-link { display: inline-block; text-decoration: none; color: var(--studio-muted); font-size: 14px; margin-bottom: 24px; transition: color 0.2s; }
.back-link:hover { color: var(--studio-ink); }

.detail-header { display: flex; align-items: center; gap: 8px; margin-bottom: 12px; }
.badge { padding: 4px 12px; border-radius: 12px; font-size: 12px; font-weight: 600; }
.badge-notice { background: rgba(102,126,234,0.2); color: var(--studio-accent); }
.badge-event { background: rgba(255,78,80,0.2); color: #ff4e50; }
.badge-update { background: rgba(249,212,35,0.2); color: #7b541b; }
.pin-badge { font-size: 12px; color: #7b541b; }

h1 { font-size: 26px; color: var(--studio-ink); margin: 0 0 12px 0; line-height: 1.4; }
.detail-meta { font-size: 13px; color: var(--studio-muted); margin-bottom: 30px; display: flex; gap: 4px; }

.detail-image { margin-bottom: 28px; border-radius: 12px; overflow: hidden; }
.detail-image img { width: 100%; max-height: 400px; object-fit: cover; display: block; }

.detail-content { color: var(--studio-ink); font-size: 15px; line-height: 1.8; padding: 24px; background: var(--studio-border); border-radius: 12px; border: 1px solid var(--studio-border); }

.admin-btns { display: flex; gap: 12px; margin-top: 30px; padding-top: 20px; border-top: 1px solid var(--studio-border); }
.btn-edit { text-decoration: none; padding: 10px 20px; background: rgba(102,126,234,0.2); color: var(--studio-accent); border-radius: 8px; font-size: 14px; font-weight: 600; transition: background 0.2s; }
.btn-edit:hover { background: rgba(102,126,234,0.35); }
.btn-delete { padding: 10px 20px; background: rgba(255,78,80,0.15); color: #ff4e50; border: none; border-radius: 8px; font-size: 14px; font-weight: 600; cursor: pointer; transition: background 0.2s; }
.btn-delete:hover { background: rgba(255,78,80,0.3); }

.loading { text-align: center; padding: 80px 0; color: var(--studio-muted); }

@media (max-width: 768px) {
  h1 { font-size: 20px; }
  .detail-content { padding: 16px; font-size: 14px; }
}
</style>
