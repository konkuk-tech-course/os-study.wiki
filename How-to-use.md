
### 구성
```
os-study.wiki
├── (기수별 문서 저장 디렉토리)
│   ├── (주제별 내용 문서 관리 디렉토리) 
│   │   ├── (사진 파일1) 
│   │   ├── (사진 파일2)
│   │   └── (주제).md (기수별 홈페이지 문서)
│   │
│   └── First_Term_Home.md (기수별 홈페이지 문서)
├── Home.md (스터디 전체 홈페이지)
├── How to use.md (현재 파일)
└── _Sidebar.md
```


---
### 사전 작업
- 각 기수 문서 root 디렉토리 만들기
    - 디렉토리 이름 형식은 `(기수)기` 입니다. (ex. 1기 → `os-study.wiki/1기`)
- 각 기수 문서 root 디렉토리 내에 기수별 학습 카테고리를 정리한 홈페이지 만들기
    - 참고 : [1기 Home](https://github.com/konkuk-tech-course/os-study/wiki/First_Term_Home)
- 각 기수 문서 root 디렉토리 내에 각 주제별 문서 관련 파일들을 관리하는 디렉토리를 만들고 해당 디렉토리에 md 파일 및 사진 파일을 저장하세요.
  - 사진 파일은 문서 내에서 사용하는 것이 아닌 이후 수정을 위해 저장하는 용도입니다.
  - 예시 : `os-study.wiki/1기/운영체제에_대한_정의/운영체제에_대한_정의.md`, `os-study.wiki/1기/운영체제에_대한_정의/운OS_Components.png`

<br/>
<br/>

### 학습 내용 정리 문서 관리
> clone을 먼저 받아주세요
>
> _* 플랫폼에서 수정했다면 꼭 디렉토리에서 PULL 해주세요._<br/>
> _* IDE가 아닌 되도록 bash로 작업해주세요._

1. 각 기수에 해당하는 디렉토리 내에 `(기수별 문서 저장 디렉토리)/(주제).md` 파일을 만들어 해당 주제에 대해 학습한 내용을 정리한다.
    - 주제 이름의 공백은 `언더바(_)`로 구분하여 작성한다. (ex. 운영체제에 대한 정의 → `운영체제에_대한_정의.md`)

<br/>

2. `_Sidebar.md` 수정
- 각 기수 별 `<details></details>`에서 
`<ul></ul>` 내부에 a태그로 본인이 작성한 내용의 페이지 주소를 등록합니다.`<li><a></a></li>`
```markdown
<!-- 여기는 되도록 수정하지 마세요. -->
<h1>네트워크 스터디</h1>

- [Home](https://github.com/konkuk-tech-course/os-study/wiki)
- [How to use](https://github.com/konkuk-tech-course/os-study/wiki)

<h2>1기</h2>
<details>
  <summary>
    학습내용
  </summary>
  <ul>
    <li><a href="https://github.com/konkuk-tech-course/os-study/wiki/%EC%9A%B4%EC%98%81%EC%B2%B4%EC%A0%9C%EC%97%90_%EB%8C%80%ED%95%9C_%EC%A0%95%EC%9D%98">운영체제에 대한 정의</a></li>
    <li><a href="#">프로세스와 스레드의 차이</a></li>
    <li><a href="#">프로세스의 주소 공간</a></li>
  </ul>
</details>
```

<br/>

3. 본인 기수 홈페이지 페이지 수정
- 본인이 작성한 내용의 페이지 주소를
목차 내의 해당 주제의 링크로 등록합니다.

```markdown
# 참여자
- 정동규
- 엄수혁

# 학습 키워드
- 목차
    - [운영체제의 대한 정의](https://github.com/konkuk-tech-course/os-study/wiki/%EC%9A%B4%EC%98%81%EC%B2%B4%EC%A0%9C%EC%97%90_%EB%8C%80%ED%95%9C_%EC%A0%95%EC%9D%98)
    - [프로세스와 스레드의 차이]()
    - [프로세스의 주소 공간]()
    - [인터럽트]()
    - [시스템 콜]()
    - [커널]()
    - [PCB / Context Switching]()
    - [IPC]()
    - [CPU 스케쥴]()
    - [데드락]()
    - [동기화]()
    - [가상 메모리 & 메모리]()
    - [세마포어 & 뮤텍스]()
    - [페이징 & 세그먼테이션 & 페이지 교체 알고리즘]()
    - [파일시스템]()
```

<br/>
<br/>

### 비고
- 사진 삽입은 문서 PUSH 이후, Wiki 플랫폼 내에서 **드래그 앤 드롭**으로 삽입하는 것이 인식이 잘 됩니다.
  - 만약 파일을 저장하고 싶으면 디렉토리를 새로 파서 저장하세요.
