# 진재원 202430131

👍 [Next.js 공식 문서](https://nextjs.org/docs)

## 2026.12.02 (Week 14)

### Next.js의 스타일

- Tailwind CSS
- CSS Modules
- Global CSS
- External Stylesheets
- Sass (Guide)
- CSS-in-JS (Guide)

## 2026.11.25 (Week 13)

### Fetch의 이해

[ fetch(url) ]

- `fetch()` 함수는 브라우저의 Fetch API로, HTTP 요청을 보낼 때 사용함.
- 기본적으로 GET 방식으로 요청을 수행함.
- 첫 번째 인자로 요청(request)할 URL, 두 번째 인자로 요청 옵션을 전달함.
- 옵션은 method, headers, body 등이 있음. [참고 문서](https://developer.mozilla.org/ko/docs/Web/API/Fetch_API/Using_Fetch)
- `Promise<Response>` 객체를 반환함.
- 응답이 도착하면 `then()`을 통해 결과를 처리함.
- 성공적으로 응답이 도착하면 `resolve()` 함수가 호출됨.
- Promise는 네트워크 요청이 완료되면 resolve(성공)됨.

> 알면 좋은점
>
> HTTP 상태 코드가 4xx/5xx 이어도 Promise는 reject(오류)되지 않음.
>
> 네트워크 에러(통신 오류)가 아니라면 무조건 resolve가 됨.
>
> 따라서 404, 500 등의 오류를 처리하려면 예외 처리가 별도로 필요함.

[ .then((res) => ...) ]

- `fetch()`가 반환한 Promise 객체가 `then()` 메서드를 가지고 있음.
- Promise 객체가 resolve(성공)되면, `then()`의 callback 함수가 실행됨.
- 여기서 res는 서버에서 반환된 Promise 객체임.
- Promise 객체는 status, header, body 등 HTTP 응답 전체를 포함함.
- `res.ok`는 상태 코드가 200~299 인지 불리언(Boolean)으로 알려줌.
- `res.status`는 숫자로 알려줌. (예: 200, 404)
- fetch와 마찬가지로 예외 처리는 별도로 해야 함.

```TypeScript
function getPosts() {
  return fetch("https://jsonplaceholder.typicode.com/posts").then((res) => {
    res.json();
  });
}
```

[ res.json() ]

- `res.json()`은 이 Response 객체의 본문(body)를 JSON으로 파싱하는 비동기 함수임.
- 내부적으로 문자열 형태의 Response body를 읽고, `JSON.parse()`를 수행하여 자바스크립트 객체로 변환함.
- 이 함수도 Promise를 반환하기 때문에 다시 `then()` 체이닝을 통해 파싱된 데이터를 사용할 수도 있음.
- 파싱이 완료되면 resolve(성공)되고, 파싱에 실패(유효하지 않은 JSON)하면 reject(거부)됨.
- Response body는 한 번만 읽을 수 있고 `res.json()` 또는 `res.text()` 등 하나만 사용이 가능함
- 내부적으로는 response stream -> text -> JSON.parse(text) 처럼 동작함.
- JSON 파싱 에러의 예외 처리가 필요함.

### Suspense Component

> 비동기 작업 중에 UI의 일부를 일시적으로 대체 UI(fallback)로 보여주어 사용자 경험을 향상시키는 React 기능 (데이터 로딩, 컴포넌트 동적 임포트 등)

[ Suspense의 핵심 기능 ]

- 비동기 작업이 완료될 때까지 해당 컴포넌트 트리 렌더링을 일시 중지함.
- 작업이 완료되면 실제 UI로 자동 전환함.
- 비동기 로딩 중 보여 줄 fallback UI(로딩 인디케이터 등)를 지정할 수 있음.
- import하여 사용함. `import { Suspense } from "react";`
- Suspense 내부에 여러 개의 컴포넌트가 있을 경우, 내부 컴포넌트 중 하나라도 로딩 중이면 fallback UI가 표시되고, 모든 작업이 완료되면 한번에 실제 UI가 노출됨.
- 이 기능을 활용하면 여러 비동기 컴포넌트를 독립적으로 대기하거나, 병렬 로딩 상태를 효과적으로 관리할 수 있음.

## 2026.11.18 (Week 12)

### 1. Fetching Data (데이터 가져오기)

#### 1-1. 서버 컴포넌트

- 서버 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있음.
  1. fetch API
  2. ORM 또는 데이터베이스

[ 1. fetch API 사용 ]

- 데이터를 가져오려면 fetch API를 사용하여 컴포넌트를 비동기식 함수로 변환하고 다음 fetch의 호출을 기다림.

예를 들어:

```TypeScript
export default async function Page() {
  const data = await fetch("https://api.vercel.app/blog");
  const posts = await data.json();
  return (
    <ul>
      {posts.map((post) => {
        <li key={post.id}>{post.title}</li>
      })}
    </ul>
  )
}
```

> [ 알아두면 좋은 정보 ]

- fetch 응답은 기본적으로 캐싱되지 않음.
- 그러나 Next.js는 라우팅 페이지를 미리 렌더링 하고, 성능 향상을 위해 출력은 캐싱됨.
- 동적 렌더링을 사용하려면 `{ cache: 'no-store' }` 옵션을 사용. `[fetch API 참고]`
- 개발 중에는 가시성과 디버깅을 개선하기 위해 fetch 호출을 기록할 수 있음. `[logging API 참고]`
- 여담: Next.js 15.1 이후부터 서버 컴포넌트에서 await 없이 fetch를 사용하게 되었음.

[ 2. ORM 또는 데이터베이스 사용 ]

- 서버 컴포넌트는 서버에서 렌더링 되기 때문에 ORM이나 데이터베이스 클라이언트를 사용해서 안전하게 데이터베이스 쿼리를 실행할 수 있음.
- 컴포넌트를 비동기 함수로 변환하고 호출을 기다리면 됨.

```TypeScript
import { db, posts } from "@/lib/db";

export default async function Page() {
  const allPosts = await db.select().from(posts);
  return (
    <ul>
      {allPosts.map((post) => {
        <li key={post.id}>{post.title}</li>
      })}
    <ul/>
  )
}
```

> ORM(Object-Relational Mapping)은 객체 지향 프로그래밍 언어와 관계형 데이터베이스 간의 데이터를 자동으로 변환해주는 기술

### 1.2 클라이언트 컴포넌트

- 클라이언트 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있음.
  1. React의 use Hook
  2. SWR 또는 React Query 와 같은 통신 라이브러리

[ 1. use Hook을 사용한 스트리밍 데이터 ]

- React의 use Hook을 사용하여 서버에서 클라이언트로 데이터를 스트리밍함.
- 서버 컴포넌트에서 데이터를 먼저 fetch하고, 그 결과(Promise)를 클라이언트 컴포넌트에 prop으로 전달함.
- 서버 컴포넌트는 async가 가능하기 때문에 await fetch() 도 사용 가능함.
- 하지만 클라이언트 컴포넌트에서는 async가 불가능하기 때문에 직접 fetch가 불가능 함. (렌더링 중 fetch 금지)
- 이런 이유 때문에 서버에서 fetch한 결과를 prop으로 넘기고, 클라이언트에서는 use(Promise)를 써서 데이터를 가져옴.

## 2026.11.11 (Week 11)

### Context Provider 동작 순서

1. 사용자가 ThemeStatus의 버튼 클릭
2. `toggleTheme()` 호출. (ThemeStatus가 Provider의 함수를 호출)
3. Provider 내부의 `setTheme`이 실행되어 theme 상태가 변경.
4. 상태 변경으로 Provider와 그 하위 컴포넌트들이 리렌더링되어 theme 값이 최신으로 반영됨.
5. useEffect가 실행되어 `document.documentElement.dataset.theme` 값도 갱신. (글로벌 스타일 반영)

```text
RootLayout 렌더
⬇️
ThemeProvider 생성 (useState: theme)
⬇️
Provider value 제공 -> children 렌더
⬇️
ThemeStatus(useContext) 읽음
⬇️
사용자 클릭 -> toggleTheme() 호출
⬇️
setTheme(newTheme) 실행 (state 변경)
⬇️
useEffect 실행 -> document.documentElement.dataset.theme 업데이트
⬇️
Provider & Consumer 리렌더 -> UI 갱신
```

## 2026.11.04 (Week 10)

인터리빙(Interleaving)은 여러 데이터 블록이나 비트를 섞어서 전송하거나 처리하여 오류 발생 시 영향을 최소화하는 기술.

특히 데이터 통신에서 버스트 오류(연속적인 오류)를 줄이고 오류 정정 코드를 효과적으로 사용하기 위해 사용됨.

server component의 prop를 client component에 전달할 수 있음.

이를 통해 client component 내에서 server에서 렌더링된 UI를 시각적으로 중첩할 수 있음.

### Context

Next.js에서 Context는 React의 Context API를 사용하여 컴포넌트 사이에 데이터를 공유하는 메커니즘

부모 컴포넌트에서 자식 컴포넌트로 직접 props를 전달하지 않고도, 특정 데이터를 필요한 컴포넌트에서 쉽게 접근하고 사용할 수 있도록 도와줌.

#### Context 주요 특징

[전역 상태 관리]

- Context를 사용하면 애플리케이션 전체에서 공유해야 하는 데이터를 중앙 집중적으로 관리할 수 있음. (사용자 정보, 테마 설정 등)

[props drilling 문제 해결]

- 컴포넌트 트리가 깊어질수록 props를 계속 전달해야 하는 번거로움을 줄여줌.
- Context를 사용하면 필요한 컴포넌트에서 바로 데이터를 가져올 수 있으므로, 코드의 가독성을 높이고 유지 보수를 용이하게 함.

[React Component에서 사용]

- Context는 React에서 제공하는 기능이기 때문에, Next.js에서도 React 컴포넌트를 사용하여 구현함.

## 2026.10.28 (Week 9)

client JavaScript 번들의 크기를 줄이려면 UI의 큰 부분을 client component로 표시하는 대신 특정 대화형 component에 "use client"를 추가.

예를 들어, 다음 예제의 `<Layout>` component는 로고와 탐색 링크와 같은 정적 요소가 대부분이지만 대화형 검색창이 포함되어 있음.

`<Search />`는 대화형이기 때문에 client component가 되어야 하지만, 나머지 layout은 server component로 유지될 수 있음.

## 2026.10.14 (Week 7)

### 낙관적 업데이트 (Optimistic Update)

서버의 응답을 기다리지 않고, UI를 즉시 변경한 후 서버에 요청을 보내는 방식.

만약 응답이 없으면 롤백됨.

사용자에 의해서 이벤트(ex: 좋아요 버튼 클릭)가 발생 하면, 서버 응답을 기다리지 않고 클라이언트의 UI를 즉시 변경(업데이트)함.

서버에 보낸 요청의 성공을 낙관(optimistic)한다고 가정해서 먼저 화면에 변화를 보여줌.

서버에서 응답이 없으면, UI를 원래 상태로 되돌림(rollback).

네트워크 지연 동안에도 앱이 "빠르게 반응"하도록 느끼게 하는 것이 목적.

(장점)

- 서버 응답 속도와 관계없이 즉각적인 피드백을 제공하여 사용자 경험을 향상시킴.
- 네트워크 상태가 나쁘거나 응답 시간이 길어도 사용자에게 체감되는 속도가 빠름.

(단점)

- 서버에서 오류가 발생하면, 사용자에게는 잠시 동안 잘못된 정보가 표시될 수 있음.
- 오류 발생 시 복구 로직이 필요함.

### 비관적 업데이트 (Pessimistic Update)

이벤트가 발생하면 먼저 서버에 요청을 보내고, 서버에서 성공 응답을 받은 후에 클라이언트의 UI를 업데이트함. (일반적)

(장점)

- 서버의 응답을 기반으로 하기 때문에 데이터의 일관성 보장.
- 오류가 발생할 가능성이 낮고, 잘못된 정보가 표시될 염려가 없음.

(단점)

- 사용자는 서버의 응답을 기다려야하므로, 응답이 늦어지면 사용자 경험이 저하될 수 있음.
- 특히 네트워크 지연이 발생할 경우 체감 속도가 느려짐.

### Falsy

Falsy는 프로그래밍 언어, 특히 JS에서 조건문이나 논리 연산 등 불리언(boolean) 값이 필요한 맥락에서 false로 평가되는 값들을 의미함.

- false 값 뿐만 아니라 다양한 false에 해당하는 값들을 포괄하는 개념임.
- 거짓 같은 값(Falsy)은 Boolean 문맥에서 false로 평가되는 값임.

[예시]

1. false
2. 0 (숫자)
3. "" (빈 문자열)
4. null: 값이 없음을 의도적으로 명시할 때 사용되는 값 (개발자가 할당)
5. undefined: 값이 할당되지 않았을 때 사용되는 값 (시스템에 의해 자동 부여)
6. NaN: Not-a-Number

## 2026.10.07 (Week 6)

### await이 없어도 async를 붙여 두는 이유

Next.js 13+의 App Router에서 page.tsx 같은 <u>Server Component는 비동기 렌더링을 전제</u>로 하고 있음.

즉, page.tsx 안에서 <u>데이터를 fetch하는 경우가 많기 때문에</u> async를 기본으로 붙여도 전혀 문제가 없음.

1. 일관성 유지: 같은 프로젝트 안에서 어떤 페이지는 async, 어떤 페이지는 일반 function이면 혼란스러울 수 있음. -> Next.js 공식 문서도 대부분 async function으로 예시를 작성함.

2. 확장성: 지금은 더미 데이터(`posts.find(...)`)를 쓰지만, <u>나중에 DB나 API에서 데이터를 가져올 때 await fetch(...) 같은 코드가 들어갈 수 있기 때문에</u>, 미리 async를 붙여 두면 수정할 필요가 없음.

3. React Server Component 호환성: Server Component는 Promise를 반환할 수 있어야하고, Next.js는 내부적으로 async 함수 패턴에 맞춰 최적화된 렌더링 파이프라인을 갖고 있어서 <u>async가 붙어 있어도 불필요한 오버헤드가 거의 없음.</u>

#### 2.3 느린 네트워크

- 네트워크가 느리거나 불안정한 경우, 링크를 클릭하기 전에 프리페칭이 완료되지 않을 수 있음.
- 이것은 정적 경로와 동적 경로 모두에 영향을 미칠 수 있음.
- 이 경우, loading.tsx 파일이 아직 프리페칭되지 않았기 때문에 즉시 표시되지 않을 수 있음.
- 체감 성능을 개선하기 위해 <u>useLinkStatus Hook을 사용</u>하여 전환이 진행되는 동안 사용자에게 인라인 시각적 피드백을 표시할 수 있음. (링크의 스피너 또는 텍스트 글리머)

```TypeScript
'use client'

import { useLinkStatus } from 'next/link'

export default function LoadingIndicator() {
  const { pending } = useLinkStatus()
  return (
    <span aria-hidden className={`link-hint ${pending ? 'is-pending' : ''}`} />
  )
}
```

#### 2.4 프리페칭 비활성화

- `<Link>` 컴포넌트에서 prefetch prop을 false로 설정하여 프리페칭을 사용하지 않도록 선택할 수 있음.

- 이는 대량의 링크 목록(예: 무한 스크롤 테이블)을 렌더링할 때 불필요한 리소스 사용을 방지하는데 유용함.

```TypeScript
<Link prefetch={false} href="/blog">
  Blog
</Link>
```

- 그러나 <u>프리페칭을 비활성화하면 다음과 같은 단점</u>이 있음.
- <u>정적 라우팅</u>은 사용자가 링크를 클릭할 때만 가져옴.
- <u>동적 라우팅</u>은 클라이언트가 해당 경로로 이동하기 전에 서버에서 먼저 렌더링 되어야 함.
- 프리페칭을 완전히 비활성화하지 않고 <u>리소스 사용량을 줄이려면</u>, <u>마우스 호버 시에만 프리페칭을 사용</u>하면 됨.
- 이렇게 하면 <u>뷰포트의 모든 링크가 아닌</u>, 사용자가 <u>방문할 가능성이 높은 경로로만 프리페칭이 제한</u>됨.

#### 2.5 Hydration이 완료되지 않음

- `<Link>`는 클라이언트 컴포넌트이기 때문에 라우팅 페이지를 <u>프리페칭하기 전에 하이드레이션해야</u> 함.
- 초기 방문 시 대용량 JS Bundle로 인해 <u>하이드레이션이 지연되어 프리페칭이 바로 시작되지 않을 수</u> 있음.
- React는 <u>선택적 Hydration을 통해 이를 완화</u>하며, 다음과 같은 방법으로 이를 더욱 개선할 수 있음.
- `@next/bundle-analyzer` 플러그인을 사용하면 대규모 종속성을 제거하여, <u>번들 크기를 식별하고 줄일 수</u> 있음.
- 가능하다면 클라이언트에서 서버로 로직을 이동할 것

### 1. Server && Client Component

- client 환경과 server 환경은 서로 다른 기능을 가지고 있음.
- server 및 client component를 사용하면 사용하는 사례에 따라 각각의 환경에서 필요한 로직을 실행할 수 있음.
- 다음과 같은 항목이 필요할 경우에는 client component를 사용함.
  - state 및 event handler -> `onClick`, `onChange`
  - LifeCycle logic -> `useEffect`
  - 브라우저 전용 API -> `localStorage`, `window`, `Navigator.geolocation` 등
  - 사용자 정의 Hook

- 다음과 같은 항목이 필요할 경우에는 server component를 사용
  - 서버의 데이터베이스 혹은 API에서 data를 가져오는 경우
  - API key, token 및 기타 보안 데이터를 client에 노출하지 않고 사용
  - 브라우저로 전송되는 JS의 양을 줄이고 싶을 때 사용
  - `콘텐츠가 포함된 첫 번째 페인트(First Contentful Paint-FCP)`를 개선하고, 콘텐츠를 client에 점진적으로 스트리밍

## 2026.09.30 (Week 5)

### 1. How navigation works (네비게이션 작동 방식)

- Server Rendering (서버 렌더링)
- Prefetching (프리페칭)
- Streaming (스트리밍)
- Client-side transitions (클라이언트 측 전환)

#### 1.1 Server Rendering

Next.js에서 레이아웃(layout)과 페이지(page)는 기본적으로 React 서버 컴포넌트.

서버 렌더링에는 <u>발생 시점에 따라 두 가지 유형</u>이 있음.

- <u>**정적 렌더링**</u>(사전 렌더링)은 <u>빌드 시점이나 재검증 중에 발생</u>, <u>결과는 캐시(cache)</u>됨.
- <u>**동적 렌더링**</u>은 클라이언트 요청에 대한 응답으로 <u>요청 시점에 발생함</u>.

<u>서버 렌더링의 단점</u>은 클라이언트가 새 경로를 표시하기 전에 <u>서버의 응답을 기다려야 한다는 것</u>임.

Next.js는 <u>사용자가 방문할 가능성이 높은 경로를 미리 가져 오고(prefetching)</u>, 클라이언트 측 전환<u>(client-side transitions)</u>을 수행하여 지연 문제를 해결함.

#### HTML is also generated for the initial visit. (최초 방문을 위해서 HTML이 생성됩니다.)

일반적인 React 앱은 CSR만 사용하며, 처음 페이지를 방문할 때는 빈 HTML + JavaScript 파일만 내려주고, 브라우저가 JS를 실행해야 화면이 렌더링됨.

Next.js에서는

- 사용자가 특정 URL을 처음 방문하면(initial visit) 서버가 해당 페이지의 HTML을 미리 생성해서 브라우저에 전달함.
- 따라서 브라우저는 JS 실행 전에도 즉시 보이는 HTML 뼈대 + 컨텐츠를 표시할 수 있음.
- 이후에 React가 하이드레이션(hydration) 과정을 거쳐 상호작용이 가능해짐.

즉, 초기 방문 시에도 HTML을 생성해서 내려주기에 사용자 경험(UX)이 좋아지고 SEO에도 유리하다는 의미.

#### 1.2 Prefetching

- 프리페칭은 사용자가 해당 경로로 이동하기 전에 백그라운드에서 해당 경로를 로드하는 프로세스.
- 사용자가 링크를 클릭하기 전에 다음 경로를 렌더링하는 데 필요한 데이터가 클라이언트 측에 이미 준비되어 있기 때문에 애플리케이션에서 경로 간 이동이 즉각적으로 느껴짐.
- Next.js는 `<Link>` 컴포넌트와 연결된 경로를 자동으로 사용자 뷰포트에 미리 가져옴.
- `<a>` tag를 사용하면 프리페칭을 하지 않음.

```TypeScript
import Link from 'next/link'

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <nav>
          {/* Prefetched when the link is hovered or enters the viewport */}
          <Link href="/blog">Blog</Link>
          {/* No prefetching */}
          <a href="/contact">Contact</a>
        </nav>
        {children}
      </body>
    </html>
  )
}
```

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Fserver-rendering-without-streaming.png&w=3840&q=75">

경로의 <u>어느 정도를 프리페칭할지는 정적 경로인지 동적 경로인지에 따라</u> 달라짐.

- 정적 경로 : <u>전체 경로</u>가 프리페칭
- 동적 경로 : 프리페칭을 <u>건너뛰거나</u>, `loading.tsx`가 있는 경우 경로가 <u>부분적으로 프리페칭</u>

Next.js는 동적 라우팅을 건너뛰거나 부분적으로 프리페칭하는 방법으로 <u>사용자가 방문하지 않을 수도 있는 경로</u>에 대한 <u>서버의 불필요한 작업을 방지</u>함.

하지만 네비게이션 전에 서버 응답을 기다리면 <u>사용자에게 앱이 응답하지 않는다는 인상을 줄 수도</u> 있음.

동적 경로에 대한 <u>네비게이션 환경을 개선하려면 `스트리밍`</u>을 사용할 수 있음.

#### 1.3 Streaming

스트리밍을 사용하면 서버가 전체 경로가 렌더링될 때까지 기다리지 않고, 동적 경로의 일부가 준비되는 즉시 클라이언트에 전송할 수 있음.

즉, 페이지의 일부가 아직 로드 중이더라도 사용자는 더 빨리 컨텐츠를 볼 수 있음.

동적 경로의 경우, 부분적으로 미리 가져올 수 있다는 뜻임.

즉, 공유 레이아웃과 로딩 스켈레톤을 미리 요청할 수 있음.

loading skeletons의 의미는 웹 또는 앱에서 컨텐츠가 로드되는 동안 사용자에게 보여지는 빈 화면의 일종임.

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Fserver-rendering-with-streaming.png&w=3840&q=75">

스트리밍을 사용하려면 <u>라우팅 폴더에 `loading.tsx` 파일을 생성</u>
<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Floading-special-file.png&w=3840&q=75">

```TypeScript
export default function Loading() {
  // Add fallback UI that will be shown while the route is loading.
  return <LoadingSkeleton />
}
```

Next.js는 내부적으로 page.tsx 컨텐츠를 `<Suspense>` 경계로 자동 래핑.

미리 가져온 <u>대체 UI는 경로가 로드되는 동안 표시</u>되고, 준비가 되면 <u>실제 컨텐츠로 대체</u>됨.

`<Suspense>` 컴포넌트를 사용하여 <u>중첩된 컴포넌트에 대한 로딩 UI를 만들 수도</u> 있음.

**loading.tsx의 이점**

- 사용자에게 <u>즉각적인 네비게이션과 시각적 피드백 제공</u>
- 공유 레이아웃은 <u>상호 작용 가능</u>, 네비게이션은 중단할 수 있음.
- 개선된 핵심 웹 핵심 지표: TTFB, FCP 및 TTI

네비게이션 환경을 더욱 개선하기 위해 Next.js는 <u>`<Link>` 컴포넌트를 사용하여 클라이언트 측 전환을 수행</u>함.

#### 1.4 Client-side transitions

일반적으로 서버 렌더링 페이지로 이동하면 전체 페이지가 로드됨.

- 이로 인해 state가 삭제되고, 스크롤 위치가 재설정되며, 상호작용이 차단됨.

Next.js는 `<Link>` 컴포넌트를 사용하는 클라이언트 측 전환을 통해 이를 방지함. 페이지를 다시 로딩하는 대신 다음과 같은 방법으로 컨텐츠를 동적으로 업데이트 함.

공유 레이아웃과 UI를 유지함.

현재 페이지를 미리 가져온(prefetching) 로딩 상태 또는 사용 가능한 경우 새 페이지로 바꿈.

클라이언트 측 전환은 서버에서 렌더링된 앱을 클라이언트에서 렌더링된 앱처럼 느껴지게 하는 요소

또한 프리페칭 및 스트리밍과 함께 사용하면 동적 경로에서도 빠른 전환 가능.

### 2. 전환을 느리게 만드는 요인

- Next.js는 <u>최적화를 통해 네비게이션 속도가 빠르게 반응성이 뛰어남.</u>
- 하지만 <u>특정 조건에서는 전환 속도가 여전히 느릴 수</u> 있음.
- 다음은 <u>몇 가지 일반적인 원인과 사용자 경험을 개선하는 방법</u>

#### 2-1 동적 경로 없는 loading.tsx

동적 경로로 이동할 때 클라이언트는 결과를 표시하기 전에 서버의 응답을 기다려야 함.

- 이로 인해 사용자는 앱이 응답하지 않는다는 인상을 받을 수 있음.

부분 프리페칭을 활성화하고, 즉시 네비게이션을 트리거하고, 경로가 렌더링되는 동안 로딩 UI를 표시하려면 동적 경로에 loading.tsx를 추가하는 것이 좋음.

```TypeScript
export default function Loading() {
  return <LoadingSkeleton />
}
```

#### 2.2 동적 세그먼트 없는 generateStaticParams

- 동적 세그먼트는 사전 렌더링 될 수 있지만, generateStaticParams가 누락되어 사전 렌더링되지 않는 경우, 해당 경로는 요청 시점에 동적 렌더링으로 대체됨.
- generateStaticParams를 추가하여 빌드 시점에 경로가 정적으로 생성되도록 할 수 있음.

```TypeScript
export async function generateStaticParams() {
  const posts = await fetch('https://.../posts').then((res) => res.json())

  return posts.map((post) => ({
    slug: post.slug,
  }))
}

export default async function Page({
  params,
}: {
  params: Promise<{ slug: string }>
}) {
  const { slug } = await params
  // ...
}
```

## 2026.09.23 (Week 4)

### Link Component

`<Link>`는 HTML `<a>` 요소를 확장하여 프리페칭(Prefetching)과 라우트 간 클라이언트 사이드 내비게이션 기능을 제공하는 React 컴포넌트임.
Next.js에서 라우트 간 이동을 위해 주로 사용되는 방법임.

```TypeScript
import Link from "next/Link";

export default function Page() {
  return <Link href="/dashboard">DashBoard</Link>
}
```

다음과 같은 prop을 `<Link>` 컴포넌트에 전달할 수 있음.

`href` -> `href="/dashboard"` / Type: String or Object (필수)

`replace` -> `replace={false}` / Type: Boolean

`scroll` -> `scroll={false}` / Type: Boolean

`prefetch` -> `prefetch={false}` / Type: Boolean

`onNavigate` -> `onNavigate={(e) => {}}` / Type: Function

`transitionTypes` -> `transitionTypes={['slide-in']}` / Type: string[]

`href` 속성을 제외한 나머지 속성은 optional임.

### Creating a nested route(중첩 라우트 만들기)

중첩 라우트는 다중 URL 세그먼트로 구성된 라우트임.

예를 들어, `/blog/[slug]` 경로는 세 개의 세그먼트로 구성됨.

- `/` (Root Segment)
- `blog` (Segment)
- `[slug]` (Leaf Segment)

Next.js에서

- 폴더는 URL 세그먼트에 매핑되는 경로 세그먼트를 정의하는데 사용됨.
- 즉 폴더가 URL 세그먼트가 된다는 의미
- 파일(예: page 및 layout)은 세그먼트에 표시되는 UI를 만드는데 사용됨.
- 폴더를 중첩하면 중첩된 라우트를 만들 수 있음.

예를 들어 `/blog` 에 대한 경로를 추가하려면 app 디렉터리에 blog라는 폴더를 만들고 `/blog` 에 공개적으로 액세스할 수 있도록 하려면 `page.tsx` 파일을 추가하면 됨.

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Fblog-nested-route.png&w=3840&q=75">

폴더를 계속 중첩하여 중첩된 경로를 만들 수 있음.

예를 들어 특정 블로그 게시물에 대한 경로를 만들려면 blog 안에 새 `[slug]` 폴더를 만들고 page 파일을 추가함.

폴더 이름을 대괄호(예: `[slug]`)로 묶으면 데이터에서 여러 페이지를 생성하는데 사용되는 동적 경로 세그먼트가 생성됨. 예) 블로그 게시물, 제품 페이지 등

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Fnested-layouts.png&w=3840&q=75">

### [slug]의 이해

slug는 사이트의 특정 페이지를 쉽게 읽을 수 있는 형태로 식별하는 URL의 일부

- 신문이나 잡지 등에서 핵심 의미를 포함하는 단어만을 조합해 간단 명료하게 제목을 작성하는 것을 슬러그라고 하는 것에서 유래했음.

문서의 경로 `/blog/[slug]`의 `[slug]` 부분은 불러올 데이터의 key를 말함.

따라서 데이터에는 slug key가 반드시 있어야 함.

```TypeScript
// posts.ts
// dummy data

export const posts = [
  {
    slug: "nextjs",
    title: "Next.js 소개",
    content: "Next.js는 React 기반의 풀스택 프레임워크입니다.",
  },
  {
    slug: "routing",
    title: "App Router 알아보기",
    content: "Next.js 13부터는 App Router가 도입되었습니다.",
  },
  {
    slug: "ssr-ssg",
    title: "SSR vs SSG",
    content: "서버 사이드 렌더링과 정적 사이트 생성의 차이를 알아봅니다.",
  },
  {
    slug: "dynamic-routes",
    title: "동적 라우팅",
    content: "Next.js에서 [slug]를 활용한 라우팅 방식입니다.",
  },
];
```

예를 들어 첫번째 데이터를 호출하는 경우라면 `/blog/nextjs` 라고 호출함.

`[slug]`는 반드시 slug일 필요는 없음. 단, `[foo]`라고 했다면 데이터에 반드시 foo key(필드)가 있어야 함.

### Rendering with search params(검색 매개변수를 사용한 렌더링)

**무엇을 언제 사용해야 할까?**

- 페이지에 대한 데이터를 로드하기 위해 검색 매개변수가 필요한 경우(예: 페이지 매김, 데이터베이스에서 필터링) searchParams prop을 사용함.
- 검색 매개변수가 클라이언트에서만 사용되는 경우(예: props를 통해 이미 로딩된 목록을 필터링 하는 경우) useSearchParams를 사용함.
- 콜백이나 이벤트 핸들러에서 new URLSearchParams(window.location.search)를 사용하여 리렌더링을 하지 않고도 검색 매개변수를 읽어올 수 있음.

**searchParams**

- URL의 쿼리 문자열(Query String)을 읽는 방법
- 예시 URL: `/products?category=shoes&page=2`
- 여기서 `category=shoes`, `page=2`가 _search parameters_
- Next.js의 App Router에서 searchParams는 다음과 같이 사용할 수 있음

```TypeScript
export default function ProductPage({ searchParams }) {
  return <p>카테고리: {searchParams.category}</p>
}
```

### 동적 렌더링

Next.js에서 페이지는 크게 정적(static) 또는 동적(dynamic)으로 렌더링될 수 있음.

searchParams는 요청이 들어와야만 값을 알 수 있기 때문에, Next.js는 이 페이지를 정적으로 미리 생성할 수 없고, 요청이 올 때마다 새로 렌더링해야 함.

따라서 해당 페이지는 자동으로 동적 렌더링(dynamic rendering)으로 처리됨.

즉, searchParams를 사용하는 순간 Next.js는 "이 페이지는 요청이 들어와야 동작하네?" -> "그럼 정적으로 미리 만들 수 없겠다!" 라고 판단함.

## 2026.09.16 (Week 3)

### Folder and file conventions (폴더 및 파일 규칙)

#### [병렬 및 가로채기 라우팅] Parallel and Intercepted Routes

- 이러한 기능은 슬롯 기반 레이아웃이나 모달 라우팅과 같은 특정 UI 패턴에 적합함.
- 부모 레이아웃에서 렌더링되는 명명된 슬롯(named slots)에는 @slot을 사용함.
- 인터셉트 패턴을 사용하면 URL을 변경하지 않고도 현재 레이아웃 내에서 다른 경로를 렌더링할 수 있음.
- 예를 들면 목록 위에 모달 형태로 상세 보기를 표시할 때 사용할 수 있음.

| Pattern (docs) | Meaning                        | 일반적인 사용 사례                       |
| -------------- | ------------------------------ | ---------------------------------------- |
| @folder        | 명명된 슬롯(Named slot)        | 사이드바 + 메인 콘텐츠                   |
| (.)folder      | 동일 레벨 가로채기(Intercept)  | 모달에서 형제 라우트 미리보기            |
| (..)folder     | 한 단계 위 가로채기(Intercept) | 부모의 자식 라우트를 오버레이로 열기     |
| (..)(..)folder | 두 단계 위 가로채기(Intercept) | 깊게 중첩된 라우트를 오버레이로 열기     |
| (...)folder    | 루트에서 가로채기(Intercept)   | 현재 화면에 루트 기준의 다른 라우트 표시 |

### Organizing your project

#### [컴포넌트 계층] Component Hierarchy

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Ffile-conventions-component-hierarchy.png&w=3840&q=75">

- 라우트 세그먼트에 정의된 특수 파일은 `layout.js` → `template.js` → `error.js` → `loading.js` → `not-found.js` → `page.js` 또는 중첩된 `layout.js` 순서로 렌더링됨.
- `layout.js`는 라우트 세그먼트의 가장 바깥에서 공통 UI를 제공하며, 하위의 모든 특수 파일과 페이지를 감쌈.
- `template.js`는 `layout.js`와 하위 컴포넌트 사이에 위치하며, 자신의 라우트 세그먼트가 변경되면 고유한 키를 가진 새 인스턴스로 다시 마운트됨.
- `error.js`는 하위 컴포넌트를 React Error Boundary로 감싸고, 오류가 발생하면 대체 UI를 표시함.
- `loading.js`는 하위 컴포넌트를 React Suspense Boundary로 감싸고, 콘텐츠가 준비되는 동안 로딩 UI를 표시함.
- `not-found.js`는 라우트 세그먼트에서 `notFound()`가 호출되었을 때 찾을 수 없음 UI를 렌더링함.
- `page.js`는 해당 경로에서 실제로 표시되는 UI이며, 같은 세그먼트의 컴포넌트 계층에서 가장 안쪽에 위치함.

#### [중첩된 컴포넌트 계층] Nested Component Hierarchy

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Fnested-file-conventions-component-hierarchy.png&w=3840&q=75">

- 특수 파일의 컴포넌트 계층은 중첩 라우트에서도 재귀적으로 적용됨.
- 자식 라우트 세그먼트의 컴포넌트는 부모 세그먼트의 `layout.js`, Error Boundary, Suspense Boundary 내부에 중첩됨.
- 예를 들어 `/dashboard/settings`의 `settings` 세그먼트는 부모인 `dashboard` 세그먼트의 레이아웃과 오류·로딩 UI를 상속하면서 자체 레이아웃과 오류·로딩 UI를 추가할 수 있음.
- 따라서 부모 세그먼트의 공통 UI는 유지되고, 하위 세그먼트별 로딩 상태와 오류 처리를 독립적으로 구성할 수 있음.

#### src folder

프로젝트 파일을 app 폴더에 함께 저장할 수는 있지만 꼭 그럴 필요는 없음.

원한다면 app 디렉터리 외부에 보관할 수도 있음.

<img src="https://nextjs.org/_next/image?url=https%3A%2F%2Fh8DxKfmAPhn8O0p3.public.blob.vercel-storage.com%2Fdocs%2Fdark%2Fproject-organization-project-root.png&w=3840&q=75">

### layout의 기본 구성

- app/layout.tsx -> 프로젝트 전체를 감싸는 루트 레이아웃
- children -> 라우트 전환 시 해당 페이지나 하위 레이아웃이 들어오는 자리
- metadata -> SEO 정보(title, description 등)를 Next.js가 자동으로 `<head>`에 삽입
