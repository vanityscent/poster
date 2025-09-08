# Vibe Shop - 기술명세서

## 프로젝트 개요

**프로젝트명**: Vibe Shop - Modern E-commerce Experience  
**버전**: 1.0.0  
**개발 기간**: 2025년  
**프로젝트 유형**: React TypeScript 기반 E-commerce 웹 애플리케이션  

### 프로젝트 목적
단일 HTML 파일로 구현된 커머스 샘플을 현대적인 React TypeScript 애플리케이션으로 전환하여 확장 가능하고 유지보수가 용이한 프로덕션 레벨의 E-commerce 플랫폼을 구축합니다.

## 기술 스택

### 프론트엔드
- **React**: ^18.3.1 - UI 라이브러리
- **TypeScript**: ^5.5.3 - 정적 타입 검사
- **Vite**: ^5.4.2 - 빌드 도구 및 개발 서버
- **Tailwind CSS**: ^3.4.1 - 유틸리티 기반 CSS 프레임워크
- **Lucide React**: ^0.344.0 - 아이콘 라이브러리

### 개발 도구
- **ESLint**: ^9.9.1 - 코드 품질 검사
- **PostCSS**: ^8.4.35 - CSS 후처리
- **Autoprefixer**: ^10.4.18 - CSS 벤더 프리픽스 자동 추가

## 아키텍처 설계

### 디렉토리 구조
```
src/
├── components/          # 재사용 가능한 UI 컴포넌트
│   ├── Header.tsx      # 헤더 (검색, 네비게이션, 장바구니)
│   ├── Hero.tsx        # 히어로 섹션
│   ├── ProductCard.tsx # 제품 카드
│   ├── ProductGrid.tsx # 제품 그리드 레이아웃
│   ├── ProductModal.tsx# 제품 상세 모달
│   ├── StarRating.tsx  # 별점 표시
│   ├── Toast.tsx       # 알림 토스트
│   └── Footer.tsx      # 푸터
├── hooks/              # 커스텀 React 훅
│   ├── useCart.ts      # 장바구니 상태 관리
│   └── useSearch.ts    # 검색 및 필터링
├── types/              # TypeScript 타입 정의
│   └── Product.ts      # 제품 관련 타입
├── data/               # 정적 데이터
│   └── products.ts     # 제품 데이터
├── App.tsx             # 메인 애플리케이션 컴포넌트
├── main.tsx            # 애플리케이션 진입점
└── index.css           # 글로벌 스타일
```

### 컴포넌트 아키텍처
- **단일 책임 원칙**: 각 컴포넌트는 하나의 명확한 역할을 담당
- **Props 기반 통신**: 부모-자식 간 데이터 전달
- **커스텀 훅**: 비즈니스 로직과 상태 관리 분리
- **타입 안전성**: 모든 컴포넌트에 TypeScript 타입 적용

## 핵심 기능

### 1. 제품 카탈로그
- **카테고리 필터링**: All, Accessories, Audio, Computers, Mobile
- **실시간 검색**: 제품명 및 설명 기반 검색
- **반응형 그리드**: 1열(모바일) → 4열(데스크톱) 자동 조정
- **제품 옵션**: 사양, 메모리, 색상 선택 지원

### 2. 장바구니 시스템
- **실시간 카운트**: 헤더에 장바구니 아이템 수 표시
- **옵션별 관리**: 동일 제품의 다른 옵션을 별도 아이템으로 관리
- **수량 조절**: 모달에서 수량 증감 기능
- **토스트 알림**: 장바구니 추가 시 시각적 피드백

### 3. 제품 상세 모달
- **이미지 갤러리**: 메인 이미지 및 썸네일 표시
- **옵션 선택**: 드롭다운, 버튼, 컬러 팔레트 UI
- **수량 선택**: +/- 버튼 및 직접 입력 지원
- **키보드 접근성**: ESC 키로 모달 닫기

### 4. 사용자 경험
- **다크 모드**: 시스템 설정 기반 자동 테마 전환
- **스무스 스크롤**: 히어로 버튼 클릭 시 제품 그리드로 이동
- **호버 효과**: 카드 확대, 버튼 색상 변화 등 마이크로 인터랙션
- **로딩 상태**: 부드러운 애니메이션과 전환 효과

## 데이터 모델

### Product 타입
```typescript
interface Product {
  id: string;           // 고유 식별자
  name: string;         // 제품명
  priceMin: number;     // 최저 가격
  priceMax: number;     // 최고 가격
  rating: number;       // 평점 (1-5)
  category: string;     // 카테고리
  desc: string;         // 제품 설명
  options: ProductOptions; // 선택 가능한 옵션
  img: string;          // 이미지 식별자
}

interface ProductOptions {
  specs?: string[];     // 사양 옵션
  memory?: string[];    // 메모리 옵션
  color?: string[];     // 색상 옵션 (HEX 코드)
}
```

### CartItem 타입
```typescript
interface CartItem {
  productId: string;
  quantity: number;
  selectedOptions: { [key: string]: string };
}
```

## 상태 관리

### useCart 훅
- **cartItems**: 장바구니 아이템 배열
- **cartCount**: 총 아이템 수량
- **addToCart**: 장바구니 추가 함수
- **showToast**: 토스트 표시 상태

### useSearch 훅
- **searchTerm**: 검색어
- **activeCategory**: 활성 카테고리
- **filteredProducts**: 필터링된 제품 목록
- **실시간 필터링**: useMemo를 활용한 성능 최적화

## 디자인 시스템

