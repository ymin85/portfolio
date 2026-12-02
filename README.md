<!DOCTYPE html>
<html lang="ko" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Do it! | 프론트엔드 개발자 & UI/UX 디자이너 포트폴리오</title>
    <!-- Google Fonts: Pretendard & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@300;400;500;700&display=swap" rel="stylesheet">
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Noto Sans KR', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            blue: '#3b82f6',
                            dark: '#1e293b',
                            slateBg: '#dbe4f0', // 첨부 이미지의 Contact 섹션과 유사한 연한 슬레이트 블루 톤
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="font-sans text-slate-800 bg-white antialiased selection:bg-blue-500 selection:text-white">

    <!-- 1. 헤더 (Header) -->
    <header id="navbar" class="fixed top-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 transition-all duration-300">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <!-- 왼쪽 텍스트 로고 -->
                <a href="#home" class="text-xl sm:text-2xl font-extrabold tracking-tight text-blue-600 hover:text-blue-700 transition-colors">
                    Do it!
                </a>

                <!-- 데스크톱 내비게이션 메뉴 -->
                <nav class="hidden md:flex space-x-8 items-center">
                    <a href="#home" class="nav-link text-sm font-medium text-slate-600 hover:text-blue-600 transition-colors">홈</a>
                    <a href="#projects" class="nav-link text-sm font-medium text-slate-600 hover:text-blue-600 transition-colors">프로젝트</a>
                    <a href="#contact" class="nav-link text-sm font-medium text-slate-600 hover:text-blue-600 transition-colors">연락하기</a>
                </nav>

                <!-- 모바일 햄버거 버튼 -->
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" type="button" aria-label="메뉴 열기" class="p-2.5 rounded-lg text-slate-600 hover:text-blue-600 hover:bg-slate-100 focus:outline-none transition-colors">
                        <svg id="menu-icon-open" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                        <svg id="menu-icon-close" class="w-6 h-6 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- 모바일 드롭다운 메뉴 -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-4 space-y-1 shadow-lg">
            <a href="#home" class="mobile-nav-link block px-3 py-3 rounded-lg text-base font-medium text-slate-700 hover:text-blue-600 hover:bg-slate-50 transition-colors">홈</a>
            <a href="#projects" class="mobile-nav-link block px-3 py-3 rounded-lg text-base font-medium text-slate-700 hover:text-blue-600 hover:bg-slate-50 transition-colors">프로젝트</a>
            <a href="#contact" class="mobile-nav-link block px-3 py-3 rounded-lg text-base font-medium text-slate-700 hover:text-blue-600 hover:bg-slate-50 transition-colors">연락하기</a>
        </div>
    </header>

    <!-- 2. 히어로 섹션 (Hero Section) -->
    <section id="home" class="relative pt-16 min-h-[540px] sm:min-h-[620px] flex items-center justify-center overflow-hidden bg-slate-900">
        <!-- 모던한 다크 데스크 셋업 배경 이미지 -->
        <img 
            src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1920&q=80" 
            alt="모던하고 미니멀한 개발자 데스크 셋업" 
            onerror="this.onerror=null; this.src='https://placehold.co/1920x1080/0f172a/e2e8f0?text=Modern+Developer+Workspace';"
            class="absolute inset-0 w-full h-full object-cover object-center scale-105 transition-transform duration-1000"
        >
        <!-- 가독성을 위한 다크 오버레이 -->
        <div class="absolute inset-0 bg-gradient-to-b from-slate-950/65 via-slate-900/55 to-slate-950/80"></div>

        <!-- 히어로 중앙 콘텐츠 -->
        <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 text-center text-white py-16">
            <span class="inline-block px-3.5 py-1.5 mb-5 text-xs sm:text-sm font-medium tracking-wider uppercase bg-white/10 backdrop-blur-sm border border-white/20 rounded-full text-blue-200">
                Creative Web Portfolio
            </span>
            <h1 class="text-3xl sm:text-5xl md:text-6xl font-bold tracking-tight leading-tight mb-4 drop-shadow-sm">
                안녕하세요!<br>
                <!-- [수정 안내] 아래 '홍길동' 부분을 본인의 실제 이름으로 변경하세요 -->
                저는 <span class="text-blue-400">박영민</span>입니다.
            </h1>
            <p class="text-base sm:text-xl text-slate-200 font-light max-w-xl mx-auto mb-8 leading-relaxed">
                프론트엔드 개발자 · UI/UX 디자이너<br class="sm:hidden">
                사용자 중심의 직관적이고 감각적인 웹 경험을 설계합니다.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3 sm:gap-4">
                <a href="#projects" class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-blue-600 hover:bg-blue-500 text-white font-semibold text-sm sm:text-base shadow-lg shadow-blue-600/30 transition-all duration-200 hover:-translate-y-0.5">
                    프로젝트 보기
                </a>
                <a href="#contact" class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 backdrop-blur-md border border-white/25 text-white font-medium text-sm sm:text-base transition-all duration-200">
                    연락하기
                </a>
            </div>
        </div>
    </section>

    <!-- 3. 프로젝트 섹션 (Projects Section) -->
    <section id="projects" class="py-20 sm:py-28 bg-white">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- 섹션 타이틀 -->
            <div class="text-center mb-14">
                <h2 class="text-3xl sm:text-4xl font-bold text-blue-600 tracking-tight mb-3">프로젝트</h2>
                <p class="text-slate-500 text-sm sm:text-base max-w-lg mx-auto">
                    기획부터 디자인, 프론트엔드 개발까지 직접 참여한 주요 작업물입니다. 카드를 클릭해 상세 내용을 확인해 보세요.
                </p>
            </div>

            <!-- 3열 반응형 카드 그리드 (모바일 1열, 데스크톱 3열) -->
            <div id="projects-grid" class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- 프로젝트 카드들은 바닐라 JS로 렌더링되어 모달 데이터와 완벽히 연동됩니다 -->
            </div>
        </div>
    </section>

    <!-- 4. Contact 섹션 (Contact Section) -->
    <section id="contact" class="py-20 sm:py-28 bg-[#dbe4f0]">
        <div class="max-w-xl mx-auto px-4 sm:px-6">
            <!-- 섹션 타이틀 -->
            <div class="text-center mb-10">
                <h2 class="text-3xl sm:text-4xl font-bold text-blue-600 tracking-tight mb-3">연락하기</h2>
                <p class="text-slate-600 text-sm sm:text-base">
                    새로운 프로젝트 협업이나 궁금한 점이 있다면 언제든 메시지를 남겨주세요.
                </p>
            </div>

            <!-- Contact 폼 -->
            <form id="contact-form" novalidate class="space-y-4">
                <div>
                    <label for="name" class="sr-only">이름</label>
                    <input 
                        type="text" 
                        id="name" 
                        name="name" 
                        placeholder="이름" 
                        required
                        class="w-full px-4 py-3.5 rounded-xl bg-white border border-slate-200/80 text-slate-800 placeholder-slate-400 text-sm sm:text-base shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                    >
                </div>

                <div>
                    <label for="email" class="sr-only">이메일</label>
                    <input 
                        type="email" 
                        id="email" 
                        name="email" 
                        placeholder="이메일" 
                        required
                        class="w-full px-4 py-3.5 rounded-xl bg-white border border-slate-200/80 text-slate-800 placeholder-slate-400 text-sm sm:text-base shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                    >
                </div>

                <div>
                    <label for="message" class="sr-only">메시지</label>
                    <textarea 
                        id="message" 
                        name="message" 
                        rows="4" 
                        placeholder="메시지" 
                        required
                        class="w-full px-4 py-3.5 rounded-xl bg-white border border-slate-200/80 text-slate-800 placeholder-slate-400 text-sm sm:text-base shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all resize-none"
                    ></textarea>
                </div>

                <!-- 유효성 검사 및 제출 피드백 메시지 박스 -->
                <div id="form-feedback" class="hidden p-4 rounded-xl text-sm font-medium transition-all" role="alert"></div>

                <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-blue-600 hover:bg-blue-700 active:scale-[0.99] text-white font-semibold text-sm sm:text-base shadow-md shadow-blue-600/20 transition-all duration-200 cursor-pointer"
                >
                    보내기
                </button>
            </form>
        </div>
    </section>

    <!-- 5. 푸터 (Footer) -->
    <footer class="bg-white border-t border-slate-200 py-10">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <!-- [수정 안내] 아래 '홍길동' 부분을 본인의 실제 이름으로 변경하세요 -->
            <p class="text-xs sm:text-sm text-slate-500">
                &copy; 2026 홍길동. All rights reserved.
            </p>
            
            <!-- 소셜 링크 -->
            <div class="flex items-center space-x-5">
                <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" class="text-slate-400 hover:text-blue-600 transition-colors p-2">
                    <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"></path>
                    </svg>
                </a>
                <a href="mailto:hello@example.com" aria-label="Email" class="text-slate-400 hover:text-blue-600 transition-colors p-2">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path>
                    </svg>
                </a>
            </div>
        </div>
    </footer>

    <!-- 프로젝트 상세 모달 (Project Detail Modal) -->
    <div id="project-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-slate-950/60 backdrop-blur-sm transition-opacity duration-300" aria-modal="true" role="dialog">
        <div id="modal-panel" class="bg-white rounded-2xl max-w-2xl w-full overflow-hidden shadow-2xl transform transition-all scale-95 opacity-0 duration-300">
            <!-- 모달 상단 이미지 & 닫기 버튼 -->
            <div class="relative h-56 sm:h-72 bg-slate-100">
                <img id="modal-img" src="" alt="프로젝트 상세 이미지" class="w-full h-full object-cover">
                <button id="modal-close-btn" type="button" aria-label="모달 닫기" class="absolute top-4 right-4 p-2.5 rounded-full bg-slate-900/60 hover:bg-slate-900 text-white backdrop-blur-md transition-colors cursor-pointer">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>

            <!-- 모달 본문 -->
            <div class="p-6 sm:p-8">
                <div id="modal-tags" class="flex flex-wrap gap-2 mb-3"></div>
                <h3 id="modal-title" class="text-2xl font-bold text-slate-900 mb-3"></h3>
                <p id="modal-desc" class="text-slate-600 text-sm sm:text-base leading-relaxed mb-6"></p>
                
                <!-- 주요 구현 내용 -->
                <div class="bg-slate-50 rounded-xl p-4 mb-6 border border-slate-100">
                    <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">주요 구현 기능</h4>
                    <ul id="modal-features" class="text-sm text-slate-700 space-y-1.5 list-disc list-inside"></ul>
                </div>

                <div class="flex flex-col sm:flex-row justify-end gap-3">
                    <button id="modal-close-footer" type="button" class="px-5 py-2.5 rounded-xl border border-slate-200 text-slate-600 hover:bg-slate-50 font-medium text-sm transition-colors cursor-pointer">
                        닫기
                    </button>
                    <a id="modal-demo-link" href="#projects" class="px-5 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-medium text-sm text-center shadow-sm transition-colors">
                        라이브 데모 보기
                    </a>
                </div>
            </div>
        </div>
    </div>

    <!-- 바닐라 JavaScript 로직 -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. 프로젝트 데이터 정의 (모던한 감각의 고화질 이미지로 교체)
            const projectsData = [
                {
                    id: 1,
                    title: '프로젝트 1',
                    subtitle: 'React 기반 웹앱 개발',
                    image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x600/e2e8f0/475569?text=Project+1+Dashboard',
                    tags: ['React', 'TypeScript', 'Tailwind CSS'],
                    description: '실시간 데이터 분석과 직관적인 시각화를 제공하는 SPA(Single Page Application) 대시보드 웹 애플리케이션입니다. 빠른 상태 관리와 부드러운 페이지 전환에 중점을 두어 개발했습니다.',
                    features: [
                        'React Hooks 및 커스텀 훅을 활용한 모듈화된 상태 관리',
                        '반응형 대시보드 UI 및 다크 모드 테마 지원',
                        'REST API 비동기 데이터 패칭 및 캐싱 최적화'
                    ],
                    demoUrl: '#projects'
                },
                {
                    id: 2,
                    title: '프로젝트 2',
                    subtitle: '반응형 포트폴리오 사이트',
                    image: 'https://images.unsplash.com/photo-1586717791821-3f44a563fa4c?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x600/e2e8f0/475569?text=Project+2+UI+UX',
                    tags: ['HTML5', 'CSS3', 'Vanilla JS'],
                    description: '미니멀한 감성과 감각적인 타이포그래피를 결합한 반응형 브랜드 쇼케이스 웹사이트입니다. 모바일과 데스크톱 모든 환경에서 일관된 사용자 경험을 제공합니다.',
                    features: [
                        'CSS Grid와 Flexbox를 활용한 유동적 레이아웃 설계',
                        '바닐라 JavaScript 기반 인터랙티브 갤러리 및 모달 구현',
                        '웹 접근성(ARIA) 준수 및 이미지 지연 로딩 성능 개선'
                    ],
                    demoUrl: '#projects'
                },
                {
                    id: 3,
                    title: '프로젝트 3',
                    subtitle: 'UI/UX 디자인 시스템 구축',
                    image: 'https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80',
                    fallback: 'https://placehold.co/800x600/e2e8f0/475569?text=Project+3+Code',
                    tags: ['Design System', 'Figma', 'Storybook'],
                    description: '여러 프로덕트에서 일관된 브랜드 경험과 개발 생산성을 높이기 위해 구축한 재사용 가능한 UI 컴포넌트 라이브러리 및 디자인 토큰 시스템입니다.',
                    features: [
                        '컬러, 타이포그래피, 간격 등 표준 디자인 토큰 정의',
                        '버튼, 입력 폼, 모달 등 30여 종의 접근성 준수 컴포넌트 제작',
                        '디자이너와 개발자 간 원활한 협업을 위한 문서화 가이드 제공'
                    ],
                    demoUrl: '#projects'
                }
            ];

            // 2. 프로젝트 카드 렌더링
            const projectsGrid = document.getElementById('projects-grid');
            
            projectsData.forEach(project => {
                const card = document.createElement('article');
                card.className = 'group bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm hover:shadow-xl hover:-translate-y-1.5 transition-all duration-300 cursor-pointer flex flex-col justify-between';
                card.setAttribute('tabindex', '0');
                card.setAttribute('role', 'button');
                card.setAttribute('aria-label', `${project.title} 상세 보기`);

                const tagsHtml = project.tags.map(tag => 
                    `<span class="px-2.5 py-0.5 text-xs font-medium rounded-md bg-blue-50 text-blue-600">${tag}</span>`
                ).join('');

                card.innerHTML = `
                    <div>
                        <div class="relative aspect-[4/3] w-full overflow-hidden rounded-xl bg-slate-100 mb-5">
                            <img 
                                src="${project.image}" 
                                alt="${project.title} 썸네일" 
                                onerror="this.onerror=null; this.src='${project.fallback}';"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                            >
                            <div class="absolute inset-0 bg-slate-900/0 group-hover:bg-slate-900/15 transition-colors duration-300 flex items-center justify-center">
                                <span class="opacity-0 group-hover:opacity-100 px-3.5 py-1.5 rounded-full bg-white/95 text-slate-800 text-xs font-semibold shadow-md transition-opacity duration-300">
                                    상세 보기
                                </span>
                            </div>
                        </div>
                        <div class="text-center">
                            <h3 class="text-lg font-bold text-slate-900 group-hover:text-blue-600 transition-colors mb-1">${project.title}</h3>
                            <p class="text-sm text-slate-500 mb-4">${project.subtitle}</p>
                        </div>
                    </div>
                    <div class="flex flex-wrap justify-center gap-1.5 pt-2 border-t border-slate-100">
                        ${tagsHtml}
                    </div>
                `;

                // 클릭 및 엔터키 이벤트로 모달 열기
                card.addEventListener('click', () => openModal(project));
                card.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter' || e.key === ' ') {
                        e.preventDefault();
                        openModal(project);
                    }
                });

                projectsGrid.appendChild(card);
            });

            // 3. 프로젝트 상세 모달 제어
            const modal = document.getElementById('project-modal');
            const modalPanel = document.getElementById('modal-panel');
            const modalImg = document.getElementById('modal-img');
            const modalTags = document.getElementById('modal-tags');
            const modalTitle = document.getElementById('modal-title');
            const modalDesc = document.getElementById('modal-desc');
            const modalFeatures = document.getElementById('modal-features');
            const modalDemoLink = document.getElementById('modal-demo-link');
            const closeBtnTop = document.getElementById('modal-close-btn');
            const closeBtnFooter = document.getElementById('modal-close-footer');

            function openModal(project) {
                modalImg.src = project.image;
                modalImg.onerror = () => { modalImg.src = project.fallback; };
                modalTitle.textContent = `${project.title} — ${project.subtitle}`;
                modalDesc.textContent = project.description;
                modalDemoLink.href = project.demoUrl;

                modalTags.innerHTML = project.tags.map(tag => 
                    `<span class="px-3 py-1 text-xs font-semibold rounded-full bg-blue-50 text-blue-600">${tag}</span>`
                ).join('');

                modalFeatures.innerHTML = project.features.map(feat => 
                    `<li>${feat}</li>`
                ).join('');

                modal.classList.remove('hidden');
                modal.classList.add('flex');
                document.body.style.overflow = 'hidden';

                // 애니메이션 트리거
                requestAnimationFrame(() => {
                    modalPanel.classList.remove('scale-95', 'opacity-0');
                    modalPanel.classList.add('scale-100', 'opacity-100');
                });
            }

            function closeModal() {
                modalPanel.classList.remove('scale-100', 'opacity-100');
                modalPanel.classList.add('scale-95', 'opacity-0');

                setTimeout(() => {
                    modal.classList.add('hidden');
                    modal.classList.remove('flex');
                    document.body.style.overflow = '';
                }, 200);
            }

            closeBtnTop.addEventListener('click', closeModal);
            closeBtnFooter.addEventListener('click', closeModal);
            modalDemoLink.addEventListener('click', closeModal);

            // 모달 바깥 영역 클릭 시 닫기
            modal.addEventListener('click', (e) => {
                if (e.target === modal) closeModal();
            });

            // ESC 키로 모달 닫기
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape' && !modal.classList.contains('hidden')) {
                    closeModal();
                }
            });

            // 4. 모바일 햄버거 메뉴 토글
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const iconOpen = document.getElementById('menu-icon-open');
            const iconClose = document.getElementById('menu-icon-close');
            const mobileNavLinks = document.querySelectorAll('.mobile-nav-link');

            function toggleMobileMenu() {
                const isHidden = mobileMenu.classList.contains('hidden');
                if (isHidden) {
                    mobileMenu.classList.remove('hidden');
                    iconOpen.classList.add('hidden');
                    iconClose.classList.remove('hidden');
                } else {
                    mobileMenu.classList.add('hidden');
                    iconOpen.classList.remove('hidden');
                    iconClose.classList.add('hidden');
                }
            }

            mobileMenuBtn.addEventListener('click', toggleMobileMenu);

            // 모바일 메뉴 링크 클릭 시 메뉴 자동 닫기
            mobileNavLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                    iconOpen.classList.remove('hidden');
                    iconClose.classList.add('hidden');
                });
            });

            // 5. Contact 폼 유효성 검사 및 제출 피드백
            const contactForm = document.getElementById('contact-form');
            const formFeedback = document.getElementById('form-feedback');

            function showFeedback(message, isSuccess) {
                formFeedback.textContent = message;
                formFeedback.classList.remove('hidden', 'bg-red-100', 'text-red-700', 'border-red-200', 'bg-emerald-100', 'text-emerald-800', 'border-emerald-200');
                
                if (isSuccess) {
                    formFeedback.classList.add('bg-emerald-100', 'text-emerald-800', 'border', 'border-emerald-200');
                } else {
                    formFeedback.classList.add('bg-red-100', 'text-red-700', 'border', 'border-red-200');
                }
            }

            contactForm.addEventListener('submit', (e) => {
                e.preventDefault();

                const nameVal = document.getElementById('name').value.trim();
                const emailVal = document.getElementById('email').value.trim();
                const messageVal = document.getElementById('message').value.trim();
                const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

                if (!nameVal) {
                    showFeedback('이름을 입력해 주세요.', false);
                    document.getElementById('name').focus();
                    return;
                }

                if (!emailVal || !emailRegex.test(emailVal)) {
                    showFeedback('올바른 이메일 주소를 입력해 주세요.', false);
                    document.getElementById('email').focus();
                    return;
                }

                if (!messageVal) {
                    showFeedback('전달하실 메시지를 입력해 주세요.', false);
                    document.getElementById('message').focus();
                    return;
                }

                // 전송 성공 시 피드백 표시 및 폼 초기화
                showFeedback(`${nameVal}님, 메시지가 성공적으로 전송되었습니다! 확인 후 빠르게 답변드리겠습니다.`, true);
                contactForm.reset();

                // 5초 후 메시지 자동 숨김
                setTimeout(() => {
                    formFeedback.classList.add('hidden');
                }, 5000);
            });
        });
    </script>
</body>
</html># portfolio
