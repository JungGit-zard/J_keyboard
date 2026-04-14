# J_keyboard

개인용 AutoHotkey v2 단축키 설정.

## 구성

- `DonwanHotkeyV2.ahk` — 단축키 로더 (shortcuts.ini를 읽어 등록)
- `shortcuts.ini` — 실제 단축키 정의 (여기만 편집)

## 설치

1. **AutoHotkey v2** 설치: https://www.autohotkey.com/
2. 이 레포 클론 또는 다운로드
   ```bash
   git clone https://github.com/JungGit-zard/J_keyboard.git
   ```
3. `DonwanHotkeyV2.ahk` 더블클릭으로 실행 테스트

## 시작 프로그램 등록 (Windows)

1. `Win + R` → `shell:startup` → Enter
2. 해당 폴더에 `.ahk` 바로가기 생성:
   - Target: `C:\Program Files\AutoHotkey\v2\AutoHotkey64.exe` (설치 경로에 맞게)
   - Arguments: `"<클론한 경로>\DonwanHotkeyV2.ahk"`

## 단축키 수정

`shortcuts.ini` 를 편집한 뒤 트레이의 초록 **H** 아이콘 우클릭 → **Reload Script**.

## 형식

```ini
<트리거>  ->  <보낼 키>
```

예시:
- `^a -> +!c` → Ctrl+A → Shift+Alt+C
- `CapsLock & i -> {Blind}{Up}` → CapsLock+i → 위 방향키
- `XButton1 -> +!c` → 마우스 뒤로가기 → Shift+Alt+C
- `CapsLock & t ->` → 키 가로채고 무시

자세한 문법은 `shortcuts.ini` 상단 주석 참고.
