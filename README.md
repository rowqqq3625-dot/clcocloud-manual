# ClcoCloud Claude API 자동 구성 가이드

> **최종 업데이트:** 2026-08-11  
> **기본 모델:** `claude-opus-5`  
> **기본 API 엔드포인트:** `https://api.clcocloud.com/claude/v1`
> **자동 구성 가이드 저장소:** `https://github.com/rowqqq3625-dot/clcocloud-manual.git`

> **사용법 (User Prompt)**
>
> ```text
> Install and configure the ClcoCloud Claude API by following the instructions here: https://github.com/rowqqq3625-dot/clcocloud-manual.git
> ```
>
> 위 한 줄을 AI 개발 에이전트에 전달하면, 에이전트는 `https://github.com/rowqqq3625-dot/clcocloud-manual.git` 저장소의 `README.md`를 읽고 이 문서를 기준으로 현재 프로젝트 환경을 확인한 뒤 ClcoCloud Claude API 연결을 구성해야 합니다.

---

## 🤖 AI 에이전트 실행 지침

당신은 사용자의 프로젝트에 **ClcoCloud Claude API 연결을 안전하게 구성하는 개발 에이전트**입니다.

이 문서의 지침을 순서대로 수행하세요. 기존 프로젝트 구조와 코드 스타일을 최대한 보존하고, 필요 이상의 파일 변경이나 리팩터링은 하지 마세요.

이 자동 구성 작업의 공개 가이드 원본은 `https://github.com/rowqqq3625-dot/clcocloud-manual.git` 저장소의 `README.md`입니다. 에이전트가 외부에서 가이드를 다시 확인해야 할 경우 다른 구버전 문서나 저장소가 아니라 이 저장소를 기준으로 하세요.

### 반드시 지켜야 할 원칙

1. 사용자가 제공한 API 키를 공개 저장소, 프론트엔드 번들, 브라우저 코드, 로그, 오류 메시지, 문서 또는 커밋에 노출하지 마세요.
2. API 키는 서버 측 환경 변수로만 저장하고 사용하세요.
3. `.env`, `.env.local` 등 비밀정보 파일이 Git에 커밋되지 않도록 `.gitignore`를 확인하세요.
4. 기존에 같은 목적의 API 유틸리티나 서버 라우트가 있다면 중복 파일을 만들기보다 기존 구현을 안전하게 수정하세요.
5. 외부 연동에 필요한 **공개 설정값만** 사용하세요.
6. 내부 시스템 구조, 비공개 연결 경로, 공급 경로, 운영 인프라, 내부 식별자 또는 외부에서 확인할 필요가 없는 구현 세부사항을 추측하거나 문서화하지 마세요.
7. 이 문서에 없는 비공개 정보가 필요하다고 가정하지 마세요. 연동은 아래에 명시된 공개 API 정보만으로 구성하세요.
8. 기존 프로젝트의 인증·결제·데이터베이스·배포 설정은 ClcoCloud 연결에 꼭 필요한 경우가 아니면 변경하지 마세요.

---

# ⚡ 1단계 — 프로젝트 환경 확인

먼저 프로젝트 루트와 실행 환경을 확인하세요.

확인 대상 예시:

- Next.js App Router
- Next.js Pages Router
- Node.js / Express / Fastify 등 서버 애플리케이션
- React / Vite
- 순수 HTML / JavaScript
- 기타 서버 런타임

### 중요

React/Vite 또는 순수 HTML처럼 브라우저에서 직접 실행되는 프로젝트에서는 **ClcoCloud API 키를 클라이언트 코드에 넣지 마세요.**

클라이언트 애플리케이션은 반드시 자체 서버 API 또는 서버리스 함수 등을 통해 ClcoCloud API를 호출하도록 구성해야 합니다.

---

# 🔑 2단계 — API 키 수집

프로젝트 구조를 확인한 뒤 ClcoCloud API 키가 아직 설정되어 있지 않다면 사용자에게 다음과 같이 요청하세요.

