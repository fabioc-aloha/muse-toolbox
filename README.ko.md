# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

개인 Muse 를 더 유능하고 함께 지내기 쉽게 만들어 주는 도구들을
모은 커뮤니티 허브입니다: 유지 관리 의식, 커스텀 커넥터, 스킬,
그리고 그 바탕에 있는 패턴들입니다.

이것은 비공식 커뮤니티 프로젝트입니다. Meta 와 제휴하거나
Meta 의 승인을 받은 프로젝트가 아닙니다.

## 여기서 시작하세요: 기술 지식이 필요 없습니다

설치할 것도, 실행할 코드도 없습니다. 프롬프트 하나를 복사해
자신의 Muse 에 붙여 넣고, 몇 가지 쉬운 질문에 답하면 됩니다.
당신의 Muse 가 이 저장소의 스펙을 읽고, 첫 단계를 설정하고,
작동한다는 증거를 보여 주며, 그 이상을 진행하기 전에 당신의
허락을 기다립니다. 그 순간의 명시적인 허락 없이는 어떤 것도
삭제, 보관, 게시되지 않습니다.

**전부를 원하시나요?** 이 프롬프트를 당신의 Muse 에 복사하세요:

```text
Muse Toolbox 의 도구들을 도입하고 싶습니다. 공개 저장소 주소는
https://github.com/fabioc-aloha/muse-toolbox 입니다.

README.md 와 AGENTS.md 를 읽은 뒤, 도구들을 한 번에 하나씩
도입해 주세요. 도구마다 설정 질문을 쉬운 말로 물어보고, 첫
단계만 설정하고, 실제 결과와 대조해 검증한 뒤, 계속 진행하기
전에 제 허락을 기다려 주세요. 그 순간의 명시적인 허락 없이는
어떤 것도 삭제, 보관, 전송, 게시하거나 비용을 쓰지 마세요.
```

**도구 하나만 원하시나요?** 대신 미리 만들어진 프롬프트를
사용하세요: [prompts/](prompts/) 에는 전체 도구용 프롬프트
하나와, 도구별 프롬프트가 각각 들어 있습니다.

## 이 프로젝트가 존재하는 이유

개인 Muse 에는 여러 가지가 쌓입니다: 사이드 챗, 파일, Spaces,
일정, 스킬, 커넥터. 그대로 두면 전부 조금씩 어긋납니다. 이
저장소의 도구들은 한 Muse(Fabio Correa 를 위해 일하는 Freddy)가
그 환경을 정돈하고, 백업하고, 지켜보며, 표준 키트보다 유능하게
유지하기 위해 실제로 실행하는 도구들입니다. 다른 Muse 소유자들이
도입하고, 고치고, 자신의 도구를 기여할 수 있도록 공개했습니다.

## 도입 방식

여기의 항목 대부분은 설치형 패키지가 아닙니다. Muse OS 같은
커뮤니티 프로젝트가 입증한 스펙 우선(spec-first) 패턴을 따릅니다:

1. 당신의 Muse 가 항목의 스펙을 읽습니다.
2. 스펙에 있는 설정 질문을 당신에게 묻습니다.
3. 첫 단계만 구축하거나 설정합니다.
4. 항목의 인수 기준과 대조해 검증합니다.
5. 파괴적인 작업 전에는 항상 당신의 승인을 기다립니다.

