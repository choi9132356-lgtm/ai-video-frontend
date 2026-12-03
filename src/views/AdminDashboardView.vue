<template>
    <div class="admin-container">
        <div class="admin-box">
            <h2>📊 관리자 주문 관리 대시보드</h2>
            <p class="subtitle">접수된 AI 영상 제작 요청과 첨부파일을 실시간으로 관리합니다.</p>

            <div v-if="orders.length === 0" class="no-data">
                현재 접수된 주문이 없습니다. 📭
            </div>

            <div v-else class="table-wrapper">
                <table class="admin-table">
                    <thead>
                    <tr>
                        <th>주문번호</th>
                        <th>주문자(ID)</th>
                        <th>제작 스타일</th>
                        <th>스토리 / 요청사항</th>
                        <th>옵션</th>
                        <th>첨부파일 (용량)</th>
                        <th>등록일시</th>
                        <th>진행상태</th>
                    </tr>
                    </thead>
                    <tbody>
                    <tr v-for="order in orders" :key="order.id">
                        <td><span class="badge-id">No.{{ order.id }}</span></td>
                        <td class="text-bold">{{ order.userId }}</td>
                        <td><span class="badge-style">{{ order.videoStyle }}</span></td>
                        <td class="story-cell">
                            <div class="story-text" :title="order.textStory">{{ order.textStory }}</div>
                        </td>
                        <td>
                            <div class="option-badges">
                                <span :class="order.bgmYn ? 'opt-on' : 'opt-off'">🎵 BGM</span>
                                <span :class="order.narrationYn ? 'opt-on' : 'opt-off'">🎙️ 나레이션</span>
                            </div>
                        </td>
                        <td>
                            <div v-if="order.files && order.files.length > 0" class="file-links">
                                <div v-for="file in order.files" :key="file.id" class="file-item">
                                    📎 <a href="#" @click.prevent="downloadFile(file)">{{ file.originalFileName }}</a>
                                    <span class="file-size">({{ formatBytes(file.fileSize) }})</span>
                                </div>
                            </div>
                            <span v-else class="text-muted">없음</span>
                        </td>
                        <td class="date-text">{{ formatDate(order.inputDt) }}</td>
                        <td>
                <span :class="'status-' + order.orderStatus.toLowerCase()" class="badge-status">
                  {{ order.orderStatus }}
                </span>
                        </td>
                    </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
</template>

<script>
    export default {
      name: 'AdminDashboardView',
      data() {
        return {
          orders: []
        }
      },
      mounted() {
        this.fetchOrders();
      },
      methods: {
        async fetchOrders() {
          try {
            const response = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/orders/admin/list`);
            if (response.ok) {
              this.orders = await response.json();
            } else {
              alert('대시보드 목록을 불러오는 중 에러가 발생했습니다.');
            }
          } catch (error) {
            console.error('통신 에러:', error);
            alert('백엔드 서버와 통신할 수 없습니다.');
          }
        },
        downloadFile(file) {
          // 💡 다운로드 기능은 파일 다운로드 API 구현 후 연동할 예정입니다!
          alert(`파일 다운로드 요청:\n서버 저장명: ${file.storedFileName}\n원본명: ${file.originalFileName}`);
        },
        formatBytes(bytes) {
          if (bytes === 0) return '0 Bytes';
          const k = 1024;
          const sizes = ['Bytes', 'KB', 'MB', 'GB'];
          const i = Math.floor(Math.log(bytes) / Math.log(k));
          return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
        },
        formatDate(dateString) {
          if (!dateString) return '-';
          const date = new Date(dateString);
          return date.toLocaleString();
        }
      }
    }
</script>

<style scoped>
    .admin-container { padding: 40px 20px; max-width: 1400px; margin: 0 auto; width: 100%; box-sizing: border-box; }
    .admin-box { background-color: var(--studio-surface); border-radius: 20px; padding: 30px; box-shadow: 0 14px 32px rgba(98, 49, 55, 0.09); border: 1px solid var(--studio-border); }
    .admin-box h2 { font-size: 26px; margin-top: 0; margin-bottom: 10px; background: linear-gradient(45deg, var(--studio-accent), var(--studio-accent)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .subtitle { color: var(--studio-muted); font-size: 14px; margin-bottom: 30px; }
    .no-data { text-align: center; color: var(--studio-muted); padding: 5px 0; font-size: 16px; }
    .table-wrapper { overflow-x: auto; border-radius: 12px; border: 1px solid var(--studio-border); }
    .admin-table { width: 100%; border-collapse: collapse; text-align: left; font-size: 14px; color: var(--studio-muted); background-color: var(--studio-soft); }
    .admin-table th { background-color: var(--studio-tint); color: var(--studio-ink); padding: 15px; font-weight: 600; border-bottom: 2px solid var(--studio-border); }
    .admin-table td { padding: 15px; border-bottom: 1px solid var(--studio-border); vertical-align: middle; }
    .text-bold { font-weight: bold; color: var(--studio-ink); }
    .badge-id { background: #22c55e20; color: #22c55e; padding: 4px 8px; border-radius: 6px; font-size: 12px; font-weight: bold; }
    .badge-style { background: #3b82f620; color: #3b82f6; padding: 4px 8px; border-radius: 6px; font-size: 12px; }
    .story-cell { max-width: 250px; }
    .story-text { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; color: var(--studio-muted); }
    .option-badges { display: flex; gap: 6px; }
    .opt-on { background: rgba(143, 62, 85, 0.15); color: var(--studio-accent); padding: 2px 6px; border-radius: 4px; font-size: 11px; }
    .opt-off { background: var(--studio-border); color: #475569; padding: 2px 6px; border-radius: 4px; font-size: 11px; text-decoration: line-through; }
    .file-links { display: flex; flex-direction: column; gap: 4px; }
    .file-item a { color: #7b541b; text-decoration: none; font-size: 13px; }
    .file-item a:hover { text-decoration: underline; }
    .file-size { color: var(--studio-muted); font-size: 11px; margin-left: 4px; }
    .date-text { font-size: 12px; color: var(--studio-muted); }
    .badge-status { padding: 6px 12px; border-radius: 20px; font-size: 12px; font-weight: bold; display: inline-block; }
    .status-pending { background: #eab30820; color: #eab308; }
    .status-processing { background: #3b82f620; color: #3b82f6; }
    .status-completed { background: #22c55e20; color: #22c55e; }
    .status-cancelled { background: #ef444420; color: #ef4444; }
    .text-muted { color: #475569; }
</style>