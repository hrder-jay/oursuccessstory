<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OSS - Our Success Story</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Noto Sans KR', sans-serif; background-color: #f3f4f6; }
        .card-hover:hover { transform: translateY(-5px); box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05); }
        .feature-section { display: none; }
        .loader {
            border: 4px solid #f3f3f3; border-top: 4px solid #4f46e5; border-radius: 50%;
            width: 40px; height: 40px; animation: spin 1s linear infinite;
        }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        /* Chat UI */
        .chat-bubble { max-width: 75%; }
        .chat-bubble-user { background-color: #4f46e5; color: white; border-radius: 20px 20px 5px 20px; }
        .chat-bubble-ai { background-color: #e5e7eb; color: #1f2937; border-radius: 20px 20px 20px 5px; }
        /* Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        ::-webkit-scrollbar-thumb { background: #888; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #555; }
        .quiz-option:hover { background-color: #f0f0f8; }
    </style>
</head>
<body>

    <div id="login-section" class="flex items-center justify-center h-screen">
        <div class="w-full max-w-md p-4">
            <form id="loginForm" class="bg-white shadow-lg rounded-xl px-8 pt-6 pb-8 mb-4">
                <div class="text-center mb-10">
                    <h1 class="font-bold text-4xl text-indigo-600">OSS</h1>
                    <p class="text-lg text-gray-600 mt-2">Our Success Story</p>
                    <p class="text-gray-500 mt-4">로그인하여 취업 여정을 시작하세요.</p>
                </div>
                <div class="mb-4">
                    <label class="block text-gray-700 text-sm font-bold mb-2" for="username">아이디</label>
                    <input class="shadow-sm appearance-none border rounded-lg w-full py-3 px-4 text-gray-700 leading-tight focus:outline-none focus:ring-2 focus:ring-indigo-500" id="username" type="text" value="test1">
                </div>
                <div class="mb-6">
                    <label class="block text-gray-700 text-sm font-bold mb-2" for="password">비밀번호</label>
                    <input class="shadow-sm appearance-none border rounded-lg w-full py-3 px-4 text-gray-700 mb-3 leading-tight focus:outline-none focus:ring-2 focus:ring-indigo-500" id="password" type="password" value="test1">
                    <p id="errorMessage" class="text-red-500 text-xs italic hidden">아이디 또는 비밀번호가 일치하지 않습니다.</p>
                </div>
                <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-4 rounded-lg focus:outline-none focus:shadow-outline w-full" type="submit">로그인</button>
            </form>
            <p class="text-center text-gray-500 text-xs">&copy;2024 Our Success Story. All rights reserved.</p>
        </div>
    </div>

    <div id="app-section" class="hidden">
        <nav class="bg-white shadow-md sticky top-0 z-30">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-between h-16">
                    <div class="flex items-center cursor-pointer" id="home-button"><span class="font-bold text-2xl text-indigo-600">OSS</span><span class="ml-2 text-lg font-semibold">Our Success Story</span></div>
                    <div class="flex items-center"><span class="mr-4 hidden sm:block">test1님, 환영합니다!</span><button id="logoutButton" class="bg-indigo-600 text-white px-3 py-2 rounded-md text-sm font-medium hover:bg-indigo-700">로그아웃</button></div>
                </div>
            </div>
        </nav>

        <main id="dashboard-main" class="max-w-7xl mx-auto py-12 px-4 sm:px-6 lg:px-8">
            <div id="main-header" class="text-center mb-12">
                <h1 class="text-4xl font-bold tracking-tight text-gray-900 sm:text-5xl">당신의 성공적인 취업을 위한 AI 파트너</h1>
                <p class="mt-4 text-xl text-gray-600">OSS와 함께 최고의 자기소개서를 만들고, 면접에 완벽히 대비하세요.</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div data-target="feature1-section" class="feature-card bg-white rounded-xl shadow-lg p-8 flex items-center space-x-6 transition duration-300 card-hover cursor-pointer"><div class="bg-teal-100 p-4 rounded-full"><svg class="h-10 w-10 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" /></svg></div><div><h3 class="text-2xl font-bold mb-1">취업은 처음이지?</h3><p class="text-gray-600">나를 알아가는 시간, AI와 함께 첫 걸음을 내딛어 보세요.</p></div></div>
                <div data-target="feature2-section" class="feature-card bg-white rounded-xl shadow-lg p-8 flex items-center space-x-6 transition duration-300 card-hover cursor-pointer"><div class="bg-indigo-100 p-4 rounded-full"><svg class="h-10 w-10 text-indigo-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" /></svg></div><div><h3 class="text-2xl font-bold mb-1">나만의 Success Story 만들기</h3><p class="text-gray-600">AI의 도움으로 당신의 이야기를 가장 매력적인 자소서로 만드세요.</p></div></div>
                <div data-target="feature3-section" class="feature-card bg-white rounded-xl shadow-lg p-8 flex items-center space-x-6 transition duration-300 card-hover cursor-pointer"><div class="bg-purple-100 p-4 rounded-full"><svg class="h-10 w-10 text-purple-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M17 8h2a2 2 0 012 2v6a2 2 0 01-2 2h-2v4l-4-4H9a2 2 0 01-2-2V4a2 2 0 012-2h8a2 2 0 012 2v4z" /></svg></div><div><h3 class="text-2xl font-bold mb-1">면접 시뮬레이션</h3><p class="text-gray-600">실전과 같은 AI 면접으로 자신감을 완성하세요.</p></div></div>
                <div data-target="feature4-section" class="feature-card bg-white rounded-xl shadow-lg p-8 flex items-center space-x-6 transition duration-300 card-hover cursor-pointer"><div class="bg-yellow-100 p-4 rounded-full"><svg class="h-10 w-10 text-yellow-600" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" /></svg></div><div><h3 class="text-2xl font-bold mb-1">개인 경력 관리</h3><p class="text-gray-600">나의 커리어를 추적하고 최신 트렌드로 경쟁력을 더하세요.</p></div></div>
            </div>
        </main>
        
        <div id="feature-content-wrapper" class="max-w-7xl mx-auto py-12 px-4 sm:px-6 lg:px-8">
            <section id="feature1-section" class="feature-section"></section>
            <section id="feature2-section" class="feature-section"></section>
            <section id="feature3-section" class="feature-section"></section>
            <section id="feature4-section" class="feature-section"></section>
        </div>
    </div>

    <script type="module">
        // --- 전역 변수 및 설정 ---
        const API_KEY = ""; // 나중에 여기에 API 키를 입력하세요.
        const API_URL = `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash-latest:generateContent?key=${API_KEY}`;
        
        const appState = {
            currentUser: null,
            feature1Data: {
                jobInfo: {},
                wviResult: null,
                big5Result: null,
                belbinResult: null,
                socialExperiences: [],
            },
            feature2Data: {
                generatedCount: 0
            },
            feature4Data: {
                trends: [
                    { title: "2024년 하반기 IT 산업 채용 트렌드 분석", summary: "클라우드 네이티브 및 AI 전문가 수요가 급증하고 있으며, 개발자의 소프트 스킬 중요성이 더욱 강조되고 있습니다.", link: "#" },
                    { title: "마케팅 직무, 이제는 데이터 분석이 필수", summary: "퍼포먼스 마케팅의 성장으로 데이터 분석 및 활용 능력을 갖춘 마케터에 대한 선호도가 높아지고 있습니다.", link: "#" }
                ]
            }
        };

        // --- DOM 요소 ---
        const loginSection = document.getElementById('login-section');
        const appSection = document.getElementById('app-section');
        const loginForm = document.getElementById('loginForm');
        const usernameInput = document.getElementById('username');
        const passwordInput = document.getElementById('password');
        const errorMessage = document.getElementById('errorMessage');
        const logoutButton = document.getElementById('logoutButton');
        const homeButton = document.getElementById('home-button');
        const dashboardMain = document.getElementById('dashboard-main');
        
        // --- 핵심 로직 ---
        
        // Gemini API 호출 함수
        async function callGeminiAPI(prompt, retryCount = 3, delay = 1000) {
            if (!API_KEY) {
                console.error("API 키가 설정되지 않았습니다.");
                await new Promise(resolve => setTimeout(resolve, 1500));
                 // 데모용 응답
                if (prompt.includes("WVI")) return "<h1>직업 가치관 검사(WVI) 결과 리포트</h1><p>분석 결과, 당신은 '성취'와 '자기계발'을 가장 중요한 가치로 생각합니다. 이는 끊임없이 배우고 성장하며, 도전적인 과제를 통해 성취감을 느끼는 환경에서 높은 만족도를 보일 것을 의미합니다. 반면, '경제적 보상'이나 '안정성'과 같은 가치는 상대적으로 후순위로 나타났습니다. 따라서 IT 스타트업의 신규 프로젝트 개발 직무나, 성과 기반의 인센티브 시스템을 갖춘 컨설팅 직무에서 크게 성장할 잠재력을 가지고 있습니다.</p>";
                if (prompt.includes("Belbin")) return "<h1>팀 역할 선호도(Belbin) 결과 리포트</h1><p>분석 결과, 당신의 주요 팀 역할은 '자원 탐색가(Resource Investigator)'와 '완결자(Completer Finisher)'입니다. 새로운 아이디어나 외부 자원을 팀에 가져오는 데 능숙하며, 동시에 주어진 과업을 꼼꼼하게 마무리하여 높은 품질을 보장하는 강점을 가지고 있습니다. 이는 신사업 기획 단계에서는 아이디어를 발산하고, 프로젝트 마감 단계에서는 완성도를 높이는 데 크게 기여할 수 있음을 시사합니다. 다만, 두 역할의 균형을 맞추는 노력이 필요합니다.</p>"
                if (prompt.includes("자소서")) return "지원하신 마케팅 직무는 데이터 분석 역량과 고객 중심 사고가 필수적입니다. 대학 시절, 200명의 학생을 대상으로 설문조사를 진행하고 SPSS 툴을 활용하여 데이터를 분석했던 경험은 고객의 숨은 니즈를 파악하는 저의 강점을 잘 보여줍니다. 이를 통해 도출한 인사이트로 교내 축제 부스 매출을 150% 신장시킨 성공 경험은 귀사의 성과에 직접적으로 기여할 수 있는 저의 잠재력을 증명합니다.";
                if (prompt.includes("면접 질문")) return "우리 회사에 지원한 동기가 무엇인가요?";
                if (prompt.includes("면접 평가")) return JSON.stringify({ overall: "전반적으로 직무에 대한 이해도가 높고 자신의 경험을 잘 연결하여 답변하는 모습이 인상적이었습니다. 다만, 일부 답변에서 STAR 기법을 활용하여 구체적인 성과를 수치적으로 제시한다면 더욱 설득력이 높아질 것입니다.", scores: [85, 90, 75, 80, 85], pros: ["직무 이해도 높음", "논리적인 답변 구조"], cons: ["성과의 구체성 부족"], tip: "자신의 경험을 이야기할 때, '어떤 상황에서(Situation), 어떤 과제가 주어졌고(Task), 어떻게 행동했으며(Action), 그 결과 어떤 성과가 있었는지(Result)'를 수치적으로 명확하게 제시하는 연습을 해보세요.", script: "매출을 높였습니다 -> SNS 채널 분석을 통해 타겟 고객층을 재설정하고, A/B 테스트를 통해 광고 효율을 20% 개선하여 최종적으로 분기 매출을 1,500만원 증대시켰습니다." });
                return `[데모] AI 응답: "${prompt}"`;
            }

            try {
                const payload = { contents: [{ parts: [{ text: prompt }] }] };
                const response = await fetch(API_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                if (!response.ok) {
                    if (response.status === 429 && retryCount > 0) {
                        console.warn(`API 요청 제한. ${delay}ms 후 재시도...`);
                        await new Promise(resolve => setTimeout(resolve, delay));
                        return callGeminiAPI(prompt, retryCount - 1, delay * 2);
                    }
                    throw new Error(`API Error: ${response.statusText}`);
                }
                const result = await response.json();
                const text = result.candidates?.[0]?.content?.parts?.[0]?.text;
                if (!text) throw new Error("API 응답 parsing 실패");
                return text.trim();
            } catch (error) {
                console.error("Gemini API 호출 오류:", error);
                return "AI 응답 생성 중 오류가 발생했습니다.";
            }
        }

        // --- 뷰 관리 ---
        function showView(viewName) {
            dashboardMain.style.display = 'none';
            document.querySelectorAll('.feature-section').forEach(s => s.style.display = 'none');
            
            if (viewName === 'dashboard') {
                dashboardMain.style.display = 'block';
            } else {
                const targetSection = document.getElementById(viewName);
                if (targetSection) targetSection.style.display = 'block';
            }
            window.scrollTo(0, 0);
        }

        // --- 초기화 및 이벤트 리스너 ---
        document.addEventListener('DOMContentLoaded', () => {
            loginForm.addEventListener('submit', (e) => {
                e.preventDefault();
                if (usernameInput.value === 'test1' && passwordInput.value === 'test1') {
                    appState.currentUser = 'test1';
                    loginSection.classList.add('hidden');
                    appSection.classList.remove('hidden');
                    showView('dashboard');
                } else {
                    errorMessage.classList.remove('hidden');
                }
            });

            logoutButton.addEventListener('click', () => {
                appState.currentUser = null;
                appSection.classList.add('hidden');
                loginSection.classList.remove('hidden');
                passwordInput.value = 'test1';
                errorMessage.classList.add('hidden');
            });
            
            homeButton.addEventListener('click', () => {
                const feature1Container = document.getElementById('feature1-section');
                feature1Container.innerHTML = getFeature1HTML(); // 메인 화면으로 돌아갈 때 초기화
                bindFeature1Listeners();
                showView('dashboard');
            });
            
            document.querySelectorAll('.feature-card').forEach(card => {
                card.addEventListener('click', () => {
                    const targetId = card.dataset.target;
                    renderFeaturePage(targetId);
                    showView(targetId);
                });
            });
        });
        
        function renderFeaturePage(pageId) {
            const container = document.getElementById(pageId);
            // 페이지를 처음 로드할 때만 렌더링하도록 수정
            if (pageId === 'feature1-section') {
                container.innerHTML = getFeature1HTML();
                bindFeature1Listeners();
            }
            else if (container.innerHTML.trim() === "") {
                let html = '';
                if (pageId === 'feature2-section') html = getFeature2HTML();
                else if (pageId === 'feature3-section') html = getFeature3HTML();
                else if (pageId === 'feature4-section') html = getFeature4HTML();
                container.innerHTML = html;
                bindEventListeners(pageId);
            }
        }
        
        // --- HTML 템플릿 함수들 ---

        function getFeature1HTML() {
            return `
                <div class="text-center mb-10">
                    <h2 class="text-3xl font-bold">취업은 처음이지?</h2>
                    <p class="text-gray-600 mt-2">자신을 깊이 이해하는 것이 성공적인 취업의 첫걸음입니다. 아래 5가지 단계를 통해 자신을 탐색해보세요.</p>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <div id="f1-card-job" class="f1-main-card bg-white p-6 rounded-lg shadow-md cursor-pointer hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl mb-2">1. 희망 직무/산업</h3>
                        <p class="text-gray-600">나의 커리어 목표와 방향을 설정합니다.</p>
                    </div>
                    <div id="f1-card-wvi" class="f1-main-card bg-white p-6 rounded-lg shadow-md cursor-pointer hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl mb-2">2. 가치관 정립 (WVI)</h3>
                        <p class="text-gray-600">내가 중요하게 생각하는 직업 가치를 찾습니다.</p>
                    </div>
                    <div id="f1-card-big5" class="f1-main-card bg-white p-6 rounded-lg shadow-md cursor-pointer hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl mb-2">3. 성격검사 (Big5)</h3>
                        <p class="text-gray-600">나의 타고난 성격적 강점을 파악합니다.</p>
                    </div>
                    <div id="f1-card-belbin" class="f1-main-card bg-white p-6 rounded-lg shadow-md cursor-pointer hover:shadow-xl transition-shadow">
                        <h3 class="font-bold text-xl mb-2">4. 직무성향 검사 (Belbin)</h3>
                        <p class="text-gray-600">팀 안에서 나의 역할과 시너지를 알아봅니다.</p>
                    </div>
                    <div id="f1-card-experience" class="f1-main-card bg-white p-6 rounded-lg shadow-md cursor-pointer hover:shadow-xl transition-shadow md:col-span-2 lg:col-span-1">
                        <h3 class="font-bold text-xl mb-2">5. 나의 사회 경험</h3>
                        <p class="text-gray-600">흩어져 있는 나의 경험들을 자산으로 만듭니다.</p>
                    </div>
                </div>
            `;
        }

        function getF1JobHTML() {
            return `
                <div class="bg-white p-8 rounded-lg shadow-lg">
                    <h3 class="font-bold text-2xl mb-6">1. 희망 직무/산업 설정</h3>
                    <div class="space-y-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">희망 산업군</label>
                            <select id="f1-industry" class="block w-full text-base border-gray-300 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm rounded-md">
                                <option>IT/인터넷/게임</option><option>미디어/디자인</option><option>마케팅/광고/홍보</option><option>금융/은행/보험</option><option>제조/화학/건설</option><option>서비스/교육/컨설팅</option><option>유통/무역/운송</option><option>의료/제약/바이오</option><option value="custom">기타(직접입력)</option>
                            </select>
                            <input id="f1-industry-custom" type="text" class="hidden mt-2 focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" placeholder="희망 산업군을 직접 입력하세요.">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">희망 직종</label>
                            <select id="f1-job-category" class="block w-full text-base border-gray-300 focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm rounded-md">
                                <option>경영/기획/사무</option><option>마케팅/MD/영업</option><option>IT/개발/데이터</option><option>디자인</option><option>인사/총무/HR</option><option>생산/품질관리</option><option>연구/R&D</option><option value="custom">기타(직접입력)</option>
                            </select>
                             <input id="f1-job-category-custom" type="text" class="hidden mt-2 focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" placeholder="희망 직종을 직접 입력하세요.">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">희망 직무 (최대 3개)</label>
                            <input id="f1-job-duties" type="text" class="focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" placeholder="예: 프론트엔드 개발, UX 기획, 퍼포먼스 마케터">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-1">전공</label>
                            <input id="f1-major" type="text" class="focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-md" placeholder="예: 컴퓨터공학과">
                        </div>
                        <div class="flex justify-end space-x-2">
                           <button id="f1-back-btn" class="bg-gray-500 text-white py-2 px-4 rounded-md hover:bg-gray-600">이전</button>
                           <button id="f1-job-save-btn" class="bg-indigo-600 text-white py-2 px-4 rounded-md hover:bg-indigo-700">저장하기</button>
                        </div>
                    </div>
                </div>`;
        }
        
        function getF1ExperienceHTML() {
            return `
                <div class="bg-white rounded-lg shadow-lg">
                   <div class="p-8">
                        <h3 class="text-2xl font-bold mb-6">5. 나의 사회 경험</h3>
                        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                            <div class="lg:col-span-1 space-y-4">
                                <h4 class="text-xl font-bold">경험 추가하기</h4>
                                <input id="f1-exp-org" type="text" placeholder="조직명 (예: OSS 컴퍼니)" class="w-full rounded-md border-gray-300 placeholder:text-gray-400">
                                <textarea id="f1-exp-tasks" rows="4" placeholder="주요 활동 및 과업 (예: 신규 서비스 UI/UX 개선 프로젝트 참여, 사용자 리서치 및 프로토타입 제작)" class="w-full rounded-md border-gray-300 placeholder:text-gray-400"></textarea>
                                <input id="f1-exp-period" type="text" placeholder="수행 기간 (예: 2024.01 ~ 2024.06)" class="w-full rounded-md border-gray-300 placeholder:text-gray-400">
                                <textarea id="f1-exp-notes" rows="3" placeholder="활동 소감 (예: 실제 사용자의 피드백을 반영하여 서비스를 개선하는 과정에서 뿌듯함을 느꼈고, 협업의 중요성을 배움)" class="w-full rounded-md border-gray-300 placeholder:text-gray-400"></textarea>
                                <button id="f1-add-exp-btn" class="w-full bg-indigo-600 text-white py-2 rounded-md hover:bg-indigo-700">경험 추가</button>
                            </div>
                            <div class="lg:col-span-2">
                                 <h4 class="text-xl font-bold mb-4">나의 경험 목록</h4>
                                 <div id="f1-experience-list" class="space-y-4 max-h-[450px] overflow-y-auto pr-2">
                                    <p class="text-gray-500">아직 추가된 경험이 없습니다.</p>
                                 </div>
                            </div>
                        </div>
                   </div>
                   <div class="bg-gray-50 p-4 flex justify-end">
                        <button id="f1-back-btn" class="bg-gray-500 text-white py-2 px-4 rounded-md hover:bg-gray-600">이전</button>
                   </div>
                </div>
            `;
        }
        
        function getQuizHTML(quizType) {
            const quizzes = {
                wvi: {
                    title: "2. 가치관 정립 (WVI)",
                    description: "Work Values Inventory (WVI) 20문항 검사입니다. 각 문항이 당신에게 얼마나 중요한지 평가해주세요.",
                    questions: [
                        "새로운 기술이나 지식을 배울 수 있는 일", "일의 결과에 대해 정당한 보상을 받는 것", "직업적인 안정성을 보장받는 것", "나의 능력을 충분히 발휘할 수 있는 일", "다른 사람들을 돕고 봉사할 수 있는 일",
                        "동료들과 원만하고 즐겁게 지내는 것", "창의적이고 독창적인 아이디어를 낼 수 있는 일", "자율성을 가지고 스스로 업무를 계획하고 실행하는 것", "사회적으로 인정받고 명예를 얻을 수 있는 일", "다양하고 변화가 있는 일을 하는 것",
                        "나의 신념이나 가치관에 따라 일하는 것", "분명하고 체계적인 절차에 따라 일하는 것", "승진이나 발전 가능성이 높은 일", "리더로서 팀이나 조직을 이끌어 나가는 것", "일과 삶의 균형(워라밸)을 유지하는 것",
                        "미적으로 아름답거나 조화로운 것을 만들어내는 일", "경제적으로 높은 수입을 얻는 것", "위험을 감수하고 도전적인 과업을 수행하는 것", "편안하고 스트레스가 적은 환경에서 일하는 것", "사회에 긍정적인 영향을 미칠 수 있는 일"
                    ],
                },
                big5: {
                    title: "3. 성격검사 (Big5)",
                    description: "Big5 성격 30문항 검사입니다. 각 문항이 자신을 얼마나 잘 설명하는지 평가해주세요.",
                    questions: [
                        // 성실성 (6)
                        "나는 계획을 세우고 그에 따라 행동하는 편이다.", "나는 맡은 일은 끝까지 책임지고 완수한다.", "나는 체계적이고 꼼꼼하게 일 처리를 한다.", "나는 충동적으로 행동하기보다 신중하게 결정한다.", "나는 주변을 항상 깨끗하게 정돈해 둔다.", "나는 정해진 규칙이나 절차를 잘 따르는 편이다.",
                        // 외향성 (6)
                        "나는 다른 사람들과 어울리는 것을 좋아한다.", "나는 대화에 적극적으로 참여하고 나 자신을 잘 표현한다.", "나는 새로운 사람들을 만나는 것이 즐겁다.", "나는 혼자 있기보다 다른 사람들과 함께 있을 때 에너지를 얻는다.", "나는 주목받는 것을 즐기는 편이다.", "나는 낙관적이고 긍정적인 태도를 가지고 있다.",
                        // 개방성 (6)
                        "나는 상상력이 풍부하고 창의적인 아이디어를 내는 것을 좋아한다.", "나는 새로운 경험이나 지식에 대해 호기심이 많다.", "나는 예술이나 미적인 것에 관심이 많다.", "나는 추상적이거나 철학적인 생각에 잠기는 것을 즐긴다.", "나는 변화를 두려워하지 않고 새로운 것을 시도하는 것을 좋아한다.", "나는 다양한 가치관이나 문화를 존중한다.",
                        // 우호성 (6)
                        "나는 다른 사람들에게 친절하고 동정심이 많다.", "나는 다른 사람을 돕는 것에서 보람을 느낀다.", "나는 다른 사람의 의견을 존중하고 잘 수용하는 편이다.", "나는 갈등을 피하고 조화로운 관계를 유지하려고 노력한다.", "나는 다른 사람을 신뢰하고 협조적으로 행동한다.", "나는 겸손하고 이타적인 태도를 가지고 있다.",
                        // 신경성(정서적 불안정성) (6)
                        "나는 걱정이나 불안을 자주 느끼는 편이다.", "나는 사소한 일에도 쉽게 스트레스를 받는다.", "나는 감정 기복이 심한 편이다.", "나는 우울하거나 슬픈 감정을 자주 느낀다.", "나는 다른 사람의 시선을 많이 의식한다.", "나는 스트레스 상황에서 쉽게 평정심을 잃는다."
                    ],
                },
                belbin: {
                    title: "4. 직무성향 검사 (Belbin)",
                    description: "Belbin Team Role 18문항 검사입니다. 각 문항에 대해 자신과 가장 가깝다고 생각하는 행동 하나를 선택해주세요.",
                    questions: [
                        // 각 문항은 실제 Belbin 검사의 의도를 단순화한 것입니다.
                        { q: "팀에 기여할 때, 나는 주로...", a: ["새로운 아이디어나 가능성을 제시한다 (자원탐색가)", "논리적으로 분석하고 객관적인 판단을 내린다 (평가자)", "팀의 목표를 명확히 하고 방향을 제시한다 (조정자)"] },
                        { q: "팀 회의에서 나의 역할은...", a: ["다양한 의견을 조율하고 합의를 이끌어낸다 (팀워크촉진자)", "실행 가능한 계획을 세우고 역할을 분배한다 (실행자)", "복잡한 아이디어를 명확하게 설명하고 공유한다 (전문가)"] },
                        { q: "프로젝트 진행 중 어려움이 생기면...", a: ["마감 기한을 맞추기 위해 팀원들을 독려한다 (추진자)", "문제의 원인을 파악하고 해결책을 모색한다 (지략가)", "세부 사항을 꼼꼼히 검토하여 오류를 찾아낸다 (완결자)"] },
                        { q: "나는 팀에서 ... 라는 말을 듣는다.", a: ["'긍정적이고 사교적이다' (자원탐색가)", "'냉철하고 분석적이다' (평가자)", "'목표 지향적이고 결단력 있다' (조정자)"] },
                        { q: "나는 ... 할 때 가장 큰 만족을 느낀다.", a: ["'팀의 화합과 협력을 이끌어낼 때' (팀워크촉진자)", "'계획이 순조롭게 실행되는 것을 볼 때' (실행자)", "'나의 전문 지식으로 팀에 기여할 때' (전문가)"] },
                        { q: "나의 약점은 때로 ... 이다.", a: ["'지나치게 완벽을 추구하는 것' (완결자)", "'새로운 아이디어에 쉽게 흥미를 잃는 것' (자원탐색가)", "'다른 사람의 감정을 헤아리지 못하는 것' (평가자)"] },
                        // 추가 12문항 (위 6개 패턴 반복)
                        { q: "팀 프로젝트를 시작할 때 나는...", a: ["외부 네트워크를 활용해 유용한 정보를 가져온다 (자원탐색가)", "프로젝트의 장단점을 신중하게 검토한다 (평가자)", "팀의 강점을 파악하고 역할을 부여한다 (조정자)"] },
                        { q: "팀의 의사결정 과정에서 나는...", a: ["갈등을 중재하고 팀 분위기를 부드럽게 만든다 (팀워크촉진자)", "아이디어를 구체적인 실행 단계로 전환한다 (실행자)", "특정 분야에 대한 깊이 있는 지식을 제공한다 (전문가)"] },
                        { q: "나는 ... 상황에서 능력을 발휘한다.", a: ["압박감 속에서 결과를 만들어내야 할 때 (추진자)", "기존에 없던 창의적인 해결책이 필요할 때 (지략가)", "최종 결과물의 품질을 점검해야 할 때 (완결자)"] },

                        { q: "동료들은 나를 ... 사람으로 생각한다.", a: ["'에너지가 넘치고 외향적이다' (자원탐색가)", "'이성적이고 객관적이다' (평가자)", "'성숙하고 자신감 있다' (조정자)"] },
                        { q: "나에게 중요한 것은 ... 이다.", a: ["'팀원들과의 긍정적인 관계' (팀워크촉진자)", "'효율적이고 체계적인 업무 처리' (실행자)", "'나의 전문성을 인정받는 것' (전문가)"] },
                        { q: "내가 개선해야 할 점은 ... 이다.", a: ["'세부 사항에 대한 관심 부족' (자원탐색가)", "'지나치게 비판적인 태도' (평가자)", "'다른 사람에게 일을 위임하는 것' (조정자)"] },

                        { q: "새로운 프로젝트 기회가 생겼을 때 나는...", a: ["열정적으로 기회를 탐색하고 가능성을 찾는다 (자원탐색가)", "모든 옵션을 신중하게 평가하여 최선을 선택한다 (평가자)", "팀의 목표 달성을 위해 사람들을 조직한다 (조정자)"] },
                        { q: "팀 내 갈등 상황에서 나는...", a: ["상대방의 입장을 듣고 공감하며 중재한다 (팀워크촉진자)", "문제 해결을 위한 실용적인 시스템을 제안한다 (실행자)", "사실에 기반한 데이터를 제공하여 논의를 돕는다 (전문가)"] },
                        { q: "나는 ... 할 때 스트레스를 받는다.", a: ["'진행이 더디고 장애물이 많을 때' (추진자)", "'틀에 박힌 방식으로만 일해야 할 때' (지략가)", "'마감 직전 실수가 발견되었을 때' (완결자)"] },

                        { q: "사람들은 나에게 ... 조언을 구한다.", a: ["'새로운 트렌드나 정보에 대해' (자원탐색가)", "'중요한 결정에 대한 객관적인 의견' (평가자)", "'팀 운영이나 리더십에 대해' (조정자)"] },
                        { q: "업무를 할 때 나는 ...을 선호한다.", a: ["'팀원들과 협력하여 시너지를 내는 것' (팀워크촉진자)", "'정리된 계획에 따라 꾸준히 실행하는 것' (실행자)", "'나의 전문 분야에 깊이 파고드는 것' (전문가)"] },
                        { q: "나는 가끔 ... 경향이 있다.", a: ["'다른 사람을 너무 밀어붙이는 것' (추진자)", "'현실과 동떨어진 생각을 하는 것' (지략가)", "'사소한 것에 지나치게 걱정하는 것' (완결자)"] },
                    ],
                }
            };

            const quizData = quizzes[quizType];
            let questionsHTML = '';
            if (quizType === 'belbin') {
                 questionsHTML = quizData.questions.map((item, index) => `
                    <div class="mb-6 p-4 border rounded-md">
                        <p class="font-medium mb-3">${index + 1}. ${item.q}</p>
                        <div class="space-y-2">
                            ${item.a.map((ans, ans_idx) => `
                                <label class="block p-3 rounded-md cursor-pointer quiz-option border border-gray-200">
                                    <input type="radio" name="q${index}" value="${ans.match(/\((.*?)\)/)[1]}" class="mr-2">${ans.replace(/\s\(.*\)/, '')}
                                </label>
                            `).join('')}
                        </div>
                    </div>
                `).join('');
            } else {
                 questionsHTML = quizData.questions.map((q, index) => `
                    <div class="mb-4 p-4 border rounded-md">
                        <p class="font-medium mb-3">${index + 1}. ${q}</p>
                        <div class="flex justify-around items-center text-sm text-gray-600">
                            <span>전혀 그렇지 않다</span>
                            <div class="flex space-x-2 sm:space-x-4">
                                <label><input type="radio" name="q${index}" value="1" class="mx-1"></label>
                                <label><input type="radio" name="q${index}" value="2" class="mx-1"></label>
                                <label><input type="radio" name="q${index}" value="3" class="mx-1"></label>
                                <label><input type="radio" name="q${index}" value="4" class="mx-1"></label>
                                <label><input type="radio" name="q${index}" value="5" class="mx-1"></label>
                            </div>
                            <span>매우 그렇다</span>
                        </div>
                    </div>
                `).join('');
            }
            
            return `
                <div class="bg-white p-8 rounded-lg shadow-lg">
                    <h3 class="font-bold text-2xl mb-2">${quizData.title}</h3>
                    <p class="text-gray-600 mb-8">${quizData.description}</p>
                    <form id="f1-quiz-form" data-quiz-type="${quizType}">
                        ${questionsHTML}
                        <div class="flex justify-end space-x-2 mt-8">
                            <button type="button" id="f1-back-btn" class="bg-gray-500 text-white py-2 px-4 rounded-md hover:bg-gray-600">이전</button>
                            <button type="submit" class="bg-indigo-600 text-white py-2 px-4 rounded-md hover:bg-indigo-700">결과 보기</button>
                        </div>
                    </form>
                </div>`;
        }
        
        function getResultHTML(quizType, result) {
            const titles = { wvi: '직업 가치관(WVI) 결과', big5: '성격(Big5) 결과', belbin: '팀 역할(Belbin) 결과' };
            return `
                <div id="f1-result-container" class="bg-white p-8 rounded-lg shadow-lg">
                    <h3 class="font-bold text-2xl mb-6 text-center">${titles[quizType]} 리포트</h3>
                    <div id="f1-loader" class="flex justify-center my-8"><div class="loader"></div></div>
                    <div id="f1-result-content" class="prose max-w-none hidden">
                        ${result}
                    </div>
                    <div class="flex justify-end space-x-2 mt-8">
                        <button id="f1-back-btn" class="bg-gray-500 text-white py-2 px-4 rounded-md hover:bg-gray-600">이전</button>
                        <button id="f1-download-btn" class="bg-teal-500 text-white py-2 px-4 rounded-md hover:bg-teal-600 hidden">HTML로 저장</button>
                    </div>
                </div>`;
        }

        // --- 기능별 HTML (Feature 2, 3, 4) ---
        function getFeature2HTML() { /* 기존과 동일 */ return `
                <h2 class="text-3xl font-bold mb-2">나만의 Success Story 만들기</h2>
                <p class="text-gray-600 mb-8">AI가 당신의 경험을 바탕으로 매력적인 자소서를 만들어 드립니다. 아래 옵션을 설정하고 시작해보세요.</p>
                <div class="bg-white p-6 rounded-lg shadow mb-8">
                    <h3 class="font-bold text-xl mb-6">자소서 생성 옵션</h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div>
                            <label class="block text-sm font-medium text-gray-700">글자수</label>
                            <select id="f2-char-count" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                                <option>500자 이내</option><option>1000자 이내</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700">작성 스타일</label>
                             <select id="f2-style" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                                <option>서술식</option><option>개조식</option>
                            </select>
                        </div>
                        <div class="md:col-span-2">
                             <label class="block text-sm font-medium text-gray-700">자소서 문항</label>
                             <select id="f2-question-select" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50">
                                <option value="">선택하세요</option>
                                <option>성장 과정을 기술하시오.</option>
                                <option>지원 직무에 대한 강점과 약점을 기술하시오.</option>
                                <option>팀워크를 발휘하여 성과를 낸 경험을 기술하시오.</option>
                                <option>갈등을 해결한 경험에 대해 기술하시오.</option>
                                <option>창의적인 아이디어를 제시하여 문제를 해결한 경험을 기술하시오.</option>
                                <option>가장 도전적이었던 경험과 그를 통해 배운 점을 기술하시오.</option>
                                <option>지원 동기와 입사 후 포부를 기술하시오.</option>
                                <option>자신의 가치관에 대해 기술하시오.</option>
                                <option>리더십을 발휘한 경험에 대해 기술하시오.</option>
                                <option>실패를 극복한 경험에 대해 기술하시오.</option>
                                <option value="custom">자소서 문항 직접 입력</option>
                            </select>
                        </div>
                        <div id="f2-custom-question-wrapper" class="md:col-span-2 hidden">
                             <input id="f2-custom-question-input" type="text" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm" placeholder="자소서 문항을 직접 입력하세요.">
                        </div>
                    </div>
                     <button id="f2-generate-btn" class="mt-6 w-full bg-indigo-600 text-white py-2 rounded-md hover:bg-indigo-700 font-bold">자소서 생성하기 (최대 3개)</button>
                </div>
                <div id="f2-loader" class="hidden justify-center my-4"><div class="loader"></div></div>
                <div id="f2-result-container" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
            `;}
        function getFeature3HTML() { /* 기존과 동일 */ return `
                <h2 class="text-3xl font-bold mb-2">면접 시뮬레이션</h2>
                <p class="text-gray-600 mb-8">실전과 같은 AI 면접을 통해 자신감을 키워보세요.</p>
                <div id="f3-setup-screen">
                    <div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="font-bold text-xl mb-6">면접 환경 설정</h3>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                           <div><label class="block text-sm font-medium text-gray-700">면접관 스타일</label><select id="f3-interviewer-style" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm"><option>논리적이고 날카로운</option><option>감성적이고 공감해주는</option><option>다소 압박하는</option></select></div>
                            <div><label class="block text-sm font-medium text-gray-700">질문 스타일</label><select id="f3-question-style" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm"><option>짧고 간결한 질문</option><option>길고 상세한 질문</option></select></div>
                            <div><label class="block text-sm font-medium text-gray-700">꼬리 질문</label><select id="f3-followup-style" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm"><option value="yes">있음</option><option value="no">없음</option></select></div>
                           <div><label class="block text-sm font-medium text-gray-700">면접 방식</label><select id="f3-type" class="mt-1 block w-full rounded-md border-gray-300 shadow-sm"><option value="text">텍스트 면접</option><option value="voice" disabled>음성 면접 (준비중)</option></select></div>
                        </div>
                        <button id="f3-start-btn" class="mt-6 w-full bg-indigo-600 text-white py-2 rounded-md hover:bg-indigo-700 font-bold">시뮬레이션 시작</button>
                    </div>
                </div>
                <div id="f3-simulation-screen" class="hidden"><div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="font-bold text-xl mb-4">AI 면접 진행중...</h3>
                        <div id="f3-interview-window" class="h-96 overflow-y-auto p-4 bg-gray-50 rounded-md border mb-4 space-y-4"></div>
                        <div class="flex">
                            <input id="f3-interview-input" type="text" class="flex-grow focus:ring-indigo-500 focus:border-indigo-500 block w-full shadow-sm sm:text-sm border-gray-300 rounded-l-md" placeholder="답변을 입력하세요...">
                            <button id="f3-interview-send-btn" class="bg-indigo-600 text-white px-4 py-2 rounded-r-md hover:bg-indigo-700">답변 제출</button>
                        </div>
                         <button id="f3-end-btn" class="mt-4 w-full bg-red-600 text-white py-2 rounded-md hover:bg-red-700">면접 종료</button>
                </div></div>
                <div id="f3-result-screen" class="hidden"><div class="bg-white p-6 rounded-lg shadow">
                        <h3 class="font-bold text-xl mb-4 text-center">AI 면접 결과 보고서</h3>
                        <div id="f3-result-loader" class="hidden justify-center my-4"><div class="loader"></div></div>
                        <div id="f3-result-content" class="hidden">
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div class="p-4 border rounded-md"><h4 class="font-bold mb-2">종합 평가</h4><p id="f3-overall-evaluation" class="text-gray-700"></p></div>
                                <div class="p-4 border rounded-md flex justify-center items-center"><div class="w-full h-64"><canvas id="f3-radar-chart"></canvas></div></div>
                                <div class="p-4 border rounded-md"><h4 class="font-bold mb-2">장점 분석</h4><ul id="f3-pros" class="list-disc list-inside text-green-600"></ul></div>
                                 <div class="p-4 border rounded-md"><h4 class="font-bold mb-2">보완점 분석</h4><ul id="f3-cons" class="list-disc list-inside text-yellow-600"></ul></div>
                                <div class="md:col-span-2 p-4 border rounded-md bg-indigo-50"><h4 class="font-bold mb-2 text-indigo-800">합격을 위한 Tip</h4><p id="f3-tip" class="text-indigo-700"></p></div>
                                <div class="md:col-span-2 p-4 border rounded-md"><h4 class="font-bold mb-2">스크립트 교정 예시</h4><p id="f3-script" class="text-gray-700 bg-gray-100 p-2 rounded"></p></div>
                            </div>
                            <button id="f3-retry-btn" class="mt-6 w-full bg-indigo-600 text-white py-2 rounded-md hover:bg-indigo-700">다시하기</button>
                </div></div></div>`;}
        function getFeature4HTML() { /* 기존과 동일. 단, 개인 경험 관리는 Feature 1로 이동함 */ return `
                 <h2 class="text-3xl font-bold mb-8">개인 경력 관리</h2>
                 <p class="text-gray-600 mb-4">'취업은 처음이지?' 메뉴에서 입력한 나의 경험/역량 데이터를 이곳에서 확인할 수 있습니다. 최신 트렌드를 확인하며 경쟁력을 높여보세요.</p>
                 <div class="bg-white rounded-lg shadow">
                    <div class="border-b border-gray-200">
                        <nav id="f4-tabs" class="-mb-px flex space-x-8" aria-label="Tabs">
                            <button data-tab="experience" class="f4-tab-btn whitespace-nowrap py-4 px-1 border-b-2 font-medium text-sm border-indigo-500 text-indigo-600">나의 경험/역량</button>
                            <button data-tab="trends" class="f4-tab-btn whitespace-nowrap py-4 px-1 border-b-2 font-medium text-sm border-transparent text-gray-500 hover:text-gray-700 hover:border-gray-300">산업/직무 트렌드</button>
                        </nav>
                    </div>
                    <div id="f4-tab-content" class="p-6">
                        <div id="f4-experience-content" class="f4-tab-panel">
                             <h3 class="text-xl font-bold mb-4">나의 경험 목록</h3>
                             <div id="f4-experience-list" class="space-y-4 max-h-96 overflow-y-auto pr-2">
                                <p class="text-gray-500">아직 추가된 경험이 없습니다.</p>
                             </div>
                            <div class="mt-8">
                                <h3 class="text-xl font-bold mb-4">나의 성장 그래프 (역량)</h3>
                                <div class="h-64"><canvas id="f4-growth-chart"></canvas></div>
                            </div>
                        </div>
                        <div id="f4-trends-content" class="f4-tab-panel hidden">
                            <h3 class="text-xl font-bold mb-4">최신 산업/직무 트렌드</h3>
                            <div id="f4-trends-list" class="space-y-4"></div>
                        </div>
                    </div>
                 </div>
            `;}

        // --- Big5 결과 생성 (AI 호출 없이) ---
        function generateBig5Report(scores) {
            const dimensions = {
                C: { name: '성실성(Conscientiousness)', score: scores.C, desc: scores.C > 18 ? '매우 체계적이고 책임감이 강하며, 목표 지향적인 성향을 보입니다. 스스로 높은 기준을 설정하고 이를 달성하기 위해 꾸준히 노력합니다. 계획적이고 꼼꼼하여 신뢰를 주는 타입입니다.' : '비교적 자유롭고 즉흥적인 성향을 보입니다. 엄격한 계획보다는 상황에 따라 유연하게 대처하는 것을 선호하며, 때로는 충동적인 결정을 내리기도 합니다. 틀에 얽매이지 않는 자유로운 사고가 장점입니다.' },
                E: { name: '외향성(Extraversion)', score: scores.E, desc: scores.E > 18 ? '사교적이고 활동적이며, 다른 사람들과 함께 있을 때 에너지를 얻습니다. 대화를 주도하고 자신을 표현하는 데 능숙하며, 폭넓은 대인 관계를 즐깁니다. 긍정적이고 열정적인 태도를 가집니다.' : '내향적이고 신중하며, 혼자만의 시간을 통해 에너지를 충전합니다. 소수의 깊은 관계를 선호하며, 말수가 적고 관찰력이 뛰어납니다. 차분하고 사려 깊은 태도가 장점입니다.' },
                O: { name: '개방성(Openness to Experience)', score: scores.O, desc: scores.O > 18 ? '상상력이 풍부하고 지적 호기심이 높습니다. 새로운 경험, 아이디어, 가치에 대해 개방적인 태도를 보이며, 예술이나 추상적인 개념에 대한 관심이 많습니다. 창의적이고 독창적인 사고를 합니다.' : '현실적이고 실용적인 성향을 보입니다. 익숙하고 검증된 방식을 선호하며, 추상적인 개념보다는 구체적인 사실에 더 집중합니다. 전통적인 가치를 중시하며, 일관성과 안정을 추구합니다.' },
                A: { name: '우호성(Agreeableness)', score: scores.A, desc: scores.A > 18 ? '이타적이고 공감 능력이 뛰어나며, 다른 사람들과 조화로운 관계를 유지하는 것을 중요하게 생각합니다. 친절하고 협조적이며, 다른 사람을 신뢰하는 경향이 있습니다. 팀워크에 강점을 보입니다.' : '자신의 의견을 솔직하게 표현하고, 경쟁적인 상황에서 능력을 발휘합니다. 때로는 비판적이거나 회의적인 시각을 보이기도 하며, 객관적인 사실과 논리를 중시합니다. 독립적이고 분석적인 태도가 장점입니다.' },
                N: { name: '신경성(Neuroticism, 정서적 안정성 반대)', score: scores.N, desc: scores.N > 18 ? '다양한 감정을 풍부하게 느끼며, 스트레스 상황에 민감하게 반응하는 경향이 있습니다. 걱정이나 불안을 자주 느끼지만, 이는 위험을 미리 감지하고 대비하는 신중함으로 이어질 수 있습니다. 감수성이 예민합니다.' : '정서적으로 안정되어 있고, 스트레스 상황에서도 침착함을 유지합니다. 걱정이나 불안을 잘 느끼지 않으며, 대체로 차분하고 느긋한 태도를 보입니다. 위기 상황에서 높은 회복탄력성을 보입니다.' }
            };

            let reportHTML = `
                <p class="mb-6">Big5 성격 검사는 개인의 성격을 5가지 주요 차원으로 나누어 이해하는 모델입니다. 각 차원은 개인의 사고, 감정, 행동 패턴을 설명하며, 자신의 강점과 보완점을 파악하는 데 도움을 줍니다.</p>
                <div class="space-y-6">
            `;
            for (const key in dimensions) {
                const dim = dimensions[key];
                const scorePercentage = (dim.score / 30) * 100;
                reportHTML += `
                    <div class="p-4 border rounded-md">
                        <h4 class="text-xl font-bold">${dim.name}</h4>
                        <div class="w-full bg-gray-200 rounded-full h-2.5 my-2">
                            <div class="bg-indigo-600 h-2.5 rounded-full" style="width: ${scorePercentage}%"></div>
                        </div>
                        <p class="text-sm text-gray-700">점수: ${dim.score}/30</p>
                        <p class="mt-2">${dim.desc}</p>
                    </div>
                `;
            }
            reportHTML += `</div><h4 class="text-xl font-bold mt-8 mb-4">종합 요약</h4>`;
            
            const sorted = Object.values(dimensions).sort((a,b) => b.score - a.score);
            const highest = sorted[0];
            const lowest = sorted[4];
            
            reportHTML += `<p>당신의 성격에서 가장 두드러지는 특성은 <strong>'${highest.name}'</strong>입니다. ${highest.desc.split('.')[0]}. 반면, <strong>'${lowest.name}'</strong> 특성은 상대적으로 덜 나타나는 편입니다. 이러한 성격 특성을 이해하고 자신에게 맞는 직무와 환경을 탐색하는 것이 중요합니다. 예를 들어, 높은 '${highest.name}'은 ${highest.name === '성실성' ? '체계적인 프로젝트 관리' : highest.name === '외향성' ? '고객 응대나 영업' : highest.name === '개방성' ? '창의적인 기획이나 연구' : highest.name === '우호성' ? '팀 협업이나 고객 지원' : '예술이나 상담 분야'}에서 강점으로 작용할 수 있습니다.</p>`;

            return reportHTML;
        }

        // --- 이벤트 리스너 바인딩 ---
        function bindFeature1Listeners() {
            const container = document.getElementById('feature1-section');
            
            const resetToMain = () => {
                container.innerHTML = getFeature1HTML();
                bindFeature1Listeners();
            };
            
            // 메인 화면 카드 클릭 이벤트
            const cardJob = document.getElementById('f1-card-job');
            if(cardJob) cardJob.onclick = () => {
                container.innerHTML = getF1JobHTML();
                document.getElementById('f1-back-btn').onclick = resetToMain;
                
                // 직무/산업 저장 로직
                document.getElementById('f1-job-save-btn').onclick = () => {
                    const industrySelect = document.getElementById('f1-industry');
                    const jobCategorySelect = document.getElementById('f1-job-category');
                    appState.feature1Data.jobInfo = {
                        industry: industrySelect.value === 'custom' ? document.getElementById('f1-industry-custom').value : industrySelect.value,
                        jobCategory: jobCategorySelect.value === 'custom' ? document.getElementById('f1-job-category-custom').value : jobCategorySelect.value,
                        jobDuties: document.getElementById('f1-job-duties').value,
                        major: document.getElementById('f1-major').value
                    };
                    alert('저장되었습니다!');
                    // TODO: [데이터 저장] 사용자의 희망 직무 정보
                    resetToMain();
                };
                // 직접입력 input 토글
                industrySelect.onchange = (e) => document.getElementById('f1-industry-custom').classList.toggle('hidden', e.target.value !== 'custom');
                jobCategorySelect.onchange = (e) => document.getElementById('f1-job-category-custom').classList.toggle('hidden', e.target.value !== 'custom');
            };

            const cardWvi = document.getElementById('f1-card-wvi');
            if(cardWvi) cardWvi.onclick = () => showQuiz('wvi');

            const cardBig5 = document.getElementById('f1-card-big5');
            if(cardBig5) cardBig5.onclick = () => showQuiz('big5');

            const cardBelbin = document.getElementById('f1-card-belbin');
            if(cardBelbin) cardBelbin.onclick = () => showQuiz('belbin');

            const cardExperience = document.getElementById('f1-card-experience');
            if(cardExperience) cardExperience.onclick = () => {
                container.innerHTML = getF1ExperienceHTML();
                document.getElementById('f1-back-btn').onclick = resetToMain;
                updateExperienceList(); // 기존 목록 렌더링
                // 경험 추가 로직
                document.getElementById('f1-add-exp-btn').onclick = () => {
                     const newExp = {
                        org: document.getElementById('f1-exp-org').value,
                        tasks: document.getElementById('f1-exp-tasks').value,
                        period: document.getElementById('f1-exp-period').value,
                        notes: document.getElementById('f1-exp-notes').value,
                    };
                    if (!newExp.org || !newExp.tasks) {
                        alert("조직명과 주요 활동은 필수 항목입니다.");
                        return;
                    }
                    appState.feature1Data.socialExperiences.push(newExp);
                    updateExperienceList();
                    // 입력 필드 초기화
                    document.getElementById('f1-exp-org').value = '';
                    document.getElementById('f1-exp-tasks').value = '';
                    document.getElementById('f1-exp-period').value = '';
                    document.getElementById('f1-exp-notes').value = '';
                    // TODO: [데이터 저장] 사용자의 사회 경험
                };
            };
            
            const updateExperienceList = () => {
                const listDiv = document.getElementById('f1-experience-list');
                if(!listDiv) return;
                const experiences = appState.feature1Data.socialExperiences;
                if(experiences.length === 0) {
                    listDiv.innerHTML = `<p class="text-gray-500">아직 추가된 경험이 없습니다.</p>`;
                    return;
                }
                listDiv.innerHTML = experiences.map((exp, index) => `
                    <div class="p-4 border rounded-md bg-gray-50">
                        <h5 class="font-bold">${exp.org} <span class="text-sm font-normal text-gray-500">(${exp.period})</span></h5>
                        <p class="text-gray-800 mt-2"><strong class="font-semibold text-indigo-700">주요 활동:</strong><br>${exp.tasks.replace(/\n/g, '<br>')}</p>
                        <p class="text-gray-800 mt-2"><strong class="font-semibold text-indigo-700">소감:</strong><br>${exp.notes.replace(/\n/g, '<br>')}</p>
                    </div>
                `).join('');
            };

            const showQuiz = (quizType) => {
                container.innerHTML = getQuizHTML(quizType);
                document.getElementById('f1-back-btn').onclick = resetToMain;
                const form = document.getElementById('f1-quiz-form');
                form.onsubmit = (e) => {
                    e.preventDefault();
                    handleQuizSubmit(quizType, new FormData(form));
                };
            };
            
            const handleQuizSubmit = async (quizType, formData) => {
                const answers = {};
                let questionCount = 0;
                if(quizType === 'belbin') questionCount = 18;
                else if(quizType === 'big5') questionCount = 30;
                else if(quizType === 'wvi') questionCount = 20;

                // 모든 문항이 체크되었는지 확인
                if (Array.from(formData.keys()).length < questionCount) {
                    alert("모든 문항에 답변해주세요.");
                    return;
                }
                
                formData.forEach((value, key) => answers[key] = value);

                container.innerHTML = getResultHTML(quizType);
                document.getElementById('f1-back-btn').onclick = resetToMain;
                
                let reportContent = '';
                if (quizType === 'big5') {
                    const scores = { C: 0, E: 0, O: 0, A: 0, N: 0 };
                    for(let i=0; i<6; i++) scores.C += parseInt(answers[`q${i}`]);
                    for(let i=6; i<12; i++) scores.E += parseInt(answers[`q${i}`]);
                    for(let i=12; i<18; i++) scores.O += parseInt(answers[`q${i}`]);
                    for(let i=18; i<24; i++) scores.A += parseInt(answers[`q${i}`]);
                    for(let i=24; i<30; i++) scores.N += parseInt(answers[`q${i}`]);
                    reportContent = generateBig5Report(scores);
                    appState.feature1Data.big5Result = reportContent;
                } else if (quizType === 'wvi') {
                    const prompt = `취업 준비생의 WVI(직업 가치관) 검사 결과입니다. 각 20개 문항에 대해 1~5점으로 응답했습니다. 결과를 분석하여 어떤 가치를 중요하게 생각하는지, 어떤 직무/산업에 어울리는지 상세하고 전문적인 종합 리포트를 HTML 형식으로 생성해주세요. 결과: ${JSON.stringify(answers)}`;
                    reportContent = await callGeminiAPI(prompt);
                    appState.feature1Data.wviResult = reportContent;
                } else if (quizType === 'belbin') {
                    const roleCounts = {};
                    Object.values(answers).forEach(role => {
                        roleCounts[role] = (roleCounts[role] || 0) + 1;
                    });
                     const prompt = `취업 준비생의 Belbin 팀 역할 선호도 검사 결과입니다. 각 역할별 선택 횟수는 다음과 같습니다: ${JSON.stringify(roleCounts)}. 이 결과를 바탕으로 개인의 주요 팀 역할과 부차적 역할은 무엇인지, 강점과 잠재적 약점은 무엇인지, 어떤 팀 환경에서 시너지를 낼 수 있는지 상세하고 전문적인 종합 리포트를 HTML 형식으로 생성해주세요.`;
                    reportContent = await callGeminiAPI(prompt);
                    appState.feature1Data.belbinResult = reportContent;
                }
                
                // TODO: [데이터 저장] 각 검사 결과
                
                const loader = document.getElementById('f1-loader');
                const resultContentDiv = document.getElementById('f1-result-content');
                const downloadBtn = document.getElementById('f1-download-btn');
                
                loader.style.display = 'none';
                resultContentDiv.innerHTML = reportContent;
                resultContentDiv.classList.remove('hidden');
                downloadBtn.classList.remove('hidden');
                
                downloadBtn.onclick = () => {
                    const title = document.querySelector('#f1-result-container h3').innerText;
                    const content = resultContentDiv.innerHTML;
                    const blob = new Blob([`<html><head><meta charset="UTF-8"><title>${title}</title><style>body{font-family:sans-serif;line-height:1.6;padding:20px;}h1,h3,h4{color:#333;}div{border:1px solid #eee;padding:15px;margin-bottom:15px;border-radius:8px;}</style></head><body>${content}</body></html>`], { type: 'text/html' });
                    const link = document.createElement('a');
                    link.href = URL.createObjectURL(blob);
                    link.download = `OSS_${quizType.toUpperCase()}_결과리포트.html`;
                    link.click();
                };
            };
        }
        
        let interviewChatHistory = [];
        let f3RadarChart = null;
        let f4GrowthChart = null;

        function bindEventListeners(pageId) {
            // Feature 2
            if (pageId === 'feature2-section') {
                const customQuestionWrapper = document.getElementById('f2-custom-question-wrapper');
                document.getElementById('f2-question-select').onchange = (e) => {
                    customQuestionWrapper.classList.toggle('hidden', e.target.value !== 'custom');
                };
                document.getElementById('f2-generate-btn').onclick = async () => {
                    if (appState.feature2Data.generatedCount >= 3) {
                        alert("자소서는 최대 3개까지 생성할 수 있습니다."); return;
                    }
                    const loader = document.getElementById('f2-loader');
                    loader.style.display = 'flex';
                    const charCount = document.getElementById('f2-char-count').value;
                    const style = document.getElementById('f2-style').value;
                    let question = document.getElementById('f2-question-select').value;
                    if (question === 'custom') {
                        question = document.getElementById('f2-custom-question-input').value;
                    }
                    if (!question) {
                        alert("자소서 문항을 선택하거나 입력해주세요.");
                        loader.style.display = 'none'; return;
                    }

                    // feature1에서 수집한 모든 정보를 프롬프트에 활용
                    const userInfo = JSON.stringify(appState.feature1Data);
                    const prompt = `취업 준비생의 자기분석 데이터(${userInfo})를 바탕으로, 다음 자소서 문항에 대해 ${charCount}, ${style}으로 매우 매력적이고 구체적인 자소서를 작성해줘. 문항: "${question}"`;
                    const result = await callGeminiAPI(prompt);

                    appState.feature2Data.generatedCount++;
                    const resultContainer = document.getElementById('f2-result-container');
                    const newResultId = `f2-result-${appState.feature2Data.generatedCount}`;
                    
                    const resultCard = document.createElement('div');
                    resultCard.className = "bg-white p-4 rounded-lg shadow";
                    resultCard.innerHTML = `
                        <h4 class="font-bold mb-2 break-all">결과 ${appState.feature2Data.generatedCount}: ${question}</h4>
                        <textarea id="${newResultId}" class="w-full h-64 border rounded-md p-2">${result}</textarea>
                        <button data-target="${newResultId}" class="f2-download-btn mt-2 w-full bg-teal-500 text-white py-2 rounded-md hover:bg-teal-600">HTML로 다운로드</button>
                    `;
                    resultContainer.appendChild(resultCard);
                    loader.style.display = 'none';
                    document.querySelectorAll('.f2-download-btn').forEach(btn => {
                        btn.onclick = (e) => {
                            const targetId = e.target.dataset.target;
                            const content = document.getElementById(targetId).value;
                            const blob = new Blob([`<html><head><meta charset="UTF-8"></head><body><pre>${content}</pre></body></html>`], { type: 'text/html' });
                            const link = document.createElement('a');
                            link.href = URL.createObjectURL(blob);
                            link.download = `OSS_자소서_${targetId}.html`;
                            link.click();
                        }
                    });
                };
            }
            // Feature 3
            if (pageId === 'feature3-section') {
                const setupScreen = document.getElementById('f3-setup-screen');
                const simScreen = document.getElementById('f3-simulation-screen');
                const resultScreen = document.getElementById('f3-result-screen');

                document.getElementById('f3-start-btn').onclick = async () => {
                    setupScreen.style.display = 'none';
                    simScreen.style.display = 'block';
                    interviewChatHistory = [];
                    const interviewWindow = document.getElementById('f3-interview-window');
                    interviewWindow.innerHTML = '<div class="flex justify-center my-4"><div class="loader"></div></div>';
                    const settings = {
                        interviewer: document.getElementById('f3-interviewer-style').value,
                        question: document.getElementById('f3-question-style').value,
                        followup: document.getElementById('f3-followup-style').value,
                    };
                    const prompt = `지금부터 AI 면접관 역할을 시작합니다. 면접관 스타일은 '${settings.interviewer}', 질문 스타일은 '${settings.question}', 꼬리질문은 '${settings.followup}' 설정입니다. 지원자의 자기분석 데이터(${JSON.stringify(appState.feature1Data)})를 참고하여 첫 번째 면접 질문을 해주세요.`;
                    const firstQuestion = await callGeminiAPI(prompt);
                    interviewChatHistory.push({ role: 'ai', text: firstQuestion });
                    updateInterviewWindow();
                };

                const updateInterviewWindow = () => {
                    const interviewWindow = document.getElementById('f3-interview-window');
                    interviewWindow.innerHTML = interviewChatHistory.map(msg => `
                        <div class="flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}"><div class="p-3 chat-bubble ${msg.role === 'user' ? 'chat-bubble-user' : 'chat-bubble-ai'}">${msg.text.replace(/\n/g, '<br>')}</div></div>
                    `).join('');
                    interviewWindow.scrollTop = interviewWindow.scrollHeight;
                };

                const handleInterviewSend = async () => {
                    const input = document.getElementById('f3-interview-input');
                    const answer = input.value.trim();
                    if (!answer) return;
                    interviewChatHistory.push({ role: 'user', text: answer });
                    updateInterviewWindow();
                    input.value = '';
                    const prompt = `AI 면접관 역할 수행 중. 이전 대화: ${JSON.stringify(interviewChatHistory.slice(-3))}. 사용자의 답변: "${answer}". 이 답변을 바탕으로 다음 질문을 해주세요.`;
                    const nextQuestion = await callGeminiAPI(prompt);
                    interviewChatHistory.push({ role: 'ai', text: nextQuestion });
                    updateInterviewWindow();
                };
                
                document.getElementById('f3-interview-send-btn').onclick = handleInterviewSend;
                document.getElementById('f3-interview-input').onkeydown = (e) => { if(e.key === 'Enter') handleInterviewSend() };

                document.getElementById('f3-end-btn').onclick = async () => {
                    simScreen.style.display = 'none';
                    resultScreen.style.display = 'block';
                    document.getElementById('f3-result-loader').style.display = 'flex';
                    document.getElementById('f3-result-content').classList.add('hidden');
                    const prompt = `다음 면접 대화 기록을 분석하여 종합 평가, 역량별 점수(5개 항목: 직무 이해도, 논리력, 의사소통, 경험의 구체성, 인성/가치관)를 100점 만점으로, 장점, 보완점, 합격팁, 스크립트 교정 예시를 JSON 형식으로 제공해줘. 대화 기록: ${JSON.stringify(interviewChatHistory)}`;
                    const resultData = await callGeminiAPI(prompt);
                    
                    try {
                        const parsed = JSON.parse(resultData);
                        document.getElementById('f3-overall-evaluation').textContent = parsed.overall;
                        document.getElementById('f3-pros').innerHTML = parsed.pros.map(p => `<li>${p}</li>`).join('');
                        document.getElementById('f3-cons').innerHTML = parsed.cons.map(c => `<li>${c}</li>`).join('');
                        document.getElementById('f3-tip').textContent = parsed.tip;
                        document.getElementById('f3-script').textContent = parsed.script;

                        const ctx = document.getElementById('f3-radar-chart').getContext('2d');
                        if (f3RadarChart) f3RadarChart.destroy();
                        f3RadarChart = new Chart(ctx, {
                            type: 'radar',
                            data: {
                                labels: ['직무 이해도', '논리력', '의사소통', '경험의 구체성', '인성/가치관'],
                                datasets: [{ label: '면접 역량 점수', data: parsed.scores, backgroundColor: 'rgba(79, 70, 229, 0.2)', borderColor: 'rgba(79, 70, 229, 1)', borderWidth: 1 }]
                            },
                            options: { responsive: true, maintainAspectRatio: false, scales: { r: { beginAtZero: true, max: 100 } } }
                        });
                    } catch(e) {
                        console.error("결과 분석 실패:", e);
                        document.getElementById('f3-overall-evaluation').textContent = "결과를 분석하는 데 실패했습니다. 원본 데이터: " + resultData;
                    }
                    
                    document.getElementById('f3-result-loader').style.display = 'none';
                    document.getElementById('f3-result-content').classList.remove('hidden');
                };
                
                document.getElementById('f3-retry-btn').onclick = () => {
                    resultScreen.style.display = 'none';
                    setupScreen.style.display = 'block';
                };
            }
            
            // Feature 4
            if (pageId === 'feature4-section') {
                const tabs = document.querySelectorAll('.f4-tab-btn');
                const panels = document.querySelectorAll('.f4-tab-panel');
                tabs.forEach(tab => {
                    tab.onclick = () => {
                        tabs.forEach(t => t.classList.remove('border-indigo-500', 'text-indigo-600'));
                        tab.classList.add('border-indigo-500', 'text-indigo-600');
                        panels.forEach(p => p.classList.add('hidden'));
                        document.getElementById(`f4-${tab.dataset.tab}-content`).classList.remove('hidden');

                        if(tab.dataset.tab === 'experience') {
                             const listDiv = document.getElementById('f4-experience-list');
                             const experiences = appState.feature1Data.socialExperiences;
                             if (experiences.length === 0) {
                                listDiv.innerHTML = `<p class="text-gray-500">'취업은 처음이지?' 메뉴에서 사회 경험을 추가해주세요.</p>`;
                                return;
                             }
                            listDiv.innerHTML = experiences.map((exp) => `
                                <div class="p-4 border rounded-md bg-gray-50">
                                    <h5 class="font-bold">${exp.org} <span class="text-sm font-normal text-gray-500">(${exp.period})</span></h5>
                                    <p class="text-gray-800 mt-2"><strong class="font-semibold text-indigo-700">주요 활동:</strong><br>${exp.tasks.replace(/\n/g, '<br>')}</p>
                                    <p class="text-gray-800 mt-2"><strong class="font-semibold text-indigo-700">소감:</strong><br>${exp.notes.replace(/\n/g, '<br>')}</p>
                                </div>
                            `).join('');
                        }
                    };
                });
                
                const updateTrendsList = () => {
                    const listDiv = document.getElementById('f4-trends-list');
                    listDiv.innerHTML = appState.feature4Data.trends.map(trend => `
                        <div class="p-4 border rounded-md">
                            <h4 class="font-bold">${trend.title}</h4>
                            <p class="text-gray-700 my-2">${trend.summary}</p>
                            <a href="${trend.link}" target="_blank" class="text-indigo-600 hover:underline">자세히 보기 &rarr;</a>
                        </div>
                    `).join('');
                };
                updateTrendsList();
                
                const ctx = document.getElementById('f4-growth-chart').getContext('2d');
                if (f4GrowthChart) f4GrowthChart.destroy();
                f4GrowthChart = new Chart(ctx, {
                    type: 'line',
                    data: {
                        labels: ['1월', '2월', '3월', '4월', '5월', '6월'], // 예시 데이터
                        datasets: [{ label: '나의 역량 점수', data: [65, 68, 72, 75, 80, 85], fill: false, borderColor: 'rgb(75, 192, 192)', tension: 0.1 }]
                    },
                    options: { responsive: true, maintainAspectRatio: false }
                });
            }
        }
    </script>
</body>
</html>
