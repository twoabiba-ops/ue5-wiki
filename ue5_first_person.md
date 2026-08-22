# [UE5] 1인칭 심리스 컷신 연출 (Seamless 1st Person Cutscene)

인게임 플레이 화면에서 끊김 없이 컷신으로 진입하고 다시 돌아오는 몰입형 카메라 블렌딩 시스템 구축 방법입니다.

## 1. 시퀀서 원점 동기화 (Transform Origin)
시퀀서의 애니메이션이 맵의 절대 좌표가 아니라 플레이어가 서 있는 위치를 기준으로 재생되도록 해야 합니다[cite: 2].
*   `Create Level Sequence Player` 노드의 `Override Instance Data`를 **True**로 체크합니다[cite: 2].
*   `Set Transform Origin Actor` 노드를 호출하여 타겟을 **현재 플레이어 캐릭터**로 지정합니다[cite: 2].

## 2. 화면 튐(Pop) 방지 설정
인게임 카메라에서 시퀀서 카메라로 전환될 때 화면 비율 차이로 인해 튀는 현상을 방지해야 합니다[cite: 2].
*   시네 카메라와 인게임 카메라 양쪽 모두 디테일 패널에서 `Constraint Aspect Ratio`를 끕니다[cite: 2].
*   **`Override Aspect Ratio Axis Constraint`를 True로 체크**하여 양쪽 세팅을 일치시킵니다[cite: 2].

## 3. 카메라 블렌딩 복귀
컷신 종료 후 다시 플레이어 카메라로 부드럽게 돌아오기 위한 세팅입니다.
*   시퀀서의 **Camera Cuts** 트랙에서 **Can Blend** 옵션을 켜고 가장자리를 드래그하여 블렌딩 영역을 만듭니다[cite: 2].
