<p align="center"><img src="docs/screenshots/70/app-icon.jpg" width="96" alt="여울목 앱 아이콘"></p>

<h1 align="center">여울목 iOS</h1>

<p align="center">계곡에 가기 전, 물부터 확인하는 앱</p>

<p align="center">
<a href="https://apps.apple.com/kr/app/id6835930285"><b>App Store</b></a> ·
<a href="https://github.com/yeoulmok/server"><b>서버 저장소</b></a> ·
<a href="docs/images/intro.jpg"><b>소개 이미지</b></a>
</p>

<br>

계곡은 맑은 날에도 상류에 내린 비로 물이 갑자기 불어납니다. 여울목은 강원을 중심으로 계곡 126곳의 강수 · 수위 관측 자료를 보고 위험 단계를 판정해, 구독한 계곡이 위험해지면 알림으로 알려 줍니다.

- **팀**: 2인 (iOS 1 · 서버 1) · 강릉과학산업진흥원 「My AI 랩」 우수 사례 선정
- **출시**: App Store 1.0 (2026.12) · iOS 17.0 이상 · iPhone 전용

<br>

## 화면

<table>
<tr>
<td width="20%" align="center" valign="top"><b>홈</b><br><br><img src="docs/screenshots/83/home.jpg" width="150" alt="구독한 계곡의 위험 단계를 보여 주는 홈"><br><sub>가장 먼저 볼 계곡과 구독 목록</sub></td>
<td width="20%" align="center" valign="top"><b>상세 수치</b><br><br><img src="docs/screenshots/107/after-rain.jpg" width="150" alt="강수와 수위의 최근 3시간 그래프"><br><sub>단계 기준과 최근 3시간 그래프</sub></td>
<td width="20%" align="center" valign="top"><b>경보</b><br><br><img src="docs/screenshots/72/alarm.jpg" width="150" alt="위험 단계의 전체 화면 경보"><br><sub>행동 요령과 반복 경보음</sub></td>
<td width="20%" align="center" valign="top"><b>근처 계곡</b><br><br><img src="docs/screenshots/72/nearby.jpg" width="150" alt="내 위치 근처 계곡 지도와 목록"><br><sub>지도와 거리순 목록</sub></td>
<td width="20%" align="center" valign="top"><b>검색</b><br><br><img src="docs/screenshots/96/filter-more.jpg" width="150" alt="지역으로 거르는 계곡 검색"><br><sub>지역 필터와 나눠 불러오기</sub></td>
</tr>
</table>

<sub>일부 화면은 예시 데이터입니다.</sub>

<br>

## 먼저 정한 안전 규칙

홍수 경보 앱에서 가장 위험한 것은, 모르는 상태가 안전해 보이는 것이라고 봤습니다. 그래서 화면보다 규칙을 먼저 정하고 테스트로 고정했습니다.

| 규칙 | 화면에서 | 테스트 |
|:--|:--|:--|
| **판정 불가 ≠ 안전** | 회색과 물음표로 표시하고, 목록에서 안전보다 위에 둡니다. 앱이 모르는 단계 값도 판정 불가로 처리합니다. | `unknownNeverLooksSafe` |
| **값 없음 ≠ 0** | 0mm는 '비 안 옴', 값 없음은 '–'로 표시하고 막대를 그리지 않습니다. | `nullValuesStayNilNotZero` `missingValueDrawsNoBar` |
| **끊긴 자료는 기준 시각과 함께** | 연결이 끊기면 저장해 둔 정보를 보여 주되, 언제 기준인지 항상 표시합니다. | `bannerTextHasDateAndKoreanTime` |

<br>

## 해결한 문제

### 1. 연결은 멀쩡한데 뜨던 오프라인 배너 ([#99](https://github.com/yeoulmok/ios/pull/99))

- **문제**: 검색 목록을 100줄 넘게 내린 뒤 상세에 갔다 오면, "연결할 수 없어 …" 배너가 떴습니다.
- **원인**: 보던 줄 수만큼 다시 받으려고 `limit=111`을 보냈는데, 서버는 100까지만 받아 422로 거절했습니다. Mock에는 이 제한이 없어 테스트가 잡지 못했습니다.
- **해결**: 100줄씩 나눠 받고, Mock도 서버와 같은 범위만 받게 했습니다.