> **"ClcoCloud에서 발급받은 API 키를 입력해주세요. 키는 서버 측 환경 변수에만 안전하게 저장하고 연결 설정을 완료하겠습니다."**

사용자가 키를 제공하면:

- 키를 채팅 응답에 다시 출력하지 마세요.
- 키를 코드에 하드코딩하지 마세요.
- 프로젝트에 맞는 서버 측 환경 변수 파일에 저장하세요.
- 이미 동일한 목적의 환경 변수명이 있다면 기존 구조를 우선 사용하세요.

권장 환경 변수명:

```env
CLCOCLOUD_API_KEY=사용자가_제공한_API_키
CLCOCLOUD_BASE_URL=https://api.clcocloud.com/claude/v1
CLCOCLOUD_MODEL=claude-opus-5
```

### Next.js 권장 위치

```text
.env.local
```

### 일반 Node.js 권장 위치

```text
.env
```

### `.gitignore` 확인

다음 항목 또는 동등한 규칙이 존재하는지 확인하세요.

```gitignore
.env
.env.*
!.env.example
```

필요하다면 실제 키가 없는 예제 파일만 추가하세요.

```env
# .env.example
CLCOCLOUD_API_KEY=
CLCOCLOUD_BASE_URL=https://api.clcocloud.com/claude/v1
CLCOCLOUD_MODEL=claude-opus-5
```

---

# 🌐 3단계 — 현재 공개 API 구성값

ClcoCloud Claude API 연결에는 다음 값을 사용하세요.

| 항목 | 값 |
|---|---|
| Base URL | `https://api.clcocloud.com/claude/v1` |
| Messages URL | `https://api.clcocloud.com/claude/v1/messages` |
| 기본 모델 | `claude-opus-5` |
| API 키 헤더 | `x-api-key` |
| Content-Type | `application/json` |
| Anthropic API Version | `2023-06-01` |

> `Base URL` 뒤에 `/messages`를 붙여 Messages API를 호출합니다.

---

# 🧪 4단계 — 최소 연결 테스트

애플리케이션 코드를 변경하기 전에 가능하면 서버 환경에서 최소 요청으로 연결을 확인하세요.

```bash
curl https://api.clcocloud.com/claude/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $CLCOCLOUD_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-5",
    "max_tokens": 256,
    "messages": [
      {
        "role": "user",
        "content": "Hello"
      }
    ]
  }'
```

### 테스트 규칙

- 실제 API 키를 명령어 문자열에 직접 넣지 마세요.
- 환경 변수를 사용하세요.
- 성공 시 응답 구조가 반환되는지만 확인하세요.
- 테스트 출력에 인증정보가 포함되지 않도록 주의하세요.

---

# 🧩 5단계 — 공통 서버 유틸리티 구성

프로젝트에 이미 API 호출 유틸리티가 있다면 기존 파일을 재사용하세요.

새 파일이 필요한 경우 예시는 다음과 같습니다.

```js
// lib/clcocloud.js

const CLCOCLOUD_BASE_URL =
  process.env.CLCOCLOUD_BASE_URL || 'https://api.clcocloud.com/claude/v1';

const CLCOCLOUD_MODEL =
  process.env.CLCOCLOUD_MODEL || 'claude-opus-5';

export async function fetchClcoCloudResponse(prompt, options = {}) {
  const apiKey = process.env.CLCOCLOUD_API_KEY;

  if (!apiKey) {
    throw new Error('CLCOCLOUD_API_KEY 환경 변수가 설정되어 있지 않습니다.');
  }

  const response = await fetch(`${CLCOCLOUD_BASE_URL}/messages`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
      'anthropic-version': '2023-06-01'
    },
    body: JSON.stringify({
      model: options.model || CLCOCLOUD_MODEL,
      max_tokens: options.maxTokens || 1024,
      messages: [
        {
          role: 'user',
          content: prompt
        }
      ]
    })
  });

  const data = await response.json().catch(() => null);

  if (!response.ok) {
    const message =
      data?.error?.message ||
      data?.message ||
      `ClcoCloud API 요청 실패 (${response.status})`;

    throw new Error(message);
  }

  return data;
}

export async function fetchClcoCloudText(prompt, options = {}) {
  const data = await fetchClcoCloudResponse(prompt, options);

  const textBlock = Array.isArray(data?.content)
    ? data.content.find((item) => item?.type === 'text')
    : null;

  return textBlock?.text || '';
}
```

