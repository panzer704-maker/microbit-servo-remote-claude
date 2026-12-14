# 서보 리모컨 (micro:bit 블루투스 웹 앱)

휴대폰 크롬에서 ON / OFF 버튼을 누르면, 블루투스로 micro:bit에 연결된 서보모터(P1)가 움직여요.

- ON → 서보 90도, OFF → 서보 0도
- Web Bluetooth 사용 (안드로이드 크롬에서 작동, 아이폰은 안 됨)
- micro:bit 코드: https://makecode.microbit.org/_05g7kR4oTE0a (켜면 이름 5글자 표시, A+B로 다시 보기)
  (bluetooth 확장, "No Pairing Required" 설정, UART로 `on\n` / `off\n` 받기)

## 쓰는 방법
1. micro:bit에 위 코드를 다운로드 (화면에 ♥)
2. 휴대폰 크롬으로 이 페이지 열기
3. 닉네임 칸에 마이크로비트 이름 5글자 입력 → [micro:bit 찾아서 연결] → BBC micro:bit 선택
4. ✔ 연결됨 → ON / OFF
