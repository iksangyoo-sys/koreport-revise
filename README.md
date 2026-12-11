# koreport-revise

한국어 업무 보고서 초안(PPT·문서·문안)을 **교정·첨삭·윤문**하는 Agent Skill입니다. 문장 다듬기에 그치지 않고 헤드라인·스토리·이슈↔답·News & Differences까지 구조를 고치는 **강편집**이 기본이며, 고친 곳마다 원칙을 답니다.

## 설치

```bash
npx skills add iksangyoo-sys/koreport-revise
```

Claude Code, Codex, Cursor 등 Agent Skills를 지원하는 도구에서 쓸 수 있습니다. claude.ai에서는 이 저장소를 zip으로 받아 스킬로 업로드합니다.

## 쓰는 법

보고서 초안을 주고 "이 보고서 교정해 줘", "첨삭해 줘", "반려됐는데 봐 줘"라고 요청합니다. 고칠 장만 주기보다 보고서 전체(목차·앞 장 포함)를 주면 결과가 좋습니다.

산출물: 진단 요약 → 구조 변경표 → 교정본(헤드라인 후보 3개 포함) → 뺀 것 표 → 고친 곳 표(분류 | 전 | 후 | 원칙) → 확인 필요

## 구성

- `SKILL.md` — 교정 절차와 산출 형식
- `references/` — 교정 사례집(장 성격별 체크리스트), 헤드라인·묶고–풀기, 논리, 문장 간결·정확, 독자 관점, 퇴고 일반론, 안내문·가정통신문 지침

교정 원칙의 출처는 koreport 방법론(『결정을 이끄는 보고』)과 사내 보고서 첨삭 기록입니다. 장 단위 첨삭 원문 사례집은 사내 자료라 이 공개판에는 없습니다. 회사 양식 PPT로 다시 그리는 일은 [koreport-skill](https://github.com/iksangyoo-sys/koreport-skill)이 맡습니다.