### 2. 화면이 다시 보일 때마다 나가던 같은 요청 ([#104](https://github.com/yeoulmok/ios/pull/104) · [#105](https://github.com/yeoulmok/ios/pull/105))

- **문제**: 상세에서 돌아오거나 탭을 바꿀 때마다 같은 자료를 다시 받았습니다. 응답은 작지만 요청 한 번에 약 0.25~0.4초가 걸렸습니다.
- **해결**: 저장소 앞에 60초 메모리 캐시를 끼우고, 동시에 온 같은 요청은 하나로 합쳤습니다. 화면은 `ValleyRepository` 프로토콜만 알고 있어 거의 고치지 않았습니다.
- **안전 기준**: 당겨서 새로고침하거나 푸시가 오면 캐시를 비워 항상 새 자료를 받습니다.

### 3. 위치를 못 받으면 멈추던 홈 ([#68](https://github.com/yeoulmok/ios/pull/68))

- **문제**: 위치 권한은 있는데 위치가 늦게 오면, 홈이 로딩에서 멈췄습니다.
- **해결**: 위치는 최대 1.5초만 기다리고, 늦으면 위치 없이 목록부터 보여 줍니다.

<br>

## 구조

```
SwiftUI View → ViewModel (@Observable) → ValleyRepository (protocol)

ValleyRepository
├─ CachingValleyRepository      60초 메모리 캐시
│  └─ ServerValleyRepository    실제 서버
└─ MockValleyRepository         테스트 · 미리보기
```

- `Features/` 화면별 코드 · `Shared/` 모델 · 네트워크 · 저장소 · 공통 부품 · `Mock/` 가짜 응답 (출시 빌드에서 제외)
- **기술**: SwiftUI · Swift Concurrency · URLSession · APNs · AVFoundation · MapKit · Swift Charts · Keychain. 외부 라이브러리는 쓰지 않습니다.
- **테스트**: 단위 377개 (Swift Testing) · UI 63개 (XCUITest)

<br>

## 실행 방법

Xcode 27 이상이 필요합니다.

```bash
cp yeoulmok/Config.example.xcconfig yeoulmok/Config.xcconfig
```

1. `Config.xcconfig`의 `API_BASE_URL`에 서버 API 주소를 넣습니다. 끝에 `/api`를 붙이고, xcconfig에서는 `//`가 주석이라 `https:/$()/` 형태로 씁니다.
2. `yeoulmok/yeoulmok.xcodeproj`를 열고 `yeoulmok` 스킴을 실행합니다.
3. 서버 없이 보려면 실행 옵션에 `-useMockData`를 넣습니다 (Debug 빌드).
4. 빌드와 단위 테스트는 `./scripts/check.sh`로 한 번에 확인합니다.

`Config.xcconfig`와 비밀 값(APNs 키 `.p8`, 토큰 등)은 커밋하지 않습니다.

<br>

## 개발 규칙

- 기능 하나 = 이슈 하나 = 브랜치 하나 = PR 하나. 기능 ID(예: `APP-HOME-01`)로 기획 문서 · 이슈 · PR을 잇습니다.
- 브랜치 `feat/12-subscribed-list` · 커밋 `유형: 한 일 (#이슈번호)` · PR 제목 `[기능 ID] 작업 요약`
- `main`에는 직접 push하지 않고, PR → Squash merge로만 반영합니다.
- AI(Claude Code)는 계획을 승인받은 뒤 구현합니다. 판정 기준은 사람이 정하고, AI가 테스트를 고쳐서 통과시키지 못하게 합니다. 자세한 규칙은 [CLAUDE.md](CLAUDE.md)에 있습니다.

<br>

---

<sub>판단 보조 정보이며 공식 재난경보를 대체하지 않습니다. 자료: 한강홍수통제소, 기상청</sub>