### 색상 팔레트
- **Primary**: Blue (#0b58d5, #1540b3)
- **Secondary**: Purple (#7c3aed)
- **Accent**: Green (#22c55e)
- **Neutral**: Gray scale (#f8fafc ~ #0f172a)
- **Semantic**: Success, Warning, Error 색상

### 타이포그래피
- **Font Family**: system-ui, -apple-system, "Noto Sans KR"
- **Font Weights**: 400 (regular), 700 (bold), 800 (extra-bold)
- **Line Height**: 1.5 (본문), 1.2 (제목)

### 간격 시스템
- **Base Unit**: 4px
- **Spacing Scale**: 4px, 8px, 12px, 16px, 24px, 32px, 48px
- **Border Radius**: 8px, 12px, 16px, 999px (pill)

### 그림자 시스템
- **Card Shadow**: 0 10px 30px rgba(2,6,23,.08)
- **Modal Shadow**: 0 25px 50px rgba(0,0,0,.25)
- **Hover Shadow**: 0 20px 40px rgba(2,6,23,.12)

## 반응형 디자인

### 브레이크포인트
- **Mobile**: < 640px (1열 그리드)
- **Tablet**: 640px - 1023px (2열 그리드)
- **Desktop**: ≥ 1024px (4열 그리드)
- **Max Width**: 1200px (컨테이너 최대 너비)

### 적응형 요소
- **헤더**: 모바일에서 카테고리 탭을 하단으로 이동
- **검색바**: 모바일에서 너비 조정
- **모달**: 모바일에서 단일 열, 데스크톱에서 2열 레이아웃
- **카드**: 터치 디바이스에서 더 큰 터치 영역

## 접근성 (Accessibility)

### ARIA 속성
- **aria-label**: 버튼 및 인터랙티브 요소 설명
- **aria-pressed**: 토글 버튼 상태 표시
- **role**: 의미적 역할 명시
- **aria-live**: 동적 콘텐츠 변경 알림

### 키보드 네비게이션
- **Tab 순서**: 논리적 포커스 이동
- **ESC 키**: 모달 닫기
- **Enter/Space**: 버튼 활성화
- **포커스 표시**: 명확한 포커스 링

### 시각적 접근성
- **색상 대비**: WCAG 2.1 AA 기준 준수
- **텍스트 크기**: 최소 16px 기본 크기
- **호버 상태**: 마우스 및 키보드 모두 지원

## 성능 최적화

### React 최적화
- **useMemo**: 필터링 결과 메모이제이션
- **useCallback**: 이벤트 핸들러 최적화
- **컴포넌트 분할**: 작은 단위로 컴포넌트 분리
- **지연 로딩**: 필요시 동적 임포트 적용 가능

### 번들 최적화
- **Vite**: 빠른 개발 서버 및 최적화된 프로덕션 빌드
- **Tree Shaking**: 사용하지 않는 코드 제거
- **Code Splitting**: 라우트별 코드 분할 (확장 시)
- **Asset Optimization**: 이미지 및 폰트 최적화

## 확장 가능성

### 추가 기능 계획
- **사용자 인증**: 로그인/회원가입 시스템
- **결제 시스템**: Stripe 연동
- **주문 관리**: 주문 내역 및 상태 추적
- **리뷰 시스템**: 사용자 리뷰 및 평점
- **위시리스트**: 관심 상품 저장

### 기술적 확장
- **상태 관리**: Redux Toolkit 또는 Zustand 도입
- **라우팅**: React Router 추가
- **API 연동**: REST API 또는 GraphQL
- **데이터베이스**: Supabase 또는 Firebase
- **배포**: Vercel, Netlify 자동 배포

## 테스트 전략

### 단위 테스트
- **컴포넌트 테스트**: React Testing Library
- **훅 테스트**: @testing-library/react-hooks
- **유틸리티 함수**: Jest

### 통합 테스트
- **사용자 플로우**: Cypress 또는 Playwright
- **API 통합**: MSW (Mock Service Worker)
- **접근성 테스트**: axe-core

## 배포 및 운영

### 개발 환경
```bash
npm run dev    # 개발 서버 실행
npm run build  # 프로덕션 빌드
npm run preview # 빌드 결과 미리보기
npm run lint   # 코드 품질 검사
```

### 프로덕션 배포
- **빌드 최적화**: Vite 프로덕션 빌드
- **정적 호스팅**: Vercel, Netlify, GitHub Pages
- **CDN**: 글로벌 콘텐츠 배포
- **모니터링**: 성능 및 오류 추적

## 보안 고려사항

### 클라이언트 보안
- **XSS 방지**: React의 기본 이스케이핑 활용
- **CSRF 방지**: API 연동 시 토큰 기반 인증
- **입력 검증**: 사용자 입력 데이터 검증
- **의존성 관리**: 정기적인 보안 업데이트

## 브라우저 지원

### 지원 브라우저
- **Chrome**: 최신 2개 버전
- **Firefox**: 최신 2개 버전
- **Safari**: 최신 2개 버전
- **Edge**: 최신 2개 버전

### 폴리필
- **ES6+ 기능**: Vite 자동 처리
- **CSS 기능**: Autoprefixer 적용
- **모바일 지원**: 터치 이벤트 및 뷰포트 최적화

## 문서화

### 코드 문서화
- **TypeScript**: 타입 정의를 통한 자체 문서화
- **JSDoc**: 복잡한 함수 및 컴포넌트 설명
- **README**: 프로젝트 설정 및 실행 가이드
- **CHANGELOG**: 버전별 변경사항 기록

### 사용자 가이드
- **컴포넌트 스토리북**: UI 컴포넌트 문서화
- **API 문서**: 확장 시 API 명세서
- **배포 가이드**: 운영 환경 설정 가이드

---

**작성일**: 2025년  
**작성자**: Bolt AI Assistant  
**문서 버전**: 1.0.0