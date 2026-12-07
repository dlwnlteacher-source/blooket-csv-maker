# 블루킷 CSV 만들기

수업 자료(PDF, 한글 HWPX, 워드, PPT, 엑셀, CSV, TXT)를 올리면 그 내용으로 4지선다 문제를 만들어 Blooket 가져오기용 CSV로 내려받는 웹앱입니다. 모든 교과에 쓸 수 있습니다.

## 쓰는 법

- `index.html`을 브라우저(크롬, 엣지)로 열면 바로 실행됩니다. 설치나 서버가 필요 없습니다.
- claude.ai에 올린 같은 페이지도 있습니다: <https://claude.ai/artifact/McXMkjR2WDVYv8YcRwkcJV>

순서: 1단계에 자료 올리기 → 2단계에서 AI로 또는 규칙으로 문제 만들기 → 카드에서 고치기 → 3단계에서 CSV 내려받기 → Blooket의 Create → CSV Upload로 올리기.

## 문제를 만드는 방법

| 방법 | 필요한 것 | 쓸 수 있는 곳 |
|---|---|---|
| Claude | Claude 로그인 | claude.ai 링크로 열었을 때 |
| Gemini | Google AI Studio API 키 | HTML 파일로 열었을 때 |
| ChatGPT | OpenAI API 키(구독과 별도) | HTML 파일로 열었을 때 |
| AI 채팅에 붙여넣기 | 아무 AI 채팅 계정 | 어디서나 |
| 규칙으로 만들기 | 없음 | 어디서나, 인터넷 없이도 |

API 키는 각자의 브라우저에만 남고 해당 AI 회사 말고는 어디로도 보내지 않습니다. 학습 자료는 브라우저에 저장하지 않습니다.

## 고칠 때

- 모든 코드가 `index.html` 한 파일에 있습니다(HTML, CSS, 자바스크립트).
- 고친 뒤 파일을 브라우저로 다시 열어 확인합니다.
- 엑셀, PDF, 한글(HWPX) 파일을 읽는 도구는 인터넷에서 그때그때 불러옵니다(cdnjs). CSV와 TXT는 인터넷 없이도 읽습니다.
- Blooket 이용약관이 프로그램으로 자동 등록하는 것을 막고 있어, 등록은 CSV를 직접 올리는 방식으로 둡니다.

## 학교 ↔ 집 옮기기

처음 한 번(집):

```bash
git clone https://github.com/dlwnlteacher-source/blooket-csv-maker.git
```

고친 뒤 올리기:

```bash
git add -A
git commit -m "고친 내용 한 줄"
git push
```

다른 컴퓨터에서 최신본 받기:

```bash
git pull
```
