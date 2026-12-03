<template>
  <div class="notice-write-page">
    <div class="notice-write-container">
      <router-link to="/notices" class="back-link">← 목록으로</router-link>

      <h1>{{ isEdit ? '📝 공지 수정' : '✍️ 새 공지 작성' }}</h1>

      <form @submit.prevent="handleSubmit" class="write-form">
        <!-- 카테고리 -->
        <div class="form-group">
          <label>카테고리</label>
          <select v-model="form.category" required>
            <option value="">선택하세요</option>
            <option value="공지">공지</option>
            <option value="이벤트">이벤트</option>
            <option value="업데이트">업데이트</option>
          </select>
        </div>

        <!-- 제목 -->
        <div class="form-group">
          <label>제목</label>
          <input type="text" v-model="form.title" placeholder="공지사항 제목을 입력하세요" required maxlength="200" />
        </div>

        <!-- 이미지 업로드 -->
        <div class="form-group">
          <label>이미지 (선택)</label>
          <div class="file-upload-area">
            <input type="file" accept="image/*" @change="handleImageUpload" ref="fileInput" id="notice-image-input" />
            <label for="notice-image-input" class="file-upload-label">
              {{ uploadingImage ? '업로드 중...' : '📷 이미지 선택' }}
            </label>
          </div>
          <div v-if="form.imageUrl" class="image-preview">
            <img :src="getFullImageUrl(form.imageUrl)" alt="미리보기" />
            <button type="button" class="remove-image-btn" @click="removeImage">✕ 삭제</button>
          </div>
        </div>

        <!-- 본문 -->
        <div class="form-group">
          <label>내용</label>
          <textarea v-model="form.content" placeholder="공지사항 내용을 입력하세요..." rows="12" required></textarea>
        </div>

        <!-- 상단 고정 -->
        <div class="form-group checkbox-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="form.pinned" />
            📌 상단 고정 (홈페이지 팝업에 표시됨)
          </label>
        </div>

        <!-- 제출 -->
        <div class="form-actions">
          <button type="submit" class="btn-submit" :disabled="submitting">
            {{ submitting ? '저장 중...' : (isEdit ? '수정 완료' : '게시하기') }}
          </button>
          <router-link to="/notices" class="btn-cancel">취소</router-link>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'NoticeWriteView',
  data() {
    return {
      isEdit: false,
      editId: null,
      form: {
        category: '',
        title: '',
        content: '',
        imageUrl: '',
        pinned: false
      },
      submitting: false,
      uploadingImage: false
    }
  },
  mounted() {
    if (sessionStorage.getItem('userRole') !== 'ADMIN') {
      alert('관리자만 접근 가능합니다.');
      this.$router.push('/notices');
      return;
    }
    const editId = this.$route.query.edit;
    if (editId) {
      this.isEdit = true;
      this.editId = editId;
      this.loadNotice(editId);
    }
  },
  methods: {
    getFullImageUrl(url) {
      if (!url) return '';
      if (url.startsWith('http')) return url;
      return `${import.meta.env.VITE_API_BASE_URL}${url}`;
    },
    async loadNotice(id) {
      try {
        const res = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/notices/${id}`);
        const data = await res.json();
        this.form.category = data.category;
        this.form.title = data.title;
        this.form.content = data.content;
        this.form.imageUrl = data.imageUrl || '';
        this.form.pinned = data.pinned;
      } catch (e) {
        alert('공지사항을 불러올 수 없습니다.');
        this.$router.push('/notices');
      }
    },
    async handleSubmit() {
      this.submitting = true;
      try {
        const baseUrl = import.meta.env.VITE_API_BASE_URL;
        const url = this.isEdit ? `${baseUrl}/api/notices/${this.editId}` : `${baseUrl}/api/notices`;
        const method = this.isEdit ? 'PUT' : 'POST';

        const res = await fetch(url, {
          method,
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(this.form)
        });

        if (!res.ok) throw new Error('저장 실패');

        alert(this.isEdit ? '수정되었습니다!' : '게시되었습니다!');
        this.$router.push('/notices');
      } catch (e) {
        alert('저장에 실패했습니다. 다시 시도해주세요.');
      } finally {
        this.submitting = false;
      }
    },
    async handleImageUpload(e) {
      const file = e.target.files[0];
      if (!file) return;

      this.uploadingImage = true;
      try {
        const formData = new FormData();
        formData.append('file', file);

        const res = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/notices/upload-image`, {
          method: 'POST',
          body: formData
        });

        if (!res.ok) throw new Error('업로드 실패');
        const data = await res.json();
        this.form.imageUrl = data.imageUrl;
      } catch (err) {
        alert('이미지 업로드에 실패했습니다.');
      } finally {
        this.uploadingImage = false;
      }
    },
    removeImage() {
      this.form.imageUrl = '';
      if (this.$refs.fileInput) {
        this.$refs.fileInput.value = '';
      }
    }
  }
}
</script>

