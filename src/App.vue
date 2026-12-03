<template>
  <div id="vue-root-container">

    <header>
      <router-link to="/" class="logo-link">
        <div class="logo">Movie Day Studio</div>
      </router-link>

      <!-- 모바일 햄버거 버튼 (좁은 화면에서만 표시) -->
      <button class="hamburger-btn" @click="isMenuOpen = !isMenuOpen" :aria-expanded="isMenuOpen" aria-label="메뉴 열기">
        <span v-if="!isMenuOpen">☰</span>
        <span v-else>✕</span>
      </button>

      <div class="nav-buttons" :class="{ 'is-open': isMenuOpen }" @click="isMenuOpen = false">
        <!-- 🎯 [신규 추가] 누구나 언제든 예제 영상을 볼 수 있도록 첫 번째 메뉴로 쇼케이스 링크 배치 -->
        <router-link to="/showcase" class="nav-menu-item">영상 샘플</router-link>
        <router-link to="/production-samples" class="nav-menu-item">제작 샘플</router-link>
        <router-link to="/invitation" class="nav-menu-item">모바일 청첩장</router-link>
        <router-link to="/process" class="nav-menu-item">제작 과정</router-link>
        <router-link to="/gallery" class="nav-menu-item">갤러리</router-link>
        <router-link to="/notices" class="nav-menu-item">공지사항</router-link>

        <router-link to="/my-orders" class="nav-menu-item">주문 내역</router-link>
        <router-link v-if="isLoggedIn && userRole === 'ADMIN'" to="/admin" class="nav-menu-item admin-menu-item">ERP 관리자 🛠️</router-link>
        <span class="nav-divider">|</span>

        <template v-if="!isLoggedIn">
          <a href="/login" class="btn btn-login">로그인</a>
          <a href="/signup" class="btn btn-signup">회원가입</a>
        </template>

        <template v-else>
          <span class="user-welcome">👋 {{ loginUserName }}님</span>
          <button @click="handleLogout" class="btn btn-login" style="background: transparent; cursor: pointer; color: #ff4e50; font-weight: bold;">
            로그아웃
          </button>
        </template>
      </div>
    </header>

    <router-view></router-view>

    <!-- 접속 시 자동 팝업 -->
    <div v-if="showPopup && popupNotice" class="popup-overlay" @click.self="closePopup">
      <div class="popup-box">
        <button class="popup-close-btn" @click="closePopup">&times;</button>
        <div class="popup-image" v-if="popupNotice.imageUrl">
          <img :src="getFullImageUrl(popupNotice.imageUrl)" :alt="popupNotice.title" />
        </div>
        <div class="popup-text">
          <router-link :to="'/notices/' + popupNotice.id" class="popup-cta" @click="closePopup">자세히 보기 →</router-link>
        </div>
        <div class="popup-footer">
          <label class="popup-today-check">
            <input type="checkbox" v-model="dontShowToday" />
            오늘 하루 안 보기
          </label>
          <button class="popup-close-text" @click="closePopup">닫기</button>
        </div>
      </div>
    </div>

    <div v-if="$route.path === '/'" class="main-content-wrapper">
      <HomeView />

      <footer>
        <div class="footer-content">
          <h3>Contact Us</h3>
          <p>제작 문의나 커스텀 영상 요청은 아래 인스타그램 디엠(DM)으로 편하게 연락주세요!</p>
          <a href="https://www.instagram.com/MovieDayStudio" target="_blank" class="instagram-btn">
            📸 @MovieDayStudio 문의하기
          </a>
          <div class="copyright">
            &copy; 2026 AI Video Studio. All rights reserved.
          </div>
        </div>
      </footer>
    </div>

  </div>
</template>