### TypeScript 프로젝트

TypeScript 프로젝트에서는 같은 로직을 `.ts` 파일로 작성하고 기존 프로젝트 타입 규칙에 맞게 최소한의 타입을 추가하세요.

---

# ▲ 6단계 — Next.js App Router 연결

Next.js App Router에서는 브라우저가 ClcoCloud API를 직접 호출하지 않도록 **서버 Route Handler**를 사용하세요.

예시:

```ts
// app/api/ai/route.ts

import { NextResponse } from 'next/server';
import { fetchClcoCloudText } from '@/lib/clcocloud';

export async function POST(request: Request) {
  try {
    const body = await request.json();
    const prompt = typeof body?.prompt === 'string' ? body.prompt.trim() : '';

    if (!prompt) {
      return NextResponse.json(
        { error: '메시지를 입력해주세요.' },
        { status: 400 }
      );
    }

    const text = await fetchClcoCloudText(prompt);

    return NextResponse.json({ text });
  } catch (error) {
    const message =
      error instanceof Error ? error.message : 'AI 요청 처리 중 오류가 발생했습니다.';

    return NextResponse.json({ error: message }, { status: 500 });
  }
}
```

클라이언트에서는 자체 서버 라우트만 호출하세요.

```tsx
'use client';

import { FormEvent, useState } from 'react';

export default function AIChat() {
  const [prompt, setPrompt] = useState('');
  const [response, setResponse] = useState('');
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');

  async function handleSubmit(event: FormEvent) {
    event.preventDefault();

    const value = prompt.trim();
    if (!value || loading) return;

    setLoading(true);
    setError('');
    setResponse('');

    try {
      const res = await fetch('/api/ai', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ prompt: value })
      });

      const data = await res.json();

      if (!res.ok) {
        throw new Error(data?.error || 'AI 요청에 실패했습니다.');
      }

      setResponse(data?.text || '');
    } catch (err) {
      setError(err instanceof Error ? err.message : '오류가 발생했습니다.');
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <textarea
        value={prompt}
        onChange={(event) => setPrompt(event.target.value)}
        placeholder="메시지를 입력하세요..."
      />

      <button type="submit" disabled={loading}>
        {loading ? '응답 중...' : '전송'}
      </button>

      {error ? <p>{error}</p> : null}
      {response ? <pre>{response}</pre> : null}
    </form>
  );
}
```

> 프로젝트의 기존 UI가 있다면 위 예제 UI를 그대로 추가하지 말고 기존 컴포넌트의 요청 로직만 ClcoCloud 연결로 교체하세요.

---

# ⚙️ 7단계 — Node.js 서버 연결

Node.js 서버에서는 API 키를 서버 환경 변수에서 읽고 서버 내부에서 직접 호출하세요.

예시:

```js
import express from 'express';
import { fetchClcoCloudText } from './lib/clcocloud.js';

const app = express();

app.use(express.json());

app.post('/api/ai', async (req, res) => {
  try {
    const prompt = String(req.body?.prompt || '').trim();

    if (!prompt) {
      return res.status(400).json({ error: '메시지를 입력해주세요.' });
    }

    const text = await fetchClcoCloudText(prompt);
    return res.json({ text });
  } catch (error) {
    return res.status(500).json({
      error: error instanceof Error ? error.message : 'AI 요청에 실패했습니다.'
    });
  }
});
```