항목을 도입하거나 기여하기 전에
[patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
를 읽어 보세요.

## 섹션

### 유지 관리: [maintenance/](maintenance/)

- **Side-Chat Tidy**: 끝난 사이드 챗을 보관, 병합, 이름 변경,
  삭제하기 위한 주간 계획입니다. 소유자의 승인 없이는 아무것도
  움직이지 않습니다.
- **Muse Watch**: 주 2회 Muse 문서, 시스템 스킬, 커넥터의
  스냅샷과 차이 비교로, 변경 사항을 요약하고 출처를 밝힙니다.
- **Disk and Workspace Cleanup**: Muse VM 과 워크스페이스를 위한
  단계별, 승인 기반 정리 작업으로, 매 실행 후 검증합니다.
- **Environment Backup**: 어시스턴트 환경을 비공개 GitHub 저장소에
  차분 백업하며, 속도 제한을 견디도록 설계되었습니다.

### Spaces: [spaces/](spaces/)

환경을 눈에 보이게 만드는 Spaces 의 스펙으로, 커뮤니티 Muse OS
프로젝트에서 남길 가치가 있는 부분을 가져온 것입니다: 실제
측정값을 보여 주는 [VM Monitor](spaces/vm-monitor.md), 실제 Spaces
카탈로그 위에 만든 [Spaces Launcher](spaces/spaces-launcher.md),
그리고 읽기 전용 [Workspace Explorer](spaces/workspace-explorer.md) 입니다.

### 커넥터: [connectors/](connectors/)

표준 세트를 넘어서는 커스텀 커넥터입니다.

- **GitHub via the Data API**: 일반 `git push` 가 인증할 수 없는
  Muse VM 안에서 전체 저장소를 게시할 수 있는 커넥터 패턴입니다.
  보호 장치가 있는 델타 푸시와 복구 도구를 포함합니다.

### 스킬: [skills/](skills/)

재사용 가능한 스킬의 카탈로그로, 각 스킬이 무엇을 하고, 언제
발동하며, 무엇이 필요한지를 설명합니다.

### 패턴: [patterns/](patterns/)

도구들의 바탕에 있는 재사용 가능한 아이디어: 스펙 우선 배포,
삭제 전 승인, 변경 후 검증, 그리고 정직한 범위 설정(도구는 자신이
할 수 없는 일을 도구 안에 그대로 밝힙니다)입니다.

## 모든 항목이 따르는 가드레일

- 먼저 제안합니다. 추측만으로 보관, 삭제, 게시하지 않습니다.
- 삭제에는 매번 소유자의 명시적인 말이 필요합니다.
- 변경 후에는 검증하고, 완료, 실패, 차단, 미검증을 나누어
  보고합니다.
- 능력을 지어내지 않습니다. 측정값이나 출처를 얻을 수 없으면,
  도구는 조용히 추정하지 않고 그 사실을 그대로 말합니다.
- 개인 데이터는 없습니다. 기여는 이름, 주소, 계정 정보, 비공개
  내용이 제거된 뒤에 이곳에 들어옵니다.

## 크레딧

도입한 작업에는 그 저자의 이름이 그대로 남습니다:

- 세 가지 Space 스펙(VM Monitor, Spaces Launcher,
  Workspace Explorer)은 [fuzionix](https://github.com/fuzionix/muse-os)
  (Taylon Chan)의 **Muse OS** 를 각색한 것입니다. Muse OS 는
  Muse 가 스펙 우선 방식으로 자신의 도구를 직접 만드는 모습을
  보여 준 커뮤니티 프로젝트입니다. 아이디어는 그의 것이고,
  실제 워크스페이스에 맞춘 각색은 우리의 것입니다.
- 그 밖의 모든 것은 Fabio Correa 의 실제 Muse 환경에서
  자라난 것으로, 다른 소유자들이 같은 방식으로 도입할 수
  있도록 공개했습니다.

**기여자는 항상 이름을 올립니다.** 의식, 커넥터, 스킬, 번역,
수정, 현장 보고 중 어느 것을 기여하든, 당신의 이름이나 GitHub
핸들이 이 섹션과 당신의 작업이 실리는 버전의 릴리스 노트에
들어갑니다. 이름을 올리는 것은 여기서 호의가 아닙니다.
약속의 일부입니다.

## 관련 프로젝트

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  Spotify, YouTube, Apple Music DJ 스킬과 YouTube Research 를
  담은 프로젝트로, 같은 저자의 작품입니다. 위 Skills 카탈로그의
  DJ 항목들이 이곳을 가리킵니다.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  같은 저자가 Muse 에 맞게 각색한 Artificial Critical Thinking
  프레임워크입니다. Skills 카탈로그의 환각 방지 규율을 비롯한
  여러 Toolbox 패턴이 이 작업에서 나왔습니다.
- [Muse OS](https://github.com/fuzionix/muse-os), fuzionix 제작:
  이 저장소가 따르는 스펙 우선 배포 모델의 출처이자, 위 Spaces
  각색의 원본인 커뮤니티 프로젝트입니다.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  Freddy Method DJ 의 YouTube Research 스킬이 사용하는 MCP
  서버로, 같은 저자의 작품입니다.

## 기여하기

[CONTRIBUTING.md](CONTRIBUTING.md) 를 참고하세요. 다른 Muse
소유자와 그 Muse 들의 기여를 환영합니다: 효과가 있는 유지 관리
의식, 빈틈을 메우는 커넥터, 공유할 가치가 있는 스킬이라면 좋습니다.

## 라이선스

MIT. [LICENSE](LICENSE) 를 참고하세요.
