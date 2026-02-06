# 김광태 개인 프로필 웹사이트

개인 프로필을 소개하는 모던하고 깔끔한 웹사이트입니다.

## 📋 프로젝트 개요

이 프로젝트는 **HTML5, CSS3, JavaScript**와 **Tailwind CSS**를 사용하여 만든 반응형 개인 프로필 웹사이트입니다.

### 주요 특징

- ✨ **모던한 디자인**: 현대적인 색상 팔레트와 깔끔한 레이아웃
- 📱 **완전 반응형**: 모바일, 태블릿, 데스크톱 모든 화면에 최적화
- 🎨 **Tailwind CSS**: CDN을 통한 빠른 로딩과 유지보수 용이
- ⚡ **부드러운 애니메이션**: Fade-in 효과와 Hover 애니메이션
- 📲 **사용자 친화적**: 직관적인 네비게이션과 명확한 정보 구조

## 🛠️ 사용된 기술

### Frontend
- **HTML5**: 시맨틱 마크업
- **CSS3**: Tailwind CSS CDN (v3)
- **JavaScript**: 부드러운 스크롤, 인터랙션 효과
- **Google Fonts**: Noto Sans KR 폰트
- **Font Awesome**: 아이콘 라이브러리

### CDN 리소스
- Tailwind CSS CDN: `https://cdn.tailwindcss.com`
- Font Awesome: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/`
- Google Fonts: Noto Sans KR

## 📁 파일 구조

```
my-profile-site/
├── index.html          # 메인 프로필 웹사이트 (모든 코드 포함)
└── README.md           # 프로젝트 설명서
```

## 🚀 실행 방법

### 방법 1: 브라우저에서 직접 열기
1. `index.html` 파일을 찾습니다
2. 파일을 더블클릭하거나 브라우저로 드래그하여 엽니다
3. 웹사이트가 브라우저에서 열립니다

### 방법 2: 터미널에서 실행 (macOS)
```bash
cd /Users/kendfamily/Development/workspace/my-profile-site
open index.html
```

### 방법 3: 로컬 서버로 실행 (권장)
Python 3가 설치되어 있는 경우:
```bash
cd /Users/kendfamily/Development/workspace/my-profile-site
python -m http.server 8000
```
그 다음 브라우저에서 `http://localhost:8000` 방문

Node.js가 있는 경우:
```bash
npx http-server
```

## 📄 웹사이트 구성 섹션

### 1. 네비게이션 바
- 고정된 헤더 (화면 상단)
- 로고와 네비게이션 메뉴
- 부드러운 스크롤 링크

### 2. 히어로 섹션 (Hero Section)
- 프로필 사진 (아이콘)
- 이름: 김광태 (Kwangtae Kim)
- 역할: Student
- 소개: CS student passionate about programming
- 배경: 그라데이션 효과
- CTA 버튼: "더 알아보기"

### 3. 소개 섹션 (About Section)
- 프로필 아이콘
- 자기소개 텍스트 (3문단)
- 깔끔한 레이아웃

### 4. 기술 스택 섹션 (Skills Section)
- **프로그래밍 언어**: C, C++
- **웹 기술**: HTML, CSS, JavaScript
- 카드 기반 레이아웃
- Hover 애니메이션 효과

### 5. 연락처 섹션 (Contact Section)
- 이메일 연락처: kendfamily@gmail.com
- 클릭 시 메일 앱 자동 실행
- 하트 애니메이션 효과

### 6. 푸터 (Footer)
- 저작권 정보
- 만든 기술 스택 표기

## 🎨 디자인 특징

### 색상 팔레트
- **Primary**: 파란색 (#2563EB) 및 인디고 (#4F46E5)
- **Background**: 화이트 (#FFFFFF) 및 라이트 그레이 (#F9FAFB)
- **Text**: 다크 그레이 (#111827) 및 미드 그레이 (#4B5563)
- **Accent**: 호버 시 색상 변화

### 타이포그래피
- **폰트**: Noto Sans KR (Google Fonts)
- **제목**: Bold (700px)
- **본문**: Regular (400px)
- **강조**: Semibold (600px)

### 애니메이션
- **Fade-in**: 페이지 로드 및 스크롤 시
- **Hover Effects**: 카드 및 버튼 상호작용
- **Scale**: 스킬 뱃지 호버 시 확대
- **Translate**: 카드 호버 시 위로 이동

## 📱 반응형 설계

- **모바일 (< 768px)**: 싱글 컬럼 레이아웃
- **태블릿 (768px - 1024px)**: 2컬럼 레이아웃
- **데스크톱 (> 1024px)**: 최적화된 와이드 레이아웃

## 🔧 커스터마이징 방법

### 이름/정보 변경
`index.html` 파일을 텍스트 에디터로 열고 다음 부분을 수정하세요:
```html
<h1 class="text-5xl md:text-6xl font-bold mb-4">김광태</h1>
<p class="text-lg text-gray-600">CS student passionate about programming</p>
```

### 이메일 주소 변경
```html
<a href="mailto:kendfamily@gmail.com">
```

### 기술 스택 추가/수정
Skills 섹션에서 스킬 뱃지를 추가하거나 제거하세요:
```html
<span class="skill-badge bg-blue-100 text-blue-700 px-4 py-2 rounded-full font-semibold">새로운 기술</span>
```

### 색상 변경
Tailwind 클래스를 변경하세요:
- `from-blue-600` → 다른 색상 (예: `from-purple-600`)
- `to-indigo-600` → 다른 색상 (예: `to-pink-600`)

## ✅ 테스트 체크리스트

웹사이트를 배포하기 전에 다음을 확인하세요:

- [ ] 모든 섹션이 올바르게 표시됨
- [ ] 이름, 역할, 소개가 정확함
- [ ] 기술 스택이 모두 나열됨
- [ ] 이메일 링크가 작동함 (클릭 시 메일 앱 열림)
- [ ] 모바일 화면에서 잘 보임 (375px 너비)
- [ ] 태블릿 화면에서 잘 보임 (768px 너비)
- [ ] 데스크톱 화면에서 잘 보임 (1920px 너비)
- [ ] 모든 애니메이션이 부드럽게 작동
- [ ] 페이지 로딩 속도가 빠름
- [ ] CDN 리소스들이 모두 로드됨

## 🌐 배포 방법

### GitHub Pages로 배포
1. GitHub 저장소 생성
2. `index.html`과 `README.md` 업로드
3. Settings → Pages → main branch 선택
4. 웹사이트가 자동으로 배포됨

### Netlify로 배포
1. Netlify 가입
2. "Add new site" → "Deploy manually"
3. `index.html` 파일 드래그 & 드롭
4. 자동으로 배포됨

### Vercel로 배포
1. Vercel 가입
2. "Import Project" → GitHub 저장소 선택
3. 자동으로 배포됨

## 📚 추후 개선 사항

다음 기능들을 추가할 수 있습니다:
- [ ] 다크 모드 토글
- [ ] 다국어 지원 (한국어/영어)
- [ ] 프로젝트/포트폴리오 섹션
- [ ] 블로그 섹션
- [ ] 소셜 미디어 링크 (GitHub, LinkedIn)
- [ ] 연락 양식 (Contact Form)
- [ ] 방문자 분석 (Google Analytics)
- [ ] 검색 엔진 최적화 (SEO)

## 📞 문의사항

이메일: **kendfamily@gmail.com**

---

**마지막 업데이트**: 2024년 2월 3일
**버전**: 1.0.0
**라이선스**: MIT

이 프로젝트는 개인 포트폴리오 목적으로 자유롭게 수정 및 배포할 수 있습니다.
