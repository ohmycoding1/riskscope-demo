# RiskScope AI · PWA 데모

VLM × RAG 기반 현장 안전 코파일럿 — 2026 AI Youth Challenge 데모 버전

## 구성

```
riskscope-pwa/
├── index.html            # 메인 앱 (React + Tailwind, 단일 파일)
├── manifest.webmanifest  # PWA 매니페스트 (홈 화면 설치)
├── sw.js                 # 서비스 워커 (오프라인 캐싱)
└── icons/                # 앱 아이콘 (192/512/maskable/apple)
```

## 데모 모드 안내

이 버전은 **Mock 분석 모드**입니다. API 키 없이 어디서나 시연 가능해요.

- 사진은 아무거나 업로드 가능 (AI Hub 데이터셋 사진 권장)
- **건설업→전기 설비**, **건설업→비계·발판**, **조선업→블록 용접** 조합은 상세한 전용 분석 결과 제공
- 나머지 조합은 일반 분석 결과
- 실제 VLM·RAG 연결은 W5~W8에 Next.js 버전에서 진행 (별도 백엔드 필요)

## 로컬 실행

```bash
cd riskscope-pwa
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080
```

⚠ `index.html` 더블클릭(file://)으로도 열리지만, 서비스 워커·PWA 설치는 http(s) 환경에서만 동작합니다.

## GitHub Pages 배포 (5분)

1. GitHub에서 새 저장소 생성 (예: `riskscope-demo`)
2. 이 폴더 내용 전체 업로드
   ```bash
   git init && git add . && git commit -m "RiskScope PWA demo v1"
   git remote add origin https://github.com/ohmycoding1/riskscope-demo.git
   git push -u origin main
   ```
3. 저장소 Settings → Pages → Source: `main` 브랜치 → Save
4. 1~2분 후 `https://ohmycoding1.github.io/riskscope-demo/` 에서 접속

## 스마트폰 설치 (PWA)

- **안드로이드 Chrome**: 사이트 접속 → 메뉴(⋮) → "홈 화면에 추가"
- **아이폰 Safari**: 사이트 접속 → 공유(□↑) → "홈 화면에 추가"

설치하면 일반 앱처럼 아이콘으로 실행되고, 오프라인에서도 동작합니다.

## 시연 시나리오 (본선 PT용)

1. **홈** — 계절 경고 자동 표시 + 6개 산업 카드 보여주기
2. **안전 브리핑** — 조선업 선택 → 대불산단 통계 → 체크리스트 전체 체크 → "위험성평가서 생성하기" 자동 노출
3. **촬영** — AI Hub 전기설비 사진 업로드 → 건설업 → 전기 설비 → 외국인 2명 설정
4. **분석** — 3단계 파이프라인 애니메이션 (VLM → RAG → LLM)
5. **결과·검토 게이트** — DRAFT 배너 → PDF 잠김 확인 → 검토 탭에서 3단계 승인 → PDF 해제
6. **다국어 카드** — 베트남어·크메르어 카드 전환
7. **관리자** — 미검토 알림 + 산업별 차트

## 주의

- 분석 이력은 브라우저 localStorage에 저장됩니다 (기기별 분리, 시크릿 모드에선 휘발)
- Tailwind/React를 CDN에서 불러오므로 첫 로드에는 인터넷 필요. 이후 서비스 워커가 캐싱