<script>
  import HomeView from './views/HomeView.vue';
  export default {
      name: 'App',
      components: { HomeView },
      data() {
        return {
          isLoggedIn: false,
          loginUserName: '',
          userRole: '',
          isMenuOpen: false,
          showPopup: false,
          dontShowToday: false,
          popupNotice: null
        }
      },
      mounted() {
        this.checkLoginStatus();
        this.checkPopup();
      },
      watch: {
        $route() {
          this.checkLoginStatus();
          this.isMenuOpen = false; // 페이지 이동 시 모바일 메뉴 닫기
        }
      },
      methods: {
        async checkPopup() {
          const today = new Date().toISOString().slice(0, 10); // 'YYYY-MM-DD'
          const hideUntil = localStorage.getItem('popupHideDate');
          // 메인 페이지일 때만 팝업 표시
          if (this.$route.path === '/' && hideUntil !== today) {
            try {
              const res = await fetch(`${import.meta.env.VITE_API_BASE_URL}/api/notices`);
              const notices = await res.json();
              // 고정(pinned)된 공지 중 최신 1건만 팝업으로 사용
              // (백엔드가 pinned DESC + inputDt DESC 정렬이므로 첫 번째가 최신)
              const pinned = notices.find(n => n.pinned === true);
              if (pinned) {
                this.popupNotice = pinned;
                this.showPopup = true;
              }
            } catch (e) {
              console.error('팝업 공지 로딩 실패:', e);
            }
          }
        },
        getFullImageUrl(url) {
          if (!url) return '';
          if (url.startsWith('http')) return url;
          return `${import.meta.env.VITE_API_BASE_URL}${url}`;
        },
        closePopup() {
          if (this.dontShowToday) {
            const today = new Date().toISOString().slice(0, 10);
            localStorage.setItem('popupHideDate', today);
          }
          this.showPopup = false;
        },
        checkLoginStatus() {
          const name = sessionStorage.getItem('userName');
          const role = sessionStorage.getItem('userRole');

          if (name) {
            this.isLoggedIn = true;
            this.loginUserName = name;
            this.userRole = role;
          } else {
            this.isLoggedIn = false;
            this.loginUserName = '';
            this.userRole = '';
          }
        },
        handleLogout() {
          if (confirm("로그아웃 하시겠습니까?")) {
            sessionStorage.clear();
            this.isLoggedIn = false;
            this.loginUserName = '';
            this.userRole = '';
            alert("로그아웃 되었습니다. 👋");
            this.$router.push('/');
          }
        }
      }
    }
</script>

