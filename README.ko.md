# hfDocBridge

`hfDocBridge`는 Word, HWP, Markdown 사이에서 문서 선택 영역을 클립보드 기준으로 변환하는 Windows 프로그램이다.

Clipboard-based document bridge for Word, HWP, and Markdown.

수식 전용 도구가 아니다. 텍스트, 제목, 목록, 표, 수식, 그림이 포함된 선택 영역을 가능한 한 유지해서 옮기는 것을 목표로 한다. 다만 Markdown은 기본적으로 텍스트 형식이므로 그림은 별도 파일 참조가 필요하고, 현재 버전은 그림 파일 묶음 관리를 지원하지 않는다.

## 실행과 배포

전달받은 `hfDocBridge.exe`를 필요한 곳에 복사해서 실행한다. 예를 들어 바탕화면, 작업 폴더, 개인 도구 폴더처럼 사용자가 접근하기 쉬운 위치에 두면 된다.

프로그램은 클립보드를 사용하는 도구이므로, Word나 HWP 옆에 띄워 두고 쓰는 방식이 가장 자연스럽다.

## 사용 조건

전체 기능을 사용하려면 다음 프로그램이 필요하다.

- Microsoft Word: Word 선택 영역을 DOCX로 저장하거나, Word가 붙여넣기 좋은 클립보드 포맷을 만들 때 사용한다.
- 한글 HWP: HWP 선택 영역을 복사하고, HWP가 제공하는 `DOCX Format` 클립보드 데이터를 사용할 때 필요하다.
- Pandoc: Markdown과 DOCX 사이를 변환할 때 사용한다.

Pandoc은 공식 설치 페이지에서 받을 수 있다.

```text
https://pandoc.org/installing.html
```

Windows에서는 Pandoc installer를 설치하는 방식이 가장 간단하다. 공식 설치 안내에 따르면 Windows installer는 Pandoc을 설치하고 `pandoc` 실행 파일 위치를 `PATH`에 추가한다.

설치 후 프로그램이 Pandoc을 자동으로 찾지 못하면 `Settings`에서 `pandoc.exe` 경로를 직접 지정한다.

Pandoc 경로와 단축키는 메인 창 아래의 `...` 버튼을 눌러 `Settings`에서 설정한다.

## 외부 도구와 라이선스 고지

이 프로그램은 Markdown과 DOCX 사이의 변환을 위해 외부 프로그램인 Pandoc을 실행한다. Pandoc은 이 프로그램에 내장되어 있지 않으며, 사용자가 별도로 설치한 `pandoc.exe`를 호출한다.

Pandoc은 Pandoc 프로젝트의 라이선스를 따른다. Pandoc의 저작권과 라이선스 정보는 공식 Pandoc 저장소와 배포 문서를 확인한다.

```text
https://github.com/jgm/pandoc
https://pandoc.org/installing.html
```

설정은 사용자 계정의 다음 파일에 저장된다.

```text
%APPDATA%/hfDocBridge/settings.json
```

## 핵심 개념

이 프로그램은 파일을 직접 주고받는 도구가 아니라, 현재 클립보드 내용을 다른 형식으로 바꿔 다시 클립보드에 올리는 도구다.

클립보드는 마지막 복사 작업의 결과만 가진다. 이전 복사 내용은 사라진다. 다만 마지막 복사 내용 하나가 여러 포맷으로 동시에 들어갈 수 있다.

예를 들어 Word에서 복사하면 같은 내용이 `Text`, `RTF`, `HTML`, Office 내부 포맷 등으로 함께 들어갈 수 있다. 그 뒤 메모장에서 텍스트를 복사하면 이전 Word 포맷은 사라지고 새 `Text`만 남는다.

## 상태라인

메인 창 아래 상태라인은 현재 클립보드에서 프로그램이 인식한 주요 포맷을 보여준다.

```text
Clipboard: Text
Clipboard: RTF + Text
Clipboard: HWP-ready
Clipboard: HWP-ready + Text
Clipboard: no supported data
```

`HWP-ready`는 일반적인 Word 붙여넣기용 DOCX라는 뜻이 아니다. HWP에 붙여넣거나 이 프로그램이 HWP 계열 변환에 사용할 수 있는 `DOCX Format` 클립보드 데이터가 있다는 뜻이다.

