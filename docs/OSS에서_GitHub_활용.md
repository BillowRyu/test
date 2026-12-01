# OSS에서 GitHub 활용하기

## 1. GitHub는 OSS 개발에서 무엇을 하는가?

GitHub는 오픈소스 프로젝트의 코드와 문서를 공개하고, 개발자들이 문제를 제기하고 수정 사항을 검토하도록 돕는 협업 플랫폼이다.

| 기능 | 실제 활용 |
|---|---|
| Repository | 소스 코드와 문서 관리 |
| README | 프로젝트 목적과 사용 방법 안내 |
| LICENSE | 사용·수정·재배포 조건 명시 |
| CONTRIBUTING | 외부 기여자가 지킬 참여 방법 안내 |
| Issues | 버그와 개선 작업 등록 |
| Branch / Commit | 기본 코드와 분리해 작업하고 변경 이력 저장 |
| Pull Request | 수정 내용을 원본 프로젝트에 제안 |
| Code Review / Merge | 변경 사항을 검토하고 프로젝트에 통합 |

## 2. 실제 오픈소스 사례: First Contributions

[First Contributions 저장소](https://github.com/firstcontributions/first-contributions)는 오픈소스에 처음 참여하는 개발자가 기여 절차를 연습하도록 안내하는 공개 프로젝트다.

저장소에서 확인할 수 있는 내용은 다음과 같다.

- **README:** 프로젝트의 목적과 시작 방법을 설명한다.
- **CONTRIBUTING.md:** 기여할 때 지켜야 할 규칙을 안내한다. 기여자는 먼저 프로젝트의 안내를 읽고, 도움이 필요한 Issue를 확인하며, 변경 범위를 작게 유지하도록 권장한다.
- **Issues:** 프로젝트에서 해결할 문제나 개선 작업을 찾는 공간이다.
- **Pull Requests:** 개발자가 제안한 변경 내용을 확인하고 검토하는 공간이다.

참고 링크:
- [저장소](https://github.com/firstcontributions/first-contributions)
- [기여 안내](https://github.com/firstcontributions/first-contributions/blob/main/.github/CONTRIBUTING.md)
- [Issues](https://github.com/firstcontributions/first-contributions/issues)
- [Pull Requests](https://github.com/firstcontributions/first-contributions/pulls)

## 3. 외부 개발자의 기여 흐름

원본 저장소에 직접 수정 권한이 없는 개발자는 보통 다음 순서로 참여한다.

**원본 저장소 확인 → Fork → Branch 생성 → 파일 수정 및 Commit → 자신의 Fork에 Push → 원본 저장소로 Pull Request → 검토 및 Merge**

- **Fork:** 원본 저장소를 내 계정으로 복사한다.
- **Branch:** 복사한 저장소에서 독립적으로 작업한다.
- **Commit / Push:** 수정 내용을 기록하고 내 Fork에 올린다.
- **Pull Request:** 수정 내용을 원본 프로젝트에 반영해 달라고 요청한다.
- **Review / Merge:** 원본 프로젝트의 관리자가 변경 사항을 확인하고 반영 여부를 결정한다.

※ 프로젝트의 권한과 운영 방식에 따라 기여 절차는 달라질 수 있다. 같은 저장소에 쓰기 권한이 있는 팀원은 Fork 없이 Branch를 만들어 작업할 수도 있다.

## 4. 직접 수행한 실습과 연결

이번 실습에서는 개인 저장소 `BillowRyu/test`에서 GitHub의 기본 협업 기능을 사용했다.

- [Issue #1 – README에 프로젝트 사용 안내 추가](https://github.com/BillowRyu/test/issues/1): 개선할 내용을 Issue로 등록하고 완료 처리했다.
- [Pull Request #2 – Add contributing guide](https://github.com/BillowRyu/test/pull/2): `New-branch`에서 작성한 내용을 `main`에 병합했다.

이 실습은 저장소 소유자가 Branch와 Pull Request를 사용하는 과정을 확인한 것이다. 외부 오픈소스 프로젝트에 참여할 때는 쓰기 권한이 없을 수 있으므로 Fork가 추가될 수 있다는 차이를 이해했다.

**검토 시 유의점:** 실습 Pull Request는 병합되었지만, 별도의 다른 개발자가 승인한 리뷰가 확인된 것은 아니다. 실제 오픈소스 프로젝트에서는 메인테이너나 다른 기여자의 검토가 중요한 품질 관리 과정이다.

## 5. 정리

GitHub는 단순한 코드 저장 공간이 아니라, 프로젝트 소개·문제 관리·개발·검토·통합을 연결하는 협업 공간이다. 이러한 기능을 통해 서로 다른 개발자들이 변경 사항을 공유하고 오픈소스 소프트웨어를 함께 개선할 수 있다.

---

## 출처

1. GitHub Docs, [About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)
2. GitHub Docs, [About issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)
3. GitHub Docs, [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
4. First Contributions, [Repository](https://github.com/firstcontributions/first-contributions)
5. First Contributions, [Contribution Guide](https://github.com/firstcontributions/first-contributions/blob/main/.github/CONTRIBUTING.md)
6. BillowRyu, [실습 Issue #1](https://github.com/BillowRyu/test/issues/1), [실습 Pull Request #2](https://github.com/BillowRyu/test/pull/2)
