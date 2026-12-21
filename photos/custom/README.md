# 사진 교체 보관함 (`photos/custom/`)

법무부동산 홈페이지(https://land89495-a11y.github.io/)의 특정 매물 사진만 바꿀 때 이 폴더에 사진 파일을 넣고,
홈페이지 폴더의 `custom-photos.json`에 연결해 주면 됩니다. 기존 스프라이트(`photos/sheet-*.webp`, `photos/ext-*.webp`)는 건드리지 않습니다.

## 1. 사장님이 직접 하는 방법 (폰/PC 브라우저)
1. 홈페이지 주소 끝에 `?edit=1`을 붙여 엽니다. 예: `https://land89495-a11y.github.io/?edit=1`
   (또는 페이지 맨 아래 **사업자 정보 영역을 2.4초 안에 5번 탭** → 상단에 「사진 수정 모드」 표시줄이 나타납니다. 일반 방문자에게는 보이지 않습니다.)
2. 사진을 바꿀 매물 카드를 눌러 상세 창을 엽니다.
3. 바꿀 사진 위의 **「사진 교체」** 버튼을 누르고 원하는 사진을 고릅니다.
   → 가운데 기준 **16:9 가로 규격(800×450)**으로 자동 크롭되어 미리 보입니다.
4. **① 이 기기에 바로 적용** = 그 기기 화면에서 바로 확인(이 기기의 브라우저 저장소 `cp:<목록번호>:<슬롯>`에 저장).
   **② 16:9 파일 저장** = `001-rep.webp` 같은 이름의 규격 파일로 내려받기.
5. 내려받은 파일을 피클(Pickle)에게 보내며
   **“법무부동산 홈페이지 목록 001 대표사진 바꿔줘”** 라고 말하면 모든 방문자에게 영구 반영됩니다.

## 2. 파일 규격
- 비율 **16:9**, 권장 크기 **800×450**(최소 480×270), 형식 WebP(또는 JPG).
- 파일 이름: `<목록번호>-<슬롯>.webp`
  - `001-rep.webp` : 대표사진(= 실사진 1번, 목록 카드와 상세 상단)
  - `001-g2.webp` ~ `001-g20.webp` : 실사진 2번째~
  - `001-front.webp` : 전면 로드뷰, `001-side.webp` : 측면 로드뷰, `001-sat.webp` : 위성사진
- 목록번호는 카드의 `목록 001` 표기(001~367)입니다.

## 3. `custom-photos.json` 형식 (홈페이지 폴더 루트)
```json
{
  "001": {
    "rep": "photos/custom/001-rep.webp",
    "g2": "photos/custom/001-g2.webp",
    "front": "photos/custom/001-front.webp",
    "side": "photos/custom/001-side.webp",
    "sat": "photos/custom/001-sat.webp"
  }
}
```
- `gallery` 배열로 실사진 전체를 한 번에 바꿀 수도 있습니다: `"gallery": ["photos/custom/001-rep.webp", "photos/custom/001-g2.webp"]`
- 값은 상대 경로(`photos/custom/...`) 또는 `https://...` 주소 모두 가능합니다. 파일만 바꾸면 `index.html`을 다시 내보내지 않아도
  홈페이지가 열릴 때 `custom-photos.json`을 읽어 반영합니다(미니앱 화면은 오프라인이라 `index.html`에 내장된 `CUSTOM_PHOTOS` 값을 씁니다).
- 피클이 대행할 때: `python3 work/apply_custom_photo.py --no 001 --slot rep --file <사진경로>` → 16:9 크롭·저장 + json/id 내장 갱신을 한 번에 합니다.
