# cc-litellm-ghcp

Claude Code 를 **LiteLLM 프록시 → GitHub Copilot 모델**로 쓰는 방법을 정리한 한국어 따라 하기 가이드입니다. 단계마다 실제 실행 화면과 녹화 영상이 있습니다.

**▶ 가이드 보기: <https://junwoojeong100.github.io/cc-litellm-ghcp/>**

| 가이드 | 대상 | 내용 |
|---|---|---|
| [처음부터 따라 하기](https://junwoojeong100.github.io/cc-litellm-ghcp/guide-from-zero.html) | 아무것도 설치돼 있지 않은 macOS | Claude Code 설치 → uv · LiteLLM 설치 → GitHub Copilot 연결 → Claude Code 로 사용. 실제 실행 화면 34장 + 약 5분 녹화 |
| [LiteLLM 관리 UI 로 Copilot 모델 연결](https://junwoojeong100.github.io/cc-litellm-ghcp/guide-litellm-copilot.html) | 이미 LiteLLM · Claude Code 를 쓰는 팀 | 내장 `github_copilot/` provider 로 Copilot 의 Claude · GPT · Gemini 를 **관리 UI 에서 등록**하고 Claude Code 의 `/model` 에서 고르는 빠른 시작 + 설정 파일 · 가상 키 · 비용 집계. 화면 캡처 24장 + 영상 |
| [Cost center · 모델 정책 반영 가이드](https://junwoojeong100.github.io/cc-litellm-ghcp/guide-copilot-cost-center.html) | Cost center 마다 Azure 구독이 나뉜 GitHub Enterprise (관리자 + 개발자) | 비용이 어느 Cost center · 구독으로 청구되는지, LiteLLM 로그인 고르기, Enterprise 의 Copilot 모델 켜기 · 끄기, 켜 둔 Gemini 4종을 LiteLLM 에 등록해 Claude Code 에서 쓰기, **Cost center 3개 ↔ GitHub 계정 3개를 LiteLLM 에 연결**(백엔드 3개 + 프런트 1개, 스크립트 포함). 화면 캡처 12장. 원본: [guide-copilot-cost-center.html](https://github.com/junwoojeong100/cc-litellm-ghcp/blob/main/guide-copilot-cost-center.html) |

## 한 번 만들어 두고 다시 쓰기

`scripts/` 의 스크립트는 "처음부터 따라 하기" 의 *다음에 다시 쓰려면* 단계에서 만드는 것과 같습니다. `~/litellm/` 에 두고 `~/.local/bin/` 에 링크하면 어디서든 쓸 수 있습니다.

| 명령 | 하는 일 |
|---|---|
| `claude-copilot` | 프록시가 꺼져 있으면 켠 뒤 Claude Code 를 실행합니다. LiteLLM 에 등록된 모델 이름(`/v1/models`)으로 `/model` 선택창을 만들어 줍니다. 인자는 `claude` 에 그대로 전달됩니다. |
| `claude` | (선택) PATH 맨 앞에 두면 그냥 `claude` 만 쳐도 `claude-copilot` 으로 열립니다. 진짜 Claude Code 는 그대로 남습니다. |
| `litellm-up` · `litellm-down` | 프록시만 켜기 · 끄기. 기본 포트는 4000이며 `~/litellm/.env` 에 `LITELLM_PORT=4100` 처럼 적으면 바뀝니다. |
| `litellm-check` | 로그인된 Copilot 계정과, 등록한 모델 이름마다 호출이 되는지 한 줄씩 보여 줍니다. |

## 폴더 구성

```
index.html                      # 가이드 목록 (github.io 첫 화면)
guide-from-zero.html            # 처음부터 따라 하기
guide-litellm-copilot.html      # 관리 UI 로 Copilot 모델 연결 (빠른 시작 + 설정 파일 · 가상 키 · 비용 집계)
guide-litellm-copilot.mp4       # 위 가이드의 전체 실행 영상
guide-litellm-copilot-ui.mp4    # 위 가이드 빠른 시작의 관리 UI 화면 녹화
guide-copilot-cost-center.html  # Cost center · 모델 정책을 반영한 가이드 (GitHub Enterprise 관리자 + 개발자)
assets/from-zero/               # 처음부터 가이드의 영상 · 포스터 · 화면 캡처(shots/)
scripts/                        # claude · claude-copilot · litellm-check · litellm-up · litellm-down
.github/workflows/pages.yml     # main 에 push 하면 GitHub Pages 에 자동 배포
LICENSE                         # MIT
```

## GitHub Pages 자동 배포

`main` 에 push 하면 `.github/workflows/pages.yml` 이 사이트를 만들어 자동으로 배포합니다(Settings → Pages → Source: GitHub Actions). 수동으로 다시 배포하려면 Actions 탭의 *Deploy to GitHub Pages* → *Run workflow* 를 누르세요.

## 사용 전에 확인하세요

GitHub Copilot 을 이런 식으로 쓰는 것이 GitHub 약관과 소속 조직 정책에 맞는지 먼저 확인하세요. Anthropic 은 Claude 가 아닌 모델을 게이트웨이로 연결한 Claude Code 를 지원하지 않습니다. 이 구성은 로컬 시험용이며, 토큰 · 마스터 키는 비밀로 다루세요.

## 라이선스

[MIT](LICENSE)
