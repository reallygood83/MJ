# 김문정(배움의 달인) 공식 프로필

> 주식회사 달인랩 대표 · 테크빌교육 이사 · 유튜브 「배움의 달인」 운영자 김문정의 공식 사이트입니다.

공식 URL: [https://moonjung.kim/](https://moonjung.kim/)

## 프로젝트 소개

AI 에이전트·업무 자동화 전문가 김문정의 공식 프로필 페이지입니다. 검색엔진과 AI 답변 엔진이 인용하기 쉬운 시맨틱 구조, 메타데이터, 구조화 데이터를 포함합니다.

### 주요 구성
- 공식 프로필, 방송·미디어 출연, 운영 채널 및 프로젝트
- AI 특강·연수 및 컨설팅 안내
- FAQ 및 강연·협업 문의
- `robots.txt`, `sitemap.xml`, `llms.txt`, Open Graph 이미지

## 기술 스택

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Styling**: Tailwind CSS CDN, Neo-Brutalism UI
- **Icons**: Font Awesome 6
- **Fonts**: Pretendard
- **Deployment**: Vercel (`npm run build` 후 `public/` 배포)

## 로컬 실행

```bash
npm install
npm run build
npx serve public -l 3000
```

## 빌드 산출물

`npm run build`는 아래 파일을 `public/`으로 복사합니다.

- `index.html`
- `assets/`
- `profile.jpg`
- `profile.svg`
- `og-image.png`
- `robots.txt`
- `sitemap.xml`
- `llms.txt`

## OG 이미지 재생성

`og-image.html`을 1200×630으로 렌더링한 뒤 `og-image.png`로 저장합니다.
