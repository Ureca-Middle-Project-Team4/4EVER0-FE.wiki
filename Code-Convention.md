# Code Convention

우리는 [[Airbnb JavaScript 스타일 가이드](https://github.com/ParkSB/javascript-style-guide)](https://github.com/ParkSB/javascript-style-guide)를 따릅니다.

모든 구성 요소는 유지보수성과 확장성을 고려해 도메인 단위로 모듈화합니다.

## 📁 프로젝트 폴더 구조

```java
src/
├── api/           # Axios 인스턴스 및 API 호출 함수 (요청/응답 분리)
├── assets/        # 이미지, 폰트 등 정적 자산
├── components/    # 재사용 가능한 UI 컴포넌트
│   └── Button/
│       ├── Button.tsx          // 컴포넌트 구현
│       ├── Button.types.ts     // Props 타입 정의
│       ├── buttonVariants.ts   // cva 기반 스타일 조합
│       ├── Button.stories.tsx  // Storybook 문서
│       └── index.ts            // export 전용
├── constants/     # 상수 정의
├── hooks/         # 커스텀 훅
├── pages/         # 페이지 컴포넌트
├── provider/      # React Context 또는 공통 Provider
├── queries/       # React Query 훅 정의
├── stores/        # Zustand 상태 관리
├── styles/        # 글로벌 스타일, 테마, Tailwind 설정
├── types/         # 전역 및 도메인별 타입 정의
├── utils/         # 유틸 함수 및 헬퍼 모듈

```

- **폴더/파일 명명**: `kebab-case`
- **index 파일** 사용: 하나의 컴포넌트/모듈 내 대표 파일은 `index.ts(x)`로 설정
- **import 경로**: 절대 경로(alias: `@`) 사용, 같은 폴더는 상대 경로

## 🧩 Zustand 상태 관리

- 각 도메인마다 스토어를 분리하여 `stores/`에 정의
- 네이밍: `use{Feature}Store.ts`

```tsx
// stores/useAuthStore.ts
import { create } from 'zustand';

interface AuthState {
  isLoggedIn: boolean;
  login: () => void;
  logout: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  isLoggedIn: false,
  login: () => set({ isLoggedIn: true }),
  logout: () => set({ isLoggedIn: false }),
}));

```

## 🔗 React Query 데이터 패칭

- `queries/` 폴더에 생성
- 네이밍: `use{Feature}Query.ts`

```tsx
// queries/useUserQuery.ts
import { useQuery } from 'react-query';
import { getUser } from '@/api/userApi';

export const useUserQuery = (userId: string) =>
  useQuery(['user', userId], () => getUser(userId));

```

## 📡 API 통신 (Axios)

### Axios 인스턴스

```tsx
// api/axiosInstance.ts
import axios from 'axios';

const axiosInstance = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export default axiosInstance;

```

### API 함수 예시

```tsx
// api/userApi.ts
import axiosInstance from './axiosInstance';

export const getUser = async (userId: string) => {
  const response = await axiosInstance.get(`/users/${userId}`);
  return response.data;
};

```

## 📄 타입 정의

- 자주 사용하는 응답/요청 타입은 `types/` 폴더에서 도메인별로 정의
- Props 타입은 `Props`라는 이름으로 명시하고 비구조화 할당 사용

```tsx
// types/user.ts
export interface User {
  id: string;
  name: string;
  email: string;
}

```

```tsx
// 예시 컴포넌트
interface Props {
  children: React.ReactNode;
  className?: string;
  onClick?: () => void;
}

export default function Layout({ children, className, onClick }: Props) {
  return <main className={className} onClick={onClick}>{children}</main>;
}

```

## 🎨 스타일링

- 전역 스타일은 `styles/` 폴더에서 관리
- 컴포넌트 스타일은 `buttonVariants.ts` 또는 `.module.css`로 구성

```tsx
// components/Button/buttonVariants.ts
import { cva } from 'class-variance-authority';

export const buttonVariants = cva('inline-flex items-center justify-center', {
  variants: {
    variant: {
      default: 'bg-black text-white',
      outline: 'border border-gray-200 text-black',
    },
    size: {
      sm: 'h-8 px-3',
      lg: 'h-10 px-6',
    },
  },
  defaultVariants: {
    variant: 'default',
    size: 'sm',
  },
});

```

## ✅ 기타 규칙

- import는 절대경로(`@/`) 사용
- env 값은 `.env`에 설정하고 절대 Github등의 공개된 공간에 올리지 않도록 관리
- 모든 PR은 Lint, Format, husky 및 빌드 워크플로우 테스트 통과 후 진행됨