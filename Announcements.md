 ## 유의사항
 - 403 상태 코드를  반환 하는 경우  header에서 User-Agent를 아래와 같이 설정 합니다. User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36。	
 - 문서의 모든 인터페이스 파라미터에 나타나는 'symbol'은 거래쌍으로 바꿔야합니다. Symbol규칙: 기본화폐+상대화폐. 예: BTC/USDT, 코드기호는 BTC_USDT.
 - 문서에 언급된 마켓과 토큰의 가치는 각각 거래 지역, 거래 화폐의 종류입니다.BTC/USDT의 경우, market는 USDT, token은 BTC이다.
 - Request는 page、size 파라미터가 필요하며, Response는  count 전체 결과값을 포함합니다.