상태라인에 마우스를 올리면 어떤 변환 그룹이 활성화되는지도 볼 수 있다.

```text
Clipboard: Text | enabled: MD, Word
Clipboard: HWP-ready | DOCX Format data for HWP paste/conversion | enabled: HWP
```

표시되는 포맷은 클립보드 전체 포맷 목록이 아니라, 이 프로그램이 변환 판단에 쓰는 핵심 포맷 요약이다.

## 버튼 활성화 조건

버튼은 현재 클립보드에 변환 가능한 데이터가 있을 때만 활성화된다.

| 버튼 | 필요한 클립보드 데이터 |
| --- | --- |
| `MD ? Word` | 비어 있지 않은 `Text` |
| `MD ? HWP` | 비어 있지 않은 `Text` |
| `Word ? MD` | 비어 있지 않은 `Text` 또는 `RTF` |
| `Word ? HWP` | 비어 있지 않은 `Text` 또는 `RTF` |
| `HWP ? MD` | `DOCX Format` |
| `HWP ? Word` | `DOCX Format` |

클립보드 상태는 Windows 클립보드 변경 메시지와 500ms 타이머로 계속 다시 확인한다. 프로그램이 떠 있는 동안 다른 앱에서 복사하면 버튼 상태와 상태라인이 자동으로 바뀐다.

## 변환 범위와 한계

Word/HWP 사이를 오가는 경로는 중간에 DOCX와 원본 프로그램의 클립보드 포맷을 사용하므로 텍스트, 표, 그림, 수식이 비교적 잘 유지될 수 있다.

Markdown으로 나가는 경로는 최종 결과가 plain text다. 따라서 텍스트, 제목, 목록, 표, 수식은 Markdown 문법으로 표현될 수 있지만 그림은 Markdown 본문 안에 직접 들어가지 않는다. Pandoc은 그림을 `media/...` 같은 파일 참조로 만들 수 있지만, 현재 프로그램은 클립보드 plain text만 올리며 그림 파일 묶음 관리는 하지 않는다.

Markdown에서 Word/HWP로 들어가는 경로는 Markdown 텍스트를 Pandoc으로 DOCX로 만든 뒤 넘긴다. Markdown 안의 표와 수식은 잘 변환될 수 있고, 이미지는 Markdown이 접근 가능한 이미지 파일을 참조할 때만 의미가 있다.

Hyfeast에서 직접 작성하는 Markdown 수식 표준은 인라인 `$...$`, 표시 수식 `$$...$$`이다. Markdown에서 Word/HWP로 보내는 입력에 한해서 `hfDocBridge`는 `\(...\)`와 `\[...\]`도 호환 표기로 받아들이고, Pandoc 실행 전에 Hyfeast Markdown 표기인 `$...$`와 `$$...$$`로 정규화한다.

## 기본 사용 흐름

### Markdown을 Word로 보내기

1. Markdown 텍스트를 복사한다.
2. 상태라인이 `Clipboard: Text`로 바뀌는지 확인한다.
3. `MD ? Word`를 누른다.
4. Word에 붙여넣는다.

성공 후 클립보드에는 Word가 만든 여러 Word 계열 포맷이 들어간다. 상태라인은 보통 `Clipboard: RTF + Text`처럼 바뀐다.

Markdown 내용이 너무 크면 클립보드 변환 대신 DOCX 파일 저장으로 자동 전환된다.

현재 자동 전환 기준은 다음과 같다.

- Markdown 텍스트 12,000자 초과
- 표시 수식 블록 30개 초과

### Markdown을 HWP로 보내기

1. Markdown 텍스트를 복사한다.
2. `MD ? HWP`를 누른다.
3. HWP에 붙여넣는다.

성공 후 클립보드에는 HWP에 붙여넣기 위한 `DOCX Format` 데이터가 들어간다. 상태라인은 보통 `Clipboard: HWP-ready` 또는 `Clipboard: HWP-ready + Text`처럼 보일 수 있다.

### Word를 Markdown으로 바꾸기

