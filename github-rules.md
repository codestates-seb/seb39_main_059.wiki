<br><br>
## branch 전략
| branch 이름 | 전략 |
|:--------:|:--------:|
| `main` 브랜치 | `dev` 브랜치에서 배포할 수 있을 정도로 구현된 것을 Merge 후 배포하는 브랜치 |
| `dev` 브랜치 | 기능 개발과 버그 수정 브랜치와 Merge가 자주 일어나는 브랜치, 개발이 가장 활발하게 일어나는 브랜치 |
| `feat/기능이름` or `fix/기능이름` | 이슈나 기능에 대해 개발하는 브랜치, 구현이 끝나면 `dev` 브랜치에 Merge |

브랜치 이름을 만들 때 되도록이면 대문자 쓰지 말기!! <br>
단어가 여러개 들어가면 하이폰(-)으로 연결하기 ex) feat/get-cat

<br><br>
## commit 전략
| commit 이름 | 전략 |
|:--------:|:--------:|
| `feat` | 새로운 기능 |
| `fix`  | 버그 수정 |
| `docs` | README, wiki 등 문서 수정 |
| `style` | 코드 변경 없이 스타일 변경 (CSS 파일 등) |
| `refactor` | 리팩토링 (클린 코드) |
| `chore` | 동작에 영향이 없는 코드 변경 없는 변경사항(주석 추가 등등) |

<br><br>

## Pull Request Merge 전략<br>
| source branch ➡️ definition branch | Merge 전략 |
|:--------:|:--------:|
| feat(or fix) ➡️ dev | Merge Commit |
| dev ➡️ main | Squash and Merge |

<br>