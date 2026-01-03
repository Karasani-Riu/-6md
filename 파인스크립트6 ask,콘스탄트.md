ask
현재 틱 시점의 매도 호가로, 현재 가치로 해당 상품에 대해 활성 판매자가 수락할 수
있는 최저 가격을 나타냅니다. 이 정보는 “1T” 타임프레임에서만 사용할 수
있습니다. 다른 타임프레임에서는 변수 값은 na입니다.
타입
series float
리마크
마지막 틱 이후 매수/매도호가 값이 변경되었지만 새로운 거래가 없는 경우 이러한
변경 사항은 이 변수의 값에 반영되지 않습니다. 새 틱이 있을 때만 업데이트됩니다.
다음 참조:
openhighlowvolumetimehl2hlc3hlcc4ohlc4bid
bar_index
커런트 바 인덱스. 0부터 매기며, 첫 바의 인덱스는 0입니다.
타입
series int
보기
//@version=6
indicator("bar_index")
plot(bar_index)
plot(bar_index > 5000 ? close : 0)
리마크
버전 4 에서는 bar_index 가 n 베어리어블을 대신합니다.
바 인덱스는 첫 히스토리바가 0부터 시작합니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
last_bar_indexbarstate.isfirstbarstate.islastbarstate.isrealtime
barstate.isconfirmed
스크립트가 현재 바의 마지막 (클로징) 업데이트를 계산하는 중이면 트루
리턴합니다. 다음 스크립트 계산은 새 바 데이터가 들어오면 하게 됩니다.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
barstate.isconfirmed을 request.security 표현식에 사용하는 것은 권장하지
않습니다. request.security에서 요청하는 값은 예측할 수 없습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.isfirstbarstate.islastbarstate.ishistorybarstate.isrealtimebarstate.isnewbarstate.islast
confirmedhistory
barstate.isfirst
커런트 바가 바세트에서 첫번째 바이면 참, 아니면 거짓 리턴.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.islastbarstate.ishistorybarstate.isrealtimebarstate.isnewbarstate.isconfirmedbarstate.
islastconfirmedhistory
barstate.ishistory
커런트 바가 과거 바이면 참, 아니면 거짓 리턴.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.isfirstbarstate.islastbarstate.isrealtimebarstate.isnewbarstate.isconfirmedbarstate.isl
astconfirmedhistory
barstate.islast
커런트 바가 바세트에서 마지막 바이면 참, 아니면 거짓 리턴. 이 콘디션은 바세트에
있는 모든 실시간 바에 대해 참이 됩니다.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.isfirstbarstate.ishistorybarstate.isrealtimebarstate.isnewbarstate.isconfirmedbarstate
.islastconfirmedhistory
barstate.islastconfirmedhistory
시장이 닫힐 때 데이터셋의 마지막 바에서 스크립트가 실행 중이거나 시장이 열려
있는 경우 실시간 바 바로 앞의 바에서 스크립트가 실행 중이면 true를 반환합니다.
그렇지 않으면 false를 반환합니다.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.isfirstbarstate.islastbarstate.ishistorybarstate.isrealtimebarstate.isnew
barstate.isnew
스크립트가 현재 새 바에서 계산하는 중이면 참, 아니면 거짓 리턴. 이 변수는 과거
바 또는 새로 만들어진 실시간 바의 첫 업데이트 계산때 참이 됩니다.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.isfirstbarstate.islastbarstate.ishistorybarstate.isrealtimebarstate.isconfirmedbarstate.
islastconfirmedhistory
barstate.isrealtime
커런트 바가 실시간 바이면 참, 아니면 거짓 리턴.
타입
series bool
리마크
이 변수를 쓰는 Pine Script® 코드는 히스토리와 리얼타임 데이터에서 다르게 셈이 될
수 있습니다.
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
barstate.isfirstbarstate.islastbarstate.ishistorybarstate.isnewbarstate.isconfirmedbarstate.islas
tconfirmedhistory
bid
현재 틱 시점의 매수 호가로, 현재 가치로 해당 상품에 대해 활성 구매자가 수락할 수
있는 최고 가격을 나타냅니다. 이 정보는 “1T” 타임프레임에서만 사용할 수
있습니다. 다른 타임프레임에서는 변수 값은 na입니다.
타입
series float
리마크
마지막 틱 이후 매수/매도호가 값이 변경되었지만 새로운 거래가 없는 경우 이러한
변경 사항은 이 변수의 값에 반영되지 않습니다. 새 틱이 있을 때만 업데이트됩니다.
다음 참조:
openhighlowvolumetimehl2hlc3hlcc4ohlc4ask
box.all
스크립트가 그린 모든 박스로 채워진 어레이를 리턴합니다.
타입
array<box>
보기
//@version=6
indicator("box.all")
//delete all boxes
box.new(time, open, time + 60 * 60 * 24, close, xloc=xloc.bar_time,
border_style=line.style_dashed)
a_allBoxes = box.all
if array.size(a_allBoxes) > 0
for i = 0 to array.size(a_allBoxes) - 1
box.delete(array.get(a_allBoxes, i))
리마크
리드-온리 어레이입니다. 어레이의 제로 인덱스는 차트에서 가장 오래 된 오브젝트의
아이디입니다.
다음 참조:
box.newline.alllabel.alltable.all
chart.bg_color
"차트 세팅/모습/백그라운드" 필드로부터 차트 백그라운드 컬러를 리턴합니다.
그래디언트를 고르면 그래디언트의 미들 포인트를 리턴합니다.
타입
input color
다음 참조:
chart.fg_color
chart.fg_color
chart.bg_color 에 대해 최적의 대비가 되는 컬러를 리턴합니다.
타입
input color
다음 참조:
chart.bg_color
chart.is_heikinashi
타입
simple bool
리턴값
차트 타입이 헤이킨 아시면 true, 아니면 false 를 리턴합니다.
다음 참조:
chart.is_renkochart.is_linebreakchart.is_kagichart.is_pnfchart.is_range
chart.is_kagi
타입
simple bool
리턴값
차트 타입이 카기면 true, 아니면 false 리턴.
다음 참조:
chart.is_renkochart.is_linebreakchart.is_heikinashichart.is_pnfchart.is_range
chart.is_linebreak
타입
simple bool
리턴값
차트 타입이 라인 브레이크면 true, 아니면 false 리턴.
다음 참조:
chart.is_renkochart.is_heikinashichart.is_kagichart.is_pnfchart.is_range
chart.is_pnf
타입
simple bool
리턴값
차트 타입이 포인트 앤 피겨이면 true, 아니면 false 리턴.
다음 참조:
chart.is_renkochart.is_linebreakchart.is_kagichart.is_heikinashichart.is_range
chart.is_range
타입
simple bool
리턴값
차트 타입이 레인지이면 true, 아니면 false 리턴.
다음 참조:
chart.is_renkochart.is_linebreakchart.is_kagichart.is_pnfchart.is_heikinashi
chart.is_renko
타입
simple bool
리턴값
차트 타입이 렌코이면 true, 아니면 false 리턴.
다음 참조:
chart.is_heikinashichart.is_linebreakchart.is_kagichart.is_pnfchart.is_range
chart.is_standard
타입
simple bool
리턴값
차트 유형이 다음 중 하나가 아니면 true을 반환합니다: 렌코, 카기, 라인 브레이크,
포인트 & 피겨, 레인지, 헤이킨 아시. 그렇지 않으면 false를 반환합니다.
다음 참조:
chart.is_renkochart.is_linebreakchart.is_kagichart.is_pnfchart.is_rangechart.is_heikinashi
chart.left_visible_bar_time
현재 맨 왼쪽 바의 time 이 차트에 보임.
타입
input int
리마크
이 변수를 쓰는 스크립트는 저절로 재실행하여 그 값들을 업데이트함으로써
유저들이 차트 스크롤이나 또는 새로운 실시간 바에 의해 차트에 바뀐 것들을
반영합니다.
이 변수가 포함된 스크립트에서 생성된 알림은 이후 값이 변경되어 다시 칠할 수
있는지 여부에 관계없이 알림이 생성되는 시점에 변수에 할당된 값만 사용합니다.
다음 참조:
chart.right_visible_bar_time
chart.right_visible_bar_time
현재 맨 오른쪽 바의 time 이 차트에 보임.
타입
input int
리마크
이 변수를 쓰는 스크립트는 저절로 재실행하여 그 값들을 업데이트함으로써
유저들이 차트 스크롤이나 또는 새로운 실시간 바에 의해 차트에 바뀐 것들을
반영합니다.
이 변수가 포함된 스크립트에서 생성된 알림은 이후 값이 변경되어 다시 칠할 수
있는지 여부에 관계없이 알림이 생성되는 시점에 변수에 할당된 값만 사용합니다.
다음 참조:
chart.left_visible_bar_time
close
현재 바가 마감되었을 때의 종가 또는 아직 마감되지 않은 실시간 바의 마지막 거래
가격.
타입
series float
리마크
이전 값들은 스퀘어 브래킷 오퍼레이터 [] 를 써서 읽을 수 있습니다. 보기: close[1],
close[2].
다음 참조:
openhighlowvolumetimehl2hlc3hlcc4ohlc4askbid
dayofmonth
거래소 타임존 기준 커런트 바 데이트.
타입
series int
리마크
이 베어리어블은 바 오픈 타임의 날을 리턴합니다. 오버나잇 세션 (보기: EURUSD,
먼데이 세션이 선데이 17시 스타트) 의 경우 이 밸류는 트레이딩 데이의 날보다 1
낮을 수 있습니다.
다음 참조:
dayofmonthtimeyearmonthweekofyeardayofweekhourminutesecond
dayofweek
거래소 타임존 기준 커런트 바 요일.
타입
series int
리마크
이 베어리어블은 바 오픈 타임의 날을 리턴합니다. 오버나잇 세션 (보기: EURUSD,
먼데이 세션이 선데이 17시 스타트) 의 경우 이 밸류는 트레이딩 데이의 날보다 1
낮을 수 있습니다.
dayofweek.sunday, dayofweek.monday, dayofweek.tuesday,
dayofweek.wednesday, dayofweek.thursday, dayofweek.friday 및
dayofweek.saturday 베어리어블과 견주어 볼 수 있습니다.
다음 참조:
dayofweektimeyearmonthweekofyeardayofmonthhourminutesecond
dividends.future_amount
현재 상품의 통화로 예정된 배당금 지급액을 반환하거나, 이 데이터를 사용할 수
없는 경우 na을 반환합니다.
타입
series float
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 배당금의
예상 지급일 이후에도 스크립트가 다시 계산될 때까지 동일한 값을 반환합니다.
dividends.future_ex_date
현재 상품의 다음 배당금 지급일(Ex-date)을 반환하거나 이 데이터를 사용할 수 없는
경우 na을 반환합니다. 배당 종료일은 투자자가 더 이상 가장 최근 배당금을 받을
자격이 없는 시점을 의미합니다. 이 날짜 이전에 주식을 구매한 사람만 배당금을
받을 자격이 있습니다.
타입
series int
리턴값
밀리초 단위로 표시되는 UNIX 시간입니다.
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 배당금의
예상 지급일 이후에도 스크립트가 다시 계산될 때까지 동일한 값을 반환합니다.
dividends.future_pay_date
현재 상품의 다음 배당금 지급일(지급일)을 반환하거나 이 데이터를 사용할 수 없는
경우 na을 반환합니다. 지급일은 적격 투자자가 배당금을 수령하는 날짜를
의미합니다.
타입
series int
리턴값
밀리초 단위로 표시되는 UNIX 시간입니다.
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 배당금의
예상 지급일 이후에도 스크립트가 다시 계산될 때까지 동일한 값을 반환합니다.
earnings.future_eps
다음 수익 보고서의 예상 주당 순이익을 해당 상품 통화로 반환하거나, 이 데이터를
사용할 수 없는 경우 na을 반환합니다.
타입
series float
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 수익
보고서의 예상 시간 이후에도 스크립트가 다시 계산될 때까지 동일한 값을
반환합니다.
다음 참조:
request.earnings
earnings.future_period_end_time
다음 수익 보고서의 데이터를 확인하고 해당 수익이 포함된 재무 기간이 종료되는
날의 UNIX 타임스탬프를 반환하거나, 이 데이터를 사용할 수 없는 경우 na을
반환합니다.
타입
series int
리턴값
밀리초 단위로 표시되는 UNIX 시간입니다.
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 수익
보고서의 예상 시간 이후에도 스크립트가 다시 계산될 때까지 동일한 값을
반환합니다.
다음 참조:
request.earnings
earnings.future_revenue
다음 수익 보고서의 예상 수익을 해당 상품 통화로 반환하거나, 이 데이터를 사용할
수 없는 경우 na을 반환합니다.
타입
series float
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 수익
보고서의 예상 시간 이후에도 스크립트가 다시 계산될 때까지 동일한 값을
반환합니다.
다음 참조:
request.earnings
earnings.future_time
다음 수익 보고서의 예상 시간을 나타내는 UNIX 타임스탬프를 반환하거나, 이
데이터를 사용할 수 없는 경우 na을 반환합니다.
타입
series int
리턴값
밀리초 단위로 표시되는 UNIX 시간입니다.
리마크
이 값은 스크립트의 초기 계산 중에 한 번만 가져옵니다. 이 변수는 다음 수익
보고서의 예상 시간 이후에도 스크립트가 다시 계산될 때까지 동일한 값을
반환합니다.
다음 참조:
request.earnings
high
커런트 하이 프라이스.
타입
series float
리마크
이전 값들은 스퀘어 브래킷 오퍼레이터 [] 를 써서 읽을 수 있습니다. 보기: high[1],
high[2].
다음 참조:
openlowclosevolumetimehl2hlc3hlcc4ohlc4askbid
hl2
(high + low) / 2 의 줄임입니다
타입
series float
다음 참조:
openhighlowclosevolumetimehlc3hlcc4ohlc4askbid
hlc3
(high + low + close) / 3 의 줄임입니다
타입
series float
다음 참조:
openhighlowclosevolumetimehl2hlcc4ohlc4askbid
hlcc4
(high + low + close + close)/4 에 대한 숏컷입니다
타입
series float
다음 참조:
openhighlowclosevolumetimehl2hlc3ohlc4askbid
hour
거래소 타임존 기준 커런트 바 시간.
타입
series int
다음 참조:
hourtimeyearmonthweekofyeardayofmonthdayofweekminutesecond
label.all
스크립트가 그린 모든 라벨로 채워진 어레이를 리턴합니다.
타입
array<label>
보기
//@version=6
indicator("label.all")
//delete all labels
label.new(bar_index, close)
a_allLabels = label.all
if array.size(a_allLabels) > 0
for i = 0 to array.size(a_allLabels) - 1
label.delete(array.get(a_allLabels, i))
리마크
리드-온리 어레이입니다. 어레이의 제로 인덱스는 차트에서 가장 오래 된 오브젝트의
아이디입니다.
다음 참조:
label.newline.allbox.alltable.all
last_bar_index
라스트 차트 바 인덱스. 바 인덱스는 첫바에서 0으로 시작합니다.
타입
series int
보기
//@version=6
strategy("Mark Last X Bars For Backtesting", overlay = true,
calc_on_every_tick = true)
lastBarsFilterInput = input.int(100, "Bars Count:")
// Here, we store the 'last_bar_index' value that is known from the beginning
of the script's calculation.
// The 'last_bar_index' will change when new real-time bars appear, so we
declare 'lastbar' with the 'var' keyword.
var lastbar = last_bar_index
// Check if the current bar_index is 'lastBarsFilterInput' removed from the
last bar on the chart, or the chart is traded in real-time.
allowedToTrade = (lastbar - bar_index <= lastBarsFilterInput) or
barstate.isrealtime
bgcolor(allowedToTrade ? color.new(color.green, 80) : na)
리턴값
클로즈드 마켓의 라스트 히스토리 바 인덱스, 또는 오픈 마켓의 리얼-타임 바 인덱스.
리마크
이 변수를 사용하면 지표가 리페인팅 될 수 있습니다.
다음 참조:
bar_indexlast_bar_timebarstate.ishistorybarstate.isrealtime
last_bar_time
라스트 차트 바의 유닉스 포맷 타임. 1970년 1월 1일 00:0:00 UTC 로부터 센
밀리세컨드 수.
타입
series int
리마크
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
이 베어리어블은 바 오픈 타임 기준 타임스탬프를 리턴합니다.
다음 참조:
timetimenowtimestamplast_bar_index
line.all
스크립트가 그린 모든 라인으로 채워진 어레이를 리턴합니다.
타입
array<line>
보기
//@version=6
indicator("line.all")
//delete all lines
line.new(bar_index - 10, close, bar_index, close)
a_allLines = line.all
if array.size(a_allLines) > 0
for i = 0 to array.size(a_allLines) - 1
line.delete(array.get(a_allLines, i))
리마크
리드-온리 어레이입니다. 어레이의 제로 인덱스는 차트에서 가장 오래 된 오브젝트의
아이디입니다.
다음 참조:
line.newlabel.allbox.alltable.all
linefill.all
스크립트에서 그린 현재 라인필 오브젝트로 채워진 어레이를 리턴합니다.
타입
array<linefill>
리마크
리드-온리 어레이입니다. 어레이의 제로 인덱스는 차트에서 가장 오래 된 오브젝트의
아이디입니다.
low
커런트 로우 프라이스.
타입
series float
리마크
이전 값들은 스퀘어 브래킷 오퍼레이터 [] 를 써서 읽을 수 있습니다. 보기: low[1],
low[2].
다음 참조:
openhighclosevolumetimehl2hlc3hlcc4ohlc4askbid
minute
거래소 타임존 기준 커런트 바 분.
타입
series int
다음 참조:
minutetimeyearmonthweekofyeardayofmonthdayofweekhoursecond
month
거래소 타임존 기준 커런트 바 달.
타입
series int
리마크
이 베어리어블은 바 오픈 타임의 달을 리턴합니다. 오버나잇 세션 (보기: EURUSD,
먼데이 세션이 선데이 17시 스타트) 의 경우 이 밸류는 트레이딩 데이의 달보다 1
낮을 수 있습니다.
다음 참조:
monthtimeyearweekofyeardayofmonthdayofweekhourminutesecond
na
변수에 할당된 값이 없음을 나타내는 "사용할 수 없음" 키워드입니다.
타입
simple na
보기
//@version=6
indicator("na")
// CORRECT
// Plot no value when on bars zero to nine. Plot `close` on other bars.
plot(bar_index < 10 ? na : close)
// CORRECT ALTERNATIVE
// Initialize `a` to `na`. Reassign `close` to `a` on bars 10 and later.
float a = na
if bar_index >= 10
a := close
plot(a)
// INCORRECT
// Trying to test the preceding bar's `close` for `na`.
// The next line, if uncommented, will cause a compilation error, because
direct comparison with `na` is not allowed.
// plot(close[1] == na ? close : close[1])
// CORRECT
// Use the `na()` function to test for `na`.
plot(na(close[1]) ? close : close[1])
// CORRECT ALTERNATIVE
// `nz()` tests `close[1]` for `na`. It returns `close[1]` if it is not `na`,
and `close` if it is.
plot(nz(close[1], close))
리마크
이 변수를 비교 연산자과 함께 na의 값을 테스트하는 데 사용하면 예기치 않은
동작이 발생할 수 있으므로 사용하지 마세요. 대신 na 함수를 사용하십시오. 초기화
문에 변수의 유형이 지정되어 있는 경우 na을 사용하여 변수를 초기화할 수 있다는
점에 유의하세요.
다음 참조:
nanzfixnan
ohlc4
(시가 + 고가 + 저가 + 종가) / 4 의 줄임말
타입
series float
다음 참조:
openhighlowclosevolumetimehl2hlc3hlcc4
open
현재 시가.
타입
series float
리마크
이전 값들은 스퀘어 브래킷 오퍼레이터 [] 를 써서 읽을 수 있습니다. 보기: open[1],
open[2].
다음 참조:
highlowclosevolumetimehl2hlc3hlcc4ohlc4askbid
polyline.all
스크립트에 의해 그려진 모든 현재 polyline 인스턴스가 포함된 어레이를
리턴합니다.
타입
array<polyline>
리마크
어레이는 읽기 전용입니다. 어레이의 인덱스 0은 차트에서 가장 오래된 폴리라인
오브젝트의 ID를 참조합니다.
second
거래소 타임존 기준 커런트 바 초.
타입
series int
다음 참조:
secondtimeyearmonthweekofyeardayofmonthdayofweekhourminute
session.isfirstbar
만약 현재 바가 오늘의 세션의 첫 번째 바이면 true을 반환하고, 그렇지 않으면
false를 반환합니다. 만약 확장된 세션 정보가 사용된다면, 프리마켓 바의 첫 번째
바에만 true을 반환합니다.
타입
series bool
보기
//@version=6
strategy("`session.isfirstbar` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's first bar.
if session.isfirstbar and longCondition
strategy.entry("Long", strategy.long)
// Close the long position at the `close` of the trading session's last bar.
if session.islastbar and barstate.isconfirmed
strategy.close("Long", immediately = true)
다음 참조:
session.isfirstbar_regularsession.islastbarsession.islastbar_regular
session.isfirstbar_regular
데이 세션의 첫번째 레귤러 바면 true, 아니면 false 리턴합니다. 확장 세션 인포를
쓰던 안쓰던 결과는 똑같습니다.
타입
series bool
보기
//@version=6
strategy("`session.isfirstbar_regular` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's first bar.
if session.isfirstbar and longCondition
strategy.entry("Long", strategy.long)
// Close the long position at the `close` of the trading session's last bar.
if session.islastbar_regular and barstate.isconfirmed
strategy.close("Long", immediately = true)
다음 참조:
session.isfirstbarsession.islastbar
session.islastbar
현재 막대가 당일 세션의 마지막 막대인 경우 true을 반환하고, 그렇지 않으면
false을 반환합니다. 확장 세션 정보를 사용하는 경우, 장 마감 후 막대의 마지막
막대에서 true만 반환합니다.
타입
series bool
보기
//@version=6
strategy("`session.islastbar` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's last bar.
// The position will enter on the `open` of next session's first bar.
if session.islastbar and longCondition
strategy.entry("Long", strategy.long)
// Close 'Long' position at the close of the last bar of the trading session
if session.islastbar and barstate.isconfirmed
strategy.close("Long", immediately = true)
리마크
이 베어리어블은 모든 세션에서 딱 한번 true 리턴이 보장되지 않는데, 이는 세션의
마지막 바를 만들게 될 트레이드가 하나도 일어나지 않아 세션 마지막 바가 만들어
지지 않을 수도 있기 때문입니다.
이 베어리어블은 넌-스탠다드 차트 타입에 대해서는 예상대로 되리라 보장이 되지
않습니다. 보기: 렌코.
다음 참조:
session.isfirstbarsession.islastbar_regular
session.islastbar_regular
데이 세션의 마지막 레귤러 바면 true, 아니면 false 리턴합니다. 확장 세션 인포를
쓰던 안쓰던 결과는 똑같습니다.
타입
series bool
보기
//@version=6
strategy("`session.islastbar_regular` Example", overlay = true)
longCondition = year >= 2022
// Place a long order at the `close` of the trading session's first bar.
if session.isfirstbar and longCondition
strategy.entry("Long", strategy.long)
// Close the long position at the `close` of the trading session's last bar.
if session.islastbar_regular and barstate.isconfirmed
strategy.close("Long", immediately = true)
리마크
이 베어리어블은 모든 세션에서 딱 한번 true 리턴이 보장되지 않는데, 이는 세션의
마지막 바를 만들게 될 트레이드가 하나도 일어나지 않아 세션 마지막 바가 만들어
지지 않을 수도 있기 때문입니다.
이 베어리어블은 넌-스탠다드 차트 타입에 대해서는 예상대로 되리라 보장이 되지
않습니다. 보기: 렌코.
다음 참조:
session.isfirstbarsession.islastbarsession.isfirstbar_regular
session.ismarket
현재 바가 정규 거래 시간(즉, 시장 영업 시간)의 일부인 경우 true을 반환하고,
그렇지 않으면 false를 반환합니다.
타입
series bool
다음 참조:
session.ispremarketsession.ispostmarket
session.ispostmarket
현재 바가 시장 후의 일부인 경우 true을 반환하고, 그렇지 않으면 false를
반환합니다. 비 일중 차트의 경우 항상 false을 반환합니다.
타입
series bool
다음 참조:
session.ismarketsession.ispremarket
session.ispremarket
현재 바가 프리마켓의 일부인 경우 true을 반환하고, 그렇지 않으면 false를
반환합니다. 비 일중 차트의 경우 항상 false을 반환합니다.
타입
series bool
다음 참조:
session.ismarketsession.ispostmarket
strategy.account_currency
결과 셈에 쓰이는 커런시를 리턴하며, 스트래티지 프로퍼티에서 셋할 수 있습니다.
타입
simple string
다음 참조:
strategystrategy.convert_to_accountstrategy.convert_to_symbol
strategy.avg_losing_trade
손실 거래당 평균 손실 금액을 반환합니다. 손실 총액을 손실 거래 건수로 나눈
값으로 계산됩니다.
타입
series float
다음 참조:
strategy.avg_losing_trade_percent
strategy.avg_losing_trade_percent
손실 거래당 평균 손실 비율을 반환합니다. 손실률의 합을 손실 거래 수로 나눈
값으로 계산됩니다.
타입
series float
다음 참조:
strategy.avg_losing_trade
strategy.avg_trade
거래당 평균 수익 또는 손실 금액을 반환합니다. 모든 수익과 손실의 합계를 청산된
거래 수로 나눈 값으로 계산됩니다.
타입
series float
다음 참조:
strategy.avg_trade_percent
strategy.avg_trade_percent
거래당 평균 수익 또는 손실 비율을 반환합니다. 모든 수익 및 손실 비율의 합을
청산된 거래 수로 나눈 값으로 계산됩니다.
타입
series float
다음 참조:
strategy.avg_trade
strategy.avg_winning_trade
승리한 거래당 평균 수익금을 반환합니다. 수익의 합계를 승리한 거래의 수로 나눈
값으로 계산됩니다.
타입
series float
다음 참조:
strategy.avg_winning_trade_percent
strategy.avg_winning_trade_percent
승리한 거래당 평균 수익률을 반환합니다. 수익률의 합을 승리한 거래 수로 나눈
값으로 계산됩니다.
타입
series float
다음 참조:
strategy.avg_winning_trade
strategy.closedtrades
전체 거래 범위에서 청산된 거래 횟수
타입
series int
다음 참조:
strategy.position_sizestrategy.opentradesstrategy.wintradesstrategy.losstradesstrategy.eventra
des
strategy.closedtrades.first_index
트레이드 리스트에 나온 첫 번째(가장 오래된) 트레이드의 인덱스 또는 트레이드
넘버입니다. 이 넘버는 일반적으로 0입니다. 허용된 한도보다 많은 거래가 청산된
경우 가장 오래된 거래가 제거되며, 이 넘버는 남은 가장 오래된 트레이드의
인덱스입니다.
타입
series int
다음 참조:
strategy.position_sizestrategy.opentradesstrategy.wintradesstrategy.losstradesstrategy.eventra
des
strategy.equity
커런트 에쿼티 (strategy.initial_capital + strategy.netprofit + strategy.openprofit).
타입
series float
다음 참조:
strategy.netprofitstrategy.openprofitstrategy.position_size
strategy.eventrades
전체 거래 범위에서의 손익분기 거래 횟수
타입
series int
다음 참조:
strategy.position_sizestrategy.opentradesstrategy.closedtradesstrategy.wintradesstrategy.losstr
ades
strategy.grossloss
완료된 모든 손실 거래의 총 통화 가치.
타입
series float
다음 참조:
strategy.netprofitstrategy.grossprofit
strategy.grossloss_percent
완료된 모든 손실 거래의 총 가치로, 초기 자본의 백분율로 표시됩니다.
타입
series float
다음 참조:
strategy.grossloss
strategy.grossprofit
완료된 모든 이익 거래의 총 통화 가치
타입
series float
다음 참조:
strategy.netprofitstrategy.grossloss
strategy.grossprofit_percent
완료된 모든 수익 거래의 총 통화 가치로, 초기 자본의 백분율로 표시됩니다.
타입
series float
다음 참조:
strategy.grossprofit
strategy.initial_capital
전략 속성에 설정된 초기 자본액
타입
series float
다음 참조:
strategy
strategy.losstrades
전체 거래 범위에서의 손실 거래 횟수
타입
series int
다음 참조:
strategy.position_sizestrategy.opentradesstrategy.closedtradesstrategy.wintradesstrategy.event
rades
strategy.margin_liquidation_price
전략에 마진이 쓰이는 경우 시뮬레이션 마진 콜이 발생할 가격 포인트를 반환하고
마진 요건을 충족할 만큼 포지션을 청산합니다.
타입
series float
보기
//@version=6
strategy("Margin call management", overlay = true, margin_long = 25,
margin_short = 25,
default_qty_type = strategy.percent_of_equity, default_qty_value = 395)
float maFast = ta.sma(close, 14)
float maSlow = ta.sma(close, 28)
if ta.crossover(maFast, maSlow)
strategy.entry("Long", strategy.long)
if ta.crossunder(maFast, maSlow)
strategy.entry("Short", strategy.short)
changePercent(v1, v2) =>
float result = (v1 - v2) * 100 / math.abs(v2)
// exit when we're 10% away from a margin call, to prevent it.
if math.abs(changePercent(close, strategy.margin_liquidation_price)) <= 10
strategy.close("Long")
strategy.close("Short")
리마크
전략이 증거금을 쓰지 않는 경우, 즉 strategy 선언문에 margin_long 또는
margin_short 매개변수에 대한 인수가 지정되지 않은 경우 변수는 na을
반환합니다.
strategy.max_contracts_held_all
전체 거래 범위에서 한 번의 거래에서의 최대 계약/주식/랏/단위 수
타입
series float
다음 참조:
strategy.position_sizestrategy.max_contracts_held_longstrategy.max_contracts_held_short
strategy.max_contracts_held_long
전체 거래 범위에서 한 번의 매수 거래에서의 최대 계약/주식/랏/단위 수
타입
series float
다음 참조:
strategy.position_sizestrategy.max_contracts_held_allstrategy.max_contracts_held_short
strategy.max_contracts_held_short
전체 거래 범위에서 한 번의 매도 거래에서의 최대 계약/주식/랏/단위 수
타입
series float
다음 참조:
strategy.position_sizestrategy.max_contracts_held_allstrategy.max_contracts_held_long
strategy.max_drawdown
전체 거래 범위에서의 최대 자본 감소 값
타입
series float
다음 참조:
strategy.netprofitstrategy.equitystrategy.max_runup
strategy.max_drawdown_percent
전체 거래 범위에서 최대 자본 감소 값, 퍼센트로 표시되고, 다음 공식에 따라
계산됩니다: Lowest Value During Trade / (Entry Price x Quantity)
* 100.
타입
series float
다음 참조:
strategy.max_drawdown
strategy.max_runup
전체 거래 범위에서의 최대 자본 상승 값
타입
series float
다음 참조:
strategy.netprofitstrategy.equitystrategy.max_drawdown
strategy.max_runup_percent
전체 거래 범위에서 최대 자본 상승 값, 퍼센트로 표시되고, 다음 공식에 따라
계산됩니다: Highest Value During Trade / (Entry Price x Quantity)
* 100.
타입
series float
다음 참조:
strategy.max_runup
strategy.netprofit
완료된 모든 거래의 총 통화 가치.
타입
series float
다음 참조:
strategy.openprofitstrategy.position_sizestrategy.grossprofitstrategy.grossloss
strategy.netprofit_percent
완료된 모든 거래의 총 가치로, 초기 자본의 백분율로 표시됩니다.
타입
series float
다음 참조:
strategy.netprofit
strategy.openprofit
모든 오픈 포지션에 대한 현재 미실현 손익.
타입
series float
다음 참조:
strategy.netprofitstrategy.position_size
strategy.openprofit_percent
모든 오픈 포지션의 현재 미실현 손익을 백분율로 표시하고 공식으로 계산합니다:
openPL / realizedEquity * 100.
타입
series float
다음 참조:
strategy.openprofit
strategy.opentrades
오픈 상태로 남아 있는 마켓 포지션 엔트리 갯수. 오픈 마켓 포지션이 없으면 0 이
리턴됩니다.
타입
series int
다음 참조:
strategy.position_size
strategy.opentrades.capital_held
현재 미체결 거래가 보유한 자본금을 반환합니다.
타입
series float
보기
//@version=6
strategy(
"strategy.opentrades.capital_held example", overlay=false, margin_long=50,
margin_short=50,
default_qty_type = strategy.percent_of_equity, default_qty_value = 100
)
// Enter a short position on the first bar.
if barstate.isfirst
strategy.entry("Short", strategy.short)
// Plot the capital held by the short position.
plot(strategy.opentrades.capital_held, "Capital held")
// Highlight the chart background if the position is completely closed by
margin calls.
bgcolor(bar_index > 0 and strategy.opentrades.capital_held == 0 ?
color.new(color.red, 60) : na)
리마크
이 변수는 전략이 가상 계좌의 일부로 펀딩 거래를 시뮬레이션하지 않는 경우, 즉
strategy 함수에 0이 아닌 margin_long 또는 margin_short 인수가 포함되지
않은 경우 na을 반환합니다.
strategy.position_avg_price
커런트 마켓 포지션의 평균 엔트리 프라이스. 마켓 포지션이 플랫이면 'NaN' 이
리턴됩니다.
타입
series float
다음 참조:
strategy.position_size
strategy.position_entry_name
커런트 마켓 포지션을 오픈했던 오더 네임.
타입
series string
다음 참조:
strategy.position_size
strategy.position_size
커런트 마켓 포지션 디렉션 및 사이즈. 그 값이 0 보다 크면 마켓 포지션이 롱이고, 0
보다 작으면 숏입니다. 절대값은 거래 컨트랙트/셰어/롯트/유닛 수입니다 (포지션
사이즈).
타입
series float
다음 참조:
strategy.position_avg_price
strategy.wintrades
전체 거래 범위에서의 이익 거래 횟수
타입
series int
다음 참조:
strategy.position_sizestrategy.opentradesstrategy.closedtradesstrategy.losstradesstrategy.event
rades
syminfo.basecurrency
변수는 심볼의 기축 통화(즉, 거래 통화 또는 코인)를 나타내는 코드를 포함하는
문자열을 반환합니다. 이 심볼이 Forex 또는 크립토 페어이거나 이러한 페어를
기반으로 한 파생상품인 경우입니다. 그렇지 않으면 빈 문자열을 반환합니다. 예를
들어 "EURJPY"의 경우 "EUR"을 반환하고 "BTCUSDT"의 경우 "BTC"를 반환합니다.
"CME:6C1!"의 경우 "CAD"를 반환하며 "NASDAQ:AAPL"의 경우 빈 문자열을
반환합니다.
타입
simple string
다음 참조:
syminfo.currencysyminfo.ticker
syminfo.country
해당 심볼이 거래되는 국가의 두 글자 코드를 ISO 3166-1 alpha-2 형식으로
반환하거나 거래소가 특정 국가와 직접 연결되지 않은 경우 na를 반환합니다. 예를
들어 "NASDAQ:AAPL"의 경우 "US", "LSE:AAPL"의 경우 "GB", "BITSTAMP:BTCUSD"의
경우 na가 리턴됩니다.
타입
simple string
syminfo.currency
이 변수는 심볼의 가격 통화를 나타내는 코드를 포함하는 문자열을 반환합니다. 예를
들어 "NASDAQ:AAPL"의 경우 "USD"를 반환하고 "EURJPY"의 경우 "JPY"를 반환합니다.
타입
simple string
다음 참조:
syminfo.basecurrencysyminfo.tickercurrency.USDcurrency.EUR
syminfo.description
현재 심볼 설명
타입
simple string
다음 참조:
syminfo.tickersyminfo.prefix
syminfo.employees
회사의 직원 수.
타입
simple int
보기
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees,
shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows
= 5, border_width = 1)
if barstate.islastconfirmedhistory
// Add header cells
table.cell(table_id = result_table, column = 0, row = 0, text = "name")
table.cell(table_id = result_table, column = 1, row = 0, text = "value")
// Add employee info cells.
table.cell(table_id = result_table, column = 0, row = 1, text =
"employees")
table.cell(table_id = result_table, column = 1, row = 1, text =
str.tostring(syminfo.employees))
// Add shareholder cells.
table.cell(table_id = result_table, column = 0, row = 2, text =
"shareholders")
table.cell(table_id = result_table, column = 1, row = 2, text =
str.tostring(syminfo.shareholders))
// Add float shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 3, text =
"shares_outstanding_float")
table.cell(table_id = result_table, column = 1, row = 3, text =
str.tostring(syminfo.shares_outstanding_float))
// Add total shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 4, text =
"shares_outstanding_total")
table.cell(table_id = result_table, column = 1, row = 4, text =
str.tostring(syminfo.shares_outstanding_total))
다음 참조:
syminfo.shareholderssyminfo.shares_outstanding_floatsyminfo.shares_outstanding_total
syminfo.expiration_date
현재 선물 계약의 마지막 날 시작을 나타내는 UNIX 타임스탬프입니다. 이 변수는
비연속 선물 심볼과만 호환됩니다. 다른 심볼에서는 na을 반환합니다.
타입
simple int
syminfo.industry
심볼의 산업을 반환하거나, 심볼에 산업이 없는 경우 na을 반환합니다. 예시: 예:
"인터넷 소프트웨어/서비스", "패키지 소프트웨어", "통합 석유", "자동차" 등. 이 값은
차트의 "심볼 정보" 창에서 볼 수 있는 값과 동일합니다.
타입
simple string
리마크
섹터는 경제의 광범위한 부분입니다. 산업은 더 좁은 분류입니다. 예를 들어
NASDAQ:CAT(Caterpillar, Inc.)는 "생산자 제조" 섹터와 "트럭/건설/농기계" 산업에
속합니다.
syminfo.main_tickerid
현재 차트의 심볼을 나타내는 티커 식별자입니다. 이 값에는 콜론으로 구분된 거래소
접두사와 심볼 이름이 포함됩니다(예: “NASDAQ:AAPL”). 배당금 조정, 비표준 차트
유형, 통화 변환 등과 같은 데이터 수정에 대한 정보도 포함할 수 있습니다.
syminfo.tickerid과 달리 이 변수는 expression 함수 호출의 request.*() 인수에
사용될 때 값이 변경되지 않습니다.
타입
simple string
다음 참조:
ticker.newtimeframe.main_periodsyminfo.tickeridsyminfo.tickertimeframe.periodtimeframe.m
ultipliersyminfo.root
syminfo.mincontract
거래할 수 있는 현재 심볼의 최소 수량입니다. 이 한도는 거래소에서 설정합니다.
암호화폐의 경우 보통 1토큰 미만인 경우가 많습니다. 대부분의 다른 유형의 자산은
보통 1입니다.
타입
simple float
다음 참조:
syminfo.minticksyminfo.pointvalue
syminfo.minmove
심볼의 가격 변동 사이의 최소 증분을 계산하는 데 사용되는 정수를 반환합니다
(syminfo.mintick). 이 값은 syminfo.mintick 포뮬러의 분자입니다:
syminfo.minmove / syminfo.pricescale = syminfo.mintick.
타입
simple int
다음 참조:
ticker.newsyminfo.tickertimeframe.periodtimeframe.multipliersyminfo.root
syminfo.mintick
커런트 심볼 미니멈 틱 밸류.
타입
simple float
다음 참조:
syminfo.pointvaluesyminfo.mincontract
syminfo.pointvalue
커런트 심볼에 대한 포인트 밸류.
타입
simple float
다음 참조:
syminfo.minticksyminfo.mincontract
syminfo.prefix
현재 심볼 이름의 접두어 (보기: 'CME_EOD:TICKER' 의 접두어는 'CME_EOD').
타입
simple string
보기
//@version=6
indicator("syminfo.prefix")
// If current chart symbol is 'BATS:MSFT' then syminfo.prefix is 'BATS'.
if barstate.islastconfirmedhistory
label.new(bar_index, high, text=syminfo.prefix)
다음 참조:
syminfo.tickersyminfo.tickerid
syminfo.pricescale
심볼의 가격 변동 사이의 최소 증분을 계산하는 데 사용되는 정수를 반환합니다
(syminfo.mintick). 이 값은 syminfo.mintick 포뮬러의 분모입니다:
syminfo.minmove / syminfo.pricescale = syminfo.mintick.
타입
simple int
다음 참조:
ticker.newsyminfo.tickertimeframe.periodtimeframe.multipliersyminfo.root
syminfo.recommendations_buy
현재 심볼에 "매수" 등급을 부여한 애널리스트 수.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buy_strongsyminfo.recommendations_datesyminfo.recommendation
s_holdsyminfo.recommendations_totalsyminfo.recommendations_sellsyminfo.recommendation
s_sell_strong
syminfo.recommendations_buy_strong
현재 종목에 "강력 매수" 등급을 부여한 애널리스트 수.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buysyminfo.recommendations_datesyminfo.recommendations_holds
yminfo.recommendations_totalsyminfo.recommendations_sellsyminfo.recommendations_sell_s
trong
syminfo.recommendations_date
현재 기호에 대한 마지막 권장 사항 세트의 시작 날짜.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buysyminfo.recommendations_buy_strongsyminfo.recommendations
_holdsyminfo.recommendations_totalsyminfo.recommendations_sellsyminfo.recommendations
_sell_strong
syminfo.recommendations_hold
현재 종목에 "보유" 등급을 부여한 애널리스트 수.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buysyminfo.recommendations_buy_strongsyminfo.recommendations
_datesyminfo.recommendations_totalsyminfo.recommendations_sellsyminfo.recommendations
_sell_strong
syminfo.recommendations_sell
현재 심볼에 "매도" 등급을 부여한 애널리스트 수.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buysyminfo.recommendations_buy_strongsyminfo.recommendations
_datesyminfo.recommendations_holdsyminfo.recommendations_totalsyminfo.recommendation
s_sell_strong
syminfo.recommendations_sell_strong
현재 종목에 "강력 매도" 등급을 부여한 애널리스트 수.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buysyminfo.recommendations_buy_strongsyminfo.recommendations
_datesyminfo.recommendations_holdsyminfo.recommendations_totalsyminfo.recommendation
s_sell
syminfo.recommendations_total
현재 심볼에 대한 총 추천 수.
타입
series int
보기
//@version=6
indicator("syminfo recommendations", overlay = true)
//@variable A table containing information about analyst recommendations.
var table ratings = table.new(position.top_right, 8, 2, frame_color =
#000000)
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
// Add header cells.
table.cell(ratings, 0, 0, "Start Date", bgcolor = color.gray, text_color
= #000000, text_size = size.large)
table.cell(ratings, 1, 0, "End Date", bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 0, "Buy", bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 0, "Strong Buy", bgcolor = color.lime, text_color
= #000000, text_size = size.large)
table.cell(ratings, 4, 0, "Sell", bgcolor = color.maroon, text_color =
#000000, text_size = size.large)
table.cell(ratings, 5, 0, "Strong Sell", bgcolor = color.red, text_color
= #000000, text_size = size.large)
table.cell(ratings, 6, 0, "Hold", bgcolor = color.orange, text_color =
#000000, text_size = size.large)
table.cell(ratings, 7, 0, "Total", bgcolor = color.silver, text_color =
#000000, text_size = size.large)
// Recommendation strings
string startDate = str.format_time(syminfo.recommendations_date,
"yyyy-MM-dd")
string endDate = str.format_time(YTD, "yyyy-MM-dd")
string buyRatings = str.tostring(syminfo.recommendations_buy)
string strongBuyRatings =
str.tostring(syminfo.recommendations_buy_strong)
string sellRatings = str.tostring(syminfo.recommendations_sell)
string strongSellRatings =
str.tostring(syminfo.recommendations_sell_strong)
string holdRatings = str.tostring(syminfo.recommendations_hold)
string totalRatings = str.tostring(syminfo.recommendations_total)
// Add value cells
table.cell(ratings, 0, 1, startDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 1, 1, endDate, bgcolor = color.gray, text_color =
#000000, text_size = size.large)
table.cell(ratings, 2, 1, buyRatings, bgcolor = color.teal, text_color =
#000000, text_size = size.large)
table.cell(ratings, 3, 1, strongBuyRatings, bgcolor = color.lime,
text_color = #000000, text_size = size.large)
table.cell(ratings, 4, 1, sellRatings, bgcolor = color.maroon, text_color
= #000000, text_size = size.large)
다음 참조:
syminfo.recommendations_buysyminfo.recommendations_buy_strongsyminfo.recommendations
_datesyminfo.recommendations_holdsyminfo.recommendations_sellsyminfo.recommendations
_sell_strong
syminfo.root
퓨쳐스 컨트랙트와 같은 데리버티브 (파생물) 의 루트. 다른 심볼의 경우
syminfo.ticker 와 같은 값을 리턴합니다.
타입
simple string
보기
//@version=6
indicator("syminfo.root")
// If the current chart symbol is continuous futures ('ES1!'), it would
display 'ES'.
if barstate.islastconfirmedhistory
label.new(bar_index, high, syminfo.root)
다음 참조:
syminfo.tickersyminfo.tickerid
syminfo.sector
심볼의 섹터를 반환하거나 심볼에 섹터가 없는 경우 na을 반환합니다. 예시: 예:
"전자 기술", "기술 서비스", "에너지 광물", "내구소비재" 등. 이 값은 차트의 "심볼
정보" 창에서 볼 수 있는 값과 동일합니다.
타입
simple string
리마크
섹터는 경제의 광범위한 부분입니다. 산업은 더 좁은 분류입니다. 예를 들어
NASDAQ:CAT(Caterpillar, Inc.)는 "생산자 제조" 섹터와 "트럭/건설/농기계" 산업에
속합니다.
syminfo.session
차트 메인 시리즈의 세션 타입. 쓸 수 있는 값은 session.regular, session.extended
입니다.
타입
simple string
다음 참조:
session.regularsession.extended
syminfo.shareholders
회사의 주식 수
타입
simple int
보기
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees,
shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows
= 5, border_width = 1)
if barstate.islastconfirmedhistory
// Add header cells
table.cell(table_id = result_table, column = 0, row = 0, text = "name")
table.cell(table_id = result_table, column = 1, row = 0, text = "value")
// Add employee info cells.
table.cell(table_id = result_table, column = 0, row = 1, text =
"employees")
table.cell(table_id = result_table, column = 1, row = 1, text =
str.tostring(syminfo.employees))
// Add shareholder cells.
table.cell(table_id = result_table, column = 0, row = 2, text =
"shareholders")
table.cell(table_id = result_table, column = 1, row = 2, text =
str.tostring(syminfo.shareholders))
// Add float shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 3, text =
"shares_outstanding_float")
table.cell(table_id = result_table, column = 1, row = 3, text =
str.tostring(syminfo.shares_outstanding_float))
// Add total shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 4, text =
"shares_outstanding_total")
table.cell(table_id = result_table, column = 1, row = 4, text =
str.tostring(syminfo.shares_outstanding_total))
다음 참조:
syminfo.employeessyminfo.shares_outstanding_floatsyminfo.shares_outstanding_total
syminfo.shares_outstanding_float
회사가 발행할 수 있는 총 주식 수에서 제한 주식을 제외한 총 발행 주식 수.
타입
simple float
보기
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees,
shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows
= 5, border_width = 1)
if barstate.islastconfirmedhistory
// Add header cells
table.cell(table_id = result_table, column = 0, row = 0, text = "name")
table.cell(table_id = result_table, column = 1, row = 0, text = "value")
// Add employee info cells.
table.cell(table_id = result_table, column = 0, row = 1, text =
"employees")
table.cell(table_id = result_table, column = 1, row = 1, text =
str.tostring(syminfo.employees))
// Add shareholder cells.
table.cell(table_id = result_table, column = 0, row = 2, text =
"shareholders")
table.cell(table_id = result_table, column = 1, row = 2, text =
str.tostring(syminfo.shareholders))
// Add float shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 3, text =
"shares_outstanding_float")
table.cell(table_id = result_table, column = 1, row = 3, text =
str.tostring(syminfo.shares_outstanding_float))
// Add total shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 4, text =
"shares_outstanding_total")
table.cell(table_id = result_table, column = 1, row = 4, text =
str.tostring(syminfo.shares_outstanding_total))
다음 참조:
syminfo.employeessyminfo.shareholderssyminfo.shares_outstanding_total
syminfo.shares_outstanding_total
내부자, 주요 주주 및 직원이 보유한 제한 주식을 포함하여 회사가 발행할 수 있는 총
주식 수.
타입
simple int
보기
//@version=6
indicator("syminfo simple")
//@variable A table containing information about a company's employees,
shareholders, and shares.
var result_table = table.new(position = position.top_right, columns = 2, rows
= 5, border_width = 1)
if barstate.islastconfirmedhistory
// Add header cells
table.cell(table_id = result_table, column = 0, row = 0, text = "name")
table.cell(table_id = result_table, column = 1, row = 0, text = "value")
// Add employee info cells.
table.cell(table_id = result_table, column = 0, row = 1, text =
"employees")
table.cell(table_id = result_table, column = 1, row = 1, text =
str.tostring(syminfo.employees))
// Add shareholder cells.
table.cell(table_id = result_table, column = 0, row = 2, text =
"shareholders")
table.cell(table_id = result_table, column = 1, row = 2, text =
str.tostring(syminfo.shareholders))
// Add float shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 3, text =
"shares_outstanding_float")
table.cell(table_id = result_table, column = 1, row = 3, text =
str.tostring(syminfo.shares_outstanding_float))
// Add total shares outstanding cells.
table.cell(table_id = result_table, column = 0, row = 4, text =
"shares_outstanding_total")
table.cell(table_id = result_table, column = 1, row = 4, text =
str.tostring(syminfo.shares_outstanding_total))
다음 참조:
syminfo.employeessyminfo.shareholderssyminfo.shares_outstanding_float
syminfo.target_price_average
애널리스트가 예측한 해당 종목의 최근 1년간 목표 가격의 평균.
타입
series float
보기
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
//@variable A line connecting the current `close` to the highest yearly
price estimate.
highLine = line.new(time, close, YTD, syminfo.target_price_high, color =
color.green, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the lowest yearly
price estimate.
lowLine = line.new(time, close, YTD, syminfo.target_price_low, color =
color.red, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the median yearly
price estimate.
medianLine = line.new(time, close, YTD, syminfo.target_price_median,
color = color.gray, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the average yearly
price estimate.
averageLine = line.new(time, close, YTD, syminfo.target_price_average,
color = color.orange, xloc = xloc.bar_time)
// Fill the space between targets
linefill.new(lowLine, medianLine, color.new(color.red, 90))
linefill.new(medianLine, highLine, color.new(color.green, 90))
// Create a label displaying the total number of analyst estimates.
string estimatesText = str.format("Number of estimates: {0}",
syminfo.target_price_estimates)
label.new(bar_index, close, estimatesText, textcolor = color.white, size
= size.large)
리마크
분석가들이 시장이 닫혀 있을 때 목표치를 제공하면, 시장이 열릴 때까지 이 변수는
na을 반환할 수 있습니다.
다음 참조:
syminfo.target_price_datesyminfo.target_price_estimatessyminfo.target_price_highsyminfo.ta
rget_price_lowsyminfo.target_price_median
syminfo.target_price_date
현재 심볼에 대한 마지막 목표가 예측의 시작일.
타입
series int
보기
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
//@variable A line connecting the current `close` to the highest yearly
price estimate.
highLine = line.new(time, close, YTD, syminfo.target_price_high, color =
color.green, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the lowest yearly
price estimate.
lowLine = line.new(time, close, YTD, syminfo.target_price_low, color =
color.red, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the median yearly
price estimate.
medianLine = line.new(time, close, YTD, syminfo.target_price_median,
color = color.gray, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the average yearly
price estimate.
averageLine = line.new(time, close, YTD, syminfo.target_price_average,
color = color.orange, xloc = xloc.bar_time)
// Fill the space between targets
linefill.new(lowLine, medianLine, color.new(color.red, 90))
linefill.new(medianLine, highLine, color.new(color.green, 90))
// Create a label displaying the total number of analyst estimates.
string estimatesText = str.format("Number of estimates: {0}",
syminfo.target_price_estimates)
label.new(bar_index, close, estimatesText, textcolor = color.white, size
= size.large)
리마크
분석가들이 시장이 닫혀 있을 때 목표치를 제공하면, 시장이 열릴 때까지 이 변수는
na을 반환할 수 있습니다.
다음 참조:
syminfo.target_price_averagesyminfo.target_price_estimatessyminfo.target_price_highsyminfo
.target_price_lowsyminfo.target_price_median
syminfo.target_price_estimates
현재 심볼에 대한 최신 총 목표가 예측 수.
타입
series float
보기
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
//@variable A line connecting the current `close` to the highest yearly
price estimate.
highLine = line.new(time, close, YTD, syminfo.target_price_high, color =
color.green, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the lowest yearly
price estimate.
lowLine = line.new(time, close, YTD, syminfo.target_price_low, color =
color.red, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the median yearly
price estimate.
medianLine = line.new(time, close, YTD, syminfo.target_price_median,
color = color.gray, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the average yearly
price estimate.
averageLine = line.new(time, close, YTD, syminfo.target_price_average,
color = color.orange, xloc = xloc.bar_time)
// Fill the space between targets
linefill.new(lowLine, medianLine, color.new(color.red, 90))
linefill.new(medianLine, highLine, color.new(color.green, 90))
// Create a label displaying the total number of analyst estimates.
string estimatesText = str.format("Number of estimates: {0}",
syminfo.target_price_estimates)
label.new(bar_index, close, estimatesText, textcolor = color.white, size
= size.large)
리마크
분석가들이 시장이 닫혀 있을 때 목표치를 제공하면, 시장이 열릴 때까지 이 변수는
na을 반환할 수 있습니다.
다음 참조:
syminfo.target_price_averagesyminfo.target_price_datesyminfo.target_price_highsyminfo.targ
et_price_lowsyminfo.target_price_median
syminfo.target_price_high
애널리스트가 예측한 해당 종목의 최근 최고 연간 목표가.
타입
series float
보기
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
//@variable A line connecting the current `close` to the highest yearly
price estimate.
highLine = line.new(time, close, YTD, syminfo.target_price_high, color =
color.green, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the lowest yearly
price estimate.
lowLine = line.new(time, close, YTD, syminfo.target_price_low, color =
color.red, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the median yearly
price estimate.
medianLine = line.new(time, close, YTD, syminfo.target_price_median,
color = color.gray, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the average yearly
price estimate.
averageLine = line.new(time, close, YTD, syminfo.target_price_average,
color = color.orange, xloc = xloc.bar_time)
// Fill the space between targets
linefill.new(lowLine, medianLine, color.new(color.red, 90))
linefill.new(medianLine, highLine, color.new(color.green, 90))
// Create a label displaying the total number of analyst estimates.
string estimatesText = str.format("Number of estimates: {0}",
syminfo.target_price_estimates)
label.new(bar_index, close, estimatesText, textcolor = color.white, size
= size.large)
리마크
분석가들이 시장이 닫혀 있을 때 목표치를 제공하면, 시장이 열릴 때까지 이 변수는
na을 반환할 수 있습니다.
다음 참조:
syminfo.target_price_averagesyminfo.target_price_datesyminfo.target_price_estimatessyminf
o.target_price_lowsyminfo.target_price_median
syminfo.target_price_low
애널리스트가 예측한 해당 종목의 최근 연간 최저 목표가.
타입
series float
보기
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
//@variable A line connecting the current `close` to the highest yearly
price estimate.
highLine = line.new(time, close, YTD, syminfo.target_price_high, color =
color.green, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the lowest yearly
price estimate.
lowLine = line.new(time, close, YTD, syminfo.target_price_low, color =
color.red, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the median yearly
price estimate.
medianLine = line.new(time, close, YTD, syminfo.target_price_median,
color = color.gray, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the average yearly
price estimate.
averageLine = line.new(time, close, YTD, syminfo.target_price_average,
color = color.orange, xloc = xloc.bar_time)
// Fill the space between targets
linefill.new(lowLine, medianLine, color.new(color.red, 90))
linefill.new(medianLine, highLine, color.new(color.green, 90))
// Create a label displaying the total number of analyst estimates.
string estimatesText = str.format("Number of estimates: {0}",
syminfo.target_price_estimates)
label.new(bar_index, close, estimatesText, textcolor = color.white, size
= size.large)
리마크
분석가들이 시장이 닫혀 있을 때 목표치를 제공하면, 시장이 열릴 때까지 이 변수는
na을 반환할 수 있습니다.
다음 참조:
syminfo.target_price_averagesyminfo.target_price_datesyminfo.target_price_estimatessyminf
o.target_price_highsyminfo.target_price_median
syminfo.target_price_median
애널리스트가 예측한 해당 종목의 최근 연간 목표 가격의 중앙값.
타입
series float
보기
//@version=6
indicator("syminfo target_price")
if barstate.islastconfirmedhistory
//@variable The time value one year from the date of the last analyst
recommendations.
int YTD = syminfo.target_price_date + timeframe.in_seconds("12M") * 1000
//@variable A line connecting the current `close` to the highest yearly
price estimate.
highLine = line.new(time, close, YTD, syminfo.target_price_high, color =
color.green, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the lowest yearly
price estimate.
lowLine = line.new(time, close, YTD, syminfo.target_price_low, color =
color.red, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the median yearly
price estimate.
medianLine = line.new(time, close, YTD, syminfo.target_price_median,
color = color.gray, xloc = xloc.bar_time)
//@variable A line connecting the current `close` to the average yearly
price estimate.
averageLine = line.new(time, close, YTD, syminfo.target_price_average,
color = color.orange, xloc = xloc.bar_time)
// Fill the space between targets
linefill.new(lowLine, medianLine, color.new(color.red, 90))
linefill.new(medianLine, highLine, color.new(color.green, 90))
// Create a label displaying the total number of analyst estimates.
string estimatesText = str.format("Number of estimates: {0}",
syminfo.target_price_estimates)
label.new(bar_index, close, estimatesText, textcolor = color.white, size
= size.large)
리마크
분석가들이 시장이 닫혀 있을 때 목표치를 제공하면, 시장이 열릴 때까지 이 변수는
na을 반환할 수 있습니다.
다음 참조:
syminfo.target_price_averagesyminfo.target_price_datesyminfo.target_price_estimatessyminf
o.target_price_highsyminfo.target_price_low
syminfo.ticker
익스체인지 프레픽스가 붙지 않은 심볼 이름, 예를 들어 'MSFT'.
타입
simple string
다음 참조:
syminfo.tickeridtimeframe.periodtimeframe.multipliersyminfo.root
syminfo.tickerid
스크립트에서 사용하는 방식에 따라 차트의 심볼 또는 요청된 심볼을 나타내는 티커
식별자입니다. 이 변수 값은 request.*() 함수 호출의 expression 인수에
사용될 경우 요청된 데이터 세트의 티커 ID를 나타냅니다. 그렇지 않으면 차트의 티커
ID를 나타냅니다. 이 값에는 콜론으로 구분된 거래소 접두사와 심볼 이름이
포함됩니다(예: “NASDAQ:AAPL”). 배당금 조정, 비표준 차트 유형, 통화 변환 등과
같은 데이터 수정에 대한 정보도 포함할 수 있습니다.
타입
simple string
리마크
이 변수의 값이 항상 간단한 "prefix:ticker" 형식을 사용하는 것은 아니므로 부울 비교
또는 문자열 조작 함수에 사용하기에는 적합하지 않습니다. 이러한 컨텍스트에서
ticker.standard를 통해 변수의 결과를 실행하여 정화합니다. 이렇게 하면 불필요한
정보가 제거되고 "prefix:ticker" 구조를 사용하여 일관되게 형식이 지정된 티커 ID가
반환됩니다.
다른 컨텍스트 내에서도 스크립트의 기본 티커 ID에 항상 액세스하려면
syminfo.main_tickerid 변수를 사용하세요.
다음 참조:
ticker.newsyminfo.main_tickeridtimeframe.main_periodsyminfo.tickertimeframe.periodtimefr
ame.multipliersyminfo.root
syminfo.timezone
차트 메인 시리즈 거래소의 타임존. 쓸 수 있는 값은 timestamp 에서 보십시오.
타입
simple string
다음 참조:
timestamp
syminfo.type
심볼의 마켓 타입입니다. 값은 "stock", "fund", "dr", "right", "bond", "warrant",
"structured", "index", "forex", "futures", "spread", "economic", "fundamental",
"crypto", "spot", "swap", "option", "commodity" 입니다.
타입
simple string
다음 참조:
syminfo.ticker
syminfo.volumetype
현재 심볼의 볼륨 유형입니다. 가능한 값은 기준 통화의 경우 "base", 쿼트 통화의
경우 "quote", 거래의 경우 "tick", 거래량이 없거나 유형이 지정되지 않은 경우
"n/a"입니다.
타입
simple string
리마크
단지 몇몇 데이터 피드 프로바이더들만이 볼륨 정보를 제공합니다. 결과적으로 이
베어리어블은 그러한 심볼의 경우에만 밸류를 리턴하는데, 보통 크립토 섹터입니다.
다음 참조:
syminfo.type
ta.accdist
누적/분포 지수
타입
series float
ta.iii
인트라데이 인텐시티 인덱스.
타입
series float
보기
//@version=6
indicator("Intraday Intensity Index")
plot(ta.iii, color=color.yellow)
// the same on pine
f_iii() =>
(2 * close - high - low) / ((high - low) * volume)
plot(f_iii())
ta.nvi
네거티브 볼륨 인덱스.
타입
series float
보기
//@version=6
indicator("Negative Volume Index")
plot(ta.nvi, color=color.yellow)
// the same on pine
f_nvi() =>
float ta_nvi = 1.0
float prevNvi = (nz(ta_nvi[1], 0.0) == 0.0) ? 1.0 : ta_nvi[1]
if nz(close, 0.0) == 0.0 or nz(close[1], 0.0) == 0.0
ta_nvi := prevNvi
else
ta_nvi := (volume < nz(volume[1], 0.0)) ? prevNvi + ((close -
close[1]) / close[1]) * prevNvi : prevNvi
result = ta_nvi
plot(f_nvi())
ta.obv
온 밸런스 볼륨.
타입
series float
보기
//@version=6
indicator("On Balance Volume")
plot(ta.obv, color=color.yellow)
// the same on pine
f_obv() =>
ta.cum(math.sign(ta.change(close)) * volume)
plot(f_obv())
ta.pvi
포지티브 볼륨 인덱스.
타입
series float
보기
//@version=6
indicator("Positive Volume Index")
plot(ta.pvi, color=color.yellow)
// the same on pine
f_pvi() =>
float ta_pvi = 1.0
float prevPvi = (nz(ta_pvi[1], 0.0) == 0.0) ? 1.0 : ta_pvi[1]
if nz(close, 0.0) == 0.0 or nz(close[1], 0.0) == 0.0
ta_pvi := prevPvi
else
ta_pvi := (volume > nz(volume[1], 0.0)) ? prevPvi + ((close -
close[1]) / close[1]) * prevPvi : prevPvi
result = ta_pvi
plot(f_pvi())
ta.pvt
프라이스-볼륨 트렌드.
타입
series float
보기
//@version=6
indicator("Price-Volume Trend")
plot(ta.pvt, color=color.yellow)
// the same on pine
f_pvt() =>
ta.cum((ta.change(close) / close[1]) * volume)
plot(f_pvt())
ta.tr
실제 범위, ta.tr(handle_na = false)에 해당합니다. math.max(high -
low, math.abs(high - close[1]), math.abs(low - close[1]))로
계산됩니다.
타입
series float
다음 참조:
ta.trta.atr
ta.vwap
거래량 가중 평균가. hlc3를 소스 시리즈로 씁니다.
타입
series float
다음 참조:
ta.vwap
ta.wad
윌리엄스 어큐뮬레이션/디스트리뷰션.
타입
series float
보기
//@version=6
indicator("Williams Accumulation/Distribution")
plot(ta.wad, color=color.yellow)
// the same on pine
f_wad() =>
trueHigh = math.max(high, close[1])
trueLow = math.min(low, close[1])
mom = ta.change(close)
gain = (mom > 0) ? close - trueLow : (mom < 0) ? close - trueHigh : 0
ta.cum(gain)
plot(f_wad())
ta.wvad
윌리엄스 베어리어블 어큐뮬레이션/디스트리뷰션.
타입
series float
보기
//@version=6
indicator("Williams Variable Accumulation/Distribution")
plot(ta.wvad, color=color.yellow)
// the same on pine
f_wvad() =>
(close - open) / (high - low) * volume
plot(f_wvad())
table.all
스크립트가 그린 모든 테이블로 채워진 어레이를 리턴합니다.
타입
array<table>
보기
//@version=6
indicator("table.all")
//delete all tables
table.new(position = position.top_right, columns = 2, rows = 1, bgcolor =
color.yellow, border_width = 1)
a_allTables = table.all
if array.size(a_allTables) > 0
for i = 0 to array.size(a_allTables) - 1
table.delete(array.get(a_allTables, i))
리마크
리드-온리 어레이입니다. 어레이의 제로 인덱스는 차트에서 가장 오래 된 오브젝트의
아이디입니다.
다음 참조:
table.newline.alllabel.allbox.all
time
UNIX 포맷 커런트 바 타임. 1970년 1월 1일 00:00:00 UTC 로부터 잰 밀리세컨드
수입니다.
타입
series int
리마크
이 베어리어블은 바 오픈 타임 기준 타임스탬프를 리턴합니다. 그렇기 때문에
오버나잇 세션 (보기: EURUSD, 먼데이 세션이 선데이 17시 스타트) 의 경우 이
베어리어블은 지정된 트레이딩 데이트보다 먼저 타임을 리턴할 수 있습니다. 보기로,
EURUSD 에서는 dayofmonth(time) 가 트레이딩 데이트보다 1 낮을 수 있는데,
이는 커런트 데이 바가 실제로는 하루 앞서 오픈하기 때문입니다.
다음 참조:
timetime_closetimenowyearmonthweekofyeardayofmonthdayofweekhourminutesecond
time_close
현재 봉의 UNIX 형식 종가 시간입니다. 1970년 1월 1일 UTC 00:00:00 이후 경과한
밀리초 수를 나타냅니다. 비표준 가격 기반 차트 유형(렌코, 줄 바꿈, 카기, 포인트
&피겨, 레인지)에서 이 변수는 차트의 실시간 봉에서 na을 반환합니다.
타입
series int
다음 참조:
timetimenowyearmonthweekofyeardayofmonthdayofweekhourminutesecond
time_tradingday
커런트 바 트레이딩 시작 타임 (유닉스 포맷, UTC 1970/01/01 00:00:00 부터 흐른
밀리세컨드 값).
타입
series int
리마크
변수는 연중무휴 세션에서 유용합니다. 여기서는 현재 날짜 세션이 이전 달력
날짜에서 시작할 수 있습니다(예: FXCM:EURUSD의 월요일 세션은 일요일에 시장
시간대 기준 17:00에 시작됩니다). 월요일 일봉의 경우 time이 해당 월요일의 17:00
타임스탬프를 반환하는 것과 달리, time_tradingday는 해당 월요일 00:00 UTC의
타임스탬프를 반환합니다.
1D 보다 큰 타임프레임에 time_tradingday 를 쓰면 그 바의 마지막 트레이딩 데이
(보기: 1W 는 그 위크의 마지막 트레이딩 데이) 를 리턴합니다.
다음 참조:
timetime_close
timeframe.isdaily
커런트 레졸루션이 데일리 레졸루션이면 참, 아니면 거짓 리턴.
타입
simple bool
다음 참조:
timeframe.isdwmtimeframe.isintradaytimeframe.isminutestimeframe.issecondstimeframe.istic
kstimeframe.isweeklytimeframe.ismonthly
timeframe.isdwm
커런트 레졸루션이 데일리, 위클리, 만쓸리 레졸루션이면 참, 아니면 거짓 리턴.
타입
simple bool
다음 참조:
timeframe.isintradaytimeframe.isminutestimeframe.issecondstimeframe.istickstimeframe.isda
ilytimeframe.isweeklytimeframe.ismonthly
timeframe.isintraday
커런트 레졸루션이 인트라데이 (미니트 또는 세컨드) 이면 true. 아니면 false.
타입
simple bool
다음 참조:
timeframe.isminutestimeframe.issecondstimeframe.istickstimeframe.isdwmtimeframe.isdailyti
meframe.isweeklytimeframe.ismonthly
timeframe.isminutes
커런트 레졸루션이 미니트이면 true. 아니면 false.
타입
simple bool
다음 참조:
timeframe.isdwmtimeframe.isintradaytimeframe.issecondstimeframe.istickstimeframe.isdailyt
imeframe.isweeklytimeframe.ismonthly
timeframe.ismonthly
현재 레졸루션이 달 레졸루션이면 true, 아니면 false 리턴.
타입
simple bool
다음 참조:
timeframe.isdwmtimeframe.isintradaytimeframe.isminutestimeframe.issecondstimeframe.istic
kstimeframe.isdailytimeframe.isweekly
timeframe.isseconds
커런트 레졸루션이 세컨드이면 true. 아니면 false.
타입
simple bool
다음 참조:
timeframe.isdwmtimeframe.isintradaytimeframe.isminutestimeframe.istickstimeframe.isdailyt
imeframe.isweeklytimeframe.ismonthly
timeframe.isticks
현재 해상도가 틱 해상도인 경우 참을 반환하고, 그렇지 않으면 거짓을 반환합니다.
타입
simple bool
다음 참조:
timeframe.isdwmtimeframe.isintradaytimeframe.isminutestimeframe.issecondstimeframe.isda
ilytimeframe.isweeklytimeframe.ismonthly
timeframe.isweekly
커런트 레졸루션이 위클리 레졸루션이면 참, 아니면 거짓 리턴.
타입
simple bool
다음 참조:
timeframe.isdwmtimeframe.isintradaytimeframe.isminutestimeframe.issecondstimeframe.istic
kstimeframe.isdailytimeframe.ismonthly
timeframe.main_period
스크립트의 메인 타임프레임을 나타내는 문자열입니다. 스크립트가 선언문에
timeframe 값을 지정하는 indicator인 경우 이 변수는 해당 값을 보유합니다.
그렇지 않으면 이 변수의 값은 차트의 타임프레임을 나타냅니다.
timeframe.period와 달리 이 변수는 request.*() 함수 호출의 expression
인수에 사용될 때 값이 변경되지 않습니다.
문자열의 형식은 "<quantity>[<unit>]"이며, 여기서 <unit>는 틱의 경우 "T", 초의 경우
"S", 일의 경우 "D", 주의 경우 "W", 월의 경우 "M"이지만 분의 경우 존재하지
않습니다. 시간에는 <unit>가 존재하지 않으며, 시간별 기간은 분 단위로
표시됩니다.
변수 값은 다음과 같습니다: “10S는 10초”, “30”은 30분, “240”은 4시간, “1D”는
1일, “2W”는 2주, “3M”은 3달입니다.
타입
simple string
다음 참조:
timeframe.periodsyminfo.main_tickeridsyminfo.tickersyminfo.tickeridtimeframe.multiplier
timeframe.multiplier
레졸루션 멀티플라이어, 보기: '60' - 60, 'D' - 1, '5D' - 5, '12M' - 12.
타입
simple int
다음 참조:
syminfo.tickersyminfo.tickeridtimeframe.period
timeframe.period
스크립트에서 사용하는 방식에 따라 스크립트의 메인 타임프레임 또는 요청된
타임프레임의 스트링 표현입니다. 이 변수 값은 expression 함수 호출의
request.*() 인수에 사용되는 경우 요청된 데이터 집합의 타임프레임을
나타냅니다. 그렇지 않은 경우 이 값은 indicator 선언문의 timeframe 인수 또는
차트의 타임프레임을 나타내는 스크립트의 메인
타임프레임(timeframe.main_period)을 나타냅니다.
문자열의 형식은 "<quantity>[<unit>]"이며, 여기서 <unit>는 틱의 경우 "T", 초의 경우
"S", 일의 경우 "D", 주의 경우 "W", 월의 경우 "M"이지만 분의 경우 존재하지
않습니다. 시간에는 <unit>가 존재하지 않으며, 시간별 기간은 분 단위로
표시됩니다.
변수 값은 다음과 같습니다: “10S는 10초”, “30”은 30분, “240”은 4시간, “1D”는
1일, “2W”는 2주, “3M”은 3달입니다.
타입
simple string
리마크
다른 컨텍스트 내에서도 스크립트의 기본 타임프레임에 항상 액세스하려면
timeframe.main_period 변수를 사용하세요.
다음 참조:
timeframe.main_periodsyminfo.main_tickeridsyminfo.tickersyminfo.tickeridtimeframe.multipl
ier
timenow
UNIX 포맷 커런트 타임. 1970년 1월 1일 00:00:00 UTC 로부터 잰 밀리세컨드
수입니다.
타입
series int
리마크
이 베어리어블/펑크션을 쓰면 인디케이터 리페인팅이 생길 수 있습니다.
다음 참조:
timestamptimetime_closeyearmonthweekofyeardayofmonthdayofweekhourminutesecond
volume
커런트 바 볼륨.
타입
series float
리마크
이전 값들은 스퀘어 브래킷 오퍼레이터 [] 를 써서 읽을 수 있습니다. 보기:
volume[1], volume[2].
다음 참조:
openhighlowclosetimehl2hlc3hlcc4ohlc4askbid
weekofyear
거래소 시간대에서 현재 바가 몇 주차인지를 나타내는 번호.
타입
series int
리마크
이 베어리어블은 바 오픈 타임의 주를 리턴합니다. 오버나잇 세션 (보기: EURUSD,
먼데이 세션이 선데이 17시 스타트) 의 경우 이 밸류는 트레이딩 데이의 주보다 1
낮을 수 있습니다.
다음 참조:
weekofyeartimeyearmonthdayofmonthdayofweekhourminutesecond
year
거래소 타임존 기준 커런트 바 해.
타입
series int
리마크
이 베어리어블은 바 오픈 타임의 해를 리턴합니다. 오버나잇 세션 (보기: EURUSD,
먼데이 세션이 선데이 17시 스타트) 의 경우 이 밸류는 트레이딩 데이의 해보다 1
낮을 수 있습니다.
다음 참조:
yeartimemonthweekofyeardayofmonthdayofweekhourminutesecond
콘스탄트
adjustment.dividends
배당금 조정 유형(배당금 조정이 적용됨)의 경우 상수입니다.
타입
const string
다음 참조:
adjustment.noneadjustment.splitsticker.new
adjustment.none
비조정 타입 상수 (조정 적용 안됨).
타입
const string
다음 참조:
adjustment.splitsadjustment.dividendsticker.new
adjustment.splits
분할 조정 타입 상수 (분할 조정 적용됨).
타입
const string
다음 참조:
adjustment.noneadjustment.dividendsticker.new
alert.freq_all
alert() 펑크션의 freq 파라미터와 함께 쓰이는 이름 상수.
모든 펑크션 콜은 그 얼러트를 트리거합니다.
타입
const string
다음 참조:
alert
alert.freq_once_per_bar
alert() 펑크션의 freq 파라미터와 함께 쓰이는 이름 상수.
해당 바가 해당 얼러트를 트리거하는 동안 첫 펑크션 콜.
타입
const string
다음 참조:
alert
alert.freq_once_per_bar_close
alert() 펑크션의 freq 파라미터와 함께 쓰이는 이름 상수.
이 펑크션 콜은 리얼타임 바가 클로즈할 때 마지막 계산하든 동안 일어날 때만
얼러트를 트리거합니다.
타입
const string
다음 참조:
alert
backadjustment.inherit
ticker.new 및 ticker.modify 함수에서 backadjustment 파라미터의 값을 지정하는
상수입니다.
타입
const backadjustment
다음 참조:
ticker.newticker.modifybackadjustment.onbackadjustment.off
backadjustment.off
ticker.new 및 ticker.modify 함수에서 backadjustment 파라미터의 값을 지정하는
상수입니다.
타입
const backadjustment
다음 참조:
ticker.newticker.modifybackadjustment.onbackadjustment.inherit
backadjustment.on
ticker.new 및 ticker.modify 함수에서 backadjustment 파라미터의 값을 지정하는
상수입니다.
타입
const backadjustment
다음 참조:
ticker.newticker.modifybackadjustment.inheritbackadjustment.off
barmerge.gaps_off
요구 데이터에 대해 스트래티지 머지. 데이터가 갭없이 계속 머지되어 모든 갭이
바로 이전 값으로 채워집니다.
타입
const barmerge_gaps
다음 참조:
request.securitybarmerge.gaps_on
barmerge.gaps_on
리퀘스트 데이터에 대해 머지 (Merge) 스트래티지. 데이터는 갭과 함께 머지됩니다
(na 밸류).
타입
const barmerge_gaps
다음 참조:
request.securitybarmerge.gaps_off
barmerge.lookahead_off
리퀘스트 데이터에 대한 머지 (Merge) 스트래티지. 리퀘스트된 바셋트와 커런트
바셋트는 클로즈 타임에 따라 소팅 차례로 머지됩니다. 이 머지 스트래티지는
히스토리에 대해 계산때 "앞날"로부터 데이터를 가져오는 효과를 막습니다.
타입
const barmerge_lookahead
다음 참조:
request.securitybarmerge.lookahead_on
barmerge.lookahead_on
리퀘스트 데이터에 대한 머지 (Merge) 스트래티지. 리퀘스트된 바셋트와 커런트
바셋트는 오픈 타임에 따라 소팅 차례로 머지됩니다. 이 머지 스트래티지는
히스토리에 대해 계산때 "앞날"로부터 데이터를 가져오는 바라지 않는 가져올 수
있습니다. 스트래티지 백테스팅에서는 받아들이기 어렵지만 인디케이터에서는
쓸모가 있을 수 있습니다.
타입
const barmerge_lookahead
다음 참조:
request.securitybarmerge.lookahead_off
color.aqua
#00BCD4 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.orange
color.black
#363A45 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.greencolor.l
imecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.blue
는 #2962ff 컬러에 대한 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.olivecolor.yellowcolor.navycolor.tealcolor.aquacolor.orange
color.fuchsia
#E040FB 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.greencolor.li
mecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.gray
#787B86 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.greencolor
.limecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.green
#4CAF50 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.l
imecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.lime
#00E676 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.maroon
는 #880E4F 에 대한 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.redcolor.purplecolor.fuchsiacolor.greencolor.li
mecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.navy
#311B92 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.olivecolor.yellowcolor.bluecolor.tealcolor.aquacolor.orange
color.olive
#808000 칼라를 나타내는 상수이름입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.orange
#FF9800 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aqua
color.purple
#9C27B0 칼라를 나타내는 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.fuchsiacolor.greencolor.li
mecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.red
#F23645 색상에 대한 명명된 상수입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.purplecolor.fuchsiacolor.greencolo
r.limecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.silver
는 #B2B5BE 에 대한 네임드 콘스탄트입니다.
타입
const color
다음 참조:
color.blackcolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.greencolor.l
imecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.teal
#089981 색상에 대한 명명된 상수입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.olivecolor.yellowcolor.navycolor.bluecolor.aquacolor.orange
color.white
#FFFFFF 칼라를 나타내는 상수이름입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.marooncolor.redcolor.purplecolor.fuchsiacolor.greencolor.l
imecolor.olivecolor.yellowcolor.navycolor.bluecolor.tealcolor.aquacolor.orange
color.yellow
#FDD835 색상에 대한 명명된 상수입니다.
타입
const color
다음 참조:
color.blackcolor.silvercolor.graycolor.whitecolor.marooncolor.redcolor.purplecolor.fuchsiacolor.
greencolor.limecolor.olivecolor.navycolor.bluecolor.tealcolor.aquacolor.orange
currency.AUD
호주 달러.
타입
const string
다음 참조:
strategy
currency.BTC
비트코인.
타입
const string
다음 참조:
strategy
currency.CAD
캐나다 달러.
타입
const string
다음 참조:
strategy
currency.CHF
스위스 프랑
타입
const string
다음 참조:
strategy
currency.ETH
이더리움.
타입
const string
다음 참조:
strategy
currency.EUR
유로.
타입
const string
다음 참조:
strategy
currency.GBP
파운드 스털링.
타입
const string
다음 참조:
strategy
currency.HKD
홍콩 달러.
타입
const string
다음 참조:
strategy
currency.INR
인도 루피
타입
const string
다음 참조:
strategy
currency.JPY
일본 엔.
타입
const string
다음 참조:
strategy
currency.KRW
대한민국 원.
타입
const string
다음 참조:
strategy
currency.MYR
말레이시아 링깃.
타입
const string
다음 참조:
strategy
currency.NOK
노르웨이 크로네.
타입
const string
다음 참조:
strategy
currency.NONE
미분류 통화
타입
const string
다음 참조:
strategy
currency.NZD
뉴질랜드 달러.
타입
const string
다음 참조:
strategy
currency.RUB
러시아 루블.
타입
const string
다음 참조:
strategy
currency.SEK
스웨덴 크로나
타입
const string
다음 참조:
strategy
currency.SGD
싱가폴 달러.
타입
const string
다음 참조:
strategy
currency.TRY
터키 리라
타입
const string
다음 참조:
strategy
currency.USD
미국 달러
타입
const string
다음 참조:
strategy
currency.USDT
테더.
타입
const string
다음 참조:
strategy
currency.ZAR
남아공 란드
타입
const string
다음 참조:
strategy
dayofweek.friday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.sundaydayofweek.mondaydayofweek.tuesdaydayofweek.wednesdaydayofweek.thur
sdaydayofweek.saturday
dayofweek.monday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.sundaydayofweek.tuesdaydayofweek.wednesdaydayofweek.thursdaydayofweek.frid
aydayofweek.saturday
dayofweek.saturday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.sundaydayofweek.mondaydayofweek.tuesdaydayofweek.wednesdaydayofweek.thur
sdaydayofweek.friday
dayofweek.sunday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.mondaydayofweek.tuesdaydayofweek.wednesdaydayofweek.thursdaydayofweek.fri
daydayofweek.saturday
dayofweek.thursday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.sundaydayofweek.mondaydayofweek.tuesdaydayofweek.wednesdaydayofweek.frid
aydayofweek.saturday
dayofweek.tuesday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.sundaydayofweek.mondaydayofweek.wednesdaydayofweek.thursdaydayofweek.frid
aydayofweek.saturday
dayofweek.wednesday
dayofweek 펑크션의 return 밸류와 dayofweek 변수의 밸류를 나타내는
상수이름입니다.
타입
const int
다음 참조:
dayofweek.sundaydayofweek.mondaydayofweek.tuesdaydayofweek.thursdaydayofweek.friday
dayofweek.saturday
display.all
plot*() 및 input*() 함수의 display 매개변수와 함께 사용하기 위한 명명된
상수입니다. 가능한 모든 위치에 플롯 또는 입력 값을 표시합니다.
타입
const plot_simple_display
다음 참조:
plotplotshapeplotcharplotarrowplotbarplotcandle
display.data_window
plot*() 및 input*() 함수의 display 매개변수와 함께 사용하기 위한 명명된
상수입니다. 차트의 오른쪽 사이드바에서 액세스할 수 있는 메뉴인 데이터 창에
플롯된 값 또는 입력 값을 표시합니다.
타입
const plot_display
다음 참조:
plotplotshapeplotcharplotarrowplotbarplotcandle
display.none
display 및 plot*() 함수의 input*() 매개변수와 함께 사용하기 위한 명명된
상수입니다. 이를 사용하는 plot*() 함수는 플롯된 값을 그 어디에도 표시하지
않습니다. 그러나 얼러트 템플릿 메시지 및 fill 함수는 여전히 이 값을 사용할 수
있으며 내보낸 차트 데이터에 표시됩니다. 이 상수를 사용하는 input*() 함수는
스크립트 설정 내에서만 해당 값을 표시합니다.
타입
const plot_simple_display
다음 참조:
plotplotshapeplotcharplotarrowplotbarplotcandle
display.pane
plot*() 함수의 display 매개 변수와 함께 사용하기 위한 명명된 상수입니다.
스크립트에서 사용하는 차트 창에 플롯된 값을 표시합니다.
타입
const plot_display
다음 참조:
plotplotshapeplotcharplotarrowplotbarplotcandle
display.price_scale
plot*() 함수의 display 매개변수와 함께 사용하기 위한 명명된 상수입니다. 차트
설정에서 허용하는 경우 가격 눈금에 플롯의 레이블과 값을 표시합니다.
타입
const plot_display
다음 참조:
plotplotshapeplotcharplotarrowplotbarplotcandle
display.status_line
plot*() 및 input*() 함수의 display 매개변수와 함께 사용하기 위한 명명된
상수입니다. 차트 설정에서 허용하는 경우 차트에서 스크립트 이름 옆의 상태
표시줄에 플롯 또는 입력 값을 표시합니다.
타입
const plot_display
다음 참조:
plotplotshapeplotcharplotarrowplotbarplotcandle
dividends.gross
request.dividends 함수에 대한 명명된 상수입니다. 공제 전 주식에 대한 배당금
수익률을 요청하는 데 사용됩니다.
타입
const string
다음 참조:
request.dividends
dividends.net
request.dividends 함수에 대한 명명된 상수입니다. 공제 후 주식에 대한 배당금
반환을 요청하는 데 사용됩니다.
타입
const string
다음 참조:
request.dividends
earnings.actual
request.earnings 펑크션에 대한 네임 콘스탄트. 어닝 밸류를 요청할 때 쓰입니다.
타입
const string
다음 참조:
request.earnings
earnings.estimate
request.earnings 펑크션에 대한 네임 콘스탄트. 추정 어닝 밸류를 요청할 때
쓰입니다.
타입
const string
다음 참조:
request.earnings
earnings.standardized
request.earnings 용 네임드 콘스탄트. 표준화된 어닝즈 밸류를 요청할 때 쓰입니다.
타입
const string
다음 참조:
request.earnings
extend.both
line.new 와 line.set_extend 펑크션에 대한 네임드 콘스탄트.
타입
const string
다음 참조:
line.newline.set_extendextend.noneextend.leftextend.right
extend.left
line.new 와 line.set_extend 펑크션에 대한 네임드 콘스탄트.
타입
const string
다음 참조:
line.newline.set_extendextend.noneextend.rightextend.both
extend.none
line.new 와 line.set_extend 펑크션에 대한 네임드 콘스탄트.
타입
const string
다음 참조:
line.newline.set_extendextend.leftextend.rightextend.both
extend.right
line.new 와 line.set_extend 펑크션에 대한 네임드 콘스탄트.
타입
const string
다음 참조:
line.newline.set_extendextend.noneextend.leftextend.both
false
bool 밸류 및 비교 결과를 나타내는 리터럴.
리마크
비교 오퍼레이터 및 논리 오퍼레이터 에 대해서는 유저 매뉴얼을 보십시오.
다음 참조:
bool
font.family_default
box.new, box.set_text_font_family, label.new, label.set_text_font_family,
table.cell 및 table.cell_set_text_font_family용 기본 텍스트 글꼴 함수.
타입
const string
다음 참조:
box.newbox.set_text_font_familylabel.newlabel.set_text_font_familytable.celltable.cell_set_
text_font_familyfont.family_monospace
font.family_monospace
box.new, box.set_text_font_family, label.new, label.set_text_font_family,
table.cell 및 table.cell_set_text_font_family용 고정폭 텍스트 글꼴 함수.
타입
const string
다음 참조:
box.newbox.set_text_font_familylabel.newlabel.set_text_font_familytable.celltable.cell_set_
text_font_familyfont.family_default
format.inherit
는 indicator 펑크션에서 페어런트 시리즈의 스크립트 아웃풋 밸류 포맷팅을 고르는
네임드 콘스탄트입니다.
타입
const string
다음 참조:
indicatorformat.priceformat.volumeformat.percent
format.mintick
명명된 상수로 str.tostring 함수와 함께 사용할 수 있습니다. 이 인수를 사용하여
str.tostring에 숫자를 전달하면 나머지를 제외하고 syminfo.mintick로 나눌 수 있는
가장 가까운 값으로 숫자를 반올림하고, 동점은 반올림하여 후행 0이 포함된 해당
값의 문자열 버전을 반환합니다.
타입
const string
다음 참조:
indicatorformat.inheritformat.priceformat.volume
format.percent
는 스크립트 아웃풋 밸류를 인디케이터 펑크션에서 퍼센티지로 포매팅하는 것을
고르는 네임드 콘스탄트입니다. 밸류 뒤에 퍼센트 사인을 붙여줍니다.
타입
const string
리마크
디폴트 프리시전은 차트 자체 프리시전과 무관하게 2입니다. indicator 펑크션의
'precision' 아규먼트로 바꿀 수 있습니다.
다음 참조:
indicatorformat.inheritformat.priceformat.volume
format.price
는 indicator 펑크션에서 스크립트 아웃풋 밸류를 프라이스로 포맷팅할 때 고르는
네임드 콘스탄트입니다.
타입
const string
리마크
포맷이 format.price 이면 디폴트 프리시전 밸류가 셋됩니다. 인디케이터 펑크션의
프리시전 아규먼트를 써서 프리시전 밸류를 바꿀 수 있습니다.
다음 참조:
indicatorformat.inheritformat.volumeformat.percent
format.volume
는 indicator 펑크션에서 스크립트 아웃풋 포맷팅 밸류를 볼륨으로 고르는 상수
이름입니다. 보기: '5183' 은 '5.183K' 로 포맷됩니다.
변수가 정의한 소수점 정밀도 규칙은 다른 정밀도 설정보다 우선합니다. indicator,
strategy, 또는 plot*() 호출이 이 format 옵션을 사용할 때는 함수의 precision
매개변수가 결과에 영향을 미치지 않습니다.
타입
const string
다음 참조:
indicatorformat.inheritformat.priceformat.percent
hline.style_dashed
hline 펑크션의 dashed line 스타일을 나타내는 상수이름입니다.
타입
const hline_style
다음 참조:
hline.style_solidhline.style_dotted
hline.style_dotted
hline 펑크션의 dotted line 스타일을 나타내는 상수이름입니다.
타입
const hline_style
다음 참조:
hline.style_solidhline.style_dashed
hline.style_solid
hline 펑크션의 solid line 스타일을 나타내는 상수이름입니다.
타입
const hline_style
다음 참조:
hline.style_dottedhline.style_dashed
label.style_arrowdown
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_rightlabe
l.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_la
bel_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_arrowup
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_rightl
abel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style
_label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_circle
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_arrowuplabel.style_ar
rowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_righ
tlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.sty
le_label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_cross
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_triang
leuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arrowuplabel.style_ar
rowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_righ
tlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.sty
le_label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_diamond
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_
upper_leftlabel.style_label_upper_rightlabel.style_label_centerlabel.style_square
label.style_flag
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_circlelabel.style_arrowuplabel.style_
arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_ri
ghtlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.s
tyle_label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_center
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_
upper_leftlabel.style_label_upper_rightlabel.style_squarelabel.style_diamond
label.style_label_down
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_leftlabel.style_label_rightlabe
l.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_la
bel_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_left
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_rightla
bel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_
label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_lower_left
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_label_
upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_lower_right
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_upper_leftlabel.style_label_u
pper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_right
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_l
abel_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_up
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_downlabel.style_label_leftlabel.style_label_rightla
bel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_
label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_upper_left
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_
upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_label_upper_right
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_
upper_leftlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_none
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_xcrosslabel.style_crosslabel.style_triang
leuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arrowuplabel.style_ar
rowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_righ
tlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_square
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_
upper_leftlabel.style_label_upper_rightlabel.style_label_centerlabel.style_diamond
label.style_text_outline
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arro
wuplabel.style_arrowdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlab
el.style_label_rightlabel.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_
upper_leftlabel.style_label_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_d
iamond
label.style_triangledown
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangleuplabel.style_flaglabel.style_circlelabel.style_arrowuplabel.style_arrowdow
nlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_rightlabel.s
tyle_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_label
_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_triangleup
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_xcrosslabel.style_crossl
abel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arrowuplabel.style_arrowd
ownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_rightlabe
l.style_label_lower_leftlabel.style_label_lower_rightlabel.style_label_upper_leftlabel.style_la
bel_upper_rightlabel.style_label_centerlabel.style_squarelabel.style_diamond
label.style_xcross
label.new 와 label.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
label.newlabel.set_stylelabel.set_textalignlabel.style_nonelabel.style_crosslabel.style_triangl
euplabel.style_triangledownlabel.style_flaglabel.style_circlelabel.style_arrowuplabel.style_arr
owdownlabel.style_label_uplabel.style_label_downlabel.style_label_leftlabel.style_label_right
label.style_label_centerlabel.style_squarelabel.style_diamond
line.style_arrow_both
line.new 와 line.set_style 평크션에 대한 라안 스타일. 두 포인트 위에 화살표 솔리드
라인.
타입
const string
다음 참조:
line.newline.set_styleline.style_solidline.style_dottedline.style_dashedline.style_arrow_leftlin
e.style_arrow_right
line.style_arrow_left
line.new 와 line.set_style 평크션에 대한 라벨 스타일. 첫번째 포인트 위에 화살표
솔리드 라인.
타입
const string
다음 참조:
line.newline.set_styleline.style_solidline.style_dottedline.style_dashedline.style_arrow_rightli
ne.style_arrow_both
line.style_arrow_right
line.new 와 line.set_style 평크션에 대한 라안 스타일. 두번째 포인트 위에 화살표
솔리드 라인.
타입
const string
다음 참조:
line.newline.set_styleline.style_solidline.style_dottedline.style_dashedline.style_arrow_leftlin
e.style_arrow_both
line.style_dashed
line.new 와 line.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
line.newline.set_styleline.style_solidline.style_dottedline.style_arrow_leftline.style_arrow_rig
htline.style_arrow_both
line.style_dotted
line.new 와 line.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
line.newline.set_styleline.style_solidline.style_dashedline.style_arrow_leftline.style_arrow_rig
htline.style_arrow_both
line.style_solid
line.new 와 line.set_style 평크션에 대한 라벨 스타일.
타입
const string
다음 참조:
line.newline.set_styleline.style_dottedline.style_dashedline.style_arrow_leftline.style_arrow_
rightline.style_arrow_both
location.abovebar
plotshape, plotchar 펑크션용 로케이션 밸류. 셰이프는 메인 시리즈 바 위에
플롯됩니다.
타입
const string
다음 참조:
plotshapeplotcharlocation.belowbarlocation.toplocation.bottomlocation.absolute
location.absolute
plotshape, plotchar 펑크션용 로케이션 밸류. 셰이프는 프라이스 좌표로써
인디케이터 값으로 차트위에 플롯됩니다.
타입
const string
다음 참조:
plotshapeplotcharlocation.abovebarlocation.belowbarlocation.toplocation.bottom
location.belowbar
plotshape, plotchar 펑크션용 로케이션 밸류. 셰이프는 메인 시리즈 바 아래에
플롯됩니다.
타입
const string
다음 참조:
plotshapeplotcharlocation.abovebarlocation.toplocation.bottomlocation.absolute
location.bottom
plotshape, plotchar 펑크션용 로케이션 밸류. 셰이프는 바텀 차트 보더 가까이에
플롯됩니다.
타입
const string
다음 참조:
plotshapeplotcharlocation.abovebarlocation.belowbarlocation.toplocation.absolute
location.top
plotshape, plotchar 펑크션용 로케이션 밸류. 셰이프는 탑 차트 보더 가까이에
플롯됩니다.
타입
const string
다음 참조:
plotshapeplotcharlocation.abovebarlocation.belowbarlocation.bottomlocation.absolute
math.e
오일러의 수에 명명된 상수입니다. 이 값은 2.718284590452와 같습니다.
타입
const float
다음 참조:
math.phimath.pimath.rphi
math.phi
황금비에 명명된 상수입니다. 이 값은 1.6180339887498948과 같습니다.
타입
const float
다음 참조:
math.emath.pimath.rphi
math.pi
아르키메데스 상수 에 명명된 상수입니다. 이 값은 3.1415926535897932와 같습니다.
타입
const float
다음 참조:
math.emath.phimath.rphi
math.rphi
황금비 켤레에 명명된 상수입니다. 이 값은 0.6180339887498948과 같습니다.
타입
const float
다음 참조:
math.emath.pimath.phi
order.ascending
어레이를 작은 값부터 큰 값으로 소팅 오더를 정합니다.
타입
const sort_order
다음 참조:
array.new_floatarray.sort
order.descending
어레이를 큰 값부터 작은 값으로 소팅 오더를 정합니다.
타입
const sort_order
다음 참조:
array.new_floatarray.sort
plot.style_area
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Area' 스타일 네임드 콘스탄트.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_d
iamondplot.style_histogramplot.style_areabrplot.style_crossplot.style_columnsplot.style_circl
es
plot.style_areabr
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Area With Breaks' 스타일
네임드 콘스탄트. 데이터 갭이 채워지지 않는 것만 빼고는 plot.style_area 와 비슷함.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_d
iamondplot.style_histogramplot.style_crossplot.style_areaplot.style_columnsplot.style_circles
plot.style_circles
'서클' 스타일에 대한 명명된 상수로, plot 함수의 style 매개변수에 대한 인수로
사용됩니다.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_d
iamondplot.style_histogramplot.style_crossplot.style_areaplot.style_areabrplot.style_columns
plot.style_columns
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Columns' 스타일 네임드
콘스탄트.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_d
iamondplot.style_histogramplot.style_crossplot.style_areaplot.style_areabrplot.style_circles
plot.style_cross
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Cross' 스타일 네임드
콘스탄트.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_d
iamondplot.style_histogramplot.style_areaplot.style_areabrplot.style_columnsplot.style_circle
s
plot.style_histogram
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Histogram' 스타일 네임드
콘스탄트.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_d
iamondplot.style_crossplot.style_areaplot.style_areabrplot.style_columnsplot.style_circles
plot.style_line
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Line' 스타일 네임드 콘스탄트.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_linebrplot.style_steplineplot.style_stepline_diamondplot.st
yle_histogramplot.style_crossplot.style_areaplot.style_areabrplot.style_columnsplot.style_circ
les
plot.style_linebr
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Line With Breaks' 스타일
네임드 콘스탄트. 데이터 갭이 채워지지 않는 것만 빼고는 plot.style_line 과 비슷함.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_steplineplot.style_stepline_diamondplot.styl
e_histogramplot.style_crossplot.style_areaplot.style_areabrplot.style_columnsplot.style_circle
s
plot.style_stepline
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Step Line' 스타일 네임드
콘스탄트.
타입
const plot_style
다음 참조:
plotplot.style_lineplot.style_steplinebrplot.style_stepline_diamondplot.style_linebrplot.style_
histogramplot.style_crossplot.style_areaplot.style_areabrplot.style_columnsplot.style_circles
plot.style_stepline_diamond
plot 펑크션의 style 파라미터 아규먼트로 쓰이게 될 'Step Line With Diamonds'
스타일 네임드 콘스탄트. 데이터 체인지가 다이아몬드 셰잎으로 마크되는 것만
빼고는 plot.style_stepline 과 비슷함.
타입
const plot_style
다음 참조:
plotplot.style_steplinebrplot.style_lineplot.style_linebrplot.style_histogramplot.style_crossplo
t.style_areaplot.style_areabrplot.style_columnsplot.style_circles
plot.style_steplinebr
'나누기가 있는 스텝 라인' 스타일에 대한 명명된 상수로, plot 함수의 style 매개
변수에 대한 인수로 사용됩니다.
타입
const plot_style
다음 참조:
plotplot.style_circlesplot.style_lineplot.style_linebrplot.style_steplineplot.style_stepline_diam
ondplot.style_histogramplot.style_crossplot.style_areaplot.style_areabrplot.style_columns
position.bottom_center
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 센터의 바텀 엣지에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.top_rightpos
ition.middle_leftposition.middle_centerposition.middle_rightposition.bottom_left
position.bottom_left
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 스크린의 바텀 레프트에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.top_rightpos
ition.middle_leftposition.middle_centerposition.middle_rightposition.bottom_center
position.bottom_right
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 스크린 오른쪽 바텀에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.top_rightpos
ition.middle_leftposition.middle_centerposition.middle_rightposition.bottom_leftposition.bott
om_center
position.middle_center
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 스크린 센터에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.top_rightpos
ition.middle_leftposition.middle_rightposition.bottom_leftposition.bottom_center
position.middle_left
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 스크린 왼쪽에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.top_rightpos
ition.middle_centerposition.middle_rightposition.bottom_leftposition.bottom_center
position.middle_right
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 스크린 오른쪽에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.top_rightpos
ition.middle_leftposition.middle_centerposition.bottom_leftposition.bottom_center
position.top_center
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 센터에 있는 탑엣지에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_rightposition.middle_leftpo
sition.middle_centerposition.middle_rightposition.bottom_leftposition.bottom_center
position.top_left
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 왼쪽 위에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_centerposition.top_rightposition.middle_left
position.middle_centerposition.middle_rightposition.bottom_leftposition.bottom_center
position.top_right
테이블 위치는 table.new, table.cell 함수에서 사용됩니다.
테이블을 센터에 있는 오른쪽 위 엣지에 바인드합니다.
타입
const string
다음 참조:
table.newtable.celltable.set_positionposition.top_leftposition.top_centerposition.middle_left
position.middle_centerposition.middle_rightposition.bottom_leftposition.bottom_center
scale.left
indicator 펑크션의 스케일 밸류. 왼 프라이스 스케일에 인디케이터를 넣어 줍니다.
타입
const scale_type
다음 참조:
indicator
scale.none
indicator 펑크션의 스케일 밸류. '노 스케일' 모드로 인디케이터를 넣어 줍니다.
'overlay=true' 와 함께 쓸 수 있습니다.
타입
const scale_type
다음 참조:
indicator
scale.right
indicator 펑크션의 스케일 밸류. 오른 프라이스 스케일에 인디케이터를 넣어 줍니다.
타입
const scale_type
다음 참조:
indicator
session.extended
확장 세션 타입 상수 (확장 시간 데이터 나옴).
타입
const string
다음 참조:
session.regularsyminfo.session
session.regular
레귤러 세션 타입 상수 (확장 시간 데이터 없음).
타입
const string
다음 참조:
session.extendedsyminfo.session
settlement_as_close.inherit
ticker.new 및 ticker.modify 함수에서 settlement_as_close 파라미터의 값을
지정하는 상수입니다.
타입
const settlement
다음 참조:
ticker.newticker.modifysettlement_as_close.onsettlement_as_close.off
settlement_as_close.off
ticker.new 및 ticker.modify 함수에서 settlement_as_close 파라미터의 값을
지정하는 상수입니다.
타입
const settlement
다음 참조:
ticker.newticker.modifysettlement_as_close.onsettlement_as_close.inherit
settlement_as_close.on
ticker.new 및 ticker.modify 함수에서 settlement_as_close 파라미터의 값을
지정하는 상수입니다.
타입
const settlement
다음 참조:
ticker.newticker.modifysettlement_as_close.inheritsettlement_as_close.off
shape.arrowdown
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.arrowup
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.circle
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.cross
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.diamond
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.flag
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.labeldown
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.labelup
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.square
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.triangledown
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.triangleup
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
shape.xcross
plotshape 펑크션에 대한 셰잎 (shape) 스타일.
타입
const string
다음 참조:
plotshape
size.auto
plotshape, plotchar 펑크션에 대한 사이즈 밸류. 셰이프의 사이즈는 바 사이즈에
저절로 맞춰집니다.
타입
const string
다음 참조:
plotshapeplotcharlabel.set_sizesize.tinysize.smallsize.normalsize.largesize.huge
size.huge
plotshape, plotchar, 펑크션에 대한 사이즈 밸류. 셰이프의 사이즈는 꾸준하게 아주
큽니다 (constantly huge).
타입
const string
다음 참조:
plotshapeplotcharlabel.set_sizesize.autosize.tinysize.smallsize.normalsize.large
size.large
plotshape, plotchar, 펑크션에 대한 사이즈 밸류. 셰이프의 사이즈는 꾸준하게
큽니다 (constantly huge).
타입
const string
다음 참조:
plotshapeplotcharlabel.set_sizesize.autosize.tinysize.smallsize.normalsize.huge
size.normal
plotshape, plotchar, 펑크션에 대한 사이즈 밸류. 셰이프의 사이즈는 꾸준하게
보통입니다 (constantly normal).
타입
const string
다음 참조:
plotshapeplotcharlabel.set_sizesize.autosize.tinysize.smallsize.largesize.huge
size.small
plotshape, plotchar, 펑크션에 대한 사이즈 밸류. 셰이프의 사이즈는 꾸준하게
작습니다 (constantly small).
타입
const string
다음 참조:
plotshapeplotcharlabel.set_sizesize.autosize.tinysize.normalsize.largesize.huge
size.tiny
plotshape, plotchar, 펑크션에 대한 사이즈 밸류. 셰이프의 사이즈는 꾸준하게 아주
작습니다 (constantly tiny).
타입
const string
다음 참조:
plotshapeplotcharlabel.set_sizesize.autosize.smallsize.normalsize.largesize.huge
splits.denominator
request.splits 펑크션에 대한 네임 콘스탄트. 스플릿의 분모 (분수에서 라인 아래
숫자) 를 요청할 때 쓰입니다.
타입
const string
다음 참조:
request.splits
splits.numerator
request.splits 펑크션에 대한 네임 콘스탄트. 스플릿의 분자 (분수에서 라인 위 숫자)
를 요청할 때 쓰입니다.
타입
const string
다음 참조:
request.splits
strategy.cash
이것은 strategy 선언문에 나오는 default_qty_type 파라미터에 넣을 수 있는
아규먼트의 하나입니다. strategy.entry 또는 strategy.order 펑크션 콜의 ‘qty’
파라미터로 쓸 수 있는 값이 없을 때에만 씁니다. 트레이드에 들어갈 때 쓸
strategy.account_currency 단위 캐쉬량을 지정합니다.
타입
const string
보기
//@version=6
strategy("strategy.cash", overlay = true, default_qty_value = 50,
default_qty_type = strategy.cash, initial_capital = 1000000)
if bar_index == 0
// As ‘qty’ is not defined, the previously defined values for the
`default_qty_type` and `default_qty_value` parameters are used to enter
trades, namely 50 units of cash in the currency of
`strategy.account_currency`.
// `qty` is calculated as (default_qty_value)/(close price). If current
price is $5, then qty = 50/5 = 10.
strategy.entry("EN", strategy.long)
if bar_index == 2
strategy.close("EN")
다음 참조:
strategy
strategy.commission.cash_per_contract
오더 커미션 타입. 컨트랙트당 어카운트 커런시로 보여지는 금액.
타입
const string
다음 참조:
strategy
strategy.commission.cash_per_order
오더 커미션 타입. 오더당 어카운트 커런시로 보여지는 금액.
타입
const string
다음 참조:
strategy
strategy.commission.percent
오더 커미션 타입. 오더의 캐쉬 볼륨 퍼센티지.
타입
const string
다음 참조:
strategy
strategy.direction.all
전략에서 롱과 숏 포지션 둘 다 오픈할 수 있도록 한다.
타입
const string
다음 참조:
strategy.risk.allow_entry_in
strategy.direction.long
전략에서 롱 포지션만 오픈할 수 있게 한다.
타입
const string
다음 참조:
strategy.risk.allow_entry_in
strategy.direction.short
전략에서 숏 포지션만 오픈할 수 있게 한다.
타입
const string
다음 참조:
strategy.risk.allow_entry_in
strategy.fixed
이것은 strategy 선언문에 나오는 default_qty_type 파라미터에 넣을 수 있는
아규먼트의 하나입니다. strategy.entry 또는 strategy.order 펑크션 콜의 ‘qty’
파라미터로 쓸 수 있는 값이 없을 때에만 씁니다. 트레이드에 들어갈 때 쓸
컨트랙트/셰어/랏 수량을 지정합니다.
타입
const string
보기
//@version=6
strategy("strategy.fixed", overlay = true, default_qty_value = 50,
default_qty_type = strategy.fixed, initial_capital = 1000000)
if bar_index == 0
// As ‘qty’ is not defined, the previously defined values for the
`default_qty_type` and `default_qty_value` parameters are used to enter
trades, namely 50 contracts.
// qty = 50
strategy.entry("EN", strategy.long)
if bar_index == 2
strategy.close("EN")
다음 참조:
strategy
strategy.long
명명된 상수로 strategy.entry 및 strategy.order 명령의 direction 매개변수와 함께
사용할 수 있습니다. 이 상수는 해당 명령이 매수 주문을 생성하도록 지정합니다.
타입
const strategy_direction
다음 참조:
strategy.entrystrategy.exitstrategy.order
strategy.oca.cancel
명명된 상수로 strategy.entry 및 strategy.order 명령의 oca_type 매개변수와 함께
사용할 수 있습니다. 이 상수는 같은 oca_name 및 oca_type을 가진 다른 주문이
실행될 때 전략이 체결되지 않은 주문을 취소하도록 지정합니다.
타입
const string
리마크
전략은 동일한 틱에 체결되는 경우 OCA 그룹에서 대기 주문을 취소하거나 줄일 수
없습니다. 보기로, 같은 oca_* 아규먼트를 가진 strategy.order 콜로부터 두 개의
스탑 오더를 시장가가 트리거하는 경우, 해당 전략은 둘 가운데 어느 쪽도 전체 또는
일부 취소할 수 없습니다.
다음 참조:
strategy.entrystrategy.exitstrategy.order
strategy.oca.none
명명된 상수로 strategy.entry 및 strategy.order 명령의 oca_type 매개변수와 함께
사용할 수 있습니다. 이 상수는 같은 oca_name를 가진 주문을 포함하여 다른 모든
주문과 독립적으로 주문이 실행되도록 지정합니다.
타입
const string
다음 참조:
strategy.entrystrategy.exitstrategy.order
strategy.oca.reduce
명명된 상수로 strategy.entry 및 strategy.order 명령의 oca_type 매개변수와 함께
사용합니다. 이 상수는 동일한 oca_name 및 oca_type을 가진 다른 주문이 실행될
때 전략이 해당 주문의 크기만큼 미체결 주문을 줄이도록 지정합니다. 줄인 뒤
미체결 주문의 크기가 0에 도달하면 주문을 완전히 취소하는 것과 동일합니다.
타입
const string
리마크
전략은 동일한 틱에 체결되는 경우 OCA 그룹에서 대기 주문을 취소하거나 줄일 수
없습니다. 보기로, 같은 oca_* 아규먼트를 가진 strategy.order 콜로부터 두 개의
스탑 오더를 시장가가 트리거하는 경우, 해당 전략은 둘 가운데 어느 쪽도 전체 또는
일부 취소할 수 없습니다.
strategy.exit의 주문은 자동으로 이 OCA 유형을 사용하며 기본적으로 동일한 OCA
그룹에 속합니다.
다음 참조:
strategy.entrystrategy.exitstrategy.order
strategy.percent_of_equity
이것은 strategy 선언문에 나오는 default_qty_type 파라미터에 넣을 수 있는
아규먼트의 하나입니다. strategy.entry 또는 strategy.order 펑크션 콜의 ‘qty’
파라미터로 쓸 수 있는 값이 없을 때에만 씁니다. 트레이드에 들어갈 때 쓸 에쿼티의
퍼센티지 (0-100) 을 지정합니다.
타입
const string
보기
//@version=6
strategy("strategy.percent_of_equity", overlay = false, default_qty_value =
100, default_qty_type = strategy.percent_of_equity, initial_capital =
1000000)
// As ‘qty’ is not defined, the previously defined values for the
`default_qty_type` and `default_qty_value` parameters are used to enter
trades, namely 100% of available equity.
if bar_index == 0
strategy.entry("EN", strategy.long)
if bar_index == 2
strategy.close("EN")
plot(strategy.equity)
// The ‘qty’ parameter is set to 10. Entering position with fixed size of 10
contracts and entry market price = (10 * close).
if bar_index == 4
strategy.entry("EN", strategy.long, qty = 10)
if bar_index == 6
strategy.close("EN")
다음 참조:
strategy
strategy.short
명명된 상수로 strategy.entry 및 strategy.order 명령의 direction 매개변수와 함께
사용할 수 있습니다. 이 상수는 명령이 매도 주문을 생성하도록 지정합니다.
타입
const strategy_direction
다음 참조:
strategy.entrystrategy.exitstrategy.order
text.align_bottom
box.new, box.set_text_valign, table.cell 및 table.cell_set_text_valign 펑크션용
버티컬 텍스트 얼라인먼트.
타입
const string
다음 참조:
table.celltable.cell_set_text_valigntext.align_centertext.align_lefttext.align_right
text.align_center
box.new, box.set_text_halign, box.set_text_valign, label.new 및
label.set_textalign 펑크션용 텍스트 얼라인먼트.
타입
const string
다음 참조:
label.newlabel.set_styletext.align_lefttext.align_right
text.align_left
box.new, box.set_text_halign, label.new 및 label.set_textalign 펑크션용 호리존털
텍스트 얼라인먼트.
타입
const string
다음 참조:
label.newlabel.set_styletext.align_centertext.align_right
text.align_right
box.new, box.set_text_halign, label.new 및 label.set_textalign 펑크션용 호리존털
텍스트 얼라인먼트.
타입
const string
다음 참조:
label.newlabel.set_styletext.align_centertext.align_left
text.align_top
box.new, box.set_text_valign, table.cell 및 table.cell_set_text_valign 펑크션용
버티컬 텍스트 얼라인먼트.
타입
const string
다음 참조:
table.celltable.cell_set_text_valigntext.align_centertext.align_lefttext.align_right
text.format_bold
label.new(), box.new(), table.cell() 및 *set_text_formatting()
함수의 text_formatting 매개 변수와 함께 사용하기 위한 명명된 상수입니다.
텍스트를 볼드체로 표시합니다.
타입
const text_format
다음 참조:
label.newbox.newtable.cell
text.format_italic
label.new(), box.new(), table.cell() 및 *set_text_formatting()
함수의 text_formatting 매개 변수와 함께 사용하기 위한 명명된 상수입니다.
텍스트를 이탤릭체로 표시합니다.
타입
const text_format
다음 참조:
label.newbox.newtable.cell
text.format_none
label.new(), box.new(), table.cell() 및 *set_text_formatting()
함수의 text_formatting 매개변수와 함께 사용하기 위한 명명된 상수입니다.
특별한 텍스트 서식이 없음을 나타냅니다.
타입
const text_format
다음 참조:
label.newbox.newtable.cell
text.wrap_auto
box.new 및 box.set_text_wrap 펑크션용 오토매틱 뢔핑 모드.
타입
const string
다음 참조:
box.newbox.set_textbox.set_text_wrap
text.wrap_none
box.new 및 box.set_text_wrap 펑크션용 디스에이블드 뢔핑 모드.
타입
const string
다음 참조:
box.newbox.set_textbox.set_text_wrap
true
비교 또는 논리 오퍼레이터를 쓸 때 bool 베어리어블이 가질 수 있거나 또는 계산이
되는 익스프레션을 나타내는 리터럴.
리마크
비교 오퍼레이터 및 논리 오퍼레이터 에 대해서는 유저 매뉴얼을 보십시오.
다음 참조:
bool
xloc.bar_index
파인 드로잉을 만들고 수정하는 함수가 x 좌표를 해석하는 방법을 지정하는
상수입니다. xloc = xloc.bar_index이면 도면 객체는 각 x 좌표를 bar_index
값으로 처리합니다.
타입
const string
다음 참조:
xloc.bar_timeline.newlabel.newbox.newpolyline.newline.set_xloclabel.set_xloc
xloc.bar_time
파인 도면을 만들고 수정하는 함수가 x 좌표를 해석하는 방법을 지정하는
상수입니다. xloc = xloc.bar_time인 경우 도면 객체는 각 x 좌표를 밀리초
단위로 표시되는 UNIX 타임스탬프로 처리합니다.
타입
const string
다음 참조:
xloc.bar_indexline.newlabel.newbox.newpolyline.newline.set_xloclabel.set_xlocxloc.bar_inde
x
yloc.abovebar
label.new 펑크션에서 y-value 해석 알고리즘 지정하는 네임드 콘스탄트.
타입
const string
다음 참조:
label.newlabel.set_ylocyloc.priceyloc.belowbar
yloc.belowbar
label.new 펑크션에서 y-value 해석 알고리즘 지정하는 네임드 콘스탄트.
타입
const string
다음 참조:
label.newlabel.set_ylocyloc.priceyloc.abovebar
yloc.price
label.new 펑크션에서 y-value 해석 알고리즘 지정하는 네임드 콘스탄트.
타입
const string
다음 참조:
label.newlabel.set_ylocyloc.abovebaryloc.belowbar