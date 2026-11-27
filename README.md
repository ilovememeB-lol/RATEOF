<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>시스템 정보 · About This Device</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fonts: Pretendard, Inter & JetBrains Mono -->
    <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Three.js (3D Device Modeling) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Pretendard', 'Inter', '-apple-system', 'BlinkMacSystemFont', 'system-ui', 'Roboto', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        canvas: {
                            light: '#F8FAFC',
                            dark: '#09090B',
                        },
                        card: {
                            light: '#FFFFFF',
                            dark: '#121215',
                        },
                        hairline: {
                            light: '#E2E8F0',
                            dark: '#27272A',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* 미니멀 커스텀 스타일 및 스크롤바 */
        body {
            font-feature-settings: "cv02", "cv03", "cv04", "cv11";
            -webkit-font-smoothing: antialiased;
        }
        .tabular-nums {
            font-variant-numeric: tabular-nums;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        .bento-card {
            transition: border-color 0.2s ease, background-color 0.2s ease, opacity 0.2s ease;
        }
        @keyframes spin-slow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .animate-spin-once {
            animation: spin-slow 0.7s cubic-bezier(0.4, 0, 0.2, 1);
        }
        #device-3d-canvas {
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
        }
        @supports (padding-bottom: env(safe-area-inset-bottom)) {
            .mobile-safe-bottom {
                padding-bottom: calc(0.65rem + env(safe-area-inset-bottom));
            }
        }
    </style>
</head>
<body class="bg-[#F8FAFC] text-[#0F172A] dark:bg-[#09090B] dark:text-[#F8FAFC] min-h-screen transition-colors duration-200 selection:bg-[#2563EB] selection:text-white pb-20 lg:pb-0">

    <!-- 상단 미니멀 헤더 (데스크톱 & 휴대폰 겸용) -->
    <header class="sticky top-0 z-30 bg-[#F8FAFC]/85 dark:bg-[#09090B]/85 backdrop-blur-md border-b border-[#E2E8F0] dark:border-[#27272A]">
        <div class="max-w-[1440px] mx-auto px-3 sm:px-6 h-14 sm:h-16 flex items-center justify-between gap-2">
            <!-- 좌측: 모바일 좌측 메뉴 버튼 + 타이틀 -->
            <div class="flex items-center gap-2 sm:gap-3 min-w-0">
                <button onclick="openMobileDrawer('left')" aria-label="좌측 사양 메뉴 열기" class="lg:hidden inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-[#121215] text-[#0F172A] dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A] active:scale-95 transition cursor-pointer shrink-0">
                    <i data-lucide="panel-left" class="w-4 h-4 text-[#2563EB] dark:text-blue-400"></i>
                    <span class="hidden xs:inline">사양</span>
                </button>
                <div class="w-8 h-8 rounded-lg bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hidden sm:flex items-center justify-center text-[#0F172A] dark:text-[#F8FAFC] shadow-2xs shrink-0">
                    <i data-lucide="laptop-minimal" class="w-4 h-4"></i>
                </div>
                <div class="flex items-baseline gap-2 truncate">
                    <h1 class="text-sm sm:text-lg font-semibold tracking-tight text-[#0F172A] dark:text-[#F8FAFC] truncate">시스템 정보</h1>
                    <span class="hidden md:inline text-xs font-mono text-[#64748B] dark:text-zinc-500">About This Device 3D</span>
                </div>
            </div>

            <!-- 우측 액션 버튼 -->
            <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                <button onclick="copyAllSpecs()" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-white dark:bg-[#121215] text-[#0F172A] dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A] hover:bg-slate-50 dark:hover:bg-zinc-900 active:scale-[0.98] transition cursor-pointer">
                    <i data-lucide="copy" class="w-3.5 h-3.5 text-[#64748B] dark:text-zinc-400"></i>
                    <span class="hidden sm:inline">전체 사양 복사</span>
                    <span class="sm:hidden">복사</span>
                </button>
                <button onclick="exportJSON()" class="hidden sm:inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] hover:bg-slate-800 dark:hover:bg-zinc-200 active:scale-[0.98] transition cursor-pointer">
                    <i data-lucide="download" class="w-3.5 h-3.5"></i>
                    <span>JSON 내보내기</span>
                </button>
                <button onclick="toggleTheme()" aria-label="테마 전환" class="p-2 rounded-lg bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-[#F8FAFC] hover:bg-slate-50 dark:hover:bg-zinc-900 transition cursor-pointer">
                    <i id="theme-icon" data-lucide="moon" class="w-4 h-4"></i>
                </button>
                <button onclick="openMobileDrawer('right')" aria-label="우측 가치 분석 메뉴 열기" class="lg:hidden inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] active:scale-95 transition cursor-pointer">
                    <span class="hidden xs:inline">가치</span>
                    <i data-lucide="panel-right" class="w-4 h-4"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- 모바일 드로어 배경 오버레이 -->
    <div id="mobile-drawer-backdrop" onclick="closeMobileDrawers()" class="fixed inset-0 z-40 bg-black/45 backdrop-blur-xs opacity-0 pointer-events-none transition-opacity duration-200 lg:hidden"></div>

    <!-- 휴대폰 전용 좌/우 엣지 사이드 빠른 호출 핸들 -->
    <button onclick="openMobileDrawer('left')" aria-label="좌측 시스템 메뉴 열기" class="lg:hidden fixed left-0 top-1/2 -translate-y-1/2 z-30 flex flex-col items-center gap-1 py-3 px-1.5 rounded-r-xl bg-white/95 dark:bg-[#121215]/95 border border-l-0 border-[#E2E8F0] dark:border-[#27272A] shadow-md text-[#0F172A] dark:text-zinc-200 active:scale-95 transition cursor-pointer">
        <i data-lucide="chevron-right" class="w-3.5 h-3.5 text-[#2563EB] dark:text-blue-400"></i>
        <span class="text-[10px] font-semibold [writing-mode:vertical-rl] tracking-wider">시스템</span>
    </button>
    <button onclick="openMobileDrawer('right')" aria-label="우측 가치·보정 메뉴 열기" class="lg:hidden fixed right-0 top-1/2 -translate-y-1/2 z-30 flex flex-col items-center gap-1 py-3 px-1.5 rounded-l-xl bg-white/95 dark:bg-[#121215]/95 border border-r-0 border-[#E2E8F0] dark:border-[#27272A] shadow-md text-[#0F172A] dark:text-zinc-200 active:scale-95 transition cursor-pointer">
        <i data-lucide="chevron-left" class="w-3.5 h-3.5 text-[#059669] dark:text-emerald-400"></i>
        <span class="text-[10px] font-semibold [writing-mode:vertical-rl] tracking-wider">가치·보정</span>
    </button>

    <!-- 메인 컨테이너: 중앙 3D 기기 모델링 + 양옆 사이드 메뉴 (데스크톱 3단 / 모바일 드로어 + 중앙 3D 스테이지) -->
    <main class="max-w-[1440px] mx-auto px-3 sm:px-6 py-4 sm:py-6 space-y-6">

        <!-- 3단 하이브리드 워크스페이스 (좌측 사이드 메뉴 | 중앙 3D 기기 모델링 | 우측 사이드 메뉴) -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-4 xl:gap-5 items-stretch">

            <!-- [좌측 사이드 메뉴] 데스크톱: 좌측 사이드바 / 휴대폰: 좌측 슬라이드 드로어 -->
            <aside id="left-side-menu" aria-label="좌측 시스템 및 성능 메뉴" class="fixed inset-y-0 left-0 z-50 w-[86vw] max-w-[330px] -translate-x-full transition-transform duration-300 ease-out bg-[#F8FAFC] dark:bg-[#09090B] lg:bg-transparent lg:dark:bg-transparent lg:static lg:z-auto lg:w-auto lg:max-w-none lg:translate-x-0 lg:col-span-3 flex flex-col gap-4 p-4 lg:p-0 overflow-y-auto border-r lg:border-r-0 border-[#E2E8F0] dark:border-[#27272A]">
                <!-- 모바일 드로어 전용 헤더 -->
                <div class="flex lg:hidden items-center justify-between pb-3 border-b border-[#E2E8F0] dark:border-[#27272A]">
                    <div class="flex items-center gap-2">
                        <i data-lucide="cpu" class="w-4 h-4 text-[#2563EB] dark:text-blue-400"></i>
                        <span class="text-sm font-semibold">시스템 · 성능 메뉴</span>
                    </div>
                    <button onclick="closeMobileDrawers()" class="p-1.5 rounded-lg bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] text-slate-500 cursor-pointer">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- 좌측 메뉴 카드 1: 카테고리 빠른 이동 메뉴 -->
                <div class="rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] p-4">
                    <div class="flex items-center justify-between mb-2.5">
                        <span class="text-[11px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 uppercase tracking-wider">사양 탐색 메뉴</span>
                        <span class="text-[10px] font-mono text-slate-400">MENU</span>
                    </div>
                    <nav class="grid grid-cols-2 lg:grid-cols-1 gap-1.5">
                        <button onclick="navigateSection('all', 'bento-grid')" data-tab="all" class="tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer">
                            <span class="flex items-center gap-2"><i data-lucide="layout-grid" class="w-3.5 h-3.5"></i>전체 사양 보기</span>
                            <i data-lucide="arrow-right" class="w-3 h-3 opacity-70"></i>
                        </button>
                        <button onclick="navigateSection('valuation', 'valuation-section')" data-tab="valuation" class="tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-900 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">
                            <span class="flex items-center gap-2"><i data-lucide="badge-dollar-sign" class="w-3.5 h-3.5"></i>기기 가치 분석</span>
                            <i data-lucide="chevron-right" class="w-3 h-3 opacity-50"></i>
                        </button>
                        <button onclick="navigateSection('compute', 'bento-grid')" data-tab="compute" class="tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-900 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">
                            <span class="flex items-center gap-2"><i data-lucide="cpu" class="w-3.5 h-3.5"></i>프로세서 · GPU</span>
                            <i data-lucide="chevron-right" class="w-3 h-3 opacity-50"></i>
                        </button>
                        <button onclick="navigateSection('display', 'bento-grid')" data-tab="display" class="tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-900 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">
                            <span class="flex items-center gap-2"><i data-lucide="monitor" class="w-3.5 h-3.5"></i>디스플레이 · 색역</span>
                            <i data-lucide="chevron-right" class="w-3 h-3 opacity-50"></i>
                        </button>
                        <button onclick="navigateSection('storage', 'bento-grid')" data-tab="storage" class="tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-900 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">
                            <span class="flex items-center gap-2"><i data-lucide="hard-drive" class="w-3.5 h-3.5"></i>메모리 · 저장공간</span>
                            <i data-lucide="chevron-right" class="w-3 h-3 opacity-50"></i>
                        </button>
                        <button onclick="navigateSection('environment', 'bento-grid')" data-tab="environment" class="tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-900 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">
                            <span class="flex items-center gap-2"><i data-lucide="wifi" class="w-3.5 h-3.5"></i>네트워크 · 환경</span>
                            <i data-lucide="chevron-right" class="w-3 h-3 opacity-50"></i>
                        </button>
                    </nav>
                </div>

                <!-- 좌측 메뉴 카드 2: 핵심 하드웨어 스냅샷 & 빠른 측정 -->
                <div class="rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] p-4 flex-1 flex flex-col justify-between gap-3">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="text-[11px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 uppercase tracking-wider">핵심 하드웨어 요약</span>
                            <span class="w-1.5 h-1.5 rounded-full bg-[#059669]"></span>
                        </div>
                        <dl class="space-y-2.5 text-xs">
                            <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                                <dt class="text-[#64748B] dark:text-zinc-400">운영체제</dt>
                                <dd id="side-os" class="font-semibold text-[#0F172A] dark:text-zinc-100 truncate max-w-[155px]">-</dd>
                            </div>
                            <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                                <dt class="text-[#64748B] dark:text-zinc-400">아키텍처</dt>
                                <dd id="side-arch" class="font-mono text-[11px] text-[#0F172A] dark:text-zinc-200">-</dd>
                            </div>
                            <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                                <dt class="text-[#64748B] dark:text-zinc-400">프로세서 · 메모리</dt>
                                <dd id="hero-core-ram" class="font-mono font-semibold text-[#0F172A] dark:text-zinc-100">- 코어 · -</dd>
                            </div>
                            <div class="flex items-center justify-between py-1">
                                <dt class="text-[#64748B] dark:text-zinc-400">화면 주사율</dt>
                                <dd class="flex items-center gap-1.5">
                                    <span id="hero-hz" class="font-mono font-semibold text-[#0F172A] dark:text-zinc-100">측정 중...</span>
                                    <span id="hero-hz-status" class="text-[10px] text-[#059669] dark:text-emerald-400 font-medium">실시간</span>
                                    <button onclick="measureRefreshRate(true)" title="주사율 재측정" class="p-1 rounded hover:bg-slate-100 dark:hover:bg-zinc-800 text-[#64748B] cursor-pointer">
                                        <i id="hz-refresh-icon" data-lucide="refresh-cw" class="w-3 h-3"></i>
                                    </button>
                                </dd>
                            </div>
                        </dl>
                    </div>

                    <!-- 빠른 벤치마크 실행 버튼 -->
                    <div class="pt-2 border-t border-[#E2E8F0] dark:border-[#27272A]">
                        <button onclick="runQuickBenchmark()" class="w-full inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl text-xs font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#0F172A] dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A] hover:bg-slate-100 dark:hover:bg-zinc-900 active:scale-[0.98] transition cursor-pointer">
                            <i data-lucide="zap" class="w-3.5 h-3.5 text-[#2563EB] dark:text-blue-400"></i>
                            <span>1초 정밀 연산 테스트 실행</span>
                        </button>
                    </div>
                </div>
            </aside>

            <!-- [중앙 스테이지] 기기 3D 모델링 쇼케이스 & 라이브 HUD -->
            <div class="lg:col-span-6 rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] p-4 sm:p-5 flex flex-col justify-between relative overflow-hidden min-h-[430px] sm:min-h-[500px]">
                <!-- 상단 기기 타이틀 & 3D 폼팩터 스위처 -->
                <div class="relative z-10 flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
                    <div class="flex items-center gap-3 min-w-0">
                        <div id="hero-device-svg" class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] flex items-center justify-center text-[#0F172A] dark:text-[#F8FAFC] shrink-0">
                            <!-- 미니멀 SVG 아이콘 -->
                        </div>
                        <div class="min-w-0">
                            <div class="flex flex-wrap items-center gap-1.5">
                                <span id="hero-formfactor" class="px-2 py-0.5 text-[10px] font-semibold rounded-md bg-slate-100 dark:bg-zinc-800 text-[#0F172A] dark:text-zinc-300 border border-[#E2E8F0] dark:border-[#27272A]">감지 중</span>
                                <span id="hero-arch" class="px-2 py-0.5 text-[10px] font-mono rounded-md bg-slate-100 dark:bg-zinc-800 text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A]">-</span>
                                <span id="hero-browser-badge" class="text-[11px] text-[#64748B] dark:text-zinc-400 truncate">-</span>
                            </div>
                            <h2 id="hero-os-name" class="text-lg sm:text-xl font-semibold tracking-tight text-[#0F172A] dark:text-[#F8FAFC] truncate mt-0.5">운영체제 확인 중...</h2>
                        </div>
                    </div>

                    <!-- 3D 모델 폼팩터 전환 필 -->
                    <div id="ctrl-3d-model" class="inline-flex items-center p-1 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] self-start sm:self-center overflow-x-auto no-scrollbar max-w-full">
                        <button type="button" onclick="set3DModelPreset('auto')" data-model="auto" class="model-pill px-2 py-1 rounded-lg text-[11px] font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer shrink-0">자동</button>
                        <button type="button" onclick="set3DModelPreset('smartphone')" data-model="smartphone" class="model-pill px-2 py-1 rounded-lg text-[11px] font-medium text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer shrink-0">폰</button>
                        <button type="button" onclick="set3DModelPreset('tablet')" data-model="tablet" class="model-pill px-2 py-1 rounded-lg text-[11px] font-medium text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer shrink-0">태블릿</button>
                        <button type="button" onclick="set3DModelPreset('laptop')" data-model="laptop" class="model-pill px-2 py-1 rounded-lg text-[11px] font-medium text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer shrink-0">노트북</button>
                        <button type="button" onclick="set3DModelPreset('desktop')" data-model="desktop" class="model-pill px-2 py-1 rounded-lg text-[11px] font-medium text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer shrink-0">데스크톱</button>
                    </div>
                </div>

                <!-- 중앙 Three.js 3D 모델링 뷰포트 -->
                <div id="device-3d-container" class="relative w-full flex-1 min-h-[270px] sm:min-h-[330px] my-2 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] overflow-hidden">
                    <canvas id="device-3d-canvas" class="w-full h-full block cursor-grab active:cursor-grabbing"></canvas>

                    <!-- 좌상단 3D 인터랙션 안내 배지 -->
                    <div class="absolute top-2.5 left-2.5 pointer-events-none inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-white/85 dark:bg-[#121215]/85 backdrop-blur-xs border border-[#E2E8F0] dark:border-[#27272A] text-[10px] font-mono text-[#64748B] dark:text-zinc-400">
                        <i data-lucide="rotate-3d" class="w-3 h-3 text-[#2563EB] dark:text-blue-400"></i>
                        <span>드래그·터치 360° 회전</span>
                    </div>

                    <!-- 우상단 3D 카메라 컨트롤 버튼 -->
                    <div class="absolute top-2.5 right-2.5 flex items-center gap-1.5">
                        <button type="button" id="btn-3d-autorotate" onclick="toggle3DAutoRotate()" title="자동 회전 전환" class="p-1.5 rounded-lg bg-white/90 dark:bg-[#121215]/90 border border-[#E2E8F0] dark:border-[#27272A] text-[#2563EB] dark:text-blue-400 hover:bg-slate-100 dark:hover:bg-zinc-800 transition cursor-pointer">
                            <i data-lucide="refresh-ccw" class="w-3.5 h-3.5"></i>
                        </button>
                        <button type="button" onclick="reset3DCamera()" title="시점 초기화" class="p-1.5 rounded-lg bg-white/90 dark:bg-[#121215]/90 border border-[#E2E8F0] dark:border-[#27272A] text-[#64748B] dark:text-zinc-300 hover:bg-slate-100 dark:hover:bg-zinc-800 transition cursor-pointer">
                            <i data-lucide="maximize-2" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>

                    <!-- 하단 GPU 렌더러 오버레이 -->
                    <div class="absolute bottom-2.5 inset-x-2.5 pointer-events-none flex items-center justify-between gap-2 px-3 py-1.5 rounded-lg bg-white/85 dark:bg-[#121215]/85 backdrop-blur-xs border border-[#E2E8F0] dark:border-[#27272A]">
                        <span class="text-[10px] font-mono text-[#64748B] dark:text-zinc-400 shrink-0">GPU</span>
                        <span id="hero-gpu-short" class="text-[11px] font-mono font-medium text-[#0F172A] dark:text-zinc-200 truncate">그래픽 프로세서 분석 중...</span>
                    </div>
                </div>

                <!-- 하단 3열 핵심 스탯 스트립 -->
                <div class="grid grid-cols-3 gap-2 pt-1">
                    <div class="px-3 py-2 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="text-[10px] text-[#64748B] dark:text-zinc-400">추정 잔존 시세</div>
                        <div id="center-used-price" class="text-xs sm:text-sm font-bold font-mono tabular-nums text-[#2563EB] dark:text-blue-400 truncate mt-0.5">계산 중...</div>
                    </div>
                    <div class="px-3 py-2 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="text-[10px] text-[#64748B] dark:text-zinc-400">디스플레이 · 주사율</div>
                        <div id="center-disp-summary" class="text-xs sm:text-sm font-semibold font-mono tabular-nums text-[#0F172A] dark:text-zinc-100 truncate mt-0.5">-</div>
                    </div>
                    <div class="px-3 py-2 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="text-[10px] text-[#64748B] dark:text-zinc-400">보정 구성</div>
                        <div id="center-storage-summary" class="text-xs sm:text-sm font-semibold font-mono tabular-nums text-[#0F172A] dark:text-zinc-100 truncate mt-0.5">-</div>
                    </div>
                </div>
            </div>

            <!-- [우측 사이드 메뉴] 데스크톱: 우측 사이드바 / 휴대폰: 우측 슬라이드 드로어 -->
            <aside id="right-side-menu" aria-label="우측 가치 분석 및 보정 메뉴" class="fixed inset-y-0 right-0 z-50 w-[86vw] max-w-[330px] translate-x-full transition-transform duration-300 ease-out bg-[#F8FAFC] dark:bg-[#09090B] lg:bg-transparent lg:dark:bg-transparent lg:static lg:z-auto lg:w-auto lg:max-w-none lg:translate-x-0 lg:col-span-3 flex flex-col gap-4 p-4 lg:p-0 overflow-y-auto border-l lg:border-l-0 border-[#E2E8F0] dark:border-[#27272A]">
                <!-- 모바일 드로어 전용 헤더 -->
                <div class="flex lg:hidden items-center justify-between pb-3 border-b border-[#E2E8F0] dark:border-[#27272A]">
                    <div class="flex items-center gap-2">
                        <i data-lucide="badge-dollar-sign" class="w-4 h-4 text-[#059669] dark:text-emerald-400"></i>
                        <span class="text-sm font-semibold">가치 분석 · 사양 보정</span>
                    </div>
                    <button onclick="closeMobileDrawers()" class="p-1.5 rounded-lg bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] text-slate-500 cursor-pointer">
                        <i data-lucide="x" class="w-4 h-4"></i>
                    </button>
                </div>

                <!-- 우측 메뉴 카드 1: 기기 총합 값어치 퀵 카드 -->
                <div class="rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] p-4">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-[11px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 uppercase tracking-wider">기기 총합 값어치</span>
                        <span id="side-retention-badge" class="px-1.5 py-0.5 rounded text-[10px] font-mono font-medium bg-[#059669]/10 text-[#059669] dark:text-emerald-400">잔존율 84%</span>
                    </div>
                    <div id="side-used-price" class="text-2xl font-bold font-mono tabular-nums tracking-tight text-[#0F172A] dark:text-[#F8FAFC]">약 0원</div>
                    <div class="flex items-center justify-between text-[11px] text-[#64748B] dark:text-zinc-400 mt-1.5 pb-2.5 border-b border-[#E2E8F0] dark:border-[#27272A]">
                        <span>신품 출고가</span>
                        <span id="side-new-price" class="font-mono font-medium text-[#0F172A] dark:text-zinc-200">0원</span>
                    </div>
                    <button onclick="navigateSection('valuation', 'valuation-section')" class="w-full mt-2.5 inline-flex items-center justify-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-medium bg-[#2563EB]/10 text-[#2563EB] dark:bg-blue-500/15 dark:text-blue-400 hover:bg-[#2563EB]/15 transition cursor-pointer">
                        <span>부품별 가치 상세 보기</span>
                        <i data-lucide="arrow-down-right" class="w-3.5 h-3.5"></i>
                    </button>
                </div>

                <!-- 우측 메뉴 카드 2: 사이드 빠른 사양 보정 (RAM · SSD/HDD · 상태) -->
                <div class="rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] p-4 flex-1 flex flex-col justify-between gap-3">
                    <div class="space-y-3">
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 uppercase tracking-wider">사양 정밀 보정</span>
                            <span class="text-[10px] text-[#64748B] dark:text-zinc-500">즉시 반영</span>
                        </div>

                        <!-- 빠른 RAM 선택 -->
                        <div>
                            <div class="text-[11px] text-[#64748B] dark:text-zinc-400 mb-1.5">RAM 용량</div>
                            <div class="grid grid-cols-4 gap-1" id="side-ctrl-ram">
                                <button type="button" onclick="setCalibration('ram', 'auto')" data-val="auto" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer">자동</button>
                                <button type="button" onclick="setCalibration('ram', '4')" data-val="4" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">4G</button>
                                <button type="button" onclick="setCalibration('ram', '8')" data-val="8" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">8G</button>
                                <button type="button" onclick="setCalibration('ram', '16')" data-val="16" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">16G</button>
                                <button type="button" onclick="setCalibration('ram', '24')" data-val="24" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">24G</button>
                                <button type="button" onclick="setCalibration('ram', '32')" data-val="32" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">32G</button>
                                <button type="button" onclick="setCalibration('ram', '64')" data-val="64" class="side-cal-pill col-span-2 px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">64GB+</button>
                            </div>
                        </div>

                        <!-- 빠른 저장공간 유형 & 용량 선택 -->
                        <div>
                            <div class="flex items-center justify-between mb-1.5">
                                <span class="text-[11px] text-[#64748B] dark:text-zinc-400">저장공간</span>
                                <div id="side-ctrl-storage-type" class="inline-flex rounded-md p-0.5 bg-slate-100 dark:bg-zinc-900 border border-[#E2E8F0] dark:border-[#27272A]">
                                    <button type="button" onclick="setCalibration('storageType', 'ssd')" data-val="ssd" class="side-cal-pill px-1.5 py-0.5 rounded text-[10px] font-mono font-semibold bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] cursor-pointer">SSD/eMMC</button>
                                    <button type="button" onclick="setCalibration('storageType', 'hdd')" data-val="hdd" class="side-cal-pill px-1.5 py-0.5 rounded text-[10px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 cursor-pointer">HDD</button>
                                </div>
                            </div>
                            <div class="grid grid-cols-4 gap-1" id="side-ctrl-ssd">
                                <button type="button" onclick="setCalibration('ssd', '32')" data-val="32" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">32G</button>
                                <button type="button" onclick="setCalibration('ssd', '64')" data-val="64" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">64G</button>
                                <button type="button" onclick="setCalibration('ssd', '128')" data-val="128" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">128G</button>
                                <button type="button" onclick="setCalibration('ssd', '256')" data-val="256" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">256G</button>
                                <button type="button" onclick="setCalibration('ssd', '512')" data-val="512" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] cursor-pointer">512G</button>
                                <button type="button" onclick="setCalibration('ssd', '1024')" data-val="1024" class="side-cal-pill px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">1TB</button>
                                <button type="button" onclick="setCalibration('ssd', '2048')" data-val="2048" class="side-cal-pill col-span-2 px-1.5 py-1 rounded-lg text-[11px] font-mono font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">2TB+</button>
                            </div>
                        </div>

                        <!-- 빠른 외관 상태 선택 -->
                        <div>
                            <div class="text-[11px] text-[#64748B] dark:text-zinc-400 mb-1.5">외관 · 배터리 상태</div>
                            <div class="grid grid-cols-3 gap-1" id="side-ctrl-condition">
                                <button type="button" onclick="setCalibration('condition', 'S')" data-val="S" class="side-cal-pill px-2 py-1 rounded-lg text-[11px] font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] cursor-pointer">S급</button>
                                <button type="button" onclick="setCalibration('condition', 'A')" data-val="A" class="side-cal-pill px-2 py-1 rounded-lg text-[11px] font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">A급</button>
                                <button type="button" onclick="setCalibration('condition', 'B')" data-val="B" class="side-cal-pill px-2 py-1 rounded-lg text-[11px] font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer">B급</button>
                            </div>
                        </div>
                    </div>

                    <!-- 하단 JSON 내보내기 (모바일 드로어에서도 접근 가능) -->
                    <div class="pt-2 border-t border-[#E2E8F0] dark:border-[#27272A]">
                        <button onclick="exportJSON()" class="w-full inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl text-xs font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#0F172A] dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A] hover:bg-slate-100 dark:hover:bg-zinc-900 active:scale-[0.98] transition cursor-pointer">
                            <i data-lucide="download" class="w-3.5 h-3.5 text-[#059669] dark:text-emerald-400"></i>
                            <span>JSON 리포트 다운로드</span>
                        </button>
                    </div>
                </div>
            </aside>
        </section>

        <!-- 3. 기기 총합 값어치 분석 카드 (핵심 가치 산출 & 실시간 정밀 보정) -->
        <section id="valuation-section" data-category="valuation" class="filter-target bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-5 sm:p-7">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-5 border-b border-[#E2E8F0] dark:border-[#27272A]">
                <div class="flex items-center gap-2.5">
                    <div class="w-8 h-8 rounded-lg bg-[#2563EB]/10 dark:bg-blue-500/15 flex items-center justify-center text-[#2563EB] dark:text-blue-400">
                        <i data-lucide="badge-dollar-sign" class="w-4 h-4"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-semibold tracking-tight text-[#0F172A] dark:text-[#F8FAFC]">기기 총합 값어치 및 부품별 가치 분석</h3>
                        <p class="text-xs text-[#64748B] dark:text-zinc-400">감지된 하드웨어 등급 · 연산 스냅샷 · 보정 프로필 기반 실시간 시세 산출</p>
                    </div>
                </div>
                <div class="flex items-center gap-2 self-start sm:self-center">
                    <span id="val-tier-badge" class="px-2.5 py-1 rounded-lg text-xs font-mono font-semibold bg-slate-100 text-[#0F172A] dark:bg-zinc-800 dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A]">분석 중</span>
                    <span id="val-retention-badge" class="px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-[#059669]/10 text-[#059669] dark:text-emerald-400 border border-[#059669]/20">잔존율 84%</span>
                </div>
            </div>

            <!-- 상단 3열 핵심 가치 요약 -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4 py-5 border-b border-[#E2E8F0] dark:border-[#27272A]">
                <div class="p-4 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                    <div class="text-xs text-[#64748B] dark:text-zinc-400 mb-1">현재 추정 잔존 시세 (중고 기준)</div>
                    <div id="val-used-price" class="text-2xl sm:text-3xl font-bold font-mono tabular-nums text-[#2563EB] dark:text-blue-400 tracking-tight">계산 중...</div>
                    <div class="text-[11px] font-mono text-[#64748B] dark:text-zinc-500 mt-1.5">
                        신뢰 구간: <span id="val-confidence-range">-</span>
                    </div>
                </div>

                <div class="p-4 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                    <div class="text-xs text-[#64748B] dark:text-zinc-400 mb-1">신품 추정 출고가</div>
                    <div id="val-new-price" class="text-2xl sm:text-3xl font-bold font-mono tabular-nums text-[#0F172A] dark:text-[#F8FAFC] tracking-tight">-</div>
                    <div id="val-depreciation-note" class="text-[11px] font-mono text-[#64748B] dark:text-zinc-500 mt-1.5">신품 대비 감가액 -</div>
                </div>

                <div class="p-4 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] flex flex-col justify-between">
                    <div>
                        <div class="text-xs text-[#64748B] dark:text-zinc-400 mb-1">현재 적용된 사양 보정 프로필</div>
                        <div id="val-profile-summary" class="text-sm sm:text-base font-semibold font-mono text-[#0F172A] dark:text-zinc-100 mt-1">-</div>
                    </div>
                    <p class="text-[11px] text-[#64748B] dark:text-zinc-500 mt-2">
                        하단 또는 우측 보정 컨트롤에서 실제 용량을 선택하면 즉시 재계산됩니다.
                    </p>
                </div>
            </div>

            <!-- 중단 부품·요소별 가치 구성 내역 -->
            <div class="py-5 border-b border-[#E2E8F0] dark:border-[#27272A]">
                <div class="flex items-center justify-between text-xs mb-2.5">
                    <span class="font-semibold text-[#0F172A] dark:text-zinc-200">부품 · 요소별 가치 구성 비중</span>
                    <span class="font-mono text-[#64748B] dark:text-zinc-500">CPU · GPU · DISPLAY · MEMORY</span>
                </div>
                <div class="w-full h-2.5 rounded-full bg-slate-100 dark:bg-zinc-800 overflow-hidden flex gap-0.5 mb-4">
                    <div id="stack-cpu" class="bg-[#2563EB] h-full transition-all duration-300" style="width: 25%"></div>
                    <div id="stack-gpu" class="bg-indigo-500 h-full transition-all duration-300" style="width: 25%"></div>
                    <div id="stack-display" class="bg-[#059669] h-full transition-all duration-300" style="width: 25%"></div>
                    <div id="stack-mem" class="bg-amber-500 h-full transition-all duration-300" style="width: 25%"></div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
                    <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="flex items-center justify-between text-xs mb-1">
                            <span class="flex items-center gap-1.5 font-medium text-[#0F172A] dark:text-zinc-200">
                                <span class="w-2 h-2 rounded-full bg-[#2563EB]"></span>프로세서 (CPU)
                            </span>
                            <span id="pct-cpu" class="font-mono text-[#64748B] dark:text-zinc-400">25%</span>
                        </div>
                        <div id="amt-cpu" class="text-base font-semibold font-mono tabular-nums text-[#0F172A] dark:text-zinc-100">-</div>
                        <div id="desc-cpu" class="text-[11px] text-[#64748B] dark:text-zinc-500 truncate mt-0.5">-</div>
                    </div>

                    <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="flex items-center justify-between text-xs mb-1">
                            <span class="flex items-center gap-1.5 font-medium text-[#0F172A] dark:text-zinc-200">
                                <span class="w-2 h-2 rounded-full bg-indigo-500"></span>그래픽 (GPU)
                            </span>
                            <span id="pct-gpu" class="font-mono text-[#64748B] dark:text-zinc-400">25%</span>
                        </div>
                        <div id="amt-gpu" class="text-base font-semibold font-mono tabular-nums text-[#0F172A] dark:text-zinc-100">-</div>
                        <div id="desc-gpu" class="text-[11px] text-[#64748B] dark:text-zinc-500 truncate mt-0.5">-</div>
                    </div>

                    <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="flex items-center justify-between text-xs mb-1">
                            <span class="flex items-center gap-1.5 font-medium text-[#0F172A] dark:text-zinc-200">
                                <span class="w-2 h-2 rounded-full bg-[#059669]"></span>디스플레이 · 패널
                            </span>
                            <span id="pct-display" class="font-mono text-[#64748B] dark:text-zinc-400">25%</span>
                        </div>
                        <div id="amt-display" class="text-base font-semibold font-mono tabular-nums text-[#0F172A] dark:text-zinc-100">-</div>
                        <div id="desc-display" class="text-[11px] text-[#64748B] dark:text-zinc-500 truncate mt-0.5">-</div>
                    </div>

                    <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="flex items-center justify-between text-xs mb-1">
                            <span class="flex items-center gap-1.5 font-medium text-[#0F172A] dark:text-zinc-200">
                                <span class="w-2 h-2 rounded-full bg-amber-500"></span>메모리 · 저장공간
                            </span>
                            <span id="pct-mem" class="font-mono text-[#64748B] dark:text-zinc-400">25%</span>
                        </div>
                        <div id="amt-mem" class="text-base font-semibold font-mono tabular-nums text-[#0F172A] dark:text-zinc-100">-</div>
                        <div id="desc-mem" class="text-[11px] text-[#64748B] dark:text-zinc-500 truncate mt-0.5">-</div>
                    </div>
                </div>
            </div>

            <!-- 하단 실시간 정밀 보정 컨트롤 -->
            <div class="pt-5 grid grid-cols-1 lg:grid-cols-3 gap-4">
                <div>
                    <div class="text-xs font-medium text-[#64748B] dark:text-zinc-400 mb-2">실제 RAM 용량 보정</div>
                    <div id="ctrl-ram" class="flex flex-wrap gap-1.5">
                        <button type="button" onclick="setCalibration('ram', 'auto')" data-val="auto" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer">자동 감지</button>
                        <button type="button" onclick="setCalibration('ram', '4')" data-val="4" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">4GB</button>
                        <button type="button" onclick="setCalibration('ram', '8')" data-val="8" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">8GB</button>
                        <button type="button" onclick="setCalibration('ram', '16')" data-val="16" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">16GB</button>
                        <button type="button" onclick="setCalibration('ram', '24')" data-val="24" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">24GB</button>
                        <button type="button" onclick="setCalibration('ram', '32')" data-val="32" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">32GB</button>
                        <button type="button" onclick="setCalibration('ram', '64')" data-val="64" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">64GB+</button>
                    </div>
                </div>

                <div>
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-medium text-[#64748B] dark:text-zinc-400">저장공간 유형 · 용량</span>
                        <div id="ctrl-storage-type" class="inline-flex rounded-lg p-0.5 bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                            <button type="button" onclick="setCalibration('storageType', 'ssd')" data-val="ssd" class="cal-pill px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer">SSD/eMMC</button>
                            <button type="button" onclick="setCalibration('storageType', 'hdd')" data-val="hdd" class="cal-pill px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">HDD</button>
                        </div>
                    </div>
                    <div id="ctrl-ssd" class="flex flex-wrap gap-1.5">
                        <button type="button" onclick="setCalibration('ssd', '32')" data-val="32" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">32GB</button>
                        <button type="button" onclick="setCalibration('ssd', '64')" data-val="64" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">64GB</button>
                        <button type="button" onclick="setCalibration('ssd', '128')" data-val="128" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">128GB</button>
                        <button type="button" onclick="setCalibration('ssd', '256')" data-val="256" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">256GB</button>
                        <button type="button" onclick="setCalibration('ssd', '512')" data-val="512" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer">512GB</button>
                        <button type="button" onclick="setCalibration('ssd', '1024')" data-val="1024" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">1TB</button>
                        <button type="button" onclick="setCalibration('ssd', '2048')" data-val="2048" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-mono font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">2TB+</button>
                    </div>
                </div>

                <div>
                    <div class="text-xs font-medium text-[#64748B] dark:text-zinc-400 mb-2">기기 외관 · 배터리 상태</div>
                    <div id="ctrl-condition" class="flex flex-wrap gap-1.5">
                        <button type="button" onclick="setCalibration('condition', 'S')" data-val="S" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer">S급 (미세 사용감)</button>
                        <button type="button" onclick="setCalibration('condition', 'A')" data-val="A" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">A급 (양호)</button>
                        <button type="button" onclick="setCalibration('condition', 'B')" data-val="B" class="cal-pill px-2.5 py-1 rounded-lg text-xs font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer">B급 (사용감 있음)</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. 벤토 그리드 상세 사양 카드 -->
        <div id="bento-grid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4 sm:gap-5">

            <!-- 카드 A: 시스템 및 소프트웨어 [environment] -->
            <article data-category="environment" class="bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="terminal" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                            <h3 class="text-sm font-semibold text-slate-900 dark:text-zinc-100">시스템 및 소프트웨어</h3>
                        </div>
                        <span class="text-[11px] font-mono text-slate-400 dark:text-zinc-500">SYSTEM</span>
                    </div>

                    <dl class="space-y-3 text-xs sm:text-sm">
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">운영체제 (OS)</dt>
                            <dd id="spec-os" class="font-medium text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">CPU 아키텍처</dt>
                            <dd id="spec-arch" class="font-mono text-xs text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">기기 모델 / 폼팩터</dt>
                            <dd id="spec-model" class="font-medium text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">브라우저 버전</dt>
                            <dd id="spec-browser" class="font-mono text-xs text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">언어 · 로케일</dt>
                            <dd id="spec-lang" class="font-mono text-xs text-slate-700 dark:text-zinc-300">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1">
                            <dt class="text-slate-500 dark:text-zinc-400">표준 시간대</dt>
                            <dd id="spec-tz" class="font-mono text-xs text-slate-700 dark:text-zinc-300 text-right">-</dd>
                        </div>
                    </dl>
                </div>

                <div class="mt-4 pt-3 border-t border-[#E2E8F0] dark:border-[#27272A]">
                    <details class="group">
                        <summary class="flex items-center justify-between text-xs text-slate-500 dark:text-zinc-400 hover:text-slate-900 dark:hover:text-zinc-200 cursor-pointer list-none">
                            <span>User-Agent 원본 문자열</span>
                            <i data-lucide="chevron-down" class="w-3.5 h-3.5 transition-transform group-open:rotate-180"></i>
                        </summary>
                        <p id="spec-ua" class="mt-2 p-2.5 rounded-lg bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] font-mono text-[11px] text-slate-600 dark:text-zinc-400 break-all leading-relaxed">-</p>
                    </details>
                </div>
            </article>

            <!-- 카드 B: 프로세서 · 연산 성능 테스트 [compute] -->
            <article data-category="compute" class="bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="cpu" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                            <h3 class="text-sm font-semibold text-slate-900 dark:text-zinc-100">프로세서 및 연산 성능</h3>
                        </div>
                        <span class="text-[11px] font-mono text-slate-400 dark:text-zinc-500">CPU</span>
                    </div>

                    <!-- 논리 코어 수 요약 박스 -->
                    <div class="p-4 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] mb-4">
                        <div class="flex items-baseline justify-between">
                            <span class="text-xs text-slate-500 dark:text-zinc-400">논리 프로세서 코어</span>
                            <span id="spec-cores" class="text-xl font-semibold font-mono text-slate-900 dark:text-zinc-100">- 코어</span>
                        </div>
                        <div class="w-full bg-slate-200 dark:bg-zinc-800 h-1.5 rounded-full mt-2.5 overflow-hidden">
                            <div id="bar-cores" class="bg-slate-900 dark:bg-zinc-100 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                        </div>
                        <div class="flex justify-between text-[10px] font-mono text-slate-400 dark:text-zinc-500 mt-1.5">
                            <span>멀티스레딩 스레드 수</span>
                            <span id="spec-core-tier">-</span>
                        </div>
                    </div>

                    <!-- 1초 빠른 연산 테스트 영역 -->
                    <div class="p-4 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                        <div class="flex items-center justify-between mb-2">
                            <span class="text-xs font-medium text-[#0F172A] dark:text-zinc-300">메인 스레드 연산 스냅샷</span>
                            <span id="bench-grade" class="hidden px-2 py-0.5 text-[10px] font-semibold rounded bg-[#059669]/10 text-[#059669] dark:text-emerald-400 border border-[#059669]/20">-</span>
                        </div>
                        <div class="flex items-baseline justify-between mb-3">
                            <div>
                                <span id="bench-score" class="text-lg font-semibold font-mono tabular-nums text-[#0F172A] dark:text-[#F8FAFC]">보정 중...</span>
                                <span id="bench-unit" class="text-xs text-[#64748B] dark:text-zinc-500 ml-1"></span>
                            </div>
                            <button id="btn-bench" onclick="runQuickBenchmark()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-medium bg-white dark:bg-[#121215] text-[#0F172A] dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A] hover:bg-slate-100 dark:hover:bg-zinc-800 active:scale-[0.98] transition cursor-pointer">
                                <i data-lucide="play" class="w-3 h-3"></i>
                                <span>1초 정밀 연산 테스트</span>
                            </button>
                        </div>
                        <div class="w-full bg-slate-200 dark:bg-zinc-800 h-1 rounded-full overflow-hidden">
                            <div id="bench-progress" class="bg-[#2563EB] h-1 rounded-full transition-all duration-75" style="width: 0%"></div>
                        </div>
                    </div>
                </div>

                <p class="mt-4 text-[11px] text-[#64748B] dark:text-zinc-500 leading-relaxed">
                    초기 로드 시 백그라운드 캘리브레이션으로 기본 점수를 산출하며, 정밀 테스트 실행 시 1초간 부동소수점·삼각함수 연산 처리량을 측정합니다.
                </p>
            </article>

            <!-- 카드 C: 그래픽(GPU) 및 WebGPU [compute] -->
            <article data-category="compute" class="bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="gpu" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                            <h3 class="text-sm font-semibold text-slate-900 dark:text-zinc-100">그래픽 프로세서 (GPU)</h3>
                        </div>
                        <span class="text-[11px] font-mono text-slate-400 dark:text-zinc-500">GRAPHICS</span>
                    </div>

                    <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A] mb-4">
                        <div class="text-[11px] text-slate-500 dark:text-zinc-400 mb-1">WebGL 렌더러 모델</div>
                        <div id="spec-gpu-renderer" class="font-mono text-xs font-medium text-slate-900 dark:text-zinc-100 break-words leading-relaxed">분석 중...</div>
                    </div>

                    <dl class="space-y-3 text-xs sm:text-sm">
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">제조사 (Vendor)</dt>
                            <dd id="spec-gpu-vendor" class="font-mono text-xs text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">WebGL 표준</dt>
                            <dd id="spec-webgl" class="font-mono text-xs text-slate-800 dark:text-zinc-200">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">차세대 WebGPU 지원</dt>
                            <dd id="spec-webgpu" class="font-mono text-xs">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1">
                            <dt class="text-slate-500 dark:text-zinc-400">하드웨어 가속 · 텍스처</dt>
                            <dd id="spec-gpu-accel" class="font-mono text-xs text-slate-700 dark:text-zinc-300">-</dd>
                        </div>
                    </dl>
                </div>

                <p class="mt-4 text-[11px] text-slate-400 dark:text-zinc-500 leading-relaxed">
                    WebGL 디버그 렌더러 정보 및 브라우저의 차세대 <code class="font-mono">navigator.gpu</code> 어댑터 활성 여부를 점검합니다.
                </p>
            </article>

            <!-- 카드 D: 디스플레이 및 색영역 진단 [display] -->
            <article data-category="display" class="bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="monitor" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                            <h3 class="text-sm font-semibold text-slate-900 dark:text-zinc-100">디스플레이 및 색영역</h3>
                        </div>
                        <span class="px-2 py-0.5 text-[10px] font-mono rounded bg-slate-100 dark:bg-zinc-800 text-slate-600 dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A]">LIVE</span>
                    </div>

                    <!-- 해상도 & 뷰포트 요약 -->
                    <div class="grid grid-cols-2 gap-3 mb-4">
                        <div class="p-3 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                            <div class="text-[11px] text-slate-500 dark:text-zinc-400">화면 해상도</div>
                            <div id="spec-screen-res" class="text-sm font-semibold font-mono text-slate-900 dark:text-zinc-100 mt-0.5">- × -</div>
                            <div id="spec-phys-res" class="text-[10px] font-mono text-slate-400 dark:text-zinc-500 mt-0.5">물리 - × -</div>
                        </div>
                        <div class="p-3 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                            <div class="text-[11px] text-slate-500 dark:text-zinc-400">실시간 뷰포트</div>
                            <div id="spec-viewport-res" class="text-sm font-semibold font-mono text-slate-900 dark:text-zinc-100 mt-0.5">- × -</div>
                            <div id="spec-aspect" class="text-[10px] font-mono text-slate-400 dark:text-zinc-500 mt-0.5">비율 -</div>
                        </div>
                    </div>

                    <dl class="space-y-3 text-xs sm:text-sm">
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">픽셀 배율 (DPR)</dt>
                            <dd id="spec-dpr" class="font-mono text-xs text-slate-800 dark:text-zinc-200">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">가용 작업 영역 · 색 심도</dt>
                            <dd id="spec-avail-depth" class="font-mono text-xs text-slate-700 dark:text-zinc-300">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1">
                            <dt class="text-slate-500 dark:text-zinc-400">광색역 · 다이내믹 레인지</dt>
                            <dd id="spec-color-badges" class="flex items-center gap-1.5">
                                <!-- 배지 동적 삽입 -->
                            </dd>
                        </div>
                    </dl>
                </div>

                <p class="mt-4 text-[11px] text-slate-400 dark:text-zinc-500 leading-relaxed">
                    브라우저 창 크기 조절 시 뷰포트가 즉시 갱신되며, Display P3 광색역 및 HDR 출력 지원 여부를 판별합니다.
                </p>
            </article>

            <!-- 카드 E: 메모리 및 브라우저 할당 저장공간 [storage] -->
            <article data-category="storage" class="bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="hard-drive" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                            <h3 class="text-sm font-semibold text-slate-900 dark:text-zinc-100">메모리 및 할당 저장공간</h3>
                        </div>
                        <span class="text-[11px] font-mono text-slate-400 dark:text-zinc-500">MEMORY</span>
                    </div>

                    <div class="space-y-4">
                        <!-- 1. 기기 RAM -->
                        <div class="flex items-center justify-between pb-2.5 border-b border-slate-100 dark:border-zinc-800/70 text-xs sm:text-sm">
                            <span class="text-slate-500 dark:text-zinc-400">시스템 RAM (브라우저 표기)</span>
                            <span id="spec-ram" class="font-mono font-semibold text-slate-900 dark:text-zinc-100">-</span>
                        </div>

                        <!-- 2. JS 힙 메모리 사용량 (Chromium 계열) -->
                        <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                            <div class="flex items-center justify-between text-xs mb-1.5">
                                <span class="text-slate-600 dark:text-zinc-300 font-medium">JS 힙 메모리 (현재 탭)</span>
                                <span id="spec-heap-text" class="font-mono text-[11px] text-slate-500 dark:text-zinc-400">측정 중...</span>
                            </div>
                            <div class="w-full bg-slate-200 dark:bg-zinc-800 h-1.5 rounded-full overflow-hidden">
                                <div id="bar-heap" class="bg-slate-700 dark:bg-zinc-300 h-1.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                            </div>
                        </div>

                        <!-- 3. 브라우저 할당 저장공간 (Storage Quota) -->
                        <div class="p-3.5 rounded-xl bg-[#F8FAFC] dark:bg-[#09090B] border border-[#E2E8F0] dark:border-[#27272A]">
                            <div class="flex items-center justify-between text-xs mb-1.5">
                                <span class="text-slate-600 dark:text-zinc-300 font-medium">브라우저 할당 스토리지</span>
                                <span id="spec-storage-text" class="font-mono text-[11px] text-slate-500 dark:text-zinc-400">조회 중...</span>
                            </div>
                            <div class="w-full bg-slate-200 dark:bg-zinc-800 h-1.5 rounded-full overflow-hidden">
                                <div id="bar-storage" class="bg-emerald-500 h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                            <div class="flex justify-between text-[10px] font-mono text-slate-400 dark:text-zinc-500 mt-1.5">
                                <span id="spec-storage-percent">사용률 0%</span>
                                <span>StorageManager API</span>
                            </div>
                        </div>
                    </div>
                </div>

                <p class="mt-4 text-[11px] text-slate-400 dark:text-zinc-500 leading-relaxed">
                    보안 정책상 기기 RAM은 최대 8GB까지만 노출되며, 스토리지는 현재 출처에 할당된 가용 쿼터를 표시합니다.
                </p>
            </article>

            <!-- 카드 F: 네트워크 · 배터리 · 연결 장치 [environment / display] -->
            <article data-category="environment display" class="bento-card rounded-2xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] hover:border-slate-300 dark:hover:border-zinc-700 p-6 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between mb-5">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="wifi" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                            <h3 class="text-sm font-semibold text-slate-900 dark:text-zinc-100">네트워크 · 전원 · 연결 장치</h3>
                        </div>
                        <span id="net-pill" class="inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[11px] font-medium bg-emerald-500/10 text-emerald-700 dark:text-emerald-400">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                            온라인
                        </span>
                    </div>

                    <dl class="space-y-3 text-xs sm:text-sm">
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">연결 유형 · 등급</dt>
                            <dd id="spec-net-type" class="font-mono text-xs text-slate-800 dark:text-zinc-200">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">예상 속도 · 지연시간</dt>
                            <dd id="spec-net-speed" class="font-mono text-xs text-slate-800 dark:text-zinc-200">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">배터리 · 전원 상태</dt>
                            <dd id="spec-battery" class="font-mono text-xs text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div id="battery-bar-wrap" class="hidden pb-1">
                            <div class="w-full bg-slate-200 dark:bg-zinc-800 h-1.5 rounded-full overflow-hidden">
                                <div id="bar-battery" class="bg-[#059669] h-1.5 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                        </div>
                        <div class="flex items-center justify-between py-1 border-b border-slate-100 dark:border-zinc-800/70">
                            <dt class="text-slate-500 dark:text-zinc-400">포인터 정밀도 · 터치</dt>
                            <dd id="spec-input" class="font-mono text-xs text-slate-800 dark:text-zinc-200 text-right">-</dd>
                        </div>
                        <div class="flex items-center justify-between py-1">
                            <dt class="text-slate-500 dark:text-zinc-400">미디어 입출력 장치</dt>
                            <dd id="spec-media-devices" class="font-mono text-xs text-slate-800 dark:text-zinc-200 text-right">스캔 중...</dd>
                        </div>
                    </dl>
                </div>

                <div class="mt-4 pt-3 border-t border-[#E2E8F0] dark:border-[#27272A] flex items-center justify-between text-[11px] text-slate-400 dark:text-zinc-500">
                    <span>권한 요청 없이 장치 수만 조회</span>
                    <button onclick="scanMediaDevices(true)" class="font-medium text-slate-600 dark:text-zinc-300 hover:underline cursor-pointer">
                        장치 다시 스캔
                    </button>
                </div>
            </article>

        </div>

        <!-- 하단 보안 및 개인정보 안내 푸터 -->
        <footer class="pt-2 pb-6">
            <div class="rounded-xl bg-white dark:bg-[#121215] border border-[#E2E8F0] dark:border-[#27272A] px-5 py-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3 text-xs text-slate-500 dark:text-zinc-400">
                <div class="flex items-start sm:items-center gap-2.5">
                    <i data-lucide="shield-check" class="w-4 h-4 text-slate-400 dark:text-zinc-500 shrink-0 mt-0.5 sm:mt-0"></i>
                    <p class="leading-relaxed">
                        모든 분석은 사용자 기기 내부에서만 실행되며 외부 서버로 전송되지 않습니다. 웹 브라우저 보안 정책(Fingerprinting 방어)에 따라 <span class="text-slate-700 dark:text-zinc-300 font-medium">정확한 물리 CPU 모델명, 8GB를 초과하는 실제 RAM 용량, 물리 디스크 전체 용량</span>은 노출이 제한됩니다.
                    </p>
                </div>
                <span class="font-mono text-[11px] text-slate-400 dark:text-zinc-500 shrink-0">Local Diagnostic</span>
            </div>
        </footer>
    </main>

    <!-- 미니멀 토스트 알림 -->
    <div id="toast" class="fixed bottom-20 lg:bottom-5 right-4 sm:right-5 z-50 transform translate-y-16 opacity-0 transition-all duration-200 pointer-events-none">
        <div class="flex items-center gap-2 px-4 py-2.5 rounded-xl bg-slate-900 dark:bg-zinc-100 text-white dark:text-zinc-900 shadow-lg text-xs sm:text-sm font-medium">
            <i id="toast-icon" data-lucide="check" class="w-4 h-4 text-emerald-400 dark:text-emerald-600"></i>
            <span id="toast-msg">복사되었습니다.</span>
        </div>
    </div>

    <!-- 휴대폰 전용 하단 네비게이션 독 (Bottom Mobile Dock) -->
    <nav aria-label="휴대폰 전용 하단 빠른 메뉴" class="lg:hidden fixed bottom-0 inset-x-0 z-30 bg-white/92 dark:bg-[#121215]/92 backdrop-blur-md border-t border-[#E2E8F0] dark:border-[#27272A] px-3 pt-2 mobile-safe-bottom">
        <div class="max-w-md mx-auto grid grid-cols-4 gap-1.5">
            <button type="button" onclick="openMobileDrawer('left')" class="flex flex-col items-center justify-center gap-0.5 py-1.5 rounded-xl text-[#0F172A] dark:text-zinc-200 hover:bg-slate-100 dark:hover:bg-zinc-800 active:scale-95 transition cursor-pointer">
                <i data-lucide="panel-left" class="w-4 h-4 text-[#2563EB] dark:text-blue-400"></i>
                <span class="text-[10px] font-medium">좌측 사양</span>
            </button>
            <button type="button" onclick="focus3DStage()" class="flex flex-col items-center justify-center gap-0.5 py-1.5 rounded-xl bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] active:scale-95 transition cursor-pointer">
                <i data-lucide="box" class="w-4 h-4"></i>
                <span class="text-[10px] font-semibold">3D 기기</span>
            </button>
            <button type="button" onclick="openMobileDrawer('right')" class="flex flex-col items-center justify-center gap-0.5 py-1.5 rounded-xl text-[#0F172A] dark:text-zinc-200 hover:bg-slate-100 dark:hover:bg-zinc-800 active:scale-95 transition cursor-pointer">
                <i data-lucide="panel-right" class="w-4 h-4 text-[#059669] dark:text-emerald-400"></i>
                <span class="text-[10px] font-medium">우측 가치</span>
            </button>
            <button type="button" onclick="scrollToDetails()" class="flex flex-col items-center justify-center gap-0.5 py-1.5 rounded-xl text-[#0F172A] dark:text-zinc-200 hover:bg-slate-100 dark:hover:bg-zinc-800 active:scale-95 transition cursor-pointer">
                <i data-lucide="list-tree" class="w-4 h-4 text-slate-500 dark:text-zinc-400"></i>
                <span class="text-[10px] font-medium">상세 표</span>
            </button>
        </div>
    </nav>

    <script>
        // 전역 진단 데이터 객체
        const deviceReport = {
            generatedAt: null,
            valuation: {},
            system: {},
            compute: {},
            graphics: {},
            display: {},
            memoryAndStorage: {},
            networkAndEnvironment: {}
        };

        // 가치 산출 및 보정 상태 관리
        const valuationState = {
            ram: 'auto',          // 'auto' | '4' | '8' | '16' | '24' | '32' | '64'
            storageType: 'ssd',   // 'ssd' (SSD/eMMC) | 'hdd' (HDD)
            ssd: '512',           // '32' | '64' | '128' | '256' | '512' | '1024' | '2048'
            condition: 'S',       // 'S' | 'A' | 'B'
            userTouchedStorage: false,
            benchScore: 0,
            benchGrade: '',
            detectedRam: null,
            animatedUsed: 0,
            animatedNew: 0
        };

        // 테마 초기화 및 전환
        function initTheme() {
            const saved = localStorage.getItem('device-spec-theme');
            const prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
            const isDark = saved ? saved === 'dark' : prefersDark;
            document.documentElement.classList.toggle('dark', isDark);
            updateThemeIcon(isDark);
        }

        function updateThemeIcon(isDark) {
            const icon = document.getElementById('theme-icon');
            if (!icon) return;
            icon.setAttribute('data-lucide', isDark ? 'sun' : 'moon');
            if (window.lucide) lucide.createIcons();
        }

        function toggleTheme() {
            const isDark = document.documentElement.classList.toggle('dark');
            localStorage.setItem('device-spec-theme', isDark ? 'dark' : 'light');
            updateThemeIcon(isDark);
            update3DTheme(isDark);
        }

        // 휴대폰 전용 좌/우 사이드 드로어 제어
        function openMobileDrawer(side) {
            const leftMenu = document.getElementById('left-side-menu');
            const rightMenu = document.getElementById('right-side-menu');
            const backdrop = document.getElementById('mobile-drawer-backdrop');
            if (!leftMenu || !rightMenu || !backdrop) return;

            if (side === 'left') {
                rightMenu.classList.add('translate-x-full');
                leftMenu.classList.remove('-translate-x-full');
            } else {
                leftMenu.classList.add('-translate-x-full');
                rightMenu.classList.remove('translate-x-full');
            }

            backdrop.classList.remove('opacity-0', 'pointer-events-none');
            backdrop.classList.add('opacity-100');
        }

        function closeMobileDrawers() {
            const leftMenu = document.getElementById('left-side-menu');
            const rightMenu = document.getElementById('right-side-menu');
            const backdrop = document.getElementById('mobile-drawer-backdrop');
            if (leftMenu) leftMenu.classList.add('-translate-x-full');
            if (rightMenu) rightMenu.classList.add('translate-x-full');
            if (backdrop) {
                backdrop.classList.add('opacity-0', 'pointer-events-none');
                backdrop.classList.remove('opacity-100');
            }
        }

        function focus3DStage() {
            closeMobileDrawers();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function scrollToDetails() {
            closeMobileDrawers();
            const target = document.getElementById('valuation-section') || document.getElementById('bento-grid');
            if (target) {
                target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        function navigateSection(category, elementId) {
            filterCategory(category);
            closeMobileDrawers();
            const el = document.getElementById(elementId);
            if (el) {
                setTimeout(() => {
                    el.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }, 80);
            }
        }

        // 토스트 알림 표시
        let toastTimer = null;
        function showToast(message, isWarning = false) {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-msg');
            const iconEl = document.getElementById('toast-icon');
            if (!toast || !msgEl) return;

            msgEl.textContent = message;
            if (iconEl) {
                iconEl.setAttribute('data-lucide', isWarning ? 'alert-circle' : 'check');
                iconEl.className = isWarning
                    ? 'w-4 h-4 text-amber-400 dark:text-amber-600'
                    : 'w-4 h-4 text-emerald-400 dark:text-emerald-600';
                if (window.lucide) lucide.createIcons();
            }

            toast.classList.remove('translate-y-16', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');

            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-16', 'opacity-0');
            }, 2600);
        }

        // 카테고리 필터 탭 전환
        function filterCategory(category) {
            const buttons = document.querySelectorAll('.tab-btn');
            buttons.forEach(btn => {
                const isActive = btn.dataset.tab === category;
                btn.className = isActive
                    ? 'tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer'
                    : 'tab-btn flex items-center justify-between px-3 py-2 rounded-xl text-xs font-medium text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-900 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer';
            });

            const valuationSection = document.getElementById('valuation-section');
            if (valuationSection) {
                const showValuation = category === 'all' || category === 'valuation';
                valuationSection.classList.toggle('hidden', !showValuation);
            }

            const bentoGrid = document.getElementById('bento-grid');
            const cards = document.querySelectorAll('#bento-grid article');
            if (category === 'valuation') {
                bentoGrid.classList.add('hidden');
            } else {
                bentoGrid.classList.remove('hidden');
                cards.forEach(card => {
                    const cats = (card.dataset.category || '').split(' ');
                    const visible = category === 'all' || cats.includes(category);
                    card.classList.toggle('hidden', !visible);
                });
            }
        }

        // ==========================================
        // Three.js 중앙 기기 3D 모델링 엔진
        // ==========================================
        const scene3DState = {
            scene: null,
            camera: null,
            renderer: null,
            deviceGroup: null,
            ringMesh: null,
            screenTexture: null,
            screenCanvas: null,
            currentPreset: 'auto',
            autoRotate: true,
            isDragging: false,
            prevPointer: { x: 0, y: 0 },
            targetRot: { x: 0.16, y: -0.45 },
            currentRot: { x: 0.16, y: -0.45 },
            targetZoom: 5.2,
            currentZoom: 5.2,
            pinchStartDist: 0,
            animId: null
        };

        function resolveActive3DType() {
            if (scene3DState.currentPreset !== 'auto') return scene3DState.currentPreset;
            const ff = (deviceReport.system?.formFactor || '').toLowerCase();
            if (ff.includes('스마트폰')) return 'smartphone';
            if (ff.includes('태블릿')) return 'tablet';
            if (ff.includes('노트북') || ff.includes('크롬북')) return 'laptop';
            return 'desktop';
        }

        function set3DModelPreset(preset) {
            scene3DState.currentPreset = preset;
            const container = document.getElementById('ctrl-3d-model');
            if (container) {
                container.querySelectorAll('.model-pill').forEach(pill => {
                    const active = pill.dataset.model === preset;
                    pill.className = active
                        ? 'model-pill px-2 py-1 rounded-lg text-[11px] font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer shrink-0'
                        : 'model-pill px-2 py-1 rounded-lg text-[11px] font-medium text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer shrink-0';
                });
            }
            buildDevice3DModel();
        }

        function toggle3DAutoRotate() {
            scene3DState.autoRotate = !scene3DState.autoRotate;
            const btn = document.getElementById('btn-3d-autorotate');
            if (btn) {
                btn.className = scene3DState.autoRotate
                    ? 'p-1.5 rounded-lg bg-white/90 dark:bg-[#121215]/90 border border-[#E2E8F0] dark:border-[#27272A] text-[#2563EB] dark:text-blue-400 hover:bg-slate-100 dark:hover:bg-zinc-800 transition cursor-pointer'
                    : 'p-1.5 rounded-lg bg-white/90 dark:bg-[#121215]/90 border border-[#E2E8F0] dark:border-[#27272A] text-[#64748B] dark:text-zinc-400 hover:bg-slate-100 dark:hover:bg-zinc-800 transition cursor-pointer';
            }
        }

        function reset3DCamera() {
            scene3DState.targetRot = { x: 0.16, y: -0.45 };
            scene3DState.targetZoom = 5.2;
        }

        // 3D 기기 디스플레이에 입힐 동적 사양 캔버스 텍스처 생성/갱신
        function update3DScreenTexture() {
            if (!window.THREE) return;
            if (!scene3DState.screenCanvas) {
                scene3DState.screenCanvas = document.createElement('canvas');
                scene3DState.screenCanvas.width = 640;
                scene3DState.screenCanvas.height = 420;
                scene3DState.screenTexture = new THREE.CanvasTexture(scene3DState.screenCanvas);
            }

            const canvas = scene3DState.screenCanvas;
            const ctx = canvas.getContext('2d');
            const w = canvas.width;
            const h = canvas.height;
            const isDark = document.documentElement.classList.contains('dark');

            // 배경 그라데이션
            const grad = ctx.createLinearGradient(0, 0, w, h);
            if (isDark) {
                grad.addColorStop(0, '#0F172A');
                grad.addColorStop(0.55, '#1E293B');
                grad.addColorStop(1, '#172554');
            } else {
                grad.addColorStop(0, '#1E293B');
                grad.addColorStop(0.55, '#0F172A');
                grad.addColorStop(1, '#1D4ED8');
            }
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, w, h);

            // 미세 그리드 패턴
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.06)';
            ctx.lineWidth = 1;
            for (let x = 24; x < w; x += 32) {
                ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
            }
            for (let y = 24; y < h; y += 32) {
                ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(w, y); ctx.stroke();
            }

            // 중앙 글로우 원
            const glow = ctx.createRadialGradient(w * 0.5, h * 0.45, 10, w * 0.5, h * 0.45, 210);
            glow.addColorStop(0, 'rgba(59, 130, 246, 0.35)');
            glow.addColorStop(1, 'rgba(59, 130, 246, 0)');
            ctx.fillStyle = glow;
            ctx.fillRect(0, 0, w, h);

            // 상단 상태바
            ctx.fillStyle = 'rgba(255,255,255,0.65)';
            ctx.font = '600 15px monospace';
            ctx.fillText('ABOUT THIS DEVICE · LIVE SPEC', 32, 38);

            // OS 및 핵심 스펙 텍스트
            const osText = deviceReport.system?.os || 'System Diagnostic';
            const cores = deviceReport.compute?.logicalCores || '-';
            const hz = deviceReport.display?.refreshRateHz || 60;
            const res = deviceReport.display?.logicalResolution || '1920x1080';
            const usedVal = deviceReport.valuation?.estimatedUsedValueKRW
                ? `약 ${formatKRW(deviceReport.valuation.estimatedUsedValueKRW)}`
                : '가치 분석 중';

            ctx.fillStyle = '#FFFFFF';
            ctx.font = '700 32px sans-serif';
            ctx.fillText(osText, 32, 92);

            ctx.fillStyle = '#93C5FD';
            ctx.font = '600 18px monospace';
            ctx.fillText(`${cores} CORES  ·  ${hz}Hz  ·  ${res}`, 32, 130);

            // 하단 사양 미니 카드 2개
            ctx.fillStyle = 'rgba(15, 23, 42, 0.65)';
            ctx.fillRect(32, 265, 275, 110);
            ctx.strokeStyle = 'rgba(148, 163, 184, 0.25)';
            ctx.strokeRect(32, 265, 275, 110);

            ctx.fillStyle = '#94A3B8';
            ctx.font = '500 14px sans-serif';
            ctx.fillText('추정 잔존 시세', 48, 298);
            ctx.fillStyle = '#34D399';
            ctx.font = '700 24px monospace';
            ctx.fillText(usedVal, 48, 342);

            ctx.fillStyle = 'rgba(15, 23, 42, 0.65)';
            ctx.fillRect(333, 265, 275, 110);
            ctx.strokeRect(333, 265, 275, 110);

            ctx.fillStyle = '#94A3B8';
            ctx.font = '500 14px sans-serif';
            ctx.fillText('보정 프로필', 349, 298);
            ctx.fillStyle = '#F8FAFC';
            ctx.font = '600 17px monospace';
            const prof = `${valuationState.ram === 'auto' ? 'AUTO' : valuationState.ram + 'GB'} / ${valuationState.ssd}G ${valuationState.storageType.toUpperCase()}`;
            ctx.fillText(prof, 349, 342);

            if (scene3DState.screenTexture) {
                scene3DState.screenTexture.needsUpdate = true;
            }
        }

        function disposeGroupChildren(group) {
            while (group.children.length > 0) {
                const child = group.children[0];
                if (child.geometry) child.geometry.dispose();
                if (child.material) {
                    if (Array.isArray(child.material)) child.material.forEach(m => m.dispose());
                    else child.material.dispose();
                }
                group.remove(child);
            }
        }

        // 선택된 폼팩터에 따라 프로시저럴 3D 기기 모델 조립
        function buildDevice3DModel() {
            if (!window.THREE || !scene3DState.deviceGroup) return;
            const group = scene3DState.deviceGroup;
            disposeGroupChildren(group);
            update3DScreenTexture();

            const type = resolveActive3DType();
            const isDark = document.documentElement.classList.contains('dark');

            const metalMat = new THREE.MeshStandardMaterial({
                color: isDark ? 0x3f3f46 : 0xd4d4d8,
                metalness: 0.78,
                roughness: 0.24
            });
            const darkBodyMat = new THREE.MeshStandardMaterial({
                color: isDark ? 0x18181b : 0x27272a,
                metalness: 0.45,
                roughness: 0.35
            });
            const screenMat = new THREE.MeshStandardMaterial({
                map: scene3DState.screenTexture,
                emissive: 0x1d4ed8,
                emissiveMap: scene3DState.screenTexture,
                emissiveIntensity: 0.38,
                roughness: 0.15,
                metalness: 0.1
            });
            const lensMat = new THREE.MeshStandardMaterial({
                color: 0x09090b,
                metalness: 0.9,
                roughness: 0.1
            });

            if (type === 'smartphone') {
                // 스마트폰 본체 프레임
                const body = new THREE.Mesh(new THREE.BoxGeometry(1.38, 2.82, 0.14), metalMat);
                group.add(body);

                // 전면 베젤 & OLED 디스플레이
                const bezel = new THREE.Mesh(new THREE.BoxGeometry(1.31, 2.74, 0.02), darkBodyMat);
                bezel.position.z = 0.072;
                group.add(bezel);

                const screen = new THREE.Mesh(new THREE.PlaneGeometry(1.23, 2.64), screenMat);
                screen.position.z = 0.084;
                group.add(screen);

                // 상단 다이내믹 아일랜드
                const island = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.07, 0.01), lensMat);
                island.position.set(0, 1.21, 0.086);
                group.add(island);

                // 후면 카메라 아일랜드 & 트리플 렌즈
                const camBump = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.62, 0.04), darkBodyMat);
                camBump.position.set(-0.32, 0.96, -0.085);
                group.add(camBump);

                const lensOffsets = [[-0.43, 1.1], [-0.43, 0.82], [-0.2, 0.96]];
                lensOffsets.forEach(([lx, ly]) => {
                    const ring = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.045, 24), metalMat);
                    ring.rotation.x = Math.PI / 2;
                    ring.position.set(lx, ly, -0.105);
                    group.add(ring);

                    const glass = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.08, 0.05, 24), lensMat);
                    glass.rotation.x = Math.PI / 2;
                    glass.position.set(lx, ly, -0.108);
                    group.add(glass);
                });

                // 측면 버튼
                const sideBtn = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.36, 0.05), metalMat);
                sideBtn.position.set(0.7, 0.35, 0);
                group.add(sideBtn);

            } else if (type === 'tablet') {
                // 태블릿 유니바디 프레임
                const body = new THREE.Mesh(new THREE.BoxGeometry(2.15, 2.85, 0.11), metalMat);
                group.add(body);

                const bezel = new THREE.Mesh(new THREE.BoxGeometry(2.06, 2.76, 0.02), darkBodyMat);
                bezel.position.z = 0.058;
                group.add(bezel);

                const screen = new THREE.Mesh(new THREE.PlaneGeometry(1.94, 2.62), screenMat);
                screen.position.z = 0.07;
                group.add(screen);

                // 상단 스타일러스 펜 디테일
                const pencil = new THREE.Mesh(new THREE.CylinderGeometry(0.042, 0.042, 1.85, 16), new THREE.MeshStandardMaterial({
                    color: 0xf8fafc,
                    roughness: 0.3,
                    metalness: 0.1
                }));
                pencil.position.set(1.13, 0.1, 0);
                group.add(pencil);

                // 후면 카메라
                const cam = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.04, 24), lensMat);
                cam.rotation.x = Math.PI / 2;
                cam.position.set(-0.76, 1.12, -0.065);
                group.add(cam);

            } else if (type === 'laptop') {
                // 노트북 / 크롬북 하판 유니바디 베이스
                const base = new THREE.Mesh(new THREE.BoxGeometry(3.1, 0.1, 2.15), metalMat);
                base.position.set(0, -0.82, 0.35);
                group.add(base);

                // 키보드 웰 & 트랙패드
                const kbWell = new THREE.Mesh(new THREE.BoxGeometry(2.75, 0.02, 1.05), darkBodyMat);
                kbWell.position.set(0, -0.765, 0.05);
                group.add(kbWell);

                const trackpad = new THREE.Mesh(new THREE.BoxGeometry(0.95, 0.015, 0.62), new THREE.MeshStandardMaterial({
                    color: isDark ? 0x27272a : 0xe4e4e7,
                    metalness: 0.5,
                    roughness: 0.3
                }));
                trackpad.position.set(0, -0.765, 0.98);
                group.add(trackpad);

                // 상판 디스플레이 어셈블리 (106도 오픈 각도)
                const lidGroup = new THREE.Group();
                lidGroup.position.set(0, -0.77, -0.68);
                lidGroup.rotation.x = -0.24;

                const lidBack = new THREE.Mesh(new THREE.BoxGeometry(3.1, 2.02, 0.07), metalMat);
                lidBack.position.set(0, 1.01, 0);
                lidGroup.add(lidBack);

                const bezel = new THREE.Mesh(new THREE.BoxGeometry(3.02, 1.94, 0.015), darkBodyMat);
                bezel.position.set(0, 1.01, 0.038);
                lidGroup.add(bezel);

                const screen = new THREE.Mesh(new THREE.PlaneGeometry(2.88, 1.80), screenMat);
                screen.position.set(0, 1.01, 0.048);
                lidGroup.add(screen);

                group.add(lidGroup);

            } else {
                // 데스크톱: 스튜디오 디스플레이 모니터 + 미니 본체 + 무선 키보드
                const monitorGroup = new THREE.Group();
                monitorGroup.position.set(0, 0.35, -0.15);

                const chassis = new THREE.Mesh(new THREE.BoxGeometry(3.35, 1.98, 0.1), metalMat);
                monitorGroup.add(chassis);

                const bezel = new THREE.Mesh(new THREE.BoxGeometry(3.26, 1.89, 0.015), darkBodyMat);
                bezel.position.z = 0.052;
                monitorGroup.add(bezel);

                const screen = new THREE.Mesh(new THREE.PlaneGeometry(3.14, 1.77), screenMat);
                screen.position.z = 0.062;
                monitorGroup.add(screen);

                // L자 스탠드 넥 & 베이스
                const neck = new THREE.Mesh(new THREE.BoxGeometry(0.42, 0.95, 0.06), metalMat);
                neck.position.set(0, -1.15, -0.16);
                neck.rotation.x = 0.12;
                monitorGroup.add(neck);

                const foot = new THREE.Mesh(new THREE.BoxGeometry(1.15, 0.04, 0.72), metalMat);
                foot.position.set(0, -1.60, 0.05);
                monitorGroup.add(foot);

                group.add(monitorGroup);

                // 미니 데스크톱 본체 (우측 하단 배치)
                const miniPc = new THREE.Mesh(new THREE.BoxGeometry(1.05, 0.28, 1.05), metalMat);
                miniPc.position.set(1.15, -1.12, 0.45);
                group.add(miniPc);

                const led = new THREE.Mesh(new THREE.SphereGeometry(0.022, 12, 12), new THREE.MeshBasicMaterial({ color: 0x34d399 }));
                led.position.set(1.52, -1.16, 0.98);
                group.add(led);

                // 슬림 무선 키보드
                const kb = new THREE.Mesh(new THREE.BoxGeometry(1.75, 0.04, 0.62), metalMat);
                kb.position.set(-0.35, -1.24, 0.68);
                group.add(kb);
            }
        }

        function update3DTheme(isDark) {
            if (!scene3DState.scene) return;
            if (scene3DState.ringMesh) {
                scene3DState.ringMesh.material.color.setHex(isDark ? 0x2563eb : 0x3b82f6);
                scene3DState.ringMesh.material.opacity = isDark ? 0.35 : 0.22;
            }
            buildDevice3DModel();
        }

        function init3DDeviceStage() {
            const container = document.getElementById('device-3d-container');
            const canvas = document.getElementById('device-3d-canvas');
            if (!container || !canvas || !window.THREE) return;

            const width = container.clientWidth || 520;
            const height = container.clientHeight || 320;

            const scene = new THREE.Scene();
            scene3DState.scene = scene;

            const camera = new THREE.PerspectiveCamera(38, width / height, 0.1, 100);
            camera.position.set(0, 0.25, scene3DState.currentZoom);
            scene3DState.camera = camera;

            const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
            renderer.setSize(width, height, false);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
            scene3DState.renderer = renderer;

            // 스튜디오 3점 조명 세팅
            const ambientLight = new THREE.AmbientLight(0xffffff, 0.85);
            scene.add(ambientLight);

            const keyLight = new THREE.DirectionalLight(0xffffff, 1.15);
            keyLight.position.set(4, 6, 5);
            scene.add(keyLight);

            const rimLight = new THREE.DirectionalLight(0x60a5fa, 0.65);
            rimLight.position.set(-5, 3, -4);
            scene.add(rimLight);

            // 하단 홀로그램/스튜디오 바닥 링
            const ringGeo = new THREE.RingGeometry(1.55, 1.62, 64);
            const ringMat = new THREE.MeshBasicMaterial({
                color: 0x3b82f6,
                side: THREE.DoubleSide,
                transparent: true,
                opacity: 0.25
            });
            const ringMesh = new THREE.Mesh(ringGeo, ringMat);
            ringMesh.rotation.x = -Math.PI / 2;
            ringMesh.position.y = -1.55;
            scene.add(ringMesh);
            scene3DState.ringMesh = ringMesh;

            // 3D 기기 컨테이너 그룹
            const deviceGroup = new THREE.Group();
            scene.add(deviceGroup);
            scene3DState.deviceGroup = deviceGroup;

            buildDevice3DModel();

            // 마우스 드래그 회전 이벤트
            canvas.addEventListener('mousedown', (e) => {
                scene3DState.isDragging = true;
                scene3DState.prevPointer = { x: e.clientX, y: e.clientY };
            });

            window.addEventListener('mousemove', (e) => {
                if (!scene3DState.isDragging) return;
                const dx = e.clientX - scene3DState.prevPointer.x;
                const dy = e.clientY - scene3DState.prevPointer.y;
                scene3DState.prevPointer = { x: e.clientX, y: e.clientY };

                scene3DState.targetRot.y += dx * 0.009;
                scene3DState.targetRot.x = Math.max(-0.85, Math.min(0.85, scene3DState.targetRot.x + dy * 0.007));
            });

            window.addEventListener('mouseup', () => {
                scene3DState.isDragging = false;
            });

            // 마우스 휠 줌
            canvas.addEventListener('wheel', (e) => {
                e.preventDefault();
                scene3DState.targetZoom = Math.max(3.4, Math.min(7.8, scene3DState.targetZoom + e.deltaY * 0.003));
            }, { passive: false });

            // 모바일 터치 회전 및 핀치 줌 지원
            canvas.addEventListener('touchstart', (e) => {
                if (e.touches.length === 1) {
                    scene3DState.isDragging = true;
                    scene3DState.prevPointer = { x: e.touches[0].clientX, y: e.touches[0].clientY };
                } else if (e.touches.length === 2) {
                    scene3DState.isDragging = false;
                    const dx = e.touches[0].clientX - e.touches[1].clientX;
                    const dy = e.touches[0].clientY - e.touches[1].clientY;
                    scene3DState.pinchStartDist = Math.hypot(dx, dy);
                }
            }, { passive: true });

            canvas.addEventListener('touchmove', (e) => {
                if (e.touches.length === 1 && scene3DState.isDragging) {
                    const dx = e.touches[0].clientX - scene3DState.prevPointer.x;
                    const dy = e.touches[0].clientY - scene3DState.prevPointer.y;
                    scene3DState.prevPointer = { x: e.touches[0].clientX, y: e.touches[0].clientY };

                    scene3DState.targetRot.y += dx * 0.011;
                    scene3DState.targetRot.x = Math.max(-0.85, Math.min(0.85, scene3DState.targetRot.x + dy * 0.009));
                } else if (e.touches.length === 2 && scene3DState.pinchStartDist > 0) {
                    const dx = e.touches[0].clientX - e.touches[1].clientX;
                    const dy = e.touches[0].clientY - e.touches[1].clientY;
                    const dist = Math.hypot(dx, dy);
                    const delta = (scene3DState.pinchStartDist - dist) * 0.015;
                    scene3DState.pinchStartDist = dist;
                    scene3DState.targetZoom = Math.max(3.4, Math.min(7.8, scene3DState.targetZoom + delta));
                }
            }, { passive: true });

            canvas.addEventListener('touchend', () => {
                scene3DState.isDragging = false;
                scene3DState.pinchStartDist = 0;
            });

            // 컨테이너 리사이즈 대응
            const resizeObserver = new ResizeObserver(() => {
                if (!container || !scene3DState.renderer || !scene3DState.camera) return;
                const w = container.clientWidth;
                const h = container.clientHeight;
                if (w > 0 && h > 0) {
                    scene3DState.camera.aspect = w / h;
                    scene3DState.camera.updateProjectionMatrix();
                    scene3DState.renderer.setSize(w, h, false);
                }
            });
            resizeObserver.observe(container);

            // 애니메이션 루프
            let clock = 0;
            function animate3D() {
                scene3DState.animId = requestAnimationFrame(animate3D);
                clock += 0.025;

                if (scene3DState.autoRotate && !scene3DState.isDragging) {
                    scene3DState.targetRot.y += 0.0055;
                }

                scene3DState.currentRot.x += (scene3DState.targetRot.x - scene3DState.currentRot.x) * 0.1;
                scene3DState.currentRot.y += (scene3DState.targetRot.y - scene3DState.currentRot.y) * 0.1;
                scene3DState.currentZoom += (scene3DState.targetZoom - scene3DState.currentZoom) * 0.1;

                if (scene3DState.deviceGroup) {
                    scene3DState.deviceGroup.rotation.x = scene3DState.currentRot.x;
                    scene3DState.deviceGroup.rotation.y = scene3DState.currentRot.y;
                    scene3DState.deviceGroup.position.y = Math.sin(clock) * 0.055;
                }

                if (scene3DState.camera) {
                    scene3DState.camera.position.z = scene3DState.currentZoom;
                }

                scene3DState.renderer.render(scene3DState.scene, scene3DState.camera);
            }
            animate3D();
        }

        // 기기 폼팩터별 미니멀 SVG 일러스트
        function getDeviceSVG(formFactor) {
            if (formFactor.includes('스마트폰')) {
                return `<svg class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="6" y="2" width="12" height="20" rx="2.5"/><line x1="10" y1="5" x2="14" y2="5"/><circle cx="12" cy="18.5" r="0.6" fill="currentColor"/></svg>`;
            }
            if (formFactor.includes('태블릿')) {
                return `<svg class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="2.5" width="16" height="19" rx="2"/><circle cx="12" cy="18.5" r="0.6" fill="currentColor"/></svg>`;
            }
            if (formFactor.includes('노트북') || formFactor.includes('크롬북')) {
                return `<svg class="w-10 h-10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="12" rx="1.8"/><path d="M1.5 18.5h21"/><path d="M9 16v2.5M15 16v2.5"/></svg>`;
            }
            return `<svg class="w-10 h-10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>`;
        }

        // 원화(KRW) 포맷터
        function formatKRW(amount) {
            const rounded = Math.round(amount || 0);
            return `${rounded.toLocaleString('ko-KR')}원`;
        }

        // 가치 숫자 카운트업 애니메이션
        let valAnimFrame = null;
        function animateValuationNumbers(targetUsed, targetNew, lowEst, highEst, compUsed) {
            if (valAnimFrame) cancelAnimationFrame(valAnimFrame);

            const startUsed = valuationState.animatedUsed || targetUsed;
            const startNew = valuationState.animatedNew || targetNew;
            const duration = 380;
            const startTime = performance.now();

            const usedEl = document.getElementById('val-used-price');
            const newEl = document.getElementById('val-new-price');
            const rangeEl = document.getElementById('val-confidence-range');
            const depEl = document.getElementById('val-depreciation-note');

            function step(now) {
                const t = Math.min(1, (now - startTime) / duration);
                const ease = 1 - Math.pow(1 - t, 3);

                const curUsed = Math.round((startUsed + (targetUsed - startUsed) * ease) / 1000) * 1000;
                const curNew = Math.round((startNew + (targetNew - startNew) * ease) / 1000) * 1000;

                if (usedEl) usedEl.textContent = `약 ${formatKRW(curUsed)}`;
                if (newEl) newEl.textContent = formatKRW(curNew);

                if (t < 1) {
                    valAnimFrame = requestAnimationFrame(step);
                } else {
                    valuationState.animatedUsed = targetUsed;
                    valuationState.animatedNew = targetNew;
                    if (usedEl) usedEl.textContent = `약 ${formatKRW(targetUsed)}`;
                    if (newEl) newEl.textContent = formatKRW(targetNew);
                }
            }

            valAnimFrame = requestAnimationFrame(step);

            const sideUsed = document.getElementById('side-used-price');
            const sideNew = document.getElementById('side-new-price');
            const centerUsed = document.getElementById('center-used-price');
            if (sideUsed) sideUsed.textContent = `약 ${formatKRW(targetUsed)}`;
            if (sideNew) sideNew.textContent = formatKRW(targetNew);
            if (centerUsed) centerUsed.textContent = `약 ${formatKRW(targetUsed)}`;

            if (rangeEl) rangeEl.textContent = `${formatKRW(lowEst)} ~ ${formatKRW(highEst)}`;
            const diff = Math.max(0, targetNew - targetUsed);
            if (depEl) depEl.textContent = `신품 대비 감가액 -${formatKRW(diff)}`;

            const amtCpu = document.getElementById('amt-cpu');
            const amtGpu = document.getElementById('amt-gpu');
            const amtDisp = document.getElementById('amt-display');
            const amtMem = document.getElementById('amt-mem');
            if (amtCpu) amtCpu.textContent = formatKRW(compUsed.cpu);
            if (amtGpu) amtGpu.textContent = formatKRW(compUsed.gpu);
            if (amtDisp) amtDisp.textContent = formatKRW(compUsed.display);
            if (amtMem) amtMem.textContent = formatKRW(compUsed.mem);
        }

        // 보정 컨트롤 필 버튼 활성 상태 동기화
        function syncCalibrationPills() {
            const containerMap = {
                ram: 'ctrl-ram',
                storageType: 'ctrl-storage-type',
                ssd: 'ctrl-ssd',
                condition: 'ctrl-condition'
            };

            Object.entries(containerMap).forEach(([type, containerId]) => {
                const container = document.getElementById(containerId);
                if (!container) return;

                const pills = container.querySelectorAll('.cal-pill');
                pills.forEach(pill => {
                    const isSelected = pill.dataset.val === valuationState[type];
                    if (type === 'storageType') {
                        pill.className = isSelected
                            ? 'cal-pill px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer'
                            : 'cal-pill px-2 py-0.5 rounded-md text-[10px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer';
                        return;
                    }

                    const fontClass = type !== 'condition' ? 'font-mono ' : '';
                    pill.className = isSelected
                        ? `cal-pill px-2.5 py-1 rounded-lg text-xs ${fontClass}font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer`
                        : `cal-pill px-2.5 py-1 rounded-lg text-xs ${fontClass}font-medium bg-white dark:bg-[#121215] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] hover:text-[#0F172A] dark:hover:text-zinc-200 transition cursor-pointer`;
                });
            });

            // 우측 사이드 메뉴의 보정 컨트롤 필도 함께 동기화
            const sideMap = {
                ram: 'side-ctrl-ram',
                storageType: 'side-ctrl-storage-type',
                ssd: 'side-ctrl-ssd',
                condition: 'side-ctrl-condition'
            };
            Object.entries(sideMap).forEach(([type, containerId]) => {
                const container = document.getElementById(containerId);
                if (!container) return;
                container.querySelectorAll('.side-cal-pill').forEach(pill => {
                    const isSelected = pill.dataset.val === valuationState[type];
                    if (type === 'storageType') {
                        pill.className = isSelected
                            ? 'side-cal-pill px-1.5 py-0.5 rounded text-[10px] font-mono font-semibold bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] cursor-pointer'
                            : 'side-cal-pill px-1.5 py-0.5 rounded text-[10px] font-mono font-semibold text-[#64748B] dark:text-zinc-400 cursor-pointer';
                        return;
                    }
                    const colSpan = (pill.dataset.val === '64' && type === 'ram') || pill.dataset.val === '2048' ? 'col-span-2 ' : '';
                    const fontClass = type !== 'condition' ? 'font-mono ' : '';
                    pill.className = isSelected
                        ? `side-cal-pill ${colSpan}px-1.5 py-1 rounded-lg text-[11px] ${fontClass}font-medium bg-[#0F172A] dark:bg-[#F8FAFC] text-white dark:text-[#09090B] transition cursor-pointer`
                        : `side-cal-pill ${colSpan}px-1.5 py-1 rounded-lg text-[11px] ${fontClass}font-medium bg-[#F8FAFC] dark:bg-[#09090B] text-[#64748B] dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A] cursor-pointer`;
                });
            });
        }

        // 실시간 정밀 보정 컨트롤 핸들러
        function setCalibration(type, value) {
            if (type === 'ssd' || type === 'storageType') {
                valuationState.userTouchedStorage = true;
            }
            valuationState[type] = value;
            syncCalibrationPills();
            calculateDeviceValuation();
        }

        // 기기 총합 값어치 (추정 시세 · 신품 출고가 · 부품별 가치) 산출 엔진
        function calculateDeviceValuation() {
            const sys = deviceReport.system || {};
            const comp = deviceReport.compute || {};
            const gfx = deviceReport.graphics || {};
            const disp = deviceReport.display || {};

            const formFactor = sys.formFactor || '데스크톱';
            const isChromeOS = (sys.os || '').includes('ChromeOS') || formFactor.includes('크롬북');
            const arch = (sys.architecture || '').toLowerCase();
            const cores = typeof comp.logicalCores === 'number' ? comp.logicalCores : 4;
            const renderer = (gfx.renderer || '').toLowerCase();
            const benchScore = valuationState.benchScore || 6500;

            // 1. 프로세서 (CPU) · 연산 성능 가치 (신품 기준)
            let newCpu = isChromeOS
                ? (95000 + cores * 20000)
                : (180000 + cores * 28000);
            if (arch.includes('arm64')) {
                if (isChromeOS) {
                    newCpu += 35000;
                } else {
                    newCpu += (formFactor.includes('노트북') || formFactor.includes('데스크톱') || formFactor.includes('태블릿')) ? 230000 : 110000;
                }
            }
            newCpu += Math.min(isChromeOS ? 150000 : 260000, Math.round((benchScore / 1000) * (isChromeOS ? 10500 : 14500)));

            // 2. 그래픽 (GPU) · 가속 엔진 가치 (신품 기준)
            let newGpu = isChromeOS ? 65000 : 120000;
            if (/rtx\s*5090|rtx\s*4090/.test(renderer)) newGpu = 1850000;
            else if (/rtx\s*5080|rtx\s*4080|rx\s*7900/.test(renderer)) newGpu = 1320000;
            else if (/rtx\s*4070|rtx\s*3080|rtx\s*3090|rx\s*7800|m4\s*max|m3\s*max|m2\s*max|m1\s*max/.test(renderer)) newGpu = 920000;
            else if (/rtx\s*4060|rtx\s*3070|rtx\s*3060|rx\s*7700|rx\s*7600|m4\s*pro|m3\s*pro|m2\s*pro|m1\s*pro/.test(renderer)) newGpu = 560000;
            else if (/rtx|gtx|radeon\s*rx|apple\s*m[1-4]|apple\s*gpu/.test(renderer)) newGpu = 360000;
            else if (/iris|arc|radeon|adreno|mali/.test(renderer)) newGpu = isChromeOS ? 95000 : 190000;

            if (gfx.webgpu && gfx.webgpu.includes('활성')) {
                newGpu += isChromeOS ? 25000 : 45000;
            }

            // 3. 디스플레이 · 폼팩터 패널 가치 (신품 기준)
            let newDisplay = 150000;
            if (isChromeOS) newDisplay = 165000;
            else if (formFactor.includes('노트북')) newDisplay = 290000;
            else if (formFactor.includes('스마트폰')) newDisplay = 260000;
            else if (formFactor.includes('태블릿')) newDisplay = 240000;

            const physParts = (disp.physicalResolution || '1920x1080').split('x').map(Number);
            const physW = physParts[0] || 1920;
            const dpr = disp.pixelRatio || 1;
            if (physW >= 3400 || (dpr >= 2 && physW >= 2560)) newDisplay += 190000;
            else if (physW >= 2400) newDisplay += 110000;
            else if (physW >= 1800) newDisplay += isChromeOS ? 35000 : 50000;

            const hz = disp.refreshRateHz || 60;
            if (hz >= 240) newDisplay += 150000;
            else if (hz >= 120) newDisplay += 95000;
            else if (hz >= 90) newDisplay += 40000;

            if (disp.colorGamut === 'Display P3') newDisplay += 65000;
            if (disp.dynamicRange === 'HDR') newDisplay += 75000;

            // 4. 메모리 (RAM) · 저장공간 (SSD/eMMC 또는 HDD) 보정 가치 (신품 기준)
            const effectiveRamGB = valuationState.ram === 'auto'
                ? (valuationState.detectedRam || (isChromeOS ? 4 : 8))
                : parseInt(valuationState.ram, 10);

            const ramValTable = {
                2: 35000,
                4: 55000,
                8: 115000,
                16: 245000,
                24: 385000,
                32: 520000,
                64: 940000
            };
            const ramPrice = ramValTable[effectiveRamGB] || (effectiveRamGB * 15000);

            // SSD/eMMC vs HDD 용량별 가치 테이블 (32GB ~ 2TB+)
            const ssdValTable = {
                '32': 25000,
                '64': 40000,
                '128': 60000,
                '256': 85000,
                '512': 165000,
                '1024': 300000,
                '2048': 560000
            };
            const hddValTable = {
                '32': 10000,
                '64': 15000,
                '128': 22000,
                '256': 32000,
                '512': 48000,
                '1024': 75000,
                '2048': 115000
            };
            const storageTable = valuationState.storageType === 'hdd' ? hddValTable : ssdValTable;
            const storagePrice = storageTable[valuationState.ssd] || 85000;
            const newMem = ramPrice + storagePrice;

            // 신품 추정 출고가 합산 (만원 단위 반올림)
            const rawNewTotal = newCpu + newGpu + newDisplay + newMem;
            const totalNewPrice = Math.round(rawNewTotal / 10000) * 10000;

            // 기기 상태별 잔존율 적용 (HDD 탑재 기기는 중고 감가 소폭 추가 반영)
            const conditionMap = {
                S: { factor: 0.84, label: 'S급', retentionText: '잔존율 84%' },
                A: { factor: 0.68, label: 'A급', retentionText: '잔존율 68%' },
                B: { factor: 0.52, label: 'B급', retentionText: '잔존율 52%' }
            };
            const cond = conditionMap[valuationState.condition] || conditionMap.S;
            const storagePenalty = valuationState.storageType === 'hdd' ? 0.94 : 1.0;

            const estimatedUsedValue = Math.round((totalNewPrice * cond.factor * storagePenalty) / 10000) * 10000;
            const lowEstimate = Math.round((estimatedUsedValue * 0.90) / 10000) * 10000;
            const highEstimate = Math.round((estimatedUsedValue * 1.10) / 10000) * 10000;

            // 부품별 현재 가치 및 비중 계산
            const ratioCpu = newCpu / rawNewTotal;
            const ratioGpu = newGpu / rawNewTotal;
            const ratioDisplay = newDisplay / rawNewTotal;
            const ratioMem = newMem / rawNewTotal;

            const usedCpu = Math.round((estimatedUsedValue * ratioCpu) / 1000) * 1000;
            const usedGpu = Math.round((estimatedUsedValue * ratioGpu) / 1000) * 1000;
            const usedDisplay = Math.round((estimatedUsedValue * ratioDisplay) / 1000) * 1000;
            const usedMem = Math.max(0, estimatedUsedValue - (usedCpu + usedGpu + usedDisplay));

            const pctCpu = Math.round(ratioCpu * 100);
            const pctGpu = Math.round(ratioGpu * 100);
            const pctDisplay = Math.round(ratioDisplay * 100);
            const pctMem = Math.max(1, 100 - (pctCpu + pctGpu + pctDisplay));

            // 종합 사양 등급 배지 판별
            let gradeLabel = 'ESSENTIAL · 실속형';
            let gradeClass = 'px-2.5 py-1 rounded-lg text-xs font-mono font-semibold bg-slate-100 text-[#0F172A] dark:bg-zinc-800 dark:text-zinc-200 border border-[#E2E8F0] dark:border-[#27272A]';
            if (totalNewPrice >= 3100000) {
                gradeLabel = 'FLAGSHIP · 상위 5%';
                gradeClass = 'px-2.5 py-1 rounded-lg text-xs font-mono font-semibold bg-[#059669]/10 text-[#059669] dark:bg-emerald-500/15 dark:text-emerald-400 border border-[#059669]/25';
            } else if (totalNewPrice >= 1950000) {
                gradeLabel = 'HIGH-END · 상위 15%';
                gradeClass = 'px-2.5 py-1 rounded-lg text-xs font-mono font-semibold bg-[#2563EB]/10 text-[#2563EB] dark:bg-blue-500/15 dark:text-blue-400 border border-[#2563EB]/25';
            } else if (totalNewPrice >= 1150000) {
                gradeLabel = 'MAINSTREAM · 상위 40%';
                gradeClass = 'px-2.5 py-1 rounded-lg text-xs font-mono font-semibold bg-indigo-500/10 text-indigo-600 dark:bg-indigo-400/15 dark:text-indigo-300 border border-indigo-500/20';
            }

            const tierBadgeEl = document.getElementById('val-tier-badge');
            tierBadgeEl.textContent = gradeLabel;
            tierBadgeEl.className = gradeClass;

            document.getElementById('val-retention-badge').textContent = cond.retentionText;
            const sideRet = document.getElementById('side-retention-badge');
            if (sideRet) sideRet.textContent = cond.retentionText;

            const ramDisplayLabel = valuationState.ram === 'auto'
                ? `자동(${effectiveRamGB}GB)`
                : (valuationState.ram === '64' ? '64GB+' : `${valuationState.ram}GB`);
            const capLabel = valuationState.ssd === '1024' ? '1TB' : (valuationState.ssd === '2048' ? '2TB+' : `${valuationState.ssd}GB`);
            const typeLabel = valuationState.storageType === 'hdd'
                ? 'HDD'
                : (parseInt(valuationState.ssd, 10) <= 64 ? 'eMMC/SSD' : 'SSD');
            const ssdDisplayLabel = `${capLabel} ${typeLabel}`;
            document.getElementById('val-profile-summary').textContent = `${ramDisplayLabel} · ${ssdDisplayLabel} · ${cond.label}`;

            const centerStorage = document.getElementById('center-storage-summary');
            if (centerStorage) centerStorage.textContent = `${effectiveRamGB}G · ${ssdDisplayLabel}`;

            // Stacked Bar & 비중 업데이트
            document.getElementById('stack-cpu').style.width = `${pctCpu}%`;
            document.getElementById('stack-gpu').style.width = `${pctGpu}%`;
            document.getElementById('stack-display').style.width = `${pctDisplay}%`;
            document.getElementById('stack-mem').style.width = `${pctMem}%`;

            document.getElementById('pct-cpu').textContent = `${pctCpu}%`;
            document.getElementById('pct-gpu').textContent = `${pctGpu}%`;
            document.getElementById('pct-display').textContent = `${pctDisplay}%`;
            document.getElementById('pct-mem').textContent = `${pctMem}%`;

            document.getElementById('desc-cpu').textContent = `${cores}코어 · ${valuationState.benchScore ? valuationState.benchScore.toLocaleString('ko-KR') + ' pts' : '기본 연산'}`;
            document.getElementById('desc-gpu').textContent = gfx.summary || '내장 그래픽';
            document.getElementById('desc-display').textContent = `${disp.logicalResolution || '-'} · ${hz}Hz · ${disp.colorGamut || 'sRGB'}`;
            document.getElementById('desc-mem').textContent = `${ramDisplayLabel} RAM · ${ssdDisplayLabel}`;

            // 숫자 애니메이션 실행
            animateValuationNumbers(estimatedUsedValue, totalNewPrice, lowEstimate, highEstimate, {
                cpu: usedCpu,
                gpu: usedGpu,
                display: usedDisplay,
                mem: usedMem
            });

            // 리포트 객체 동기화
            deviceReport.valuation = {
                estimatedUsedValueKRW: estimatedUsedValue,
                confidenceRangeKRW: `${lowEstimate} ~ ${highEstimate}`,
                estimatedNewPriceKRW: totalNewPrice,
                specGrade: gradeLabel,
                calibrationProfile: {
                    ram: ramDisplayLabel,
                    storage: ssdDisplayLabel,
                    condition: cond.label,
                    retentionRate: cond.retentionText
                },
                componentBreakdownKRW: {
                    cpu: { amount: usedCpu, sharePercent: pctCpu },
                    gpu: { amount: usedGpu, sharePercent: pctGpu },
                    displayAndPanel: { amount: usedDisplay, sharePercent: pctDisplay },
                    memoryAndStorage: { amount: usedMem, sharePercent: pctMem }
                }
            };
            update3DScreenTexture();
        }

        // 1. 고정밀 OS, 아키텍처, 브라우저, 폼팩터 판별
        async function detectSystemInfo() {
            const ua = navigator.userAgent;
            let osName = '알 수 없는 OS';
            let arch = 'x86_64';
            let bitness = '64-bit';
            let modelName = '';
            let formFactor = '데스크톱';
            let browserName = '브라우저';
            let browserVersion = '';

            // High-Entropy Client Hints 조회 (Windows 11, ARM64, 정밀 버전 등)
            let highEntropy = null;
            if (navigator.userAgentData && navigator.userAgentData.getHighEntropyValues) {
                try {
                    highEntropy = await navigator.userAgentData.getHighEntropyValues([
                        'platform', 'platformVersion', 'architecture', 'bitness', 'model', 'fullVersionList'
                    ]);
                } catch (e) {
                    highEntropy = null;
                }
            }

            // OS 판별
            if (/Windows/.test(ua) || (highEntropy && highEntropy.platform === 'Windows')) {
                osName = 'Windows 10 / 11';
                if (highEntropy && highEntropy.platformVersion) {
                    const major = parseInt(highEntropy.platformVersion.split('.')[0], 10);
                    if (major >= 13) osName = 'Windows 11';
                    else if (major >= 1) osName = 'Windows 10';
                } else if (/Windows NT 10\.0/.test(ua)) {
                    osName = 'Windows 10 / 11';
                }
            } else if (/Mac OS X/.test(ua) || (highEntropy && highEntropy.platform === 'macOS')) {
                const verMatch = ua.match(/Mac OS X (\d+[._]\d+[._]?\d*)/);
                const verStr = verMatch ? verMatch[1].replace(/_/g, '.') : '';
                if (navigator.maxTouchPoints && navigator.maxTouchPoints > 2) {
                    osName = `iPadOS ${verStr}`.trim();
                    formFactor = '태블릿 (iPad)';
                    arch = 'arm64';
                } else {
                    osName = `macOS ${verStr}`.trim();
                }
            } else if (/Android/.test(ua) || (highEntropy && highEntropy.platform === 'Android')) {
                const verMatch = ua.match(/Android (\d+(\.\d+)?)/);
                osName = `Android ${verMatch ? verMatch[1] : ''}`.trim();
                formFactor = /Mobile/.test(ua) ? '스마트폰' : '태블릿';
                arch = 'arm64';
            } else if (/iPhone|iPad|iPod/.test(ua)) {
                const verMatch = ua.match(/OS (\d+_\d+(_\d+)?)/);
                const verStr = verMatch ? verMatch[1].replace(/_/g, '.') : '';
                const isPad = /iPad/.test(ua);
                osName = isPad ? `iPadOS ${verStr}`.trim() : `iOS ${verStr}`.trim();
                formFactor = isPad ? '태블릿 (iPad)' : '스마트폰 (iPhone)';
                arch = 'arm64';
            } else if (/CrOS/.test(ua)) {
                osName = 'ChromeOS';
                formFactor = '크롬북 (노트북)';
                if (!valuationState.userTouchedStorage) {
                    valuationState.storageType = 'ssd';
                    valuationState.ssd = '64';
                    syncCalibrationPills();
                }
            } else if (/Linux/.test(ua)) {
                osName = 'Linux';
            }

            // 아키텍처 및 비트 수 정밀 보정
            if (highEntropy) {
                if (highEntropy.architecture) {
                    arch = highEntropy.architecture === 'arm' ? 'arm64' : highEntropy.architecture;
                }
                if (highEntropy.bitness) {
                    bitness = `${highEntropy.bitness}-bit`;
                }
                if (highEntropy.model) {
                    modelName = highEntropy.model;
                }
            } else {
                if (/arm64|aarch64/.test(ua)) arch = 'arm64';
                else if (/x86_64|Win64|WOW64|amd64/.test(ua)) arch = 'x86_64';
                else if (/i686|i386/.test(ua)) { arch = 'x86'; bitness = '32-bit'; }
            }

            // 데스크톱 vs 노트북 추정 (배터리 존재 및 충전 상태 기반 휴리스틱)
            if (formFactor === '데스크톱' && 'getBattery' in navigator) {
                try {
                    const bat = await navigator.getBattery();
                    if (!bat.charging || bat.level < 1.0) {
                        formFactor = '노트북';
                    }
                } catch (e) { /* 무시 */ }
            }

            // 브라우저 정밀 버전 판별
            if (highEntropy && Array.isArray(highEntropy.fullVersionList)) {
                const preferred = highEntropy.fullVersionList.find(b =>
                    /Google Chrome|Microsoft Edge|Opera|Whale|Brave/.test(b.brand)
                );
                if (preferred) {
                    browserName = preferred.brand;
                    browserVersion = preferred.version;
                }
            }
            if (!browserVersion) {
                if (/Edg\/([\d.]+)/.test(ua)) { browserName = 'Microsoft Edge'; browserVersion = ua.match(/Edg\/([\d.]+)/)[1]; }
                else if (/Whale\/([\d.]+)/.test(ua)) { browserName = 'Naver Whale'; browserVersion = ua.match(/Whale\/([\d.]+)/)[1]; }
                else if (/OPR\/([\d.]+)/.test(ua)) { browserName = 'Opera'; browserVersion = ua.match(/OPR\/([\d.]+)/)[1]; }
                else if (/SamsungBrowser\/([\d.]+)/.test(ua)) { browserName = 'Samsung Internet'; browserVersion = ua.match(/SamsungBrowser\/([\d.]+)/)[1]; }
                else if (/Chrome\/([\d.]+)/.test(ua)) { browserName = 'Google Chrome'; browserVersion = ua.match(/Chrome\/([\d.]+)/)[1]; }
                else if (/Firefox\/([\d.]+)/.test(ua)) { browserName = 'Mozilla Firefox'; browserVersion = ua.match(/Firefox\/([\d.]+)/)[1]; }
                else if (/Safari\/([\d.]+)/.test(ua) && !/Chrome/.test(ua)) {
                    browserName = 'Apple Safari';
                    const v = ua.match(/Version\/([\d.]+)/);
                    browserVersion = v ? v[1] : '';
                }
            }

            const archDisplay = `${arch} (${bitness})`;
            const lang = navigator.languages ? navigator.languages.slice(0, 2).join(', ') : (navigator.language || 'ko-KR');
            const tz = Intl.DateTimeFormat().resolvedOptions().timeZone || 'Asia/Seoul';

            // DOM 반영
            document.getElementById('hero-device-svg').innerHTML = getDeviceSVG(formFactor);
            document.getElementById('hero-formfactor').textContent = formFactor;
            document.getElementById('hero-arch').textContent = archDisplay;
            document.getElementById('hero-browser-badge').textContent = `${browserName} ${browserVersion.split('.')[0] || ''}`;
            document.getElementById('hero-os-name').textContent = osName;

            const sideOs = document.getElementById('side-os');
            const sideArch = document.getElementById('side-arch');
            if (sideOs) sideOs.textContent = osName;
            if (sideArch) sideArch.textContent = archDisplay;

            document.getElementById('spec-os').textContent = osName;
            document.getElementById('spec-arch').textContent = archDisplay;
            document.getElementById('spec-model').textContent = modelName ? `${modelName} (${formFactor})` : formFactor;
            document.getElementById('spec-browser').textContent = `${browserName} ${browserVersion}`.trim();
            document.getElementById('spec-lang').textContent = lang;
            document.getElementById('spec-tz').textContent = tz;
            document.getElementById('spec-ua').textContent = ua;

            deviceReport.system = {
                os: osName,
                architecture: archDisplay,
                formFactor,
                model: modelName || 'Standard',
                browser: `${browserName} ${browserVersion}`.trim(),
                language: lang,
                timezone: tz
            };
        }

        // 2. 실시간 화면 주사율 (Hz) 측정기 (requestAnimationFrame)
        let isMeasuringHz = false;
        function measureRefreshRate(isManual = false) {
            if (isMeasuringHz) return;
            isMeasuringHz = true;

            const hzEl = document.getElementById('hero-hz');
            const statusEl = document.getElementById('hero-hz-status');
            const iconEl = document.getElementById('hz-refresh-icon');

            hzEl.textContent = '측정 중...';
            statusEl.textContent = '1.0s';
            if (iconEl) iconEl.classList.add('animate-spin-once');

            let frameCount = 0;
            let startTime = null;

            function step(timestamp) {
                if (!startTime) startTime = timestamp;
                frameCount++;
                const elapsed = timestamp - startTime;

                if (elapsed < 1000) {
                    requestAnimationFrame(step);
                } else {
                    const rawHz = (frameCount * 1000) / elapsed;
                    const standardRates = [30, 60, 75, 90, 100, 120, 144, 165, 240, 360];
                    let detectedHz = Math.round(rawHz);
                    for (const std of standardRates) {
                        if (Math.abs(rawHz - std) <= 3) {
                            detectedHz = std;
                            break;
                        }
                    }

                    hzEl.textContent = `${detectedHz} Hz`;
                    statusEl.textContent = detectedHz >= 120 ? '고주사율' : '표준';
                    if (iconEl) iconEl.classList.remove('animate-spin-once');
                    isMeasuringHz = false;

                    deviceReport.display.refreshRateHz = detectedHz;
                    const centerDisp = document.getElementById('center-disp-summary');
                    if (centerDisp) centerDisp.textContent = `${window.screen.width}×${window.screen.height} · ${detectedHz}Hz`;
                    calculateDeviceValuation();
                    if (isManual) showToast(`화면 주사율 측정 완료: ${detectedHz} Hz`);
                }
            }

            requestAnimationFrame(step);
        }

        // 3. 프로세서 및 그래픽(WebGL + WebGPU) 분석
        async function detectComputeAndGraphics() {
            const cores = navigator.hardwareConcurrency || null;
            const ram = navigator.deviceMemory || null;
            valuationState.detectedRam = ram;
            document.getElementById('spec-cores').textContent = cores ? `${cores} 코어` : '미지원';
            const corePercent = cores ? Math.min(100, Math.round((cores / 24) * 100)) : 0;
            document.getElementById('bar-cores').style.width = `${corePercent}%`;

            let coreTier = '표준 구성';
            if (cores >= 16) coreTier = '워크스테이션급 멀티코어';
            else if (cores >= 8) coreTier = '고성능 멀티코어';
            else if (cores >= 4) coreTier = '메인스트림 쿼드/헥사코어';
            document.getElementById('spec-core-tier').textContent = cores ? coreTier : '-';

            const ramLabel = ram ? (ram >= 8 ? '8GB+ RAM' : `${ram}GB RAM`) : '메모리 비공개';
            document.getElementById('hero-core-ram').textContent = `${cores ? cores + ' 코어' : '? 코어'} · ${ramLabel}`;

            // WebGL 분석
            let vendor = '확인 불가';
            let renderer = 'WebGL 미지원 환경';
            let webglVer = '미지원';
            let maxTex = '-';
            let isSoftware = false;

            try {
                const canvas = document.createElement('canvas');
                const gl = canvas.getContext('webgl2') || canvas.getContext('webgl');
                if (gl) {
                    webglVer = gl instanceof WebGL2RenderingContext ? 'WebGL 2.0' : 'WebGL 1.0';
                    const size = gl.getParameter(gl.MAX_TEXTURE_SIZE);
                    maxTex = `${size}px`;

                    const debugExt = gl.getExtension('WEBGL_debug_renderer_info');
                    if (debugExt) {
                        vendor = gl.getParameter(debugExt.UNMASKED_VENDOR_WEBGL) || gl.getParameter(gl.VENDOR);
                        renderer = gl.getParameter(debugExt.UNMASKED_RENDERER_WEBGL) || gl.getParameter(gl.RENDERER);
                    } else {
                        vendor = gl.getParameter(gl.VENDOR);
                        renderer = gl.getParameter(gl.RENDERER);
                    }

                    if (/SwiftShader|llvmpipe|Software|Microsoft Basic Render/i.test(renderer)) {
                        isSoftware = true;
                    }
                }
            } catch (e) {
                renderer = '보안 정책으로 접근 차단됨';
            }

            let cleanGpuName = renderer;
            const angleMatch = renderer.match(/ANGLE \(([^,]+),\s*([^,]+)/);
            if (angleMatch) {
                cleanGpuName = angleMatch[2].replace(/Direct3D.*|OpenGL.*|Vulkan.*/i, '').trim();
            }

            if (/Apple M\d|Apple GPU/i.test(renderer)) {
                document.getElementById('hero-arch').textContent = 'arm64 (Apple Silicon)';
                document.getElementById('spec-arch').textContent = 'arm64 (64-bit · Apple Silicon)';
                deviceReport.system.architecture = 'arm64 (64-bit · Apple Silicon)';
            }

            // WebGPU 지원 여부 확인
            let webgpuStatus = '미지원';
            let webgpuSupported = false;
            if ('gpu' in navigator) {
                try {
                    const adapter = await navigator.gpu.requestAdapter();
                    if (adapter) {
                        webgpuStatus = '활성 (어댑터 준비됨)';
                        webgpuSupported = true;
                    } else {
                        webgpuStatus = 'API 존재 (어댑터 없음)';
                    }
                } catch (e) {
                    webgpuStatus = 'API 지원됨';
                    webgpuSupported = true;
                }
            }

            document.getElementById('hero-gpu-short').textContent = cleanGpuName;
            document.getElementById('spec-gpu-renderer').textContent = renderer;
            document.getElementById('spec-gpu-vendor').textContent = vendor;
            document.getElementById('spec-webgl').textContent = webglVer;
            document.getElementById('spec-webgpu').innerHTML = webgpuSupported
                ? `<span class="text-emerald-600 dark:text-emerald-400 font-medium">${webgpuStatus}</span>`
                : `<span class="text-slate-400 dark:text-zinc-500">${webgpuStatus}</span>`;
            document.getElementById('spec-gpu-accel').textContent = webglVer === '미지원'
                ? '비활성'
                : `${isSoftware ? '소프트웨어' : '하드웨어 가속'} · ${maxTex}`;

            deviceReport.compute = {
                logicalCores: cores || 'Unknown',
                tier: coreTier
            };
            deviceReport.graphics = {
                summary: cleanGpuName,
                renderer,
                vendor,
                webgl: webglVer,
                webgpu: webgpuStatus,
                hardwareAccelerated: !isSoftware && webglVer !== '미지원'
            };
        }

        // 초기 로드 시 짧은 백그라운드 캘리브레이션 (220ms)
        function runAutoCalibration() {
            return new Promise(resolve => {
                const durationMs = 220;
                const start = performance.now();
                let totalOps = 0;

                function chunk() {
                    const chunkStart = performance.now();
                    while (performance.now() - chunkStart < 12) {
                        let acc = 0;
                        for (let i = 1; i <= 5000; i++) {
                            acc += Math.sqrt(i) * Math.sin(i) + Math.cos(i * 0.5);
                        }
                        if (acc !== 0) totalOps++;
                    }
                    const elapsed = performance.now() - start;
                    if (elapsed < durationMs) {
                        requestAnimationFrame(chunk);
                    } else {
                        const normalizedOps = totalOps * (1000 / elapsed);
                        const score = Math.round(normalizedOps * 12.5);
                        let grade = '표준 (Standard)';
                        if (score >= 18000) grade = '최상급 (Ultra)';
                        else if (score >= 11000) grade = '고성능 (High)';
                        else if (score >= 6000) grade = '양호 (Good)';

                        valuationState.benchScore = score;
                        valuationState.benchGrade = grade;

                        document.getElementById('bench-score').textContent = score.toLocaleString('ko-KR');
                        document.getElementById('bench-unit').textContent = 'pts';
                        const gradeEl = document.getElementById('bench-grade');
                        gradeEl.textContent = `${grade} · 자동보정`;
                        gradeEl.classList.remove('hidden');
                        document.getElementById('bench-progress').style.width = '100%';

                        deviceReport.compute.quickBenchmarkScore = `${score} pts (${grade})`;
                        resolve();
                    }
                }
                requestAnimationFrame(chunk);
            });
        }

        // 4. 1초 정밀 연산 테스트
        let isBenchmarking = false;
        function runQuickBenchmark() {
            if (isBenchmarking) return;
            isBenchmarking = true;

            const btn = document.getElementById('btn-bench');
            const scoreEl = document.getElementById('bench-score');
            const unitEl = document.getElementById('bench-unit');
            const gradeEl = document.getElementById('bench-grade');
            const progressEl = document.getElementById('bench-progress');

            btn.disabled = true;
            btn.classList.add('opacity-50', 'cursor-not-allowed');
            gradeEl.classList.add('hidden');
            scoreEl.textContent = '측정 중...';
            unitEl.textContent = '';
            progressEl.style.width = '0%';

            const durationMs = 1000;
            const start = performance.now();
            let totalOps = 0;

            function runChunk() {
                const chunkStart = performance.now();
                while (performance.now() - chunkStart < 15) {
                    let acc = 0;
                    for (let i = 1; i <= 5000; i++) {
                        acc += Math.sqrt(i) * Math.sin(i) + Math.cos(i * 0.5);
                    }
                    if (acc !== 0) totalOps++;
                }

                const elapsed = performance.now() - start;
                const pct = Math.min(100, Math.round((elapsed / durationMs) * 100));
                progressEl.style.width = `${pct}%`;

                if (elapsed < durationMs) {
                    requestAnimationFrame(runChunk);
                } else {
                    const score = Math.round(totalOps * 12.5);
                    let grade = '표준 (Standard)';
                    if (score >= 18000) grade = '최상급 (Ultra)';
                    else if (score >= 11000) grade = '고성능 (High)';
                    else if (score >= 6000) grade = '양호 (Good)';

                    scoreEl.textContent = score.toLocaleString('ko-KR');
                    unitEl.textContent = 'pts';
                    gradeEl.textContent = grade;
                    gradeEl.classList.remove('hidden');

                    btn.disabled = false;
                    btn.classList.remove('opacity-50', 'cursor-not-allowed');
                    isBenchmarking = false;

                    valuationState.benchScore = score;
                    valuationState.benchGrade = grade;
                    deviceReport.compute.quickBenchmarkScore = `${score} pts (${grade})`;
                    calculateDeviceValuation();
                    showToast(`1초 정밀 연산 테스트 완료: ${score.toLocaleString('ko-KR')} pts`);
                }
            }

            requestAnimationFrame(runChunk);
        }

        // 5. 디스플레이 및 색영역 진단
        function gcd(a, b) {
            return b === 0 ? a : gcd(b, a % b);
        }

        function updateDisplayDiagnostics() {
            const sw = window.screen.width;
            const sh = window.screen.height;
            const aw = window.screen.availWidth;
            const ah = window.screen.availHeight;
            const vw = window.innerWidth;
            const vh = window.innerHeight;
            const dpr = window.devicePixelRatio || 1;
            const depth = window.screen.colorDepth || 24;

            const physW = Math.round(sw * dpr);
            const physH = Math.round(sh * dpr);

            const div = gcd(sw, sh);
            const rw = Math.round(sw / div);
            const rh = Math.round(sh / div);
            const aspectStr = (rw <= 32 && rh <= 32) ? `${rw}:${rh}` : (sw / sh).toFixed(2);

            const isP3 = window.matchMedia && window.matchMedia('(color-gamut: p3)').matches;
            const isHDR = window.matchMedia && window.matchMedia('(dynamic-range: high)').matches;

            document.getElementById('spec-screen-res').textContent = `${sw} × ${sh}`;
            document.getElementById('spec-phys-res').textContent = `물리 ${physW} × ${physH} px`;
            document.getElementById('spec-viewport-res').textContent = `${vw} × ${vh}`;
            const centerDisp = document.getElementById('center-disp-summary');
            if (centerDisp) centerDisp.textContent = `${sw}×${sh} · ${deviceReport.display.refreshRateHz || 60}Hz`;
            document.getElementById('spec-aspect').textContent = `비율 ${aspectStr}`;
            document.getElementById('spec-dpr').textContent = `${dpr.toFixed(2)}x ${dpr >= 2 ? '(Retina / HiDPI)' : '(표준)'}`;
            document.getElementById('spec-avail-depth').textContent = `${aw}×${ah} · ${depth}-bit`;

            const badgesEl = document.getElementById('spec-color-badges');
            badgesEl.innerHTML = `
                <span class="px-2 py-0.5 text-[11px] font-mono rounded bg-slate-100 dark:bg-zinc-800 text-slate-700 dark:text-zinc-300 border border-[#E2E8F0] dark:border-[#27272A]">
                    ${isP3 ? 'Display P3' : 'sRGB'}
                </span>
                <span class="px-2 py-0.5 text-[11px] font-mono rounded ${isHDR ? 'bg-emerald-500/10 text-emerald-700 dark:text-emerald-400 border border-emerald-500/20' : 'bg-slate-100 dark:bg-zinc-800 text-slate-500 dark:text-zinc-400 border border-[#E2E8F0] dark:border-[#27272A]'}">
                    ${isHDR ? 'HDR' : 'SDR'}
                </span>
            `;

            deviceReport.display = {
                ...deviceReport.display,
                logicalResolution: `${sw}x${sh}`,
                physicalResolution: `${physW}x${physH}`,
                viewport: `${vw}x${vh}`,
                pixelRatio: dpr,
                colorDepth: `${depth}-bit`,
                colorGamut: isP3 ? 'Display P3' : 'sRGB',
                dynamicRange: isHDR ? 'HDR' : 'SDR'
            };
        }

        // 6. 메모리 및 브라우저 할당 스토리지 분석
        function formatBytes(bytes) {
            if (!bytes || bytes === 0) return '0 MB';
            const gb = bytes / (1024 ** 3);
            if (gb >= 1) return `${gb.toFixed(2)} GB`;
            const mb = bytes / (1024 ** 2);
            return `${mb.toFixed(1)} MB`;
        }

        async function detectMemoryAndStorage() {
            const ram = navigator.deviceMemory || null;
            const ramText = ram ? (ram >= 8 ? '8 GB 이상 (상한)' : `${ram} GB`) : '비공개 (Safari 등)';
            document.getElementById('spec-ram').textContent = ramText;

            const heapTextEl = document.getElementById('spec-heap-text');
            const heapBarEl = document.getElementById('bar-heap');
            if (performance && performance.memory) {
                const usedMB = (performance.memory.usedJSHeapSize / (1024 ** 2)).toFixed(1);
                const limitMB = (performance.memory.jsHeapSizeLimit / (1024 ** 2)).toFixed(0);
                const pct = Math.min(100, Math.round((performance.memory.usedJSHeapSize / performance.memory.jsHeapSizeLimit) * 100));
                heapTextEl.textContent = `${usedMB} MB / ${limitMB} MB`;
                heapBarEl.style.width = `${Math.max(4, pct)}%`;
                deviceReport.memoryAndStorage.jsHeap = `${usedMB} MB / ${limitMB} MB`;
            } else {
                heapTextEl.textContent = 'Chromium 전용 API';
                heapBarEl.style.width = '0%';
                deviceReport.memoryAndStorage.jsHeap = 'Not Available';
            }

            const storageTextEl = document.getElementById('spec-storage-text');
            const storageBarEl = document.getElementById('bar-storage');
            const storagePctEl = document.getElementById('spec-storage-percent');

            if (navigator.storage && navigator.storage.estimate) {
                try {
                    const est = await navigator.storage.estimate();
                    const usage = est.usage || 0;
                    const quota = est.quota || 0;
                    const pct = quota > 0 ? ((usage / quota) * 100) : 0;

                    storageTextEl.textContent = `${formatBytes(usage)} / ${formatBytes(quota)}`;
                    storageBarEl.style.width = `${Math.min(100, Math.max(2, pct))}%`;
                    storagePctEl.textContent = `사용률 ${pct.toFixed(2)}%`;

                    deviceReport.memoryAndStorage.storageQuota = `${formatBytes(usage)} / ${formatBytes(quota)} (${pct.toFixed(2)}%)`;
                } catch (e) {
                    storageTextEl.textContent = '조회 제한됨';
                }
            } else {
                storageTextEl.textContent = 'API 미지원';
            }

            deviceReport.memoryAndStorage.deviceRam = ramText;
        }

        // 7. 네트워크 · 배터리 · 입력 및 미디어 장치 분석
        function updateNetworkStatus() {
            const online = navigator.onLine;
            const pill = document.getElementById('net-pill');
            if (online) {
                pill.className = 'inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[11px] font-medium bg-emerald-500/10 text-emerald-700 dark:text-emerald-400';
                pill.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>온라인';
            } else {
                pill.className = 'inline-flex items-center gap-1.5 px-2 py-0.5 rounded-full text-[11px] font-medium bg-rose-500/10 text-rose-700 dark:text-rose-400';
                pill.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span>오프라인';
            }

            const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
            let typeStr = '표준 연결 (세부 정보 비공개)';
            let speedStr = '측정 불가';

            if (conn) {
                const eff = conn.effectiveType ? conn.effectiveType.toUpperCase() : '';
                const raw = conn.type ? conn.type : '';
                typeStr = raw ? `${raw} (${eff})` : (eff || '연결됨');
                const dl = conn.downlink !== undefined ? `${conn.downlink} Mbps` : '-';
                const rtt = conn.rtt !== undefined ? `${conn.rtt} ms` : '-';
                speedStr = `${dl} · RTT ${rtt}`;
            }

            document.getElementById('spec-net-type').textContent = typeStr;
            document.getElementById('spec-net-speed').textContent = speedStr;

            deviceReport.networkAndEnvironment.network = {
                online,
                type: typeStr,
                speedAndLatency: speedStr
            };
        }

        async function initBatteryStatus() {
            const batEl = document.getElementById('spec-battery');
            const barWrap = document.getElementById('battery-bar-wrap');
            const barEl = document.getElementById('bar-battery');
            if (!('getBattery' in navigator)) {
                batEl.textContent = '전원 어댑터 연결됨 (데스크톱)';
                deviceReport.networkAndEnvironment.battery = 'AC Power / Desktop';
                return;
            }

            try {
                const battery = await navigator.getBattery();
                const renderBat = () => {
                    const pct = Math.round(battery.level * 100);
                    const state = battery.charging ? '충전 중' : '배터리 사용';
                    batEl.textContent = `${pct}% (${state})`;
                    if (barWrap && barEl) {
                        barWrap.classList.remove('hidden');
                        barEl.style.width = `${pct}%`;
                    }
                    deviceReport.networkAndEnvironment.battery = `${pct}% (${state})`;
                };
                renderBat();
                battery.addEventListener('levelchange', renderBat);
                battery.addEventListener('chargingchange', renderBat);
            } catch (e) {
                batEl.textContent = '전원 정보 비공개';
            }
        }

        function detectInputPrecision() {
            const finePointer = window.matchMedia && window.matchMedia('(pointer: fine)').matches;
            const touchPoints = navigator.maxTouchPoints || 0;
            const pointerLabel = finePointer ? '정밀 포인터(마우스/트랙패드)' : '터치 포인터';
            const touchLabel = touchPoints > 0 ? `멀티터치 ${touchPoints}점` : '터치 없음';

            document.getElementById('spec-input').textContent = `${pointerLabel} · ${touchLabel}`;
            deviceReport.networkAndEnvironment.input = `${pointerLabel} (${touchLabel})`;
        }

        async function scanMediaDevices(isManual = false) {
            const mediaEl = document.getElementById('spec-media-devices');
            if (!navigator.mediaDevices || !navigator.mediaDevices.enumerateDevices) {
                mediaEl.textContent = 'API 미지원';
                return;
            }
            try {
                const devices = await navigator.mediaDevices.enumerateDevices();
                const cam = devices.filter(d => d.kind === 'videoinput').length;
                const mic = devices.filter(d => d.kind === 'audioinput').length;
                const spk = devices.filter(d => d.kind === 'audiooutput').length;

                const summary = `카메라 ${cam} · 마이크 ${mic} · 출력 ${spk}`;
                mediaEl.textContent = summary;
                deviceReport.networkAndEnvironment.mediaDevices = summary;
                if (isManual) showToast(`미디어 장치 스캔 완료: ${summary}`);
            } catch (e) {
                mediaEl.textContent = '접근 제한됨';
            }
        }

        // 8. 전체 사양 텍스트 복사 (document.execCommand 사용)
        function copyAllSpecs() {
            deviceReport.generatedAt = new Date().toLocaleString('ko-KR');
            const r = deviceReport;
            const v = r.valuation || {};

            const text = `[시스템 정보 및 기기 가치 분석 · About This Device]
측정 시각: ${r.generatedAt}

0. 기기 총합 값어치 추정
- 현재 추정 잔존 시세: 약 ${formatKRW(v.estimatedUsedValueKRW || 0)} (신뢰 구간: ${v.confidenceRangeKRW || '-'})
- 신품 추정 출고가: ${formatKRW(v.estimatedNewPriceKRW || 0)}
- 종합 사양 등급: ${v.specGrade || '-'}
- 적용 보정 프로필: ${v.calibrationProfile?.ram || '-'} / ${v.calibrationProfile?.storage || '-'} / ${v.calibrationProfile?.condition || '-'} (${v.calibrationProfile?.retentionRate || '-'})
- 부품별 가치 내역: CPU ${formatKRW(v.componentBreakdownKRW?.cpu?.amount || 0)} (${v.componentBreakdownKRW?.cpu?.sharePercent || 0}%) | GPU ${formatKRW(v.componentBreakdownKRW?.gpu?.amount || 0)} (${v.componentBreakdownKRW?.gpu?.sharePercent || 0}%) | 디스플레이 ${formatKRW(v.componentBreakdownKRW?.displayAndPanel?.amount || 0)} (${v.componentBreakdownKRW?.displayAndPanel?.sharePercent || 0}%) | 메모리·스토리지 ${formatKRW(v.componentBreakdownKRW?.memoryAndStorage?.amount || 0)} (${v.componentBreakdownKRW?.memoryAndStorage?.sharePercent || 0}%)

1. 시스템 및 소프트웨어
- 운영체제: ${r.system.os}
- 아키텍처: ${r.system.architecture}
- 폼팩터: ${r.system.formFactor}
- 브라우저: ${r.system.browser}
- 언어 / 시간대: ${r.system.language} / ${r.system.timezone}

2. 프로세서 및 그래픽
- 논리 CPU 코어: ${r.compute.logicalCores} 코어 (${r.compute.tier})
- 연산 스냅샷: ${r.compute.quickBenchmarkScore || '미측정'}
- GPU 요약: ${r.graphics.summary}
- WebGL / WebGPU: ${r.graphics.webgl} / ${r.graphics.webgpu}

3. 디스플레이 및 색영역
- 화면 해상도: ${r.display.logicalResolution} (물리 ${r.display.physicalResolution})
- 현재 뷰포트: ${r.display.viewport}
- 주사율 / 배율: ${r.display.refreshRateHz || '-'} Hz / ${r.display.pixelRatio}x
- 색영역 / HDR: ${r.display.colorGamut} / ${r.display.dynamicRange}

4. 메모리 및 저장공간
- 시스템 RAM: ${r.memoryAndStorage.deviceRam}
- JS 힙 메모리: ${r.memoryAndStorage.jsHeap}
- 할당 스토리지: ${r.memoryAndStorage.storageQuota || '-'}

5. 네트워크 및 환경
- 네트워크: ${r.networkAndEnvironment.network?.type} (${r.networkAndEnvironment.network?.speedAndLatency})
- 배터리: ${r.networkAndEnvironment.battery}
- 입력 / 미디어: ${r.networkAndEnvironment.input} / ${r.networkAndEnvironment.mediaDevices || '-'}
`;

            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();

            try {
                const ok = document.execCommand('copy');
                showToast(ok ? '시스템 정보 및 가치 분석 요약이 복사되었습니다.' : '복사에 실패했습니다.', !ok);
            } catch (err) {
                showToast('클립보드 접근이 제한되었습니다.', true);
            } finally {
                document.body.removeChild(textarea);
            }
        }

        // 9. JSON 내보내기
        function exportJSON() {
            deviceReport.generatedAt = new Date().toISOString();
            const blob = new Blob([JSON.stringify(deviceReport, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            const dateStr = new Date().toISOString().slice(0, 10);
            a.href = url;
            a.download = `about-this-device-${dateStr}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast(`about-this-device-${dateStr}.json 저장 완료`);
        }

        // 초기화
        window.addEventListener('DOMContentLoaded', async () => {
            initTheme();
            if (window.lucide) lucide.createIcons();

            try {
                await detectSystemInfo();
                init3DDeviceStage();
                await detectComputeAndGraphics();
                updateDisplayDiagnostics();
                await runAutoCalibration();
                calculateDeviceValuation();
                measureRefreshRate(false);
                await detectMemoryAndStorage();
                updateNetworkStatus();
                await initBatteryStatus();
                detectInputPrecision();
                await scanMediaDevices(false);
            } catch (err) {
                console.error('시스템 진단 초기화 중 오류:', err);
            }

            // 실시간 리스너
            window.addEventListener('resize', () => {
                updateDisplayDiagnostics();
                calculateDeviceValuation();
            });
            window.addEventListener('online', () => {
                updateNetworkStatus();
                showToast('네트워크가 연결되었습니다.');
            });
            window.addEventListener('offline', () => {
                updateNetworkStatus();
                showToast('오프라인 상태로 전환되었습니다.', true);
            });
            const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
            if (conn) conn.addEventListener('change', updateNetworkStatus);
        });
    </script>
</body>
</html>
