# 📈 StockFlow Pro: 프리미엄 통합 주식 현황판

StockFlow Pro는 실시간 시장 흐름을 한눈에 파악하고 직관적인 의사결정을 돕는 고성능 금융 대시보드 웹 어플리케이션입니다. 복잡한 시장 데이터를 시각적으로 재구성하여 개인 투자자에게 최적화된 경험을 제공합니다.

![StockFlow Dashboard Preview](https://img.shields.io/badge/Status-Beta-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## ✨ 핵심 기능 (Key Features)

### 1. 실시간 전문 캔들스틱 차트
- **Lightweight Charts™ 도입:** TradingView의 기술력을 바탕으로 한 업계 표준 차트 라이브러리를 사용하여 부드럽고 정확한 캔들 렌더링을 지원합니다.
- **실시간 데이터 시뮬레이션:** 1분봉 단위의 OHLC(시가, 고가, 저가, 종가) 데이터를 실시간으로 생성하여 시장의 긴박함을 재현합니다.
- **인터랙티브 경험:** 마우스 휠을 통한 줌 인/아웃, 드래그를 통한 시점 이동, 십자선 기능을 지원합니다.

### 2. 시장 대시보드 (Market Overview)
- **주요 지수 위젯:** KOSPI, KOSDAQ, NASDAQ, S&P 500의 실시간 수치와 전일 대비 등락률을 상단 바에서 상시 확인 가능합니다.
- **시장 히트맵 (Heatmap):** KOSPI 상위 종목들의 등락을 색상의 강도로 표현하여 전체적인 시장 분위기를 즉각적으로 파악할 수 있습니다.

### 3. 실시간 종목 시세 테이블
- 삼성전자, SK하이닉스, 현대차 등 국내 주요 10개 종목의 현재가, 전일 대비 변동액, 등락률, 거래량을 테이블 형식으로 제공합니다.
- 시세 변동 시 셀이 반짝이는 애니메이션 효과를 통해 데이터의 변화를 놓치지 않게 도와줍니다.

### 4. 사용자 편의 기능
- **다크 모드 지원:** 야간 투자 시 눈의 피로를 줄이기 위한 고대비 다크 모드 테마를 탑재했습니다.
- **반응형 디자인:** 다양한 화면 크기에서도 대시보드 레이아웃이 깨지지 않도록 최적화되어 있습니다.

---

## 🛠 기술 스택 (Tech Stack)

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Charts:** [Lightweight Charts](https://github.com/tradingview/lightweight-charts) (by TradingView)
- **Icons:** Unicode Emojis (System Native)
- **Font:** Pretendard / Apple SD Gothic Neo

---

## 🚀 시작하기 (Getting Started)

본 프로젝트는 별도의 백엔드 서버나 설치 과정 없이 브라우저에서 즉시 실행 가능합니다.

1. 이 저장소를 클론하거나 `index.html` 파일을 다운로드합니다.
   ```bash
   git clone https://github.com/JJOBO/DCEO.git
   ```
2. 브라우저(Chrome, Edge, Safari 권장)에서 `index.html` 파일을 엽니다.
3. 인터넷이 연결된 환경이라면 CDN을 통해 차트 라이브러리가 로드되어 실시간 시뮬레이션이 시작됩니다.

---

## 📅 로드맵 (Roadmap)

- [ ] **Phase 1:** 실제 주식 API (Open API) 연동을 통한 리얼타임 데이터 수급
- [ ] **Phase 2:** 자산 연동 서비스 및 포트폴리오 분석 리포트 기능 추가
- [ ] **Phase 3:** 사용자 지정 기술적 지표(RSI, MACD, 볼린저 밴드 등) 추가 및 알림 설정

---

## 📄 라이선스 (License)

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자유롭게 수정 및 배포가 가능합니다.

---

**StockFlow Pro** - *당신의 투자를 더 스마트하게.*
