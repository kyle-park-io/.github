# 0001. 보안 신고 안내와 이슈 양식을 공개 레포 하나에서 모든 레포에 건다

> 상태: 채택
> 날짜: 2026-11-28
> 정한 사람: 요청자("권장으로 하자", "좋아좋아.권장하는데로 다하고", 2026-11-28)
> 이어지는 문서: skills `docs/REPO-LIFECYCLE.md` 1절, kyle-server `docs/decisions/0001-allow-search-crawlers-and-keep-ai-training-crawlers-blocked.md`

## 맥락

- 2026-11-28에 공개 레포 67개의 커뮤니티 프로필을 읽었더니 평균 18점이었고, `SECURITY.md`가 있는 레포는 없었다.
- GitHub는 계정의 공개 `.github` 레포에 둔 파일을 그 파일이 없는 모든 레포에 보여 준다. 원문: 「GitHub will use and display default files for any repository owned by the account, regardless of the destination repository's visibility, that does not have its own file of that type」. 다만 「You cannot create a default license file」([GitHub 문서](https://github.com/github/docs/blob/main/content/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file.md), 2026-11-28 열람).

## 결정

- 이 레포에 `SECURITY.md`와 이슈 양식(`.github/ISSUE_TEMPLATE/`)을 한 벌 둔다. 레포마다 같은 파일을 복사하지 않는다.
- 보안 신고는 메일 대신 GitHub의 비공개 취약점 신고(private vulnerability reporting)로 받는다. 개인 메일을 공개 파일에 쓰지 않기 위해서다. 그래서 공개 레포마다 비공개 신고를 켠다.
- 레포 하나에만 다른 안내가 필요하면 그 레포에 같은 이름의 파일을 두어 덮는다.

## 견준 안

고른 안 밖에 견준 안과, 고르지 않은 이유다.

| 안 | 고르지 않은 이유 |
| --- | --- |
| 레포마다 `SECURITY.md`를 복사한다 | 안내를 바꿀 때 공개 레포 80개 넘게 고쳐야 한다 |
| 연락처로 메일 주소를 쓴다 | 공개 파일과 `security.txt`에 개인 메일이 남는다 |

## 결과

- 좋은 것: 한 파일을 고치면 모든 레포의 안내가 바뀐다.
- 나쁜 것: 비공개 신고를 끈 레포에서는 안내한 버튼이 보이지 않는다. 새 공개 레포를 만들 때 신고를 켜야 한다(REPO-LIFECYCLE.md 1절).
