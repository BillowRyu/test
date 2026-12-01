# GitHub 기능별 활용 및 평가

팀 프로젝트에서 OSS를 관리하는 상황을 기준으로 기능의 역할과 활용 효과를 정리했다.

| 기능 | 활용 방법 | 활용 평가 |
|---|---|---|
| Issues | 버그, 개선 요청, 작업 내용을 등록하고 담당자·댓글로 관리 | 문제와 진행 상황이 기록되어 협업 누락을 줄인다. 이슈가 너무 많아지면 우선순위 관리가 필요하다. |
| Milestones | 여러 Issue를 목표와 일정에 묶어 마감일까지 진행 상황을 확인 | 프로젝트의 단계별 목표를 파악하기 쉽다. 일정과 연결된 Issue를 꾸준히 갱신해야 정확하다. |
| Labels | `bug`, `enhancement`, `documentation` 등으로 Issue와 PR을 분류 | 작업 성격을 빠르게 구분하고 검색하기 쉽다. 레이블 기준을 팀에서 통일해야 혼란이 적다. |
| Pull Requests | Branch의 변경 사항을 원본 Branch에 제안하고 Files changed에서 비교·검토 | 변경 이력과 의견이 남아 코드 품질 관리에 도움이 된다. 리뷰가 지연되면 병합도 늦어질 수 있다. |
| Wiki | 설치 방법, 개발 환경, 사용 설명 등 프로젝트 지식을 페이지로 공유 | 여러 문서를 한곳에서 찾기 좋고 신규 팀원의 이해를 돕는다. 오래된 문서가 남지 않도록 관리해야 한다. |
| Projects | Issue와 PR을 표·보드로 묶고 Todo / In progress / Done 등의 상태로 관리 | 전체 업무량과 진행 상황을 한눈에 볼 수 있다. 상태를 업데이트하지 않으면 보드가 실제 상황과 달라진다. |

## 실제 계정에서 확인한 작업

저장소: [BillowRyu/test](https://github.com/BillowRyu/test)

- **Issue #1**: README 사용 안내 개선 요청을 등록하고 PR 병합 후 닫았다.
- **Issue #4**: OSS 기능 평가 과제를 등록했다. `documentation`, `enhancement` 레이블을 적용했다.
- **PR #2**: Branch에서 작성한 기여 안내 파일을 `main`에 병합했다.
- **PR #3**: OSS 활용 조사 문서를 추가하는 Pull Request를 열었다. `documentation` 레이블을 적용했으며, 현재 검토 전 상태다.

## 실습 범위 구분

현재 연결된 계정에서 Issue, Label, Pull Request, 파일 Commit은 실제로 수행했다. Milestones, Wiki, Projects는 이 작업 환경에서 생성·설정하는 기능을 사용할 수 없어, 기능의 목적과 활용 평가를 조사해 정리했다. 실제 화면에서 추가 실습을 진행한다면 각 기능의 결과 화면을 별도로 기록해야 한다.

## 참고 자료

- GitHub Docs: [Issues](https://docs.github.com/en/issues)
- GitHub Docs: [Milestones](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones)
- GitHub Docs: [Labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)
- GitHub Docs: [Pull Requests](https://docs.github.com/en/pull-requests)
- GitHub Docs: [Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/about-wikis)
- GitHub Docs: [Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