<style scoped>
.notice-write-page { padding: 40px 20px 80px; min-height: 80vh; }
.notice-write-container { max-width: 700px; margin: 0 auto; }

.back-link { display: inline-block; text-decoration: none; color: var(--studio-muted); font-size: 14px; margin-bottom: 24px; transition: color 0.2s; }
.back-link:hover { color: var(--studio-ink); }

h1 { font-size: 24px; color: var(--studio-ink); margin-bottom: 30px; }

.write-form { display: flex; flex-direction: column; gap: 24px; }

.form-group { display: flex; flex-direction: column; gap: 8px; }
.form-group label { font-size: 14px; color: var(--studio-muted); font-weight: 600; }
.form-group input,
.form-group select,
.form-group textarea { padding: 12px 16px; background: var(--studio-border); border: 1px solid var(--studio-border); border-radius: 10px; color: var(--studio-ink); font-size: 14px; transition: border-color 0.2s; outline: none; }
.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus { border-color: var(--studio-accent); }
.form-group select { cursor: pointer; }
.form-group textarea { resize: vertical; min-height: 200px; font-family: inherit; line-height: 1.6; }

.image-preview { margin-top: 10px; border-radius: 10px; overflow: hidden; position: relative; display: inline-block; }
.image-preview img { max-width: 100%; max-height: 200px; object-fit: cover; border-radius: 10px; }
.remove-image-btn { position: absolute; top: 8px; right: 8px; background: rgba(255,0,0,0.8); color: #fff; border: none; border-radius: 50%; width: 28px; height: 28px; font-size: 14px; cursor: pointer; display: flex; align-items: center; justify-content: center; }
.remove-image-btn:hover { background: rgba(255,0,0,1); }

.file-upload-area { position: relative; }
.file-upload-area input[type="file"] { position: absolute; width: 0; height: 0; opacity: 0; }
.file-upload-label { display: inline-flex; align-items: center; gap: 6px; padding: 10px 20px; background: var(--studio-border); border: 1px dashed var(--studio-border); border-radius: 10px; color: var(--studio-muted); font-size: 14px; cursor: pointer; transition: all 0.2s; }
.file-upload-label:hover { background: var(--studio-border); border-color: var(--studio-accent); color: var(--studio-ink); }

.checkbox-group { flex-direction: row; }
.checkbox-label { display: flex; align-items: center; gap: 8px; font-size: 14px; color: var(--studio-ink); cursor: pointer; }
.checkbox-label input { accent-color: var(--studio-accent); width: 16px; height: 16px; }

.form-actions { display: flex; gap: 12px; margin-top: 10px; }
.btn-submit { padding: 12px 28px; background: linear-gradient(135deg, var(--studio-accent), var(--studio-accent)); color: #fff; border: none; border-radius: 10px; font-size: 15px; font-weight: 600; cursor: pointer; transition: transform 0.2s; }
.btn-submit:hover:not(:disabled) { transform: scale(1.02); }
.btn-submit:disabled { opacity: 0.6; cursor: not-allowed; }
.btn-cancel { display: flex; align-items: center; text-decoration: none; padding: 12px 24px; background: var(--studio-border); color: var(--studio-muted); border-radius: 10px; font-size: 14px; transition: background 0.2s; }
.btn-cancel:hover { background: var(--studio-border); }

@media (max-width: 768px) {
  h1 { font-size: 20px; }
}
</style>
