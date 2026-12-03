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
        <router-link to="/invitation" class="nav-menu-item">디즈니 모바일 청첩장</router-link>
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
    </div>

      <footer class="site-footer">
        <div class="footer-content">
          <h3>무비데이 스튜디오</h3>
          <nav class="social-links" aria-label="무비데이 스튜디오 소셜 채널">
            <a class="chat-link" href="https://open.kakao.com/o/sIMtr0Ci" target="_blank" rel="noopener noreferrer">
              <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                <path d="M12 3c-5 0-9 3.1-9 7 0 2.5 1.7 4.7 4.3 5.9L6.4 20l4.4-2.9c.4.1.8.1 1.2.1 5 0 9-3.2 9-7.2s-4-7-9-7Z" />
              </svg>
              카카오톡 오픈채팅 상담
            </a>
            <a href="https://www.instagram.com/MovieDayStudio" target="_blank" rel="noopener noreferrer">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true">
                <rect x="3" y="3" width="18" height="18" rx="5" />
                <circle cx="12" cy="12" r="4" />
                <circle cx="17.5" cy="6.6" r="1" fill="currentColor" stroke="none" />
              </svg>
              Instagram
            </a>
            <a href="https://www.youtube.com/@MovieDayStudio" target="_blank" rel="noopener noreferrer">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" aria-hidden="true">
                <rect x="2.5" y="5.5" width="19" height="13" rx="4" />
                <path d="m10 9 5 3-5 3z" fill="currentColor" stroke="none" />
              </svg>
              YouTube
            </a>
          </nav>
          <div class="copyright">
            &copy; 2026 AI Video Studio. All rights reserved.
          </div>
        </div>
      </footer>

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
  :root { --studio-surface: #fffdfb; --studio-soft: #fff4ef; --studio-tint: #f8e7e4; --studio-border: #e7d3d0; --studio-ink: #36272a; --studio-muted: #695157; --studio-accent: #8f3e55; }
  body { font-family: 'Pretendard', -apple-system, sans-serif; margin: 0; padding: 0; background: radial-gradient(ellipse at top left, #fff0ec, transparent 52rem), #fffaf5; color: #36272a; overflow-x: hidden; min-height: 100vh; display: flex; flex-direction: column; }
  #vue-root-container { display: flex; flex-direction: column; min-height: 100vh; width: 100%; }
  .main-content-wrapper { display: flex; flex-direction: column; flex: 1; }
  header { display: flex; justify-content: space-between; align-items: center; padding: 20px 40px; background-color: rgba(255, 250, 245, 0.94); backdrop-filter: blur(10px); position: sticky; top: 0; z-index: 100; border-bottom: 1px solid #ead7d2; }
  header .logo { font-size: 22px; font-weight: 750; letter-spacing: -0.045em; color: #582e3a; white-space: nowrap; }
  header .nav-buttons { display: flex; align-items: center; }
  .nav-menu-item { color: #614951; text-decoration: none; font-size: 14px; font-weight: 600; margin-right: 20px; transition: color 0.3s; }
  .nav-menu-item:hover { color: #963a55; }
  .admin-menu-item { color: #854d27; }
  .admin-menu-item:hover { color: #963a55; }
  .nav-divider { color: #c5a5a6; margin-right: 15px; }
  header .nav-buttons .btn { text-decoration: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; font-weight: 600; margin-left: 10px; transition: all 0.3s; }
  header .nav-buttons .btn-login { color: #614951; }
  header .nav-buttons .btn-login:hover { color: #963a55; }
  header .nav-buttons .btn-signup { background: #8f3e55; color: white; }
  /* 햄버거 버튼 — 데스크톱에서는 숨김 */
  .hamburger-btn { display: none; background: none; border: none; color: #582e3a; font-size: 26px; cursor: pointer; padding: 4px 8px; line-height: 1; }
  .router-link-active:not(.logo-link) { color: #8f3e55 !important; font-weight: bold; }
  .site-footer { background-color: #faeae5; padding: 60px 20px; text-align: center; border-top: 1px solid var(--studio-border); margin-top: auto; width: 100%; box-sizing: border-box; flex-shrink: 0; }
  .footer-content h3 { font-size: 18px; color: #582e3a; margin: 0 0 10px 0; letter-spacing: 1px; }
  .social-links { display: flex; justify-content: center; flex-wrap: wrap; gap: 12px; margin: 18px 0 0; }
  .social-links a { display: inline-flex; align-items: center; gap: 10px; padding: 11px 16px; border: 1px solid var(--studio-border); border-radius: 12px; background: var(--studio-surface); color: var(--studio-accent); text-decoration: none; font-weight: 700; }
  .social-links a:hover { border-color: var(--studio-accent); }
  .social-links .chat-link { background: #fee500; border-color: #d5bd00; color: #24170b; }
  .social-links .chat-link:hover { background: #ffdc31; border-color: #9a8000; }
  .social-links svg { width: 24px; height: 24px; }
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
      background: #fffaf5;
      backdrop-filter: blur(12px);
      padding: 10px 20px 20px 20px;
      border-bottom: 1px solid #ead7d2;
      gap: 4px;
    }
    header .nav-buttons.is-open { display: flex; }

    .nav-menu-item { font-size: 15px; margin-right: 0; padding: 14px 8px; border-bottom: 1px solid #ead7d2; }
    .nav-divider { display: none; }

    header .nav-buttons .btn { display: block; text-align: center; margin: 6px 0 0 0; padding: 12px; font-size: 15px; }
    .user-welcome { padding: 12px 8px; display: block; }

    .site-footer { padding: 40px 20px; }
  }

  .price-row { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; margin-bottom: 12px; }
  .card-price { font-size: 20px; font-weight: 800; color: #f9d423; }
  .card-length { font-size: 13px; font-weight: 600; color: #9aa4b7; background: rgba(255,255,255,0.06); padding: 4px 10px; border-radius: 20px; }
  .logo-link { text-decoration: none; color: inherit; }
  .user-welcome { color: #582e3a; font-size: 14px; font-weight: 600; margin-right: 10px; }

  /* ===== 팝업 스타일 ===== */
  .popup-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.7); display: flex; justify-content: center; align-items: center; z-index: 9999; backdrop-filter: blur(4px); }
  .popup-box { background: var(--studio-surface); border-radius: 20px; max-width: 420px; width: 90%; overflow: hidden; position: relative; box-shadow: 0 20px 60px rgba(0,0,0,0.6); border: 1px solid rgba(255,255,255,0.1); animation: popupIn 0.3s ease; }
  @keyframes popupIn { from { opacity: 0; transform: scale(0.9) translateY(20px); } to { opacity: 1; transform: scale(1) translateY(0); } }
  .popup-close-btn { position: absolute; top: 12px; right: 14px; background: rgba(0,0,0,0.5); border: none; color: #fff; font-size: 24px; cursor: pointer; width: 32px; height: 32px; border-radius: 50%; display: flex; align-items: center; justify-content: center; z-index: 1; transition: background 0.2s; }
  .popup-close-btn:hover { background: rgba(255,78,80,0.8); }
  .popup-image { width: 100%; }
  .popup-image img { width: 100%; height: 220px; object-fit: cover; display: block; }
  .popup-text { padding: 24px 24px 16px 24px; text-align: center; }
  .popup-text h3 { font-size: 20px; margin: 0 0 10px 0; color: #fff; }
  .popup-text p { font-size: 14px; color: #9aa4b7; line-height: 1.6; margin: 0 0 16px 0; }
  .popup-cta { display: inline-block; text-decoration: none; padding: 10px 24px; background: var(--studio-accent); color: #fff; font-size: 14px; font-weight: bold; border-radius: 50px; transition: transform 0.2s; }
  .popup-cta:hover { transform: scale(1.05); }
  .popup-footer { display: flex; justify-content: space-between; align-items: center; padding: 14px 24px; border-top: 1px solid var(--studio-border); background: var(--studio-soft); }
  .popup-today-check { display: flex; align-items: center; gap: 6px; font-size: 13px; color: #717f96; cursor: pointer; }
  .popup-today-check input[type="checkbox"] { accent-color: #667eea; width: 14px; height: 14px; cursor: pointer; }
  .popup-close-text { background: none; border: none; color: #717f96; font-size: 13px; cursor: pointer; transition: color 0.2s; }
  .popup-close-text:hover { color: var(--studio-accent); }

  @media (max-width: 1050px) {
    .popup-box { max-width: 340px; }
    .popup-image img { height: 180px; }
    .popup-text h3 { font-size: 18px; }
  }
</style>
