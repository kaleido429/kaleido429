<div align="center">

![KALEIDO — Game Development, AI and Security](assets/header.svg)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=17&amp;pause=1800&amp;color=55D6BE&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=What+I+can.+What+I+want.+What+I+must.;Building+where+the+three+meet." alt="What I can. What I want. What I must. Building where the three meet." />

</div>

## `01` / About Me

게임을 만들고, 그 안에서 나온 데이터로 문제를 푸는 개발자입니다.  
직접 만든 게임에서 플레이 영상을 모아 에임봇을 탐지하는 모델을 만들었고, 지금은 게임 보안과 이상행위 탐지 분야에 도전하고 있습니다.

할 수 있는 것, 하고 싶은 것, 해야 하는 것이 겹치는 곳에서 일하려고 합니다. 그래서 게임, AI, 블록체인, 미디어 아트까지 필요한 기술은 그때그때 배워서 끝까지 만들어 왔습니다.

```yaml
$ cat focus.yaml
now:
  - Game Security & Anti-Cheat
  - Abnormal Behavior Detection
also:
  - Data Pipelines (Python, SQL)
  - Local LLM & Interactive NPCs
  - Game & Interactive Media Development
```

## `02` / Selected Projects

### Fairplay Fairy — 영상 기반 에임봇 탐지
`Graduation Project` · `Game Security` · `Machine Learning`

FPS 플레이 영상만으로 에임봇 사용 여부를 판정하는 시스템. 화면의 움직임(Optical Flow)에서 조준 패턴을 뽑아 XGBoost로 분류하고 SHAP으로 판정 근거를 해석합니다.

- Unity WebGL FPS 게임을 개발·배포하고, 플레이 영상을 자동 녹화해 정상·치트 데이터 수집
- 영상 단위 분할과 홀드아웃으로 성능을 다시 측정해 보고서 수치의 한계를 확인
- 모델링과 SHAP 해석은 팀원과 함께 진행

[Repository](https://github.com/kaleido429/Fairplay-Fairy)

### fairplay-ops — GPU 추출과 SQL 분석 파이프라인
`Follow-up` · `Python` · `SQL` · `CUDA`

Fairplay Fairy의 영상 처리와 판정 과정을 다시 만든 후속 작업. 영상 폴더에서 판정 결과까지 한 명령으로 실행됩니다.

- Optical Flow를 GPU(OpenCV CUDA)로 전환해 5.9배 단축, CPU와 결과가 달라지는 것을 확인하고 재학습
- 추출값을 SQLite에 저장하고 특징 계산·판정·오탐 분석을 SQL로 구현 (윈도우 함수, CTE)
- 임계값이 데이터 분할에 따라 크게 흔들리는 문제를 발견하고 안정화
- 영상 346개 중첩 교차검증: 재현율 0.88, 오탐률 1.0% (현재 데이터 기준)

[Repository](https://github.com/kaleido429/fairplay-ops)

### BREW: 마지막 열차의 진실
`Team Project` · `AI NPC` · `In Development`

로컬 LLM으로 움직이는 NPC와 대화하며 사건을 풀어 가는 추리 어드벤처 게임.

- Unity 기반 게임 개발, llama.cpp 서버 연동으로 네트워크 없이 동작하는 NPC 대화
- NPC 대화 및 상호작용 시스템 개발

### On-Chain Card Game
`ICP Hackathon` · `3rd Place`

- Motoko Canister 기반 게임 데이터 및 로직 구현
- React 프론트엔드 연동
- 온체인 카드 저장 및 유저 간 카드 교환

### Data-Driven Media Art
`Collaboration` · `Unity` · `REST API`

미술대학 전시 작품의 개발 지원. 게임이 아닌 작품에 게임 엔진을 쓴 사례입니다.

- 금융, 날씨, 위치 정보 API를 Unity에 연결해 실시간 데이터가 화면에 반영되도록 구현

## `03` / Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-202A33?style=flat-square&logo=python&logoColor=55D6BE) ![C%23](https://img.shields.io/badge/C%23-202A33?style=flat-square&logo=dotnet&logoColor=55D6BE) ![C](https://img.shields.io/badge/C-202A33?style=flat-square&logo=c&logoColor=55D6BE) ![C++](https://img.shields.io/badge/C%2B%2B-202A33?style=flat-square&logo=cplusplus&logoColor=55D6BE) ![SQL](https://img.shields.io/badge/SQL-202A33?style=flat-square&logo=sqlite&logoColor=55D6BE) ![Motoko](https://img.shields.io/badge/Motoko-202A33?style=flat-square)

**AI & Data**

![XGBoost](https://img.shields.io/badge/XGBoost-202A33?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-202A33?style=flat-square&logo=scikitlearn&logoColor=55D6BE) ![pandas](https://img.shields.io/badge/pandas-202A33?style=flat-square&logo=pandas&logoColor=55D6BE) ![OpenCV](https://img.shields.io/badge/OpenCV-202A33?style=flat-square&logo=opencv&logoColor=55D6BE) ![llama.cpp](https://img.shields.io/badge/llama.cpp-202A33?style=flat-square)

**Game & Interactive**

![Unity](https://img.shields.io/badge/Unity-202A33?style=flat-square&logo=unity&logoColor=white) ![WebGL](https://img.shields.io/badge/WebGL-202A33?style=flat-square&logo=webgl&logoColor=55D6BE) ![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-202A33?style=flat-square&logo=unrealengine&logoColor=white)

**Backend & Tools**

![SQLite](https://img.shields.io/badge/SQLite-202A33?style=flat-square&logo=sqlite&logoColor=55D6BE) ![Firebase](https://img.shields.io/badge/Firebase-202A33?style=flat-square&logo=firebase&logoColor=55D6BE) ![REST API](https://img.shields.io/badge/REST%20API-202A33?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-202A33?style=flat-square&logo=nvidia&logoColor=55D6BE) ![Linux](https://img.shields.io/badge/Linux-202A33?style=flat-square&logo=linux&logoColor=55D6BE) ![Git](https://img.shields.io/badge/Git-202A33?style=flat-square&logo=git&logoColor=55D6BE)

## `04` / Contribution Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kaleido429/kaleido429/output/github-contribution-grid-snake-dark.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/kaleido429/kaleido429/output/github-contribution-grid-snake.svg" />
</picture>

[View contribution activity](https://github.com/kaleido429)

## `05` / Connect

[GitHub](https://github.com/kaleido429)
<!-- Add verified public portfolio and project links here. -->

---

<div align="center">

`$ exit` · Can · Want · Must_

</div>
