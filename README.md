<div align="center">

<img src="./image/hubicon.png" alt="BSH HUB" width="76">

# BSH HUB

**BYEON SUNG HYUN · PERSONAL PROJECT ARCHIVE**

일상에 필요한 웹사이트와 도구를 한곳에 모은 개인 프로젝트 허브입니다.

[![MAIN PAGE](https://img.shields.io/badge/MAIN_PAGE-OPEN-b9f17b?style=for-the-badge&logo=github&logoColor=090d18&labelColor=111725)](https://byeonsunghyun.github.io/bsh_hub/bshhub.html)

![HTML5](https://img.shields.io/badge/HTML5-111725?style=flat-square&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-111725?style=flat-square&logo=css&logoColor=663399)
![JavaScript](https://img.shields.io/badge/JavaScript-111725?style=flat-square&logo=javascript&logoColor=F7DF1E)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-111725?style=flat-square&logo=github&logoColor=white)

[프로젝트](#projects) · [주요 기능](#features) · [파일 구성](#structure)

</div>

---

<a id="projects"></a>

## 01. Projects

현재 메인 허브에 등록된 5개의 프로젝트입니다.

### Lifestyle

| 프로젝트 | 소개 | 바로가기 |
| :--- | :--- | :---: |
| 🌏 **BSH TRAVEL** | 여행 기록 및 방문한 장소를 정리하는 개인 여행 아카이브 | [OPEN ↗](https://byeonsh.synology.me:8282/) |
| 🍳 **뭉치의 식탁** | 일상에서 활용할 수 있는 레시피 모음 | [OPEN ↗](https://byeonsh.synology.me:9560/) |

### Tools & Archive

| 프로젝트 | 소개 | 바로가기 |
| :--- | :--- | :---: |
| 🖥️ **BSH ARCHIVE** | 컴퓨터 유지보수, 오류 해결 방법 및 기술 자료 아카이브 | [OPEN ↗](https://byeonsh.synology.me:9801/) |
| 🧮 **스마트 수수료 계산** | 수수료를 간편하게 계산하는 웹 도구 | [OPEN ↗](https://byeonsunghyun.github.io/bsh_hub/fee_calculater) |
| 🖼️ **이미지 라이트** | 이미지 압축 및 파일 관리 웹 유틸리티 | [OPEN ↗](https://byeonsunghyun.github.io/bsh_hub/image_compression) |

### Trip Note

여행별 일정, 항공권, 숙소, 여행지, 맛집 및 준비물을 확인할 수 있는 여행 일정 페이지입니다. BSH TRAVEL 여행 기록 사이트와 별도로 구성되어 있습니다.

[여행 일정 열기 ↗](https://byeonsunghyun.github.io/bsh_hub/travel/main.html)

---

<a id="features"></a>

## 02. Features

| 기능 | 설명 |
| :--- | :--- |
| 🌓 Light / Dark Mode | 시스템 테마 감지 및 사용자 선택 테마 저장 |
| ⭐ Favorites | 프로젝트별 즐겨찾기 등록 및 모아보기 |
| 🔍 Search & Filter | 실시간 검색 및 카테고리별 필터링 |
| 📱 Responsive Layout | PC 카드형 레이아웃 및 모바일 압축형 목록 |
| ✨ UI Motion | 화면 등장 효과와 카드 인터랙션, 모션 감소 설정 대응 |
| 💾 Local Storage | 테마 및 즐겨찾기 설정을 브라우저에 저장 |

**Keyboard shortcuts**

| 키 | 동작 |
| :---: | :--- |
| <kbd>/</kbd> | 검색창으로 이동 |
| <kbd>Esc</kbd> | 검색창에 포커스가 있을 때 검색어 초기화 |

---

<a id="structure"></a>

## 03. Repository Structure

주요 파일과 폴더 구성입니다.

```text
bsh_hub/
├── bshhub.html                 # 프로젝트 허브 메인
├── fee_calculater.html          # 수수료 계산기
├── image_compression.html       # 이미지 유틸리티
├── image_heic.html
├── image_jpeg.html
├── image_png.html
│
├── travel/
│   ├── main.html               # 여행 선택
│   ├── qingdao.html            # 칭다오 여행
│   ├── hongkong.html           # 홍콩 여행
│   └── japan.html              # 일본 여행
│
├── css/
│   ├── travel-main.css
│   └── travel-detail.css
│
├── image/                      # 이미지 및 아이콘
└── README.md
```

> 외부 프로젝트(BSH TRAVEL, 뭉치의 식탁, BSH ARCHIVE)는 메인 허브에서 별도의 사이트로 연결됩니다.

## 04. Built With

- **HTML5** — 페이지 구조 및 프로젝트 구성
- **CSS3** — 반응형 레이아웃, 라이트·다크 테마, 애니메이션
- **Vanilla JavaScript** — 검색, 필터, 즐겨찾기 및 테마 전환
- **Google Fonts** — DM Sans, Manrope, Noto Sans KR

메인 허브는 별도의 빌드 과정 없이 브라우저에서 `bshhub.html`을 열어 사용할 수 있습니다.

---

<div align="center">

<sub>Designed &amp; Built by Byeon Sung Hyun</sub>

<sub>© Byeon Sung Hyun. All rights reserved.</sub>

</div>
