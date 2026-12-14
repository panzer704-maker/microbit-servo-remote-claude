# 🧸 웰컴 인형 리모컨 (micro:bit 블루투스 웹 앱)

학교에 와서 웹 앱에 내 인형 닉네임(한글 OK, 예: 키티)을 쓰고 [연결]을 누르면, 내 인형(micro:bit + 서보)이 연결되고 ON / OFF로 움직여요.

- ON → 서보 90도, OFF → 서보 0도
- 갤럭시: 크롬 / 아이폰: Bluefy 앱 (Web Bluetooth)
- 인형 코드(MakeCode): https://makecode.microbit.org/_M766t2hrs3pi
  - 시작하면 블록의 `nickname` 에 내 인형 이름을 적어서 다운로드

## 쓰는 방법
1. 인형 코드의 nickname 을 내 이름으로 바꾸고 micro:bit에 다운로드 (화면에 ♥)
2. 휴대폰으로 이 페이지 열기
3. 닉네임 칸에 같은 이름 쓰고 [연결] → 목록에서 BBC micro:bit 선택
   - 다른 인형을 고르면 "이건 ○○ 인형이에요" 라고 알려줘요
   - 한 번 맞게 연결되면 다음부터는 그 휴대폰이 기억해서 내 인형만 보여요
4. ✔ 연결됨 → ON / OFF

## 통신 규칙 (UART)
- 폰 → micro:bit: `who\n` (이름 묻기), `on\n`, `off\n`
- micro:bit → 폰: `id 53412,54000,\n` (글자 번호, 한글 깨짐 방지)