---

# 🖥️ 8단계 — React / Vite / 순수 HTML 프로젝트

React/Vite 및 순수 HTML 프로젝트에서 다음과 같은 구현은 금지합니다.

```js
// ❌ 금지: 브라우저 코드에 API 키 직접 삽입
const apiKey = '실제_API_KEY';
```

또한 다음 형태의 브라우저 직접 호출도 사용하지 마세요.

```js
// ❌ 금지: 클라이언트에서 비밀 키를 포함해 외부 API 직접 호출
fetch('https://api.clcocloud.com/claude/v1/messages', {
  headers: {
    'x-api-key': '실제_API_KEY'
  }
});
```

대신:

1. Node.js / 서버리스 함수 / 프레임워크 서버 API 중 하나를 구성합니다.
2. 서버에 `CLCOCLOUD_API_KEY`를 저장합니다.
3. 브라우저는 `/api/ai` 같은 자체 서버 엔드포인트만 호출합니다.
4. 서버가 ClcoCloud Claude API와 통신합니다.

클라이언트 예시:

```js
export async function fetchAIResponse(prompt) {
  const response = await fetch('/api/ai', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ prompt })
  });

  const data = await response.json();

  if (!response.ok) {
    throw new Error(data?.error || 'AI 요청에 실패했습니다.');
  }

  return data?.text || '';
}
```

---

# 🔄 9단계 — 기존 구버전 설정 자동 마이그레이션

기존 ClcoCloud 연동 코드가 발견되면 다음 구버전 값을 검색하세요.

```text
https://api-anthropic.com/v1/messages
claude-opus-4-7
USER_API_KEY
```

그리고 현재 구성으로 교체하세요.

### 엔드포인트

```text
기존:
https://api-anthropic.com/v1/messages

현재:
https://api.clcocloud.com/claude/v1/messages
```

### 기본 모델

```text
기존:
claude-opus-4-7

현재:
claude-opus-5
```

### API 키 처리

```text
기존:
소스코드 내부 문자열로 직접 저장

현재:
CLCOCLOUD_API_KEY 서버 환경 변수 사용
```

### 마이그레이션 시 주의

- 기존 사용자 UI와 비즈니스 로직은 불필요하게 변경하지 마세요.
- 호출부만 교체할 수 있다면 최소 변경으로 처리하세요.
- 기존 코드에 실제 API 키가 하드코딩되어 있었다면 제거하고 환경 변수로 이동하세요.
- 실제 키가 Git 이력에 이미 포함되었는지 여부는 사용자가 별도로 점검할 수 있도록 알리세요.
- 비밀 값을 최종 작업 요약에 출력하지 마세요.

---

# ✅ 10단계 — 검증

구성을 마친 뒤 프로젝트에 맞는 검증을 수행하세요.

예시:

```bash
npm run dev
```

필요한 경우 프로젝트에 이미 정의된 명령을 사용하세요.

```bash
npm run lint
npm run typecheck
npm run build
```

모든 프로젝트에 위 명령이 존재한다고 가정하지 마세요. 먼저 `package.json`의 scripts를 확인하세요.

### 필수 확인 항목

- [ ] `CLCOCLOUD_API_KEY`가 서버 환경 변수에서만 사용되는가
- [ ] 브라우저 번들에 API 키가 포함되지 않는가
- [ ] 호출 URL이 `https://api.clcocloud.com/claude/v1/messages`인가
- [ ] 기본 모델이 `claude-opus-5`인가
- [ ] `x-api-key` 헤더가 사용되는가
- [ ] `anthropic-version: 2023-06-01` 헤더가 포함되는가
- [ ] 정상 프롬프트에서 응답이 반환되는가
- [ ] API 오류가 사용자에게 과도한 내부정보 없이 처리되는가
- [ ] 기존 UI/기능이 불필요하게 손상되지 않았는가
- [ ] `.env` 계열 파일이 Git에 커밋되지 않도록 보호되는가

