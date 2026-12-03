<template>
    <div class="orders-container">
        <div class="orders-header">
            <h2>내 주문 내역 🎥</h2>
            <p>Movie Day Studio와 함께 만든 소중한 추억들입니다.</p>
        </div>

        <div v-if="orders.length === 0" class="empty-state">
            <div class="empty-icon">🎞️</div>
            <p>아직 제작한 영상이 없습니다.<br>첫 번째 영상을 주문해 보세요!</p>
            <router-link to="/order" class="btn-order">지금 제작하기 🚀</router-link>
        </div>

        <div v-else class="orders-grid">
            <div v-for="order in orders" :key="order.id" class="order-card">

                <div class="card-badge" :class="getOrderStatusClass(order.orderStatus)">
                    {{ getStatusText(order.orderStatus) }}
                </div>

                <div class="card-content">
                    <div class="style-icon-box">
                        <span v-if="order.videoStyle && order.videoStyle.includes('디즈니')" class="icon">🏰</span>
                        <span v-else class="icon">🍃</span>
                    </div>
                    <div class="order-info">
                        <h3>{{ order.videoStyle }}</h3>
                        <p class="order-id">주문번호: No.{{ order.id }}</p>
                        <p class="order-date" style="margin-top: 4px; color: #94a3b8;">
                            옵션: {{ order.bgmYn ? '🎵BGM' : '' }} {{ order.narrationYn ? '🎙️나레이션' : '없음' }}
                        </p>
                    </div>
                    <div class="price-tag">
                        {{ formatPrice(order.price) }}원
                    </div>
                </div>

                <div class="card-actions">
                    <a v-if="order.completedFileName" :href="order.completedFileName" target="_blank" class="btn-download">
                        영상 받기 🔗
                    </a>

                    <button v-else @click="openDetailModal(order)" class="btn-details">
                        상세 진행 상황 🔍
                    </button>
                </div>
            </div>
        </div>

        <!-- 주문 상세 내역 팝업 모달 -->
        <div v-if="isDetailModalOpen" class="detail-modal-overlay" @click.self="closeDetailModal">
            <div class="detail-modal-box">
                <div class="modal-header">
                    <h3>📋 주문 상세 내역</h3>
                    <p class="modal-order-id">주문번호: No.{{ selectedOrder.id }}</p>
                </div>

                <div class="modal-body">
                    <div class="detail-section">
                        <h4>✨ 선택한 스타일 및 옵션</h4>
                        <div class="detail-info-card">
                            <p><strong>제작 상품:</strong> {{ selectedOrder.videoStyle }}</p>
                            <p><strong>선택 옵션:</strong>
                                {{ selectedOrder.bgmYn ? '🎵 감성 배경음악(BGM)' : '' }}
                                {{ selectedOrder.narrationYn ? '🎙️ AI 나레이션' : '' }}
                                {{ !selectedOrder.bgmYn && !selectedOrder.narrationYn ? '선택 옵션 없음' : '' }}
                            </p>
                            <p><strong>결제 금액:</strong> <span class="modal-price">{{ formatPrice(selectedOrder.price) }}원</span></p>
                        </div>
                    </div>

                    <div class="detail-section">
                        <h4>📝 내가 작성한 스토리</h4>
                        <div class="story-text-box">
                            {{ selectedOrder.textStory }}
                        </div>
                    </div>

                    <div class="detail-section">
                        <h4>📸 내가 첨부한 참고 사진</h4>

                        <div v-if="selectedOrder.files && selectedOrder.files.length > 0" class="photo-grid">
                            <div
                                    v-for="(file, idx) in selectedOrder.files"
                                    :key="idx"
                                    class="photo-item"
                            >
                                <img
                                        v-if="file && file.storedFileName"
                                        :src="`${apiBaseUrl}/api/orders/view-image?storedName=${encodeURIComponent(file.storedFileName)}`"
                                        alt="참고 사진"
                                />
                            </div>
                        </div>

                        <div v-else class="photo-status-box">
                            📁 등록된 첨부 사진이 없습니다.
                        </div>
                    </div>
                </div>

                <div class="modal-footer">
                    <button @click="closeDetailModal" class="btn-modal-close">확인</button>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
    export default {
      name: 'MyOrdersView',
      data() {
        return {
          orders: [],
          apiBaseUrl: import.meta.env.VITE_API_BASE_URL,
          isDetailModalOpen: false,
          selectedOrder: {}
        }
      },
      mounted() {
        this.fetchUserOrders();
      },
      methods: {
        async fetchUserOrders() {
          const savedUserId = sessionStorage.getItem('userId');
          if (!savedUserId) {
            alert("로그인이 세션이 만료되었습니다. 다시 로그인해 주세요. 🔒");
            this.$router.push('/login');
            return;
          }
          try {
            const response = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/orders/user/${savedUserId}`);
            if (response.ok) {
              this.orders = await response.json();
              console.log("정상 수신된 유저 주문 데이터:", this.orders);
            } else {
              console.error("주문 내역 로드 실패");
            }
          } catch (error) {
            console.error("서버 통신 에러:", error);
          }
        },

        formatPrice(value) {
          if (!value) return '0';
          return value.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ",");
        },

        getOrderStatusClass(orderStatus) {
          if (!orderStatus) return 'pending';
          const s = orderStatus.toLowerCase();
          if (s === 'completed' || s === '완료') return 'completed';
          if (s === 'processing' || s === '제작중' || s === 'progress') return 'processing';
          if (s === 'cancelled' || s === '취소') return 'cancelled';
          return 'pending';
        },

        getStatusText(orderStatus) {
          if (!orderStatus) return '대기중';
          const s = orderStatus.toLowerCase();
          if (s === 'completed' || s === '완료') return '제작 완료 ✨';
          if (s === 'processing' || s === '제작중' || s === 'progress') return '영상 제작중 🎬';
          if (s === 'cancelled' || s === '취소') return '제작 취소됨 ❌';
          return '입금 대기중 ⏳';
        },

        openDetailModal(order) {
          this.selectedOrder = order;
          console.log(`[📂 상세조회] 주문 No.${order.id} 첨부파일 개수:`, order.files ? order.files.length : 0);
          this.isDetailModalOpen = true;
        },

        closeDetailModal() {
          this.isDetailModalOpen = false;
          this.selectedOrder = {};
        }
      }
    }
</script>

<style scoped>
    .orders-container { padding: 80px 20px; max-width: 1100px; margin: 0 auto; color: var(--studio-ink); }
    .orders-header { text-align: center; margin-bottom: 60px; }
    .orders-header h2 { font-size: 32px; margin-bottom: 10px; background: linear-gradient(45deg, var(--studio-accent), var(--studio-accent)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .orders-header p { color: var(--studio-muted); font-size: 16px; }

    .empty-state { text-align: center; padding: 100px 20px; background-color: var(--studio-surface); border-radius: 20px; border: 1px dashed var(--studio-border); }
    .empty-icon { font-size: 64px; margin-bottom: 20px; }
    .btn-order { display: inline-block; margin-top: 25px; padding: 14px 30px; background: linear-gradient(45deg, #ff4e50, #f9d423); color: #000; text-decoration: none; border-radius: 10px; font-weight: bold; }

    .orders-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 30px; }
    .order-card { background: var(--studio-surface); border-radius: 24px; padding: 30px; border: 1px solid var(--studio-border); position: relative; transition: all 0.3s ease; }
    .order-card:hover { transform: translateY(-8px); border-color: var(--studio-accent); box-shadow: 0 10px 30px rgba(143, 62, 85, 0.1); }

    .card-badge { position: absolute; top: 25px; right: 25px; padding: 6px 14px; border-radius: 20px; font-size: 12px; font-weight: bold; }
    .card-badge.pending { background: rgba(249, 212, 35, 0.15); color: #7b541b; }
    .card-badge.processing { background: rgba(143, 62, 85, 0.15); color: var(--studio-accent); }
    .card-badge.completed { background: rgba(34, 197, 94, 0.15); color: #22c55e; }
    .card-badge.cancelled { background: rgba(239, 68, 68, 0.15); color: #ef4444; }

    .card-content { display: flex; align-items: center; gap: 20px; margin-bottom: 30px; }
    .style-icon-box { background-color: var(--studio-soft); width: 70px; height: 70px; display: flex; align-items: center; justify-content: center; border-radius: 18px; font-size: 32px; }
    .order-info h3 { font-size: 18px; margin: 0 0 6px 0; color: var(--studio-ink); }
    .order-id, .order-date { font-size: 13px; color: var(--studio-muted); margin: 0; }
    .price-tag { margin-left: auto; font-weight: 800; color: #7b541b; font-size: 18px; }

    .card-actions { border-top: 1px solid var(--studio-border); padding-top: 20px; display: flex; justify-content: flex-end; }
    .btn-download { background: linear-gradient(45deg, var(--studio-accent), var(--studio-accent)); color: #fff; border: none; padding: 10px 20px; border-radius: 10px; font-weight: bold; cursor: pointer; transition: opacity 0.2s; text-decoration: none; }
    .btn-details { background: var(--studio-tint); color: var(--studio-muted); border: none; padding: 10px 20px; border-radius: 10px; font-weight: bold; cursor: pointer; transition: background 0.2s, color 0.2s; }
    .btn-details:hover { background: var(--studio-tint); color: var(--studio-ink); }
    .btn-download:hover { opacity: 0.9; }

    .detail-modal-overlay {
        position: fixed;
        top: 0; left: 0; width: 100%; height: 100%;
        background-color: rgba(0, 0, 0, 0.85);
        display: flex; justify-content: center; align-items: center;
        z-index: 9999; backdrop-filter: blur(5px);
    }
    .detail-modal-box {
        background-color: var(--studio-surface);
        border-radius: 24px;
        width: 90%; max-width: 520px;
        padding: 35px;
        border: 1px solid var(--studio-border);
        color: var(--studio-ink);
        text-align: left;
        box-shadow: 0 20px 45px rgba(0,0,0,0.6);
        animation: fadeInModal 0.25s ease-out;
    }
    @keyframes fadeInModal {
        from { transform: translateY(15px); opacity: 0; }
        to { transform: translateY(0); opacity: 1; }
    }
    .detail-modal-box h3 { font-size: 22px; margin: 0; color: var(--studio-ink); }
    .modal-order-id { font-size: 13px; color: var(--studio-muted); margin: 6px 0 0 0; }
    .detail-section { margin-top: 22px; }
    .detail-section h4 { font-size: 14px; color: var(--studio-accent); margin: 0 0 10px 0; font-weight: 600; }
    .detail-info-card {
        background: var(--studio-soft); padding: 16px; border-radius: 12px;
        border: 1px solid var(--studio-border); font-size: 14px; line-height: 1.7;
    }
    .detail-info-card p { margin: 0 0 8px 0; }
    .detail-info-card p:last-child { margin-bottom: 0; }
    .modal-price { color: #7b541b; font-weight: bold; }
    .story-text-box {
        background: var(--studio-soft); padding: 16px; border-radius: 12px;
        font-size: 14px; color: var(--studio-muted); line-height: 1.6;
        max-height: 140px; overflow-y: auto; white-space: pre-wrap;
        border: 1px solid var(--studio-border);
    }
    .photo-status-box {
        background: rgba(143, 62, 85, 0.04); border: 1px dashed rgba(143, 62, 85, 0.2);
        padding: 14px; border-radius: 12px; font-size: 13px; color: var(--studio-muted); line-height: 1.5;
    }
    .modal-footer { margin-top: 35px; }
    .btn-modal-close {
        width: 100%; padding: 14px;
        background: linear-gradient(45deg, var(--studio-tint), var(--studio-tint));
        color: var(--studio-ink); border: none; border-radius: 10px;
        font-size: 15px; font-weight: 600; cursor: pointer;
        transition: background 0.2s;
    }
    .btn-modal-close:hover { background: #f0d8d8; }

    .photo-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
        gap: 10px;
        background: var(--studio-soft);
        padding: 14px;
        border-radius: 12px;
        border: 1px solid var(--studio-border);
        max-height: 200px;
        overflow-y: auto;
    }
    .photo-item {
        position: relative;
        padding-top: 100px;
        border-radius: 8px;
        overflow: hidden;
        background-color: var(--studio-tint);
        border: 1px solid var(--studio-border);
    }
    .photo-item img {
        position: absolute;
        top: 0; left: 0; width: 100%; height: 100%;
        object-fit: cover;
        cursor: pointer;
        transition: transform 0.2s;
    }
    .photo-item img:hover {
        transform: scale(1.1);
    }

    @media (max-width: 768px) { .orders-grid { grid-template-columns: 1fr; } .order-card { padding: 25px; } }
</style>