<style>
  body { font-family: 'Pretendard', -apple-system, sans-serif; margin: 0; padding: 0; background: #101114; color: #ffffff; overflow-x: hidden; min-height: 100vh; display: flex; flex-direction: column; }
  #vue-root-container { display: flex; flex-direction: column; min-height: 100vh; width: 100%; }
  .main-content-wrapper { display: flex; flex-direction: column; flex: 1; }
  @keyframes auroraBg { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }
  header { display: flex; justify-content: space-between; align-items: center; padding: 20px 40px; background-color: rgba(11, 15, 25, 0.7); backdrop-filter: blur(10px); position: sticky; top: 0; z-index: 100; border-bottom: 1px solid rgba(255, 255, 255, 0.05); }
  header .logo { font-size: 22px; font-weight: 750; letter-spacing: -0.045em; color: #fff6e9; white-space: nowrap; }
  header .nav-buttons { display: flex; align-items: center; }
  .nav-menu-item { color: #9aa4b7; text-decoration: none; font-size: 14px; font-weight: 600; margin-right: 20px; transition: color 0.3s; }
  .nav-menu-item:hover { color: #ffffff; }
  .admin-menu-item { color: #f9d423; }
  .admin-menu-item:hover { color: #ffe066; }
  .nav-divider { color: rgba(255, 255, 255, 0.15); margin-right: 15px; }
  header .nav-buttons .btn { text-decoration: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; font-weight: 600; margin-left: 10px; transition: all 0.3s; }
  header .nav-buttons .btn-login { color: #aaa; }
  header .nav-buttons .btn-login:hover { color: #fff; }
  header .nav-buttons .btn-signup { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; }
  /* 햄버거 버튼 — 데스크톱에서는 숨김 */
  .hamburger-btn { display: none; background: none; border: none; color: #fff; font-size: 26px; cursor: pointer; padding: 4px 8px; line-height: 1; }
  .router-link-active:not(.logo-link) { color: #00c6ff !important; font-weight: bold; }
  footer { background-color: #060911; padding: 60px 20px; text-align: center; border-top: 1px solid rgba(255, 255, 255, 0.05); margin-top: auto; width: 100%; box-sizing: border-box; flex-shrink: 0; }
  .footer-content h3 { font-size: 18px; color: #fff; margin: 0 0 10px 0; letter-spacing: 1px; }
  .footer-content p { color: #717f96; font-size: 14px; margin-bottom: 25px; }
  .instagram-btn { display: inline-block; text-decoration: none; background: linear-gradient(45deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%); color: white; padding: 12px 24px; border-radius: 30px; font-size: 14px; font-weight: bold; transition: transform 0.2s, box-shadow 0.2s; }
  .instagram-btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(220, 39, 67, 0.4); }
  .copyright { margin-top: 40px; font-size: 12px; color: #4a5568; }

  @media (max-width: 1050px) {
    header { padding: 15px 20px; }
    header .logo { font-size: 20px; }

    /* 햄버거 버튼 표시 */
    .hamburger-btn { display: block; }

    /* 메뉴: 기본 숨김 → 햄버거 클릭 시 세로 드롭다운으로 펼침 */
    header .nav-buttons {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      right: 0;
      flex-direction: column;
      align-items: stretch;
      background: rgba(11, 15, 25, 0.97);
      backdrop-filter: blur(12px);
      padding: 10px 20px 20px 20px;
      border-bottom: 1px solid rgba(255,255,255,0.08);
      gap: 4px;
    }
    header .nav-buttons.is-open { display: flex; }

    .nav-menu-item { font-size: 15px; margin-right: 0; padding: 14px 8px; border-bottom: 1px solid rgba(255,255,255,0.05); }
    .nav-divider { display: none; }

    header .nav-buttons .btn { display: block; text-align: center; margin: 6px 0 0 0; padding: 12px; font-size: 15px; }
    .user-welcome { padding: 12px 8px; display: block; }

    footer { padding: 40px 20px; }
  }

  .price-row { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; margin-bottom: 12px; }
  .card-price { font-size: 20px; font-weight: 800; color: #f9d423; }
  .card-length { font-size: 13px; font-weight: 600; color: #9aa4b7; background: rgba(255,255,255,0.06); padding: 4px 10px; border-radius: 20px; }
  .logo-link { text-decoration: none; color: inherit; }
  .user-welcome { color: #ffffff; font-size: 14px; font-weight: 600; margin-right: 10px; }

  /* ===== 팝업 스타일 ===== */
  .popup-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); display: flex; justify-content: center; align-items: center; z-index: 9999; backdrop-filter: blur(4px); }
  .popup-box { background: #1a2236; border-radius: 20px; max-width: 420px; width: 90%; overflow: hidden; position: relative; box-shadow: 0 20px 60px rgba(0,0,0,0.6); border: 1px solid rgba(255,255,255,0.1); animation: popupIn 0.3s ease; }
  @keyframes popupIn { from { opacity: 0; transform: scale(0.9) translateY(20px); } to { opacity: 1; transform: scale(1) translateY(0); } }
  .popup-close-btn { position: absolute; top: 12px; right: 14px; background: rgba(0,0,0,0.5); border: none; color: #fff; font-size: 24px; cursor: pointer; width: 32px; height: 32px; border-radius: 50%; display: flex; align-items: center; justify-content: center; z-index: 1; transition: background 0.2s; }
  .popup-close-btn:hover { background: rgba(255,78,80,0.8); }
  .popup-image { width: 100%; }
  .popup-image img { width: 100%; height: 220px; object-fit: cover; display: block; }
  .popup-text { padding: 24px 24px 16px 24px; text-align: center; }
  .popup-text h3 { font-size: 20px; margin: 0 0 10px 0; color: #fff; }
  .popup-text p { font-size: 14px; color: #9aa4b7; line-height: 1.6; margin: 0 0 16px 0; }
  .popup-cta { display: inline-block; text-decoration: none; padding: 10px 24px; background: linear-gradient(45deg, #ff4e50, #f9d423); color: #000; font-size: 14px; font-weight: bold; border-radius: 50px; transition: transform 0.2s; }
  .popup-cta:hover { transform: scale(1.05); }
  .popup-footer { display: flex; justify-content: space-between; align-items: center; padding: 14px 24px; border-top: 1px solid rgba(255,255,255,0.08); background: rgba(0,0,0,0.2); }
  .popup-today-check { display: flex; align-items: center; gap: 6px; font-size: 13px; color: #717f96; cursor: pointer; }
  .popup-today-check input[type="checkbox"] { accent-color: #667eea; width: 14px; height: 14px; cursor: pointer; }
  .popup-close-text { background: none; border: none; color: #717f96; font-size: 13px; cursor: pointer; transition: color 0.2s; }
  .popup-close-text:hover { color: #fff; }

  @media (max-width: 1050px) {
    .popup-box { max-width: 340px; }
    .popup-image img { height: 180px; }
    .popup-text h3 { font-size: 18px; }
  }
</style>