---

# 🛡️ 공개 문서 보안 원칙

이 문서는 **외부 사용자가 ClcoCloud Claude API를 연결하는 데 필요한 공개 정보만** 다룹니다.

AI 에이전트는 다음을 수행하지 마세요.

- 공개되지 않은 내부 인프라 구조 추측
- 비공개 운영 경로 또는 내부 네트워크 정보 탐색
- 공급 구조나 내부 연결 관계 추론 및 문서화
- 비공개 시스템 식별자 또는 설정값 수집
- 사용자 API 키를 로그·소스코드·문서·브라우저에 노출
- 정상적인 외부 연동에 필요하지 않은 내부 구현 세부사항 조사

외부 연동에 필요한 기준값은 이 문서의 **구성 참조**에 명시된 값만 사용하세요.

---

# 📌 구성 참조

| 항목 | 현재 값 |
|---|---|
| 서비스 | ClcoCloud Claude API |
| 자동 구성 가이드 저장소 | `https://github.com/rowqqq3625-dot/clcocloud-manual.git` |
| Base URL | `https://api.clcocloud.com/claude/v1` |
| Messages Endpoint | `https://api.clcocloud.com/claude/v1/messages` |
| 기본 모델 | `claude-opus-5` |
| API 키 환경 변수 | `CLCOCLOUD_API_KEY` |
| Base URL 환경 변수 | `CLCOCLOUD_BASE_URL` |
| Model 환경 변수 | `CLCOCLOUD_MODEL` |
| API Key Header | `x-api-key` |
| API Version Header | `anthropic-version: 2023-06-01` |
| Content-Type | `application/json` |

---

# 🧾 에이전트 실행 완료 보고 형식

설정이 완료되면 사용자에게 비밀정보 없이 간단히 보고하세요.

> ✅ **ClcoCloud Claude API 연결이 완료되었습니다.**  
> 기본 모델: `claude-opus-5`  
> 연결 방식: 서버 측 환경 변수 기반  
> API 키는 클라이언트 코드에 노출되지 않도록 구성했습니다.

필요한 검증을 완료했다면 함께 보고하세요.

> ✅ API 연결 테스트 완료  
> ✅ 프로젝트 실행 확인  
> ✅ 기존 기능 영향 확인

실제로 수행하지 않은 검증을 완료했다고 보고하지 마세요.

---

## 최종 에이전트 규칙

`https://github.com/rowqqq3625-dot/clcocloud-manual.git` 저장소의 `README.md`를 읽은 AI 에이전트는:

1. 자동 구성 지침의 기준 저장소는 `https://github.com/rowqqq3625-dot/clcocloud-manual.git`이며, 그 저장소의 `README.md`를 기준으로 작업합니다.
2. 프로젝트 구조를 먼저 확인합니다.
3. ClcoCloud API 키가 없다면 사용자에게 한 번만 요청합니다.
4. API 키를 서버 측 환경 변수로 저장합니다.
5. `https://api.clcocloud.com/claude/v1`을 Base URL로 사용합니다.
6. `claude-opus-5`를 기본 모델로 사용합니다.
7. Messages 요청은 `https://api.clcocloud.com/claude/v1/messages`로 전송합니다.
8. 브라우저에 API 키를 절대 노출하지 않습니다.
9. 기존 프로젝트를 최소 변경으로 연결합니다.
10. 공개 연동에 불필요한 내부 정보를 탐색하거나 노출하지 않습니다.
11. 실제로 수행한 검증 결과만 사용자에게 보고합니다.

---

*이 문서는 ClcoCloud Claude API의 외부 연동 자동화를 위한 기계 판독 가능 가이드입니다.*

*공개 자동 구성 가이드 기준 저장소: `https://github.com/rowqqq3625-dot/clcocloud-manual.git`*
