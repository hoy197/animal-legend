# 동물 전설 – GitHub Pages 앱 버전 올리기 (무료)

## 1. GitHub Pages에 올리기 (처음 한 번)
1. https://github.com 에서 회원가입하고 로그인해요.
2. 오른쪽 위 **+ → New repository**
   - Repository name: `animal-legend` (영어 아무 이름)
   - **Public** 선택 → **Create repository**
3. 저장소 화면에서 **uploading an existing file** (또는 Add file → Upload files)
4. 압축을 푼 **파일을 전부** 끌어다 놓고 → 아래 **Commit changes**
   - `.nojekyll`은 숨김 파일이라 안 보여도 괜찮아요.
5. 저장소 **Settings → Pages**
   - Source: **Deploy from a branch** / Branch: **main**, **/(root)** → **Save**
6. 1~2분 뒤 위쪽에 주소가 떠요. 예: `https://내아이디.github.io/animal-legend/`

## 2. 폰에 설치하기
- 안드로이드(크롬): 주소 열기 → 메뉴(⋮) → **앱 설치** / **홈 화면에 추가**
- 아이폰(사파리): 주소 열기 → 공유(□↑) → **홈 화면에 추가**
한 번 열어 두면 인터넷 없이도 실행돼요 (친선전 빼고).

## 3. 업데이트할 때
1. 새 `index.html`과 `sw.js`를 Add file → Upload files로 같은 이름으로 다시 올려요.
   (`sw.js` 맨 위 `animal-legend-v3`의 숫자를 하나씩 올려 주세요. 제가 만들어 드리면 이미 올라가 있어요.)
2. 1~2분 뒤 앱을 한두 번 껐다 켜면 새 버전이 돼요.

## 4. 기존 기록 옮기기
1. claude.ai 버전: ⚙️ 설정 → 저장 코드 만들기 → 복사
2. 앱 버전: ⚙️ 설정 → 저장 코드 붙여넣기 → 불러오기

## 친선전
- 방 만들기 → 4자리 코드를 친구에게 → 친구도 같은 주소에서 코드 입력 → 입장. 인터넷이 필요해요.
- 두 폰을 직접 잇는 방식이라 일부 회사·학교 와이파이나 통신사 망에서는 안 될 수 있어요. 와이파이↔데이터를 바꿔 보세요.
- claude.ai 버전과 앱 버전끼리는 만날 수 없어요.

## 알아 둘 점
- 기록은 그 기기에만 저장돼요. 폰을 바꾸기 전에 저장 코드를 만들어 두세요.