1. Word에서 원하는 영역을 선택하고 `Ctrl+C`를 누른다.
2. 상태라인이 `Clipboard: RTF + Text`처럼 바뀌는지 확인한다.
3. `Word ? MD`를 누른다.
4. Markdown 텍스트가 클립보드에 들어간다.

성공 후 클립보드는 Markdown plain text로 교체된다. 상태라인은 `Clipboard: Text`가 된다.

### Word를 HWP로 보내기

1. Word에서 원하는 영역을 선택하고 `Ctrl+C`를 누른다.
2. `Word ? HWP`를 누른다.
3. HWP에 붙여넣는다.

성공 후 클립보드에는 HWP에 붙여넣기 위한 `DOCX Format` 데이터가 들어간다. 상태라인은 `Clipboard: HWP-ready`가 된다.

### HWP를 Markdown으로 바꾸기

1. HWP에서 원하는 영역을 선택하고 `Ctrl+C`를 누른다.
2. 상태라인에 `HWP-ready`가 포함되는지 확인한다.
3. `HWP ? MD`를 누른다.
4. Markdown 텍스트가 클립보드에 들어간다.

성공 후 기존 `DOCX Format`은 사라지고 Markdown plain text만 남는다. 따라서 바로 이어서 `HWP ? Word`를 누르는 것은 보통 불가능하다. 다시 HWP에서 복사해야 한다.

### HWP를 Word로 보내기

1. HWP에서 원하는 영역을 선택하고 `Ctrl+C`를 누른다.
2. 상태라인에 `HWP-ready`가 포함되는지 확인한다.
3. `HWP ? Word`를 누른다.
4. Word에 붙여넣는다.

성공 후 클립보드에는 Word가 만든 여러 Word 계열 포맷이 들어간다.

## 단축키

기본 단축키는 다음과 같다.

| 기능 | 기본 단축키 |
| --- | --- |
| `MD ? Word` | `Ctrl+Alt+M` |
| `MD ? HWP` | `Ctrl+Alt+H` |
| `Word ? MD` | `Ctrl+Alt+W` |
| `Word ? HWP` | `Ctrl+Alt+Shift+H` |
| `HWP ? MD` | `Ctrl+Alt+D` |
| `HWP ? Word` | `Ctrl+Alt+Shift+W` |

단축키는 `Settings`에서 변경할 수 있다. 단축키로 실행할 때는 현재 활성 창의 선택 영역을 먼저 복사한 뒤 변환한다.

## 자주 헷갈리는 점

- `HWP-ready`는 HWP에 붙여넣기 위한 데이터라는 뜻이다. Word에 바로 붙여넣기 좋은 포맷이라는 뜻이 아니다.
- `HWP ? MD` 후에는 `DOCX Format`이 남아 있지 않다. 결과 Markdown `Text`가 마지막 클립보드 내용이다.
- `MD ? Word` 후에는 원래 Markdown 텍스트가 그대로 남는 것이 아니라 Word가 만든 클립보드 포맷으로 바뀐다.
- `Text`가 있으면 `MD ? ...`와 `Word ? ...`가 모두 켜질 수 있다. 일반 텍스트도 Word에 붙여넣을 수 있기 때문이다.
- 클립보드 포맷은 누적되지 않는다. 마지막 복사 또는 마지막 변환 결과가 클립보드 전체를 새로 구성한다.

## 문제가 있을 때

- 버튼이 비활성화되어 있으면 먼저 상태라인을 확인한다.
- `HWP ? ...` 버튼이 꺼져 있으면 HWP에서 다시 선택 영역을 복사한다.
- `MD ? ...` 버튼이 꺼져 있으면 Markdown 텍스트가 클립보드에 있는지 확인한다.
- Pandoc 관련 오류가 나오면 `Settings`에서 `pandoc.exe` 경로를 다시 지정한다.
- Word 또는 HWP가 설치되어 있지 않으면 해당 방향의 변환은 실패할 수 있다.
- HWP 버전이나 에디션에 따라 `DOCX Format` 클립보드 데이터가 제공되지 않거나 다르게 제공될 수 있다. 이 경우 HWP 관련 변환이 비활성화되거나 실패할 수 있다.
