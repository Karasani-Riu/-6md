Pine Script® FAQ 및 가이드 (한국어 번역 통합본)
목차
1. FAQ / 시간, 날짜 및 세션 (Times, dates, and sessions)
2. FAQ / 기술 (Techniques)
3. FAQ / 문자열 및 서식 지정 (Strings and formaing)
4. FAQ / 전략 (Strategies)
5. FAQ / 프로그래밍 (Programming)
6. FAQ / 기타 데이터 및 시간 프레임 (Other data and timeframes)
7. FAQ / 지표 (Indicators)
8. FAQ / 함수 (Functions)
9. 마이그레이션 가이드 / Pine Script® 버전 6으로 (Migration guides / To Pine Script®
version 6)
10. 오류 메시지 (Error messages)
1. FAQ / 시간, 날짜 및 세션
[source: uploaded:Times, dates, and sessions.pdf]
사용자 매뉴얼 / FAQ / 시간, 날짜 및 세션
시간, 날짜 및 세션
데이터 세트의 첫 번째 막대 시간을 어떻게 가져올 수 있나요?
다음 예제 스크립트는 첫 번째 막대에서 var 키워드를 사용하여 변수를 초기화한 다음
다시 업데이트하지 않습니다. 이 변수는 UNIX 형식(1970년 1월 1일 000000 UTC 이후
경과된 밀리초)으로 막대 시가 시간을 나타내는 time 내장 변수의 값을 저장합니다.
// Pine Script™
//@version=6
indicator('첫 번째 막대의 시간')
// 데이터 세트의 첫 번째 막대 시간을 캡처합니다.
var int t = time
plot(t)
시간을 날짜-시간 문자열로 어떻게 변환할 수 있나요?
내장 함수 str.format_time()은 UNIX 타임스탬프를 날짜 및 시간의 문자열 표현으로
변환합니다. 다음 예제 스크립트에서는 날짜-시간 문자열을 얻는 네 가지 고유한 방법을
제공하며, 그중 두 가지는 날짜와 시간을 미래로 오프셋합니다. 가독성을 높이기 위해
모든 함수 호출에 대해 형식을 지정하는 대신 str.format_time()을 호출하고 일관된
형식을 적용하는 사용자 정의 함수 timeToString()을 사용합니다.
형식 "YYYY.MM.dd @ HH:mm:ss"는 ISO 8601 날짜 및 시간 표현과 유사하지만 날짜
부분을 구분하는 데 마침표를 사용하고 날짜와 시간 사이에 @ 기호를 사용합니다. 더
많은 서식 사용자 정의 옵션은 str.format_time() 문서를 참조하십시오.
[Apple Inc 1일 NASDAQ 차트 이미지입니다. 차트 오른쪽 중앙에 노란색 배경의 테이블이
표시되어 있으며, 다양한 날짜/시간 정보가 나열되어 있습니다: "bar_index = 0에서의
날짜/시간: 1980.12.12 @ 093000", "현재 날짜/시간: 2025.04.15 @ 025725", "현재
시간으로부터 4일 후 날짜/시간: 2025.04.19 @ 025725", "마지막 막대 시작 시점의
날짜/시간: 2025.04.14 @ 093000", "마지막 막대 시작 후 4일 뒤 날짜/시간: 2025.04.18
@ 000000".]
// Pine Script™
//@version=6
indicator("시간을 문자열로 변환 예제")
// 함수는 타임스탬프를 서식이 지정된 문자열로 변환합니다.
timeToString(t) =>
str.format_time(t, format = "YYYY.MM.dd @ HH:mm:ss")
var int t = time // 데이터 세트의 첫 번째 막대 시간을 캡처합니다.
var table tbl = table.new(position.middle_right, 1, 1) // 첫 번째 막대에서만 테이블을
만듭니다.
// 첫 번째 막대에서 테이블 셀을 만듭니다.
if barstate.isrst
table.cell(tbl, 0, 0, "", bgcolor = color.yellow, text_color = color.black, text_halign =
text.align_le, text_font_family = font.family_monospace)
// 마지막 막대에서 표시 텍스트를 만들고 테이블을 채웁니다.
else if barstate.islast
string txt = str.format(
"bar_index = 0에서의 날짜/시간: {0}\n현재 날짜/시간: {1}\n현재 시간으로부터 4일
후 날짜/시간: {2}\n마지막 막대 시작 시점의 날짜/시간: {3}\n마지막 막대 시작 후 4일 뒤
날짜/시간: {4}",
timeToString(t),
timeToString(timenow),
timeToString(timestamp(year(timenow), month(timenow), dayofmonth(timenow)
+ 4, hour(timenow), minute(timenow), second(timenow))), // 'hour(timenow)'로 수정
timeToString(time),
timeToString(timestamp(year, month, dayofmonth + 4)))
table.cell_set_text(tbl, 0, 0, txt)
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
2. FAQ / 기술
[source: uploaded:Techniques.pdf]
사용자 매뉴얼 / FAQ / 기술
기술
"x 인수의 막대 인덱스 값이 현재 막대 인덱스에서 너무 멉니다. 대신 시간을 사용해
보십시오" 및 "xloc.bar_index를 사용하여 위치 지정된 객체는 미래 X 막대 이상으로
그릴 수 없습니다" 오류를 어떻게 방지할 수 있나요?
이 두 오류는 현재 막대에서 너무 멀리 떨어진 객체를 만들 때 발생합니다. 선, 레이블
또는 상자의 x 지점은 스크립트가 그리는 막대를 기준으로 과거 9999개 막대 또는 미래
500개 막대 이상일 수 없습니다.
그러나 스크립트는 xloc 매개변수 대신 xloc.bar_time을 사용하고 x 인수에 대해
bar_index 대신 time을 사용하여 이러한 제한을 넘어 객체를 그릴 수 있습니다.
기본적으로 모든 드로잉은 xloc.bar_index를 사용합니다. 즉, 해당 좌표에 전달된 값은
막대 인덱스인 것처럼 처리됩니다. 드로잉이 xloc = xloc.bar_time을 지정하지 않고 시간
기반 값을 사용하는 경우, 일반적으로 수조 밀리초의 정수 값인 타임스탬프는 미래
막대의 인덱스로 처리되어 불가피하게 미래 500개 막대 제한을 초과합니다. 드로잉에
시간 기반 값을 사용하려면 항상 xloc.bar_time을 지정하십시오.
모든 선 또는 상자의 오른쪽을 어떻게 업데이트할 수 있나요?
스크립트는 모든 선 또는 상자를 배열에 저장하고 for...in 루프를 사용하여 각 객체를
반복하여 모든 선 또는 상자의 x2 값을 업데이트할 수 있습니다. line.set_x2() 또는
box.set_right() 함수를 사용하여 x2 값을 업데이트합니다.
아래 예에서는 사용자 정의 배열을 만들고 이를 반복하여 각 새 막대로 선을 확장합니다:
// Pine Script™
//@version=6
indicator("x2 업데이트 데모", "", true)
int activeLevelsInput = input.int(10, "레벨 수")
int pivotLegsInput = input.int(5, "피벗 길이")
// 피벗 가격을 저장합니다.
oat pHi = ta.pivothigh(pivotLegsInput, pivotLegsInput)
// 추적할 레벨 수와 일치하도록 크기가 조정된 첫 번째 막대의 선 배열을 초기화합니다.
var array<line> pivotLines = array.new<line>(activeLevelsInput)
// 피벗을 확인합니다. 배열에 새 선을 추가합니다. 가장 오래된 선을 제거하고
삭제합니다.
if not na(pHi)
line newPivotLine = line.new(bar_index[pivotLegsInput], pHi, bar_index, pHi)
pivotLines.push(newPivotLine)
pivotLines.shi().delete() // line.delete(pivotLines.shi())와 동일
// 모든 선 x2 값을 업데이트합니다.
if barstate.islast
for eachLine in pivotLines
eachLine.set_x2(bar_index)
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
3. FAQ / 문자열 및 서식 지정
[source: uploaded:Strings and formaing.pdf]
사용자 매뉴얼 / FAQ / 문자열 및 서식 지정
문자열 및 서식 지정
차트에 텍스트를 어떻게 배치할 수 있나요?
스크립트는 다음 방법을 사용하여 텍스트를 표시할 수 있습니다:
● 변경되지 않는 정적 텍스트의 경우 plotchar() 또는 plotshape() 함수.
● 막대마다 달라질 수 있는 동적 텍스트의 경우 레이블 및 상자.
● 차트의 동일한 영역에 유지되는 더 복잡한 텍스트(정적 또는 동적)의 경우 테이블.
텍스트 플로팅
plotchar() 및 plotshape() 함수는 막대에 고정된 텍스트를 표시할 수 있습니다:
● 단일 plotchar() 함수 호출은 text 매개변수를 사용하여 문자열을 인쇄할 수 있지만
char 매개변수를 사용하면 문자 하나만 인쇄할 수 있습니다. 문자 없이 텍스트만
플로팅하려면 char를 ""로 설정합니다.
● plotshape() 함수 호출은 text 매개변수를 사용하여 문자열을 인쇄할 수 있습니다.
모양 없이 텍스트만 플로팅하려면 (모양에 대한) color를 na로 설정하고 textcolor를
표시되는 색상으로 설정합니다.
플롯은 기본적으로 스크립트가 함수를 호출하는 막대에 나타나지만 스크립트는 플롯을
왼쪽이나 오른쪽으로 동적 막대 수만큼 오프셋할 수 있습니다. Y축에서 플롯은 막대
위/아래, 차트 상단/하단 또는 임의의 가격 수준에 나타납니다. 스크립트는 원하는 수의
막대에서 plotchar() 또는 plotshape() 함수를 호출할 수 있으며 플롯 제한에 대해 단일
플롯으로 계산됩니다.
이러한 함수를 사용할 때 스크립트 실행 중에 텍스트를 변경할 수 없습니다. text
매개변수는 "const string" 타입의 인수를 허용합니다. 즉, 막대마다 변경할 수 없으며
입력으로 제공할 수 없습니다.
예를 들어, 이 스크립트는 text 매개변수에 대한 인수가 "series string"이므로 컴파일되지
않습니다:
// Pine Script™
//@version=6
indicator("텍스트 플로팅 데모: 잘못됨", overlay = true)
oat rsi = ta.rsi(close, 14)
bool rsiUp = ta.crossover(rsi, 50)
bool rsiDn = ta.crossunder(rsi, 50)
string txt = rsiUp ? "RSI\n상승" : rsiDn ? "RSI\n하락" : ""
plotchar(series = rsiUp or rsiDn, title = "상승/하락", char = "R", text = txt, location =
location.belowbar) // 오류 발생
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
4. FAQ / 전략
[source: uploaded:Strategies.pdf]
사용자 매뉴얼 / FAQ / 전략
전략
Pine Script® 전략 스크립트를 사용하여 사용자는 과거 및 실시간 데이터에 대한
시뮬레이션된 거래를 테스트하여 거래 시스템을 백테스트하고 포워드 테스트할 수
있습니다. 전략은 지표와 유사하지만 시뮬레이션된 주문을 배치, 수정 및 취소하고
결과를 분석하는 등의 추가 기능이 있습니다. 선언문으로 strategy() 함수를 사용하는
스크립트는 주문을 시뮬레이션하고 전략 정보를 검색하기 위한 함수와 변수를 포함하는
strategy. 네임스페이스에 액세스할 수 있습니다.
사용자가 주문 배치 명령을 사용하는 전략을 차트에 적용하면 전략은 브로커
에뮬레이터를 사용하여 시뮬레이션된 거래를 계산하고 전략 테스터 탭에 결과를
표시합니다.
전략은 시장가, 지정가, 손절매 및 손절매 지정가 주문을 포함한 다양한 유형의 주문을
지원하므로 프로그래머는 다양한 거래 시나리오를 시뮬레이션할 수 있습니다. 전략 주문
명령은 주문 체결 이벤트가 발생할 때 알림을 보낼 수 있습니다. 주문 체결 이벤트는
브로커 에뮬레이터가 실시간으로 시뮬레이션된 주문을 실행할 때 트리거됩니다.
전략 기능, 기능 및 사용법에 대한 자세한 내용은 사용자 매뉴얼의 전략 섹션을
참조하십시오.
전략 기본 사항
지표를 전략으로 어떻게 전환할 수 있나요?
지표를 전략으로 변환하려면 먼저 indicator() 선언을 strategy() 선언으로 바꿉니다.
이렇게 하면 스크립트가 전략으로 지정됩니다.
주문 실행을 위한 전략 주문 함수를 추가합니다. 지표의 논리적 조건을 사용하여 전략
주문 함수를 호출합니다.
다음 예에는 초기 지표 스크립트와 지표에서 변환된 전략 스크립트의 두 가지 스크립트가
포함되어 있습니다. 간단한 RSI 오실레이터를 모멘텀 지표로 사용하여 시장 모멘텀의
방향을 측정하며, 50보다 큰 값은 상승(강세) 추세를 나타내고 50보다 작은 값은
하락(약세) 추세를 나타냅니다:
[Apple Inc 1일 NASDAQ 차트 이미지입니다. 차트 상단에는 매수/매도 신호와 함께 가격
데이터가 표시됩니다. 하단에는 두 개의 창이 있습니다. 첫 번째 창("예제 RSI 지표")에는
RSI 선이 표시되고, 50 레벨을 기준으로 색상이 변경됩니다(위는 라임색, 아래는 자홍색).
RSI가 50을 넘거나 밑으로 교차할 때 삼각형 모양이 표시됩니다. 두 번째 창("예제 RSI
전략")도 유사한 RSI 플롯을 보여주지만, 교차 지점에서 롱(+2) 또는 숏(-2) 거래 항목을
나타내는 차트 마커가 추가되어 있습니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
5. FAQ / 프로그래밍
[source: uploaded:Programming.pdf]
사용자 매뉴얼 / FAQ / 프로그래밍
프로그래밍
"범위(scope)"란 무엇을 의미하나요?
변수의 범위는 변수를 정의하고 참조할 수 있는 스크립트의 일부입니다. 전역 범위와
로컬 범위의 두 가지 주요 유형이 있습니다.
● 전역 범위: 전역 범위는 함수, if 문 또는 기타 조건문 내부에 있지 않은 스크립트의
모든 부분입니다. 스크립트의 어느 곳에서나 코드에서 전역 변수에 액세스할 수
있습니다. 전역 범위는 하나만 있습니다.
● 로컬 범위: 함수 내부 또는 로컬 블록(공백 4개로 삽입된 블록) 내부에 있는 코드는
로컬 범위를 정의합니다. 동일한 로컬 범위에 있는 코드만 로컬 변수에 액세스할 수
있습니다. 로컬 범위는 여러 개 있을 수 있습니다.
다음 예제 스크립트는 전역 범위에서 로컬 변수에 액세스하려고 할 때 "선언되지 않은
식별자" 오류를 발생시킵니다.
// Pine Script™
//@version=5 // Pine Script™ v5로 변경 (원문은 v5였음)
indicator("범위 데모")
// 전역 범위
int globalValue = close > open ? 1 : -1 // 예시 값으로 변경
if barstate.isconrmed
// 로컬 범위
int localValue = close > open ? 1 : -1 // 예시 값으로 변경
// plot(localValue, "로컬 변수", chart.fg_color, 2) // 이 줄은 오류를 발생시킵니다.
이 오류를 수정하려면 변수를 전역 범위에 선언하여 스크립트의 모든 범위에서 액세스할
수 있도록 한 다음 로컬 블록 내에서 조건부로 수정할 수 있습니다:
// Pine Script™
//@version=5 // Pine Script™ v5로 변경 (원문은 v5였음)
indicator("범위 데모")
// 전역 범위
int globalValue = close > open ? 1 : -1 // 예시 값으로 변경
int localValue = na
if barstate.isconrmed
// 로컬 범위
localValue := close > open ? 1 : -1 // := 로 수정
plot(localValue, "로컬 변수", chart.fg_color, 2)
마찬가지로 다음 스크립트는 한 로컬 범위에서 정의된 변수에 다른 로컬 범위에서
액세스하려고 할 때 "선언되지 않은 식별자" 오류를 발생시킵니다. 이 경우 로컬 범위
1에는 로컬 범위 2가 포함되지만 동일한 수준에 있어도 동일한 문제가 발생합니다.
범위에 다른 범위가 포함된 경우 내부 범위는 외부 범위에 선언된 변수에 액세스할 수
있지만 그 반대는 불가능합니다.
[Pine Script™ 코드 예시 이미지, 중첩된 로컬 범위. 전역 변수
isUpCandleWithLargerUpWick이 두 개의 중첩된 if 문(로컬 범위 1 및 2) 내에서 로컬 변수
upWickIsLarger 및 isUpCandle의 값에 따라 업데이트되는 것을 보여줍니다.]
// Pine Script™
//@version=5 // Pine Script™ v5로 변경 (원문은 v5였음)
indicator("범위 데모")
bool isUpCandleWithLargerUpWick = false
if barstate.isconrmed
// 로컬 범위 1
bool upWickIsLarger = (high - math.max(open, close)) > (math.min(open, close) -
low)
if close > open
// 로컬 범위 2
bool isUpCandle = true
isUpCandleWithLargerUpWick := upWickIsLarger and isUpCandle ? true : false //
:= 로 수정
plot(isUpCandleWithLargerUpWick, "두 로컬 변수에 종속된 전역 변수", chart.fg_color)
// 예시 값으로 변경
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
6. FAQ / 기타 데이터 및 시간 프레임
[source: uploaded:Other data and timeframes.pdf]
사용자 매뉴얼 / FAQ / 기타 데이터 및 시간 프레임
기타 데이터 및 시간 프레임
더 높은 시간 프레임에서 어떤 종류의 데이터를 가져올 수 있나요?
일반적으로 request.security() 함수는 차트 시간 프레임에서 사용할 수 있는 것과 동일한
종류의 데이터를 다른 시간 프레임에서 가져올 수 있습니다. 스크립트는 open, high, low,
close, volume 및 bar_index와 같은 내장 변수를 검색할 수 있습니다.
request.security() 함수는 요청된 컨텍스트(시간 프레임 및 심볼)에서 내장 또는 사용자
정의 함수를 평가할 수도 있습니다. 예를 들어, 다음 예제 스크립트는 ta.atr() 함수를
표현식 인수로 전달하여 일일("1D") 시간 프레임에서 평균 실제 범위(ATR) 값을
검색합니다.
// Pine Script™
//@version=5 // Pine Script™ v5로 변경 (원문은 v5였음)
indicator("HTF ATR")
oat higherTfAtr = request.security(syminfo.tickerid, "1D", ta.atr(close, 14)) // 예시로
ta.atr(close, 14) 사용
plot(higherTfAtr)
주의! 이 스크립트는 일일 값이 확정될 때 경과된 실시간 막대를 다시 그립니다. 다시
그리기를 방지하는 방법은 'request.security() 함수를 사용할 때 다시 그리기를 방지하는
방법은 무엇인가요?' FAQ 섹션을 참조하십시오.
더 낮은 시간 프레임에는 어떤 security.* 함수를 사용해야 하나요?
request.security() 함수는 차트의 현재 시간 프레임과 같거나 높은 시간 프레임에서
데이터에 액세스하기 위한 것입니다. 이 함수를 사용하여 더 낮은 시간 프레임(LTF)에서
데이터를 검색할 수 있습니다. 그러나 이 함수는 차트의 현재 막대 내에서 하나의 LTF
막대(기본적으로 마지막 막대) 값만 반환합니다.
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
7. FAQ / 지표
[source: uploaded:Indicators.pdf]
사용자 매뉴얼 / FAQ / 지표
지표
내장 거래량 또는 거래량 프로파일 지표처럼 플로팅하는 지표를 만들 수 있나요?
거래량 및 가시 범위 거래량 프로파일 지표(일부 다른 내장 지표와 함께)는 Java로
작성되었습니다. 이러한 지표는 다음과 같은 고유한 방식으로 주 차트 창에 데이터를
표시합니다:
● 막대는 절대 x 또는 y 값이 아닌 차트의 하단 또는 오른쪽 가장자리에 고정됩니다.
● 막대의 길이는 사용 가능한 공간의 상대적 백분율이며 절대 가격이나 막대 수가
아닙니다.
● 막대의 길이는 차트에 표시되는 막대 범위의 데이터에 따라 자동으로 조정됩니다.
막대의 길이는 너무 작거나 너무 크게 나타나지 않도록 정규화됩니다.
● 막대의 너비는 표시되는 공간에 맞게 자동으로 조정됩니다.
Pine Script® 지표가 동일한 방식으로 값을 플로팅하기는 어렵습니다.
plot.style_columns의 제한 사항
열로 플로팅된 거래량 또는 다른 시리즈는 차트 하단에 고정되며 막대의 너비와 길이는
동적으로 조정될 수 있습니다. 그러나 막대의 상단은 절대 가격 값으로 정의됩니다. 즉,
가격 눈금을 왜곡하지 않고 주 차트에 시리즈를 플로팅할 수 없습니다. 또한 플롯은
플로팅되는 막대를 처리하는 동안 정의되어야 하며 소급하여 플로팅할 수 없습니다.
드로잉의 제한 사항
선 및 상자와 같은 드로잉 객체는 차트 가장자리가 아닌 절대 가격 눈금에 고정됩니다.
드로잉 객체는 길이를 자동으로 조정하지 않습니다. 선은 너비를 자동으로 조정하지
않습니다. 상자는 정확히 하나의 막대 너비로 그려질 수 있으므로 너비를 자동으로
조정하지만 정확히 하나의 막대에 맞도록 그릴 수는 없습니다. 항상 한 막대의 중간에서
다른 막대의 중간으로 그려집니다.
다음 예제 스크립트는 내장 거래량 지표가 표시되는 방식을 근사화하는 몇 가지 기술을
보여줍니다.
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
8. FAQ / 함수
[source: uploaded:Functions.pdf]
사용자 매뉴얼 / FAQ / 함수
함수
함수에서 가변 길이를 사용할 수 있나요?
ta.sma(source, length)와 같이 많은 내장 기술적 분석(TA) 함수에는 length 매개변수가
있습니다. 이러한 함수의 대부분은 "series" 길이, 즉 막대마다 변경될 수 있는 길이를
처리할 수 있습니다. 그러나 일부 함수는 "simple" 정수 길이만 허용하며, 이는 0번
막대에서 알려져야 하고 스크립트 실행 중에 변경되지 않아야 합니다.
함수가 처리할 수 있는 값의 타입을 확인하려면 해당 함수의 참조 매뉴얼 항목을
확인하십시오.
추가 자료
"series" 길이를 지원하는 더 고급 버전의 함수나 추가적인 기술적 분석 도구를
사용하려면 TradingView 프로필의 ta 라이브러리를 살펴보십시오. 이 라이브러리는
광범위한 확장된 TA 관련 기능과 사용자 정의 구현을 제공합니다.
사용자 정의 함수
"series" 길이를 허용하지 않고 ta 라이브러리에서 해당 기능을 사용할 수 없는 내장
함수의 경우 사용자 정의 함수를 만드는 것을 고려하십시오.
조건에 따라 재설정되는 가변 길이에 따라 값을 어떻게 계산할 수 있나요?
특정 조건에서 재설정되는 다양한 길이에 따라 특정 값을 계산하려면 ta.barssince()
함수가 유용할 수 있습니다. 이 함수는 지정된 조건이 마지막으로 발생한 이후 경과된
막대 수를 계산하고 이 조건이 충족될 때마다 자동으로 카운트를 재설정합니다. 그러나
이 목적으로 이 함수를 사용할 때 고려해야 할 몇 가지 사항이 있습니다.
첫째, 차트 히스토리에서 조건이 처음 충족되기 전에 ta.barssince()는 na를 반환합니다.
이 값은 함수 길이에 사용할 수 없으며 특히 차트 초기 막대에서 실행될 때 오류를
발생시킬 수 있습니다. 더 강력한 버전을 사용하려면 nz()를 사용하여 초기 막대에 대해
ta.barssince()의 na 반환 값을 0으로 바꿉니다.
둘째, 조건이 충족되면 ta.barssince()는 해당 막대에 대해 0을 반환합니다. 왜냐하면
조건이 마지막으로 참이었던 이후 경과된 막대가 0개이기 때문입니다.
길이는 0이 될 수 없으므로 반환된 값 0에 1을 더하여 길이가 항상 최소 1이 되도록 해야
합니다.
다음은 이러한 원칙을 실제 목적에 사용하는 방법에 대한 예입니다. 다음 예제
스크립트는 새 날짜가 시작된 이후 최고가 및 최저가 지점을 계산합니다.
timeframe.change()를 사용하여 새 날짜의 시작을 감지하며 이것이 우리의 조건입니다.
ta.barssince() 함수는 이 조건이 마지막으로 충족된 이후 경과된 막대 수를 계산합니다.
스크립트는 이 숫자 또는 "룩백"을 ta.lowest() 및 ta.highest() 함수에 전달하며, 이 함수는
새 날짜가 시작된 이후 최고점 및 최저점을 결정합니다:
[Apple Inc 1시간 NASDAQ 차트 이미지, 새 날짜 이후 최고/최저. 차트에는 새 날짜가
시작된 이후 최고가(아쿠아색 선)와 최저가(주황색 선)가 플로팅되어 있습니다. 새 날짜의
시작은 회색 배경으로 강조 표시됩니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
9. 마이그레이션 가이드 / Pine Script® 버전 6으로
[source: uploaded:Migration guides _ To Pine Script® version 6.pdf]
사용자 매뉴얼 / 마이그레이션 가이드 / Pine Script® 버전 6으로
Pine Script® 버전 6으로
소개
Pine Script v6에는 여러 변경 사항과 새로운 기능이 도입되었습니다. 모든 새로운 기능
목록은 릴리스 노트를 참조하십시오.
일부 변경 사항은 v5 스크립트와 호환되지 않습니다. 이 가이드에서는 스크립트를 v5에서
v6으로 업데이트하는 방법을 설명합니다. 스크립트를 v4 또는 이전 버전에서 v6으로
변환하려면 이전 버전의 마이그레이션 가이드를 참조하고 스크립트를 한 번에 한 버전씩
업데이트하십시오.
Pine 편집기 변환기는 이러한 변경 사항 중 상당수를 자동으로 처리할 수 있지만 다른
변경 사항에는 수동 수정이 필요할 수 있습니다.
v5 스크립트에 영향을 미치는 변경 사항은 다음과 같습니다:
● "int" 및 "oat" 타입의 값은 더 이상 "bool"로 암시적으로 캐스팅되지 않습니다.
● 부울 값은 더 이상 na일 수 없으며 na(), nz() 및 xnan() 함수는 더 이상 "bool"
인수를 허용하지 않습니다.
● and 및 or 연산자는 이제 조건을 지연 평가합니다.
● 모든 request.*() 함수는 이제 동적으로 실행할 수 있습니다.
● 두 "const int" 값의 나눗셈은 이제 소수 값을 반환할 수 있습니다.
● 해당되는 모든 strategy.*() 함수에서 when 매개변수가 제거되었습니다.
● 전략의 기본 롱 및 숏 마진 비율은 이제 100입니다.
● 전략은 이제 9000개 거래 제한을 초과하면 오류를 발생시키는 대신 가장 오래된
주문을 결과에서 잘라냅니다.
● strategy.exit() 명령은 호출에 관련 절대 매개변수에 대한 인수도 포함된 경우 이익
실현 및 손절매 가격 또는 추적 손절매 활성화 수준을 정의하는 상대 매개변수를 더
이상 무시하지 않습니다.
● 히스토리 참조 연산자 []는 더 이상 리터럴 값 또는 사용자 정의 타입 필드의
히스토리를 직접 참조할 수 없습니다.
● 함수 호출에는 더 이상 동일한 매개변수에 대해 둘 이상의 인수를 포함할 수
없습니다.
● plot() 및 기타 함수의 oset 매개변수는 더 이상 "series" 값을 허용하지 않습니다.
● na 값은 더 이상 고유 타입의 내장 상수 대신 사용할 수 없습니다.
[Pine 편집기 스크린샷 이미지, "스크립트 관리" 드롭다운 메뉴가 열려 있고 "코드를
v6으로 변환..." 옵션이 강조 표시되어 있습니다.]
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)
10. 오류 메시지
[source: uploaded:Error messages.pdf]
사용자 매뉴얼 / 오류 메시지
오류 메시지
if 문이 너무 깁니다 (The if statement is too long)
이 오류는 if 문 내부의 들여쓴 코드가 컴파일러에 비해 너무 클 때 발생합니다. 컴파일러
작동 방식 때문에 코드 줄 수가 제한을 얼마나 초과했는지 정확히 알려주는 메시지를
받지 못합니다. 현재 유일한 해결책은 if 문을 더 작은 부분(함수 또는 더 작은 if 문)으로
나누는 것입니다. 아래 예는 상당히 긴 if 문을 보여줍니다. 이론적으로 이것은 "line 4:
statement is too long" 오류를 발생시킵니다:
// Pine Script™
//@version=6
indicator("내 스크립트")
var e = 0
if barstate.islast
a = 1
b = 2
c = 3
d = 4
e := a + b + c + d
plot(e)
이 코드를 수정하려면 이러한 줄을 자체 함수로 옮길 수 있습니다:
// Pine Script™
//@version=6
indicator("내 스크립트")
var e = 0
doSomeWork() =>
a = 1
b = 2
c = 3
d = 4
result = a + b + c + d
result // 명시적 반환 추가
if barstate.islast
e := doSomeWork()
plot(e)
스크립트가 너무 많은 증권을 요청합니다 (Script requesting too many securities)
스크립트의 최대 증권 수는 40개로 제한됩니다. 변수를 request.security 함수 호출로
선언한 다음 해당 변수를 다른 변수 및 계산의 입력으로 사용하면 여러 request.security
호출이 발생하지 않습니다. 그러나 request.security를 호출하는 함수를 선언하면 이
함수에 대한 모든 호출이 request.security 호출로 계산됩니다.
소스 코드를 보고 얼마나 많은 증권이 호출될지 말하기는 쉽지 않습니다. 다음 예에는
컴파일 후 정확히 3개의 request.security 호출이 있습니다:
[Pine Script™ 코드 예시 이미지, 여러 request.security 호출. a와 b는 동일한
request.security 호출을 사용하므로 하나로 계산됩니다. sym 함수 내의
request.security는 두 번 호출되어 두 개로 계산됩니다. 마지막 c는 또 다른 고유한
호출입니다.]
// Pine Script™
//@version=6
indicator("증권 개수")
a = request.security(syminfo.tickerid, '42', close) // (1) 첫 번째 고유 증권 호출
b = request.security(syminfo.tickerid, '42', close) // 위와 동일한 호출, 추가 호출 생성 안
함
plot(a)
plot(a + 2)
plot(b)
sym(p) => // 이 줄에는 증권 호출 없음
request.security(syminfo.tickerid, p, close)
plot(sym('D')) // (2) 증권에 대한 간접 호출 하나
plot(sym('W')) // (3) 증권에 대한 또 다른 간접 호출
c = request.security(syminfo.tickerid, timeframe.period, open) // 이 줄의 결과는
사용되지 않음
(이하 생략 - 전체 문서는 스크롤하여 확인하십시오.)