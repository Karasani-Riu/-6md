Pine Script® FAQ 및 가이드 고급편 2 (한국어 번역 통합본)
목차
1. FAQ / 알림 (Alerts)
2. FAQ / 일반 (General)
3. 작성 / 제한 사항 (Writing / Limitations)
4. 작성 / 스크립트 게시 (Writing / Publishing scripts)
5. 작성 / 프로파일링 및 최적화 (Writing / Proling and optimization)
6. 작성 / 디버깅 (Writing / Debugging)
7. 작성 / 스타일 가이드 (Writing / Style guide)
8. FAQ / 데이터 구조 (Data structures)
1. FAQ / 알림
[source: uploaded:Alerts.pdf]
사용자 매뉴얼 / FAQ / 알림
알림
스크립트에서 알림을 사용 가능하게 하려면 어떻게 해야 하나요?
지표 스크립트에서는 알림 트리거를 정의하는 두 가지 방법이 있습니다:
● alertcondition() 함수 사용
● alert() 함수 사용
전략 스크립트에서도 알림 트리거를 정의하는 두 가지 방법이 있습니다:
● alert() 함수 사용
● 주문 체결 이벤트 사용
이러한 방법은 알림 트리거를 사용 가능하게 하지만 알림을 직접 생성하지는 않습니다.
사용자는 "알림 만들기" 대화 상자의 "조건" 드롭다운 메뉴에서 적절한 트리거를
선택하여 스크립트의 알림 트리거를 사용하여 알림을 만들어야 합니다.
프로그래머는 스크립트에서 하나 이상의 유형의 여러 알림 트리거를 정의할 수 있습니다.
알림 유형은 어떻게 다른가요?
사용성
모든 스크립트는 코드 내에 alertcondition() 및 alert() 함수 호출을 포함할 수 있습니다.
그러나 alertcondition() 호출은 스크립트가 지표가 아닌 한 아무런 효과가 없습니다.
라이브러리는 alert() 호출을 포함하는 함수를 내보낼 수 있지만 알림 트리거를 직접
실행할 수는 없습니다.
주문 체결 알림 트리거는 전략에서만 사용할 수 있습니다.
알림 생성 옵션
지표 스크립트의 각 alertcondition() 호출은 "알림 만들기" 대화 상자의 "조건" 드롭다운
메뉴에서 하나의 고유한 트리거와 하나의 해당 옵션을 정의합니다. 사용자가 여러 알림을
원하면 각 알림을 개별적으로 만들어야 합니다.
[Apple Inc 1일 NASDAQ 차트 이미지입니다. 차트에는 MACD 지표와 함께 가격 데이터가
표시됩니다. MACD 선이 시그널 선 위로 교차하면 "MACD 교차 상승" 알림이 트리거되고,
아래로 교차하면 "MACD 교차 하락" 알림이 트리거됩니다. 각 알림 메시지에는 거래소,
티커, 가격 및 거래량과 같은 동적 정보가 포함됩니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
2. FAQ / 일반
[source: uploaded:General.pdf]
사용자 매뉴얼 / FAQ / 일반
FAQ
Heikin Ashi 차트에서 실제 OHLC 가격을 어떻게 얻나요?
Heikin Ashi 차트(또는 Renko, Kagi, PriceBreak 등)가 있고 여기에 Pine 스크립트를
추가했다고 가정해 보겠습니다:
// Pine Script™
//@version=6
indicator("가시적인 OHLC", overlay=true)
c = close
plot(c)
변수 c가 실제 OHLC 가격과 동일하지 않은 Heikin Ashi 종가임을 알 수 있습니다.
왜냐하면 close 내장 변수는 항상 차트의 가시적인 막대(또는 캔들)에 해당하는 값이기
때문입니다.
그렇다면 현재 차트 유형이 비표준인 경우 Pine Script® 코드에서 실제 OHLC 가격을
어떻게 얻을 수 있을까요? request.security() 함수와 ticker.new() 함수를 함께 사용해야
합니다. 다음은 예입니다:
// Pine Script™
//@version=6
indicator("실제 OHLC", overlay=true)
t = ticker.new(syminfo.prex, syminfo.ticker)
realC = request.security(t, timeframe.period, close)
plot(realC)
비슷한 방식으로 다른 OHLC 가격(시가, 고가, 저가)을 얻을 수 있습니다.
표준 차트에서 비표준 OHLC 값을 어떻게 얻나요?
비표준 차트 유형(예: Heikin Ashi 또는 Renko)에서의 백테스팅은 이러한 종류의 차트
막대가 거래 중에 접하게 될 실제 가격 움직임을 나타내지 않으므로 권장되지 않습니다.
전략이 실제 가격으로 진입하고 청산하면서도 Heikin Ashi 기반 신호를 계속 사용하려면
일반 캔들스틱 차트에서 Heikin Ashi 값을 얻는 동일한 방법을 사용할 수 있습니다:
// Pine Script™
//@version=6
strategy("BarUpDn 전략", overlay=true, default_qty_type=strategy.percent_of_equity,
default_qty_value=100) // 예시 값으로 변경
maxIdLossPcntInput = input.oat(1, "일중 최대 손실(%)")
strategy.risk.max_intraday_loss(maxIdLossPcntInput, strategy.percent_of_equity)
needTrade() =>
close > open and open > close[1] ? 1 : close < open and open < close[1] ? -1 : 0
trade = request.security(ticker.heikinashi(syminfo.tickerid), timeframe.period,
needTrade())
if trade == 1
strategy.entry("BarUp", strategy.long)
if trade == -1
strategy.entry("BarDn", strategy.short)
[USDRUB 1일 FOREX.com 차트 이미지입니다. 차트에는 가격 데이터 위에 매수(녹색
위쪽 화살표) 및 매도(빨간색 아래쪽 화살표) 신호가 표시되어 있습니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
3. 작성 / 제한 사항
[source: uploaded:Writing _ Limitations.pdf]
사용자 매뉴얼 / 작성 스크립트 / 제한 사항
제한 사항
소개
시작 페이지에서 언급했듯이:
각 스크립트는 클라우드의 계산 리소스를 사용하므로 사용자 간에 이러한
리소스를 공정하게 공유하기 위해 제한을 부과해야 합니다. 가능한 한 적은
제한을 설정하려고 노력하지만 플랫폼이 원활하게 실행되려면 물론 필요한
만큼 구현해야 합니다. 추가 심볼에서 요청된 데이터 양, 실행 시간, 메모리
사용량 및 스크립트 크기에 제한이 적용됩니다.
Pine Script®를 사용하여 복잡한 스크립트를 개발하는 경우 조만간 부과되는 몇 가지
제한 사항에 직면하게 됩니다. 이 섹션에서는 발생할 수 있는 제한 사항에 대한 개요를
제공합니다. 현재 Pine Script 프로그래머가 스크립트에서 소비하는 리소스에 대한
데이터를 얻을 수 있는 방법은 없습니다. 앞으로 이것이 바뀌기를 바랍니다.
그동안 대규모 프로젝트를 고려할 때는 프로젝트 후반에 스크립트가 제한 사항에 직면할
확률을 평가하기 위해 개념 증명을 만드는 것이 가장 안전합니다.
아래에서는 Pine Script 환경에 부과되는 제한 사항을 설명합니다.
시간
스크립트 컴파일
스크립트는 차트에서 실행되기 전에 컴파일되어야 합니다. 컴파일은 Pine 편집기에서
스크립트를 저장하거나 차트에 스크립트를 추가할 때 발생합니다. 컴파일 시간에 2분의
제한이 부과되며, 이는 스크립트의 크기와 복잡성, 이전 컴파일의 캐시된 버전 사용 가능
여부에 따라 달라집니다. 컴파일이 2분 제한을 초과하면 경고가 발생합니다. 스크립트를
줄여 해당 경고에 유의하십시오. 세 번 연속 경고 후에는 컴파일 시도에 대해 1시간
금지가 적용됩니다. 코드를 최적화할 때 가장 먼저 고려해야 할 사항은 자주 사용되는
세그먼트를 캡슐화하기 위해 함수를 사용하고 코드를 반복하는 대신 함수를 호출하여
반복을 피하는 것입니다.
[레이블 제한 예제 차트 이미지입니다. 차트에는 파란색 배경에 녹색과 빨간색 사각형이
번갈아 표시되어 있으며, 이는 na 값으로 인해 일부 레이블이 표시되지 않음을
나타냅니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
4. 작성 / 스크립트 게시
[source: uploaded:Writing _ Publishing scripts.pdf]
사용자 매뉴얼 / 작성 스크립트 / 스크립트 게시
스크립트 게시
소개
TradingView는 대규모 글로벌 Pine Script® 프로그래머 커뮤니티와 수백만 명의
트레이더를 호스팅합니다. 스크립트 작성자는 커뮤니티 스크립트 저장소에 사용자 지정
지표, 전략 및 라이브러리를 공개적으로 게시하여 커뮤니티의 다른 사람들이 이를
사용하고 배울 수 있도록 할 수 있습니다. 또한 비공개 스크립트를 게시하여 공개 릴리스
초안을 만들거나 기능을 테스트하거나 친구와 공동 작업할 수도 있습니다.
이 페이지에서는 스크립트 게시 프로세스를 설명하고 작성자가 Pine 스크립트를
효과적으로 게시하는 데 도움이 되는 권장 사항을 제공합니다.
주의! 스크립트를 게시하기 전에 하우스 규칙, 스크립트 게시 규칙 및 공급업체 요구
사항을 읽고 이해해야 합니다.
스크립트 게시물
편집 가능한 스크립트가 차트에 있고 Pine 편집기에서 열려 있으면 사용자는 오른쪽
상단의 "지표/전략/라이브러리 게시" 버튼을 선택하여 "스크립트 게시" 창을 열고
스크립트 게시물을 만들 수 있습니다:
[Pine 편집기 스크린샷 이미지입니다. "미제목 스크립트"라는 이름의 스크립트가 열려
있고 오른쪽 상단에 "지표 게시" 버튼이 파란색으로 강조 표시되어 있습니다.]
[비트코인/미국 달러 15분 COINBASE 차트 이미지입니다. LuxAlgo의 "Trendline
Breakout Navigator"라는 Pine Script® 지표가 표시되어 있습니다. 차트에는 여러
추세선과 스윙 포인트가 표시되어 있습니다.]
[Trendline Breakout Navigator [LuxAlgo] 스크립트 페이지 상단 이미지입니다. 게시된
차트의 확대된 보기를 보여줍니다.]
[스크립트 게시 창의 개인 정보 설정 섹션 이미지입니다. "공개" 및 "비공개" 옵션이
표시되어 있으며 "공개"가 선택되어 있습니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
5. 작성 / 프로파일링 및 최적화
[source: uploaded:Writing _ Proling and optimization.pdf]
사용자 매뉴얼 / 작성 스크립트 / 프로파일링 및 최적화
프로파일링 및 최적화
소개
Pine Script®는 효율적인 반복 스크립트 실행을 목표로 하는 클라우드 기반 컴파일
언어입니다. 사용자가 차트에 Pine 스크립트를 추가하면 이 매뉴얼의 실행 모델
페이지에서 설명한 대로 액세스하는 데이터 피드의 사용 가능한 각 막대 또는 틱에 대해
한 번씩 수많은 횟수로 실행됩니다.
Pine Script 컴파일러는 다양한 크기의 스크립트를 수용하고 원활하게 실행되도록 여러
내부 최적화를 자동으로 수행합니다. 그러나 이러한 최적화는 스크립트 실행의 성능 병목
현상을 방지하지는 못합니다. 따라서 실행 시간을 개선해야 할 때 중요한 코드 블록과
줄을 수정하는 방법을 식별하고 스크립트의 런타임 성능을 프로파일링하는 것은
프로그래머의 몫입니다.
이 페이지에서는 Pine 프로파일러로 스크립트의 런타임 및 실행을 프로파일링하고
모니터링하는 방법과 프로그래머가 런타임 성능을 최적화하기 위해 코드를 수정할 수
있는 몇 가지 방법을 설명합니다.
간단한 소개는 다음 비디오를 참조하십시오. 여기서는 예제 스크립트를 프로파일링하고
단계별로 최적화하며 몇 가지 일반적인 스크립트 비효율성을 검토하고 이를 방지하는
방법을 설명합니다:
[Pine 프로파일러 비디오 썸네일 이미지입니다.]
[Pine 편집기의 "더보기" 드롭다운 메뉴 이미지입니다. "개발자 도구" 섹션 아래에
"프로파일러 모드" 스위치가 강조 표시되어 있습니다.]
[프로파일링된 Pine 스크립트의 Pine 편집기 스크린샷 이미지입니다. 코드 줄 왼쪽에
다양한 길이의 주황색 막대와 백분율 값이 표시되어 각 코드 영역의 상대적 런타임
영향을 나타냅니다.]
[프로파일링된 Pine 스크립트의 Pine 편집기 스크린샷 이미지입니다. 왼쪽 여백 상단에
위쪽을 가리키는 녹색 화살표와 함께 빨간색 불꽃 아이콘이 표시되어 보기 창 밖에
중요한 코드 줄이 있음을 나타냅니다.]
[프로파일링된 Pine 스크립트의 Pine 편집기 스크린샷 이미지입니다. 마우스 포인터가
코드 줄 옆 공간에 놓여 있고 해당 줄의 성능 정보(줄 번호, 시간, 실행 횟수)를 보여주는
툴팁이 표시됩니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
6. 작성 / 디버깅
[source: uploaded:Writing _ Debugging.pdf]
사용자 매뉴얼 / 작성 스크립트 / 디버깅
디버깅
소개
TradingView의 Pine 편집기와 차트 인터페이스 간의 긴밀한 통합은 스크립트가 차트
안팎의 여러 위치에서 동적 결과를 생성할 수 있으므로 Pine Script® 코드의 효율적이고
대화형 디버깅을 용이하게 합니다. 프로그래머는 이러한 결과를 활용하여 스크립트의
동작을 구체화하고 모든 것이 예상대로 작동하는지 확인할 수 있습니다.
프로그래머가 스크립트를 작성하는 동안 발생할 수 있는 다양한 동작을 검사하는 적절한
기술을 이해하면 코드의 잠재적인 문제를 빠르고 철저하게 식별하고 해결할 수 있으므로
전반적인 코딩 경험이 더욱 원활해집니다. 이 페이지에서는 Pine Script로 작업할 때
코드를 디버깅하는 가장 편리한 몇 가지 방법을 보여줍니다.
주의! 이 페이지를 더 진행하기 전에 Pine Script 환경에서 디버깅할 때 이러한 세부
정보를 이해하는 것이 중요하므로 Pine의 실행 모델 및 타입 시스템에 익숙해지는 것이
좋습니다.
개요
Pine 스크립트는 여러 가지 다른 방식으로 결과를 출력할 수 있으며, 프로그래머는 이 중
어느 것이든 디버깅에 활용할 수 있습니다.
plot() 함수는 차트 창, 스크립트 상태 표시줄, 가격(y축) 눈금 및 데이터 창에 결과를
표시하여 숫자 및 조건부 값을 디버깅하는 간단하고 편리한 방법을 제공합니다:
[차트 디스플레이의 다양한 부분을 보여주는 이미지입니다. "상태 표시줄 디스플레이",
"차트 창 디스플레이", "가격 눈금 디스플레이" 및 "데이터 창 디스플레이"라는 레이블이
붙은 화살표가 해당 영역을 가리킵니다.]
[배경 및 막대 색상 데모 차트 이미지입니다. 차트 하단 창의 배경은 특정 조건(종가가 2개
막대에 걸쳐 상승)이 충족될 때 녹색으로 강조 표시됩니다. 주 차트의 막대는 동일한
조건에 따라 아쿠아색으로 변경됩니다.]
[드로잉 데모 차트 이미지입니다. 차트에는 고가 피벗 지점에 보라색 레이블이 표시되고
회색 선으로 연결되어 있습니다. 각 레이블에는 피벗이 발생한 날짜와 시간, 해당 가격
수준이 표시됩니다.]
[Pine 로그 데모 차트 이미지입니다. 왼쪽에는 가격 데이터가 있는 차트가 표시되고
오른쪽에는 Pine 로그 창이 표시됩니다. 로그 창에는 타임스탬프와 함께 스크립트에서
생성된 여러 정보, 경고 및 오류 메시지가 나열됩니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
7. 작성 / 스타일 가이드
[source: uploaded:Writing _ Style guide.pdf]
사용자 매뉴얼 / 작성 스크립트 / 스타일 가이드
스타일 가이드
소개
이 스타일 가이드는 변수 이름을 지정하고 Pine 스크립트를 잘 작동하는 표준 방식으로
구성하는 방법에 대한 권장 사항을 제공합니다. 모범 사례를 따르는 스크립트는 읽고
이해하고 유지 관리하기가 더 쉬워집니다.
플랫폼의 TradingView 및 PineCoders 계정에서 게시된 이러한 지침을 사용하는
스크립트를 볼 수 있습니다.
이름 지정 규칙
다음을 사용하는 것이 좋습니다:
● 모든 식별자, 즉 변수 또는 함수 이름에 대해 카멜 케이스(camelCase): ma, maFast,
maLengthInput, maColor, roundedOHLC(), pivotHT().
● 상수에 대해 모두 대문자인 스네이크 케이스(SNAKE_CASE): BULL_COLOR,
BEAR_COLOR, MAX_LOOKBACK.
● 변수의 타입이나 출처에 대한 유용한 단서를 제공하는 경우 한정 접미사 사용:
maShowInput, bearColorInput, volumesArray, maPlotID, resultsTable,
levelsColorArray.
스크립트 구성
Pine Script® 컴파일러는 특정 문이나 버전 컴파일러 주석의 위치에 대해 상당히
관대합니다. 다른 배열도 구문적으로는 정확하지만 다음과 같이 스크립트를 구성하는
것이 좋습니다:
<라이선스>
<버전>
<선언문>
<가져오기문>
<상수_선언>
<입력>
<함수_선언>
<계산>
<전략_호출>
<시각화>
<알림>
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
8. FAQ / 데이터 구조
[source: uploaded:Data structures.pdf]
사용자 매뉴얼 / FAQ / 데이터 구조
데이터 구조
Pine Script®에서 어떤 데이터 구조를 사용할 수 있나요?
Pine 데이터 구조는 다른 프로그래밍 언어의 데이터 구조와 유사하지만 몇 가지 중요한
차이점이 있습니다:
● 튜플: 하나 이상의 타입 값을 임의로 그리고 일시적으로 그룹화한 것입니다.
● 배열: 단일 타입 값의 순서 있는 시퀀스입니다.
● 행렬: 단일 타입 값의 2차원 순서 있는 시퀀스입니다.
● 객체: 하나 이상의 타입 값을 임의로 그리고 영구적으로 수집한 것입니다.
● 맵: 키-값 쌍의 순서 없는 시퀀스이며, 키는 단일 타입이고 값은 단일 타입입니다.
다음 섹션에서는 각 데이터 구조에 대해 자세히 설명합니다.
튜플
Pine Script의 튜플은 함수, 메서드 또는 로컬 블록에서 반환되는 값 목록입니다. 다른
언어와 달리 Pine의 튜플은 다른 기능을 수행하지 않습니다. 튜플에는 이름이 없으며
변수에 할당할 수 없습니다. 값을 함께 요청하고 반환한다는 사실을 제외하고는 여기에
설명된 다른 데이터 구조와 달리 값 간에 관계가 없습니다.
튜플을 정의하려면 쉼표로 구분된 값 목록을 대괄호로 묶습니다.
request.security() 호출을 사용하여 동일한 심볼 및 시간 프레임에서 여러 값을 요청하는
데 튜플을 사용하는 것이 여러 번 호출하는 것보다 효율적입니다. 예를 들어, 시가, 고가,
저가 및 종가에 대해 별도의 request.security() 호출을 포함하는 스크립트를 생각해
보십시오:
// Pine Script™
oat o = request.security(syminfo.tickerid, "D", open)
oat h = request.security(syminfo.tickerid, "D", high)
oat l = request.security(syminfo.tickerid, "D", low)
oat c = request.security(syminfo.tickerid, "D", close)
튜플을 사용하면 이러한 호출을 단일 request.security() 함수 호출로 통합하여 성능
오버헤드를 줄일 수 있습니다:
// Pine Script™
[o, h, l, c] = request.security(syminfo.tickerid, "D", [open, high, low, close])
자세한 내용은 사용자 매뉴얼의 튜플 섹션을 참조하십시오.
배열
배열은 동일한 타입의 여러 값을 단일 변수에 저장합니다. 배열의 각 요소는 배열 내
위치에 해당하는 정수인 인덱스로 효율적으로 액세스할 수 있습니다.
배열에는 임의의 수의 요소가 포함될 수 있습니다. 스크립트는 배열을 반복하여 각
요소를 차례로 특정 논리적 조건에 대해 테스트할 수 있습니다. 배열에 대해 다양한
작업을 수행하는 많은 내장 함수도 있습니다. 이러한 유연성 덕분에 배열은 매우 다양한
데이터 구조입니다.
배열은 array.new<type>() 또는 array.from() 함수를 사용하여 만들 수 있습니다. 이
간단한 예에서는 지난 5개의 종가를 배열에 저장하고 테이블에 표시합니다:
// Pine Script™
//@version=6
indicator("배열 예제")
// 첫 번째 막대에 5개의 'na' 값을 가진 배열을 선언합니다.
var array<oat> pricesArray = array.new<oat>(5)
// 각 막대에서 배열 끝에 새 값을 추가하고 첫 번째(가장 오래된) 요소를 제거합니다.
array.push(pricesArray, close)
array.shi(pricesArray)
// 테이블에 배열과 해당 내용을 표시합니다.
var table displayTable = table.new(position.middle_right, 1, 1) // 테이블 생성 위치 수정
if barstate.islast
table.cell(displayTable, 0, 0, str.tostring(pricesArray), text_color = chart.fg_color)
자세한 내용은 사용자 매뉴얼의 배열 섹션을 참조하십시오.
행렬
행렬은 스프레드시트와 같이 행과 열로 구성된 2차원 배열입니다. 행렬은 배열과
마찬가지로 동일한 내장 또는 사용자 정의 타입의 값을 저장합니다.
행렬에는 데이터를 구성하고 조작하는 데 사용할 수 있는 많은 내장 함수가 있습니다.
행렬은 복잡한 시스템 모델링, 수학 문제 해결 및 알고리즘 성능 향상에 유용합니다.
이 스크립트는 행렬 덧셈의 간단한 예를 보여줍니다. 3x3 행렬을 만들고 전치 행렬을
계산한 다음 두 행렬의 matrix.sum()을 계산합니다. 이 예는 원본 행렬, 전치 행렬 및 결과
합계 행렬을 차트의 테이블에 표시합니다.
[행렬 덧셈 예제 차트 이미지입니다. 테이블에는 "A", "AT" (A의 전치), "A + AT"라는
레이블이 붙은 세 개의 3x3 행렬이 표시됩니다. 각 행렬에는 숫자 값이 들어 있습니다.]
// Pine Script™
//@version=6
indicator("행렬 합계 예제")
//@variable "oat" 타입의 빈 행렬입니다.
m = matrix.new<oat>()
// 데이터가 포함된 행렬에 행을 추가합니다.
m.add_row(0, array.from(1, 2, 3))
m.add_row(1, array.from(0, 4, 2)) // 예시 데이터 수정
m.add_row(2, array.from(3, 1, 2)) // 예시 데이터 수정
var table displayTable = table.new(position.middle_right, 5, 2)
if barstate.islast
matrix<oat> t = m.transpose()
table.cell(displayTable, 0, 0, "A", text_color = chart.fg_color)
table.cell(displayTable, 0, 1, str.tostring(m), text_color = chart.fg_color)
table.cell(displayTable, 1, 1, "+", text_color = chart.fg_color)
table.cell(displayTable, 2, 0, "Aᵀ", text_color = chart.fg_color) // A의 전치 표기 수정
table.cell(displayTable, 2, 1, str.tostring(t), text_color = chart.fg_color)
table.cell(displayTable, 3, 1, "=", text_color = chart.fg_color)
table.cell(displayTable, 4, 0, "A + Aᵀ", text_color = color.green) // A의 전치 표기 수정
table.cell(displayTable, 4, 1, str.tostring(matrix.sum(m, t)), text_color = color.green)
자세한 내용은 사용자 매뉴얼의 행렬 섹션을 참조하십시오.
객체
Pine Script 객체는 여러 필드를 하나의 논리적 단위로 그룹화하는 컨테이너입니다.
객체는 사용자 정의 타입(UDT)의 인스턴스입니다. UDT는 기존 프로그래밍 언어의
구조체와 유사합니다. 객체가 포함할 수 있는 내용에 대한 규칙을 정의합니다.
스크립트는 먼저 type 키워드를 사용하여 UDT를 만든 다음 UDT의 내장 new() 메서드를
사용하여 해당 타입의 하나 이상의 객체를 만듭니다.
UDT는 복합 타입입니다. 임의의 수의 필드를 포함할 수 있으며 각 필드는 모든 타입일 수
있습니다. UDT의 필드 타입은 다른 UDT일 수도 있습니다. 즉, 객체는 다른 객체를 포함할
수 있습니다.
예제 스크립트는 새 피벗이 발견될 때마다 새 pivot 객체를 만들고 각 객체의 필드를
사용하여 레이블을 그립니다:
// Pine Script™
//@version=6
indicator("객체 예제", overlay = true)
// x 좌표, y 좌표 및 서식이 지정된 피벗 시간을 포함하는 세 개의 필드가 있는 피벗 타입을
만듭니다.
type pivot
int x
oat y
string pivotTime
// 새 피벗을 확인합니다. ta.pivothigh는 피벗 가격을 반환합니다.
oat pivFound = ta.pivothigh(10, 10)
// 피벗이 발견되면 새 피벗 객체를 만들고 해당 객체의 필드 값을 사용하여 레이블을
생성합니다.
if not na(pivFound)
pivot pivotObject = pivot.new(bar_index - 10, pivFound, str.format_time(time[10],
"yyyy-MM-dd")) // bar_index 오프셋 수정
label.new(pivotObject.x, pivotObject.y, pivotObject.pivotTime, textcolor =
chart.fg_color)
UDT 작업에 대한 자세한 내용은 사용자 매뉴얼의 객체 페이지를 참조하십시오.
[AAPL 1일 NASDAQ 차트 이미지입니다. 차트에는 가격 데이터와 함께 여러 개의 파란색
레이블이 표시되어 있으며, 각 레이블은 수익 발표 날짜와 해당 수익 값을 보여줍니다.
오른쪽에는 Pine 편집기가 열려 있고 "Earnings map"이라는 스크립트가 로드되어
있습니다. 편집기 하단에는 "Line 10, Col 34 Pine Script™ v5"라는 정보가 표시됩니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)