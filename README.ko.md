# hfDocBridge

Word, HWP, Markdown 사이의 클립보드 변환 도구.

`hfDocBridge`는 현재 클립보드의 선택 영역을 변환한 뒤 결과를 다시 클립보드에 넣는다. 수식 전용 도구가 아니다. Word나 HWP 옆에 띄워 두고, 원본을 복사한 다음 변환 버튼을 누르고 붙여넣으면 된다.

## 빠른 시작

1. 필요한 프로그램을 설치한다.
   - Microsoft Word
   - 한글 HWP
   - Pandoc: `https://pandoc.org/installing.html`
2. `hfDocBridge.exe`를 편한 폴더에 두고 실행한다.
3. 처음 실행할 때 Windows SmartScreen이 `Windows의 PC 보호` 또는 `알 수 없는 게시자` 경고를 띄울 수 있다. `추가 정보`를 누른 뒤 `Run anyway`를 누른다.
4. Word, HWP, Markdown 편집기에서 내용을 복사한다.
5. 맞는 변환 버튼을 누르고 결과를 붙여넣는다.

Pandoc을 자동으로 찾지 못하면 `...` 버튼으로 `Settings`를 열고 `pandoc.exe` 경로를 지정한다.

## 버튼

| 버튼 | 클립보드 원본 | 결과 |
| --- | --- | --- |
| `MD -> Word` | Markdown 텍스트 | Word에 붙여넣을 수 있는 클립보드 |
| `MD -> HWP` | Markdown 텍스트 | HWP에 붙여넣을 수 있는 클립보드 |
| `Word -> MD` | Word 선택 영역 | Markdown 텍스트 클립보드 |
| `Word -> HWP` | Word 선택 영역 | HWP에 붙여넣을 수 있는 클립보드 |
| `HWP -> MD` | HWP 선택 영역 | Markdown 텍스트 클립보드 |
| `HWP -> Word` | HWP 선택 영역 | Word에 붙여넣을 수 있는 클립보드 |

상태라인은 현재 `hfDocBridge`가 인식한 클립보드 상태를 보여준다. 예를 들면 `Clipboard: Text`, `Clipboard: RTF + Text`, `Clipboard: HWP-ready`, `Clipboard: no supported data`처럼 표시된다. 버튼이 꺼져 있으면 원본을 다시 복사하고 상태라인을 확인한다.

## Markdown 메모

- Hyfeast Markdown의 공식 수식 표기는 인라인 `$...$`, 표시 수식 `$$...$$`이다.
- Markdown에서 Word/HWP로 보낼 때는 호환 표기인 `\(...\)`와 `\[...\]`도 수식으로 받는다.
- 백틱 세 개나 물결표 세 개로 감싼 코드블록은 뒤에 어떤 이름이 붙어도 코드로 보존한다. `inp`, `math`, `python`, 그 밖의 어떤 문자열도 코드블록을 Word 수식으로 만들지 않는다.
- Word 수식으로 만들 내용은 fenced code block이 아니라 `$...$`, `$$...$$`, `\(...\)`, `\[...\]`로 작성한다.
- Markdown으로 나가는 결과는 plain text다. 이미지는 묶어서 관리하지 않으며, Pandoc이 접근할 수 있는 이미지 파일 참조가 있을 때만 의미가 있다.
- Markdown 입력이 매우 크면 클립보드 대신 DOCX 파일 저장 방식으로 전환될 수 있다.

## 단축키

| 기능 | 기본 단축키 |
| --- | --- |
| `MD -> Word` | `Ctrl+Alt+M` |
| `MD -> HWP` | `Ctrl+Alt+H` |
| `Word -> MD` | `Ctrl+Alt+W` |
| `Word -> HWP` | `Ctrl+Alt+Shift+H` |
| `HWP -> MD` | `Ctrl+Alt+D` |
| `HWP -> Word` | `Ctrl+Alt+Shift+W` |

단축키는 `Settings`에서 바꿀 수 있다. 단축키를 쓰면 현재 활성 창의 선택 영역을 먼저 복사한 뒤 선택한 변환을 실행한다.

## 문제가 있을 때

- 버튼이 꺼져 있으면 원본을 다시 복사하고 상태라인을 확인한다.
- `MD -> ...`가 꺼져 있으면 Markdown 텍스트가 클립보드에 있는지 확인한다.
- `HWP -> ...`가 꺼져 있으면 HWP에서 선택 영역을 다시 복사한다. HWP가 호환되는 `DOCX Format` 클립보드 데이터를 제공해야 한다.
- Pandoc 오류가 나오면 `Settings`에서 `pandoc.exe` 경로를 지정한다.
- Word 또는 HWP 오류가 나오면 필요한 프로그램이 설치되어 있고 다른 확인 창에 막혀 있지 않은지 확인한다.

## 외부 도구 고지

`hfDocBridge`는 Markdown/DOCX 변환을 위해 사용자가 설치한 Pandoc 실행 파일을 호출한다. Pandoc은 무료로 사용할 수 있는 오픈소스 프로그램이지만, 별도 배포 설명이 없는 한 이 프로그램에 포함되어 있지 않다.

```text
https://github.com/jgm/pandoc
https://pandoc.org/installing.html
```

설정 파일은 `%APPDATA%/hfDocBridge/settings.json`에 저장된다.

## 문의

버그 제보나 개선 제안이 있으면 `jrcho2012@gmail.com`으로 연락한다.
