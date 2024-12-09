Main Branch Protection
Main branch는 읽기 전용(read-only) 상태입니다. 사용자는 **직접 푸시(push)**할 수 없습니다.
**Pull Request(Pull 요청)**을 통해서만 병합 가능합니다.
이 설정이 활성화되면, 모든 커밋은 보호되지 않은 브랜치에 만들어지고, Pull Request를 통해 병합되어야 합니다.
승인 요구(Approvals Required):
Pull Request를 병합하려면 지정된 승인 수를 충족해야 합니다.
리뷰어가 "변경 요청(Changes Requested)"을 하지 않아야 병합 가능합니다.
Project
진행된 모든 기능(feature)은 Project 섹션에 기록해야 합니다.
진행 상황을 명확히 추적하고 공유할 수 있도록 협업 중 발생하는 모든 업데이트를 프로젝트에 반영하세요.
Branch
각 협업자는 자신의 작업을 Feature Branch에서 진행해야 합니다.
예: feature/login-page, feature/fix-navbar
새로운 Feature Branch는 Issue에서 생성하는 것이 권장됩니다.
Develop Branch를 기반으로 브랜치를 생성하세요.
Pull Request (PR) Rules
Feature Branch의 커밋은 반드시 Pull Request를 통해 병합해야 합니다.
모든 협업자는 File Changed 탭에서 변경 사항에 대한 리뷰를 남길 수 있습니다.
PR 병합을 위해서는 최소 2명의 협업자 승인이 필요합니다.
병합 흐름은 다음 순서로 진행됩니다:
[feature -> develop -> main]
Pull Request 생성 방법:
New Pull Request 버튼 클릭.
왼쪽 상단에서 Base와 Compare를 설정.
Create Pull Request 버튼 클릭.
Conflict Resolution
Develop Branch와의 변경 사항으로 인해 **충돌(Conflict)**이 발생한 경우:
Develop Branch를 로컬로 가져오고(Pull), 이를 Feature Branch에 병합하여 충돌을 해결하세요.
이후 Feature Branch를 다시 푸시합니다.
bash
코드 복사
# Develop Branch 최신 상태 가져오기
git pull origin develop

# Feature Branch로 전환
git switch feature

# Develop Branch를 병합
git merge develop

# 충돌 해결 후, 수정된 결과를 커밋
git add .
git commit -m "Resolve conflict with develop branch"

# Feature Branch 다시 푸시
git push
추가 규칙 및 권장 사항
커밋 메시지 규칙:

모든 커밋 메시지는 간결하고 명확하게 작성해야 합니다.
예: Fix login form validation error, Add navbar responsiveness
협업자의 이해를 돕기 위해 작업 의도를 명확히 설명하세요.
Branch 네이밍 규칙:

Feature Branch는 작업 내용을 명확히 나타내야 합니다.
예: feature/<작업 내용> (feature/add-login, feature/fix-navbar)
PR 제목 및 설명 규칙:

PR 제목은 작업 내용을 간결히 표현.
예: Add login page functionality
PR 설명에는 다음 내용을 포함:
변경 사항 요약
해결된 Issue 번호(예: Closes #123)
테스트 결과 및 확인 방법.
Develop Branch 병합 규칙:

Develop Branch 병합 전, 모든 테스트가 통과되었는지 확인하세요.
CI/CD 파이프라인이 설정된 경우, 상태 확인(Status Check)을 완료해야 병합할 수 있습니다.
Code Review:

협업자는 코드 리뷰 중 추가 개선 사항이나 문제가 되는 부분을 적극적으로 지적해야 합니다.
변경 사항에 대한 질문과 피드백은 PR의 댓글로 남기세요.
