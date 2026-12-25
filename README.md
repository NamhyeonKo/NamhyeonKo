<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=auto&height=150&section=header&text=NamhyunKo's%20GitHub%20😎&fontColor=FFFFFF&fontSize=32&animation=fadeIn" />

### AI Agent Developer & Security Engineer
**LangGraph/LangChain · FastMCP · RAG/GraphRAG · Secure Backend · LLM & Security**

<a href="https://www.linkedin.com/in/namhyun-ko/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=LinkedIn&logoColor=white" />
</a>
<a href="https://go-top.tistory.com/">
  <img src="https://img.shields.io/badge/Blog-000000?style=for-the-badge&logo=Tistory&logoColor=white" />
</a>
<a href="https://rhskagus.notion.site/CTF-write-up-d1d31877ecca4962b241374e5aa6d838?pvs=4">
  <img src="https://img.shields.io/badge/Write--ups-000000?style=for-the-badge&logo=Notion&logoColor=white" />
</a>

</div>

---

## 🙋‍♂️ About Me

> **"구조화된 지식과 다단계 추론으로 신뢰성 있는 AI 시스템을 구축합니다."**

LangChain, LangGraph, RAG, 그리고 Graph RAG를 중심으로, 구조화된 지식과 다단계 추론이 어떻게 신뢰성, 검색 품질, 자동화를 향상시킬 수 있는지 탐구하고 있습니다.

현재는 **에이전트 개발자(Agent Developer)** 로 성장하며, LLM과 지식 그래프, 오케스트레이션 프레임워크, 근거 기반 추론을 결합해 복잡한 실제 문제를 해결하는 시스템을 설계하고 있습니다.

**💡 핵심 관심 분야**
- **Architecture**: Agentic AI 시스템, 멀티 에이전트 오케스트레이션
- **Frameworks**: LangChain, LangGraph, FastMCP
- **Knowledge**: RAG & Graph RAG, 지식 그래프 기반 추론
- **Operations**: 검색, 평가, 자동화 워크플로우
- **Security**: LLM DLP(Data Loss Prevention) Gateway, 스마트 컨트랙트 감사 자동화, 웹 보안 및 디셉션(Deception) 탐지, AI 인프라 노출 점검

---

## 🧭 Journey & Projects

- **[2026.07 ~ 현재] 오픈소스 활동**
  - **개인 프로젝트 - Tag Ontology**: 개념 태그와 문서 설명으로 색인을 만들고, 사람과 에이전트가 필요한 원문을 찾아 읽도록 돕는 도구 모음. [공식 사이트](https://tag-ontology.github.io) · [GitHub 조직](https://github.com/tag-ontology)
    - **Obsidian 플러그인**: 태그의 상위·하위·관련 관계를 관리하고 2D·3D 그래프와 트리에서 탐색. [저장소](https://github.com/tag-ontology/obsidian-tag-ontology) · [Obsidian Community Plugins](https://community.obsidian.md/plugins/tag-ontology)
    - **VS Code 확장**: 프로젝트의 `.tow/tag-dictionary.json`을 사이드바에서 편집하고 태그 계층과 문서 연결을 그래프로 탐색. [저장소](https://github.com/tag-ontology/vscode-tag-ontology) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=namhyeonko.tag-ontology)
    - **TypeScript 라이브러리·CLI**: 태그 사전 검증·조회·편집을 지원하며, CLI는 자동화를 위한 JSON 출력과 종료 코드를 제공. [저장소](https://github.com/tag-ontology/tag-ontology) · [npm](https://www.npmjs.com/package/tag-ontology)
    - **TOW (Tag Ontology for Wiki)**: Tag Ontology CLI로 태그를 조회하고 사전을 검증하는 Obsidian vault 관리용 에이전트 스킬 플러그인. Claude Code·Codex·Antigravity를 지원하며, 승인 절차와 본문 바이트 비교(`verify-body`)로 내용 보존을 검증. [저장소](https://github.com/tag-ontology/tag-ontology-wiki)
  - **외부 기여 - Nuclei Templates**: 보안 스캐너 Nuclei의 공식 템플릿 저장소에 AI 서버의 노출과 취약점을 찾는 점검 템플릿을 기여. [저장소](https://github.com/projectdiscovery/nuclei-templates)
    - 인증 없이 열린 Mastra 에이전트 서버 탐지 템플릿 ([PR #18625](https://github.com/projectdiscovery/nuclei-templates/pull/18625), 2026.12 병합)

- **[2026.03 ~ 2026.06] 세종대학교 캡스톤 디자인 - CLEAR (MCP DLP Gateway) · 캡스톤디자인 경진대회 최우수상**
  - **CLEAR (MCP DLP Gateway)** — [sejong-capstone-seirenes/clear](https://github.com/sejong-capstone-seirenes/clear)
    - LLM Agent MCP Tool Call 민감 데이터 유출 탐지·차단 DLP 파이프라인 
    - LangGraph StateGraph 기반 DLP 판단 파이프라인 설계 및 구현
    - LLM Judge 및 필터링 지시서 생성: Anthropic, Ollama, Gemini SDK 다중 프로바이더 지원 및 2단계 결정 트리 프롬프트 설계, JSON 기반 필터링 지시서 생성

- **[2025.07 ~ 2026.02] 차세대 보안리더 양성 프로그램 (BoB 14기) - 보안제품개발**
  - **Sapiens (Web3 Vibe Audit Agent)** — [TeamSapiens/sapien (Private)](https://github.com/TeamSapiens/sapien), [랜딩 페이지](https://sapiens.team/)
    - 차세대 AI Agentic 스마트 컨트랙트 취약점 분석 시스템 개발 (BoB 그랑프리 프로젝트)
    - LangGraph, RAG 기반 멀티 에이전트 시스템(MAS) 설계 및 지식 그래프(KG)를 활용한 환각 방지 아키텍처 구현
    - 코드, 문서, Web3 지식을 온톨로지화하여 에이전트 추론 정확도 향상 및 PoC 검증 자동화 파이프라인 구축
    - **Tooling**: [web_crawling](https://github.com/NamhyeonKo/web_crawling) (LLM/RAG 최적화 데이터 수집 파이프라인)
    - **Knowledge**: [web3_bugclass_ontology](https://github.com/NamhyeonKo/web3_bugclass_ontology) (Neo4j 기반 Web3 BugClass 지식 그래프)
  - **Cody (Python Code Refactoring Agent)** — [BOB-Team-Cody/Cody](https://github.com/BOB-Team-Cody/Cody)
    - AST 기반 파이썬 코드 정보 추출 및 Neo4j를 활용한 코드 시각화(그래프 뷰) 에이전트
  - **Nuclei Template Contribution (PR#12941)** - [ProjectDiscovery Nuclei](https://github.com/projectdiscovery/nuclei-templates/pull/12941)
    - Nuclei 템플릿 오픈소스 기여 - Mongoose NoSQL Injection (CVE-2025-23061) 탐지
    - Mongoose NoSQL Injection 환경 구축 - [mongoose-cve-lab](https://github.com/NamhyeonKo/mongoose-cve-lab)

- **[2025.03 ~ 2025.06] 보안 연구 및 논문 구현**
  - **Honeytokenized Expired Access Tokens** — [honeytoken-with-expired-token](https://github.com/NamhyeonKo/honeytoken-with-expired-token)
    - CISC-S'25 논문 구현 (`만료된 Access Token의 허니토큰화: 디셉션 기반 비인가 탐지 기법 연구`)

- **[2021.03 ~ 2023.02] 보안 입문 및 커뮤니티 개발**
  - **Alert (보안 특화 커뮤니티 플랫폼)** — [alwaysalert](https://github.com/alwaysalert), [정보보호학과를 위한 커뮤니티 개발 노션](https://infosecaler-dev.notion.site/bf5a8ee292d540ef8b7c7473dd86de08)
    - Django/DRF 기반 DB 설계 (ForeignKey 확장, ManyToMany, 계층형 댓글 구조) 및 boannews.com 크롤링 API 개발
    - Docker 컨테이너 배포 및 Nginx 설정, 클라우드 보안 그룹 네트워크 환경 구성
  - **Security Factorial 보안 동아리** 가입 (2021.03) 및 웹 스터디 신입 부원 교육 담당 (2022.03 ~ 2023.02)
  - **Web Hacking** 분야 공부 및 **CTF (Web Hacking)** 참여

---

## 📝 Publications & Awards

### 🎓 학술대회 논문 (6편)
1. **Don't Let Your Agent Read Everything: Erasing an Agent's Over-fetched Data**
   - 박준영, **고남현**, 김도영, 김준식, 윤주범, 박기웅 | ICONI 2026, 국제학술대회 (2026.12)
2. **데이터 유출 방지를 위한 가상 추상화 도구(VAT) 기반 LLM 에이전트 하이브리드 보안 아키텍처**
   - 김도영, 박준영, 김준식, **고남현**, 윤주범 | 한국정보처리학회 ASK 2026 (2026.05)
3. **에이전틱 AI 환경에서의 데이터 과다 수집 위협 분석**
   - 김준식, **고남현**, 김도영, 박준영, 윤주범 | 한국정보보호학회 CISC-S'26 (2026.05)
4. **LLM의 민감 정보 유출 방지 기술의 동향과 한계**
   - 박준영, **고남현**, 김준식, 김도영, 윤주범 | 한국정보과학회 2026 KSII Spring Conference (2026.05)
5. **SAPIENS — Ontology, Graph RAG, Agentic AI를 통합한 지능형 Web3 보안 감사 시스템 설계**
   - 김진겸, **고남현**, 이학성, 최민석, 이정현, 문병석 | 한국정보보호학회 CISC-W'25 (2025.11)
6. **만료된 Access Token의 허니토큰화 — 디셉션 기반 비인가 탐지 기법 연구**
   - **고남현 (제1저자)**, 김종현 | 한국정보보호학회 CISC-S'25 (2025.06)

### 🏅 수상 및 자격증
- **정보보호학과 캡스톤디자인 경진대회 최우수상** | 세종대학교 (2026.06)
- **한국정보보호학회장상 (우수논문상)** | 한국정보보호학회 CISC-S'26 (2026.05)
- **차세대 보안리더 양성 프로그램 (BoB) 14기 수료 및 그랑프리** | 과학기술정보통신부 / KITRI (2026.02)
- **제12회 전국 ICT 융합 공모전 장려상** | 한국ICT융합협회 (2025.11)
- **정보처리기사** | 한국산업인력공단 (2026.12)
- **데이터분석 준전문가 (ADsP)** | 한국데이터산업진흥원 (2026.08)
- **AWS Certified AI Practitioner** | Amazon Web Services (2026.07)
- **SQL 개발자 (SQLD)** | 한국데이터산업진흥원 (2024.12)

### 🌐 대외활동
- **RSAC 2026 Conference 참관** | San Francisco, 4일 전 일정 (2026.03)

---

## 📚 Study (CS / Algorithm)
- [PS_practice](https://github.com/NamhyeonKo/PS_practice) — 코딩테스트 및 알고리즘 문제풀이 기록
- [sejong_university](https://github.com/NamhyeonKo/sejong_university) — CS 전공 과제 및 전공 지식 학습 내용 정리

---

## 🎸 Etc.
<div align= "center">
    <a href="https://github.com/devxb/gitanimals">
        <img src="https://render.gitanimals.org/farms/NamhyeonKo"/>
    </a>
</div>
