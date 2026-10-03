flowchart LR

    %% ===== 왼쪽 사용자 =====
    Photographer[촬영자<br/>사용자]
    Subject[피사체<br/>사용자]

    %% ===== 중앙 시스템 =====
    System[인물 사진 촬영<br/>보조 소프트웨어<br/><br/>개발 대상 시스템]

    %% ===== 오른쪽 외부 요소 =====
    Storage[사진 저장소<br/>기기 갤러리 / 파일 시스템]
    Viewer[사용자<br/>결과 확인자]

    %% ===== 하단 외부 기술 =====
    Library[외부 라이브러리 / 서비스<br/>MediaPipe · OpenCV 등]

    %% ===== 촬영자 ↔ 시스템 =====
    Photographer -->|사진 업로드 / 카메라 입력<br/>촬영 의도 입력| System
    System -->|구도 분석 결과<br/>카메라 위치 · 프레이밍 가이드| Photographer

    %% ===== 피사체 ↔ 시스템 =====
    Subject -->|사진 속 인물 정보<br/>얼굴 · 자세 등| System
    System -->|자세 · 얼굴 방향 · 위치<br/>개선 가이드| Subject

    %% ===== 저장소 ↔ 시스템 =====
    Storage -->|사진 파일 제공| System
    System -->|이미지 파일 저장<br/>선택 사항| Storage

    %% ===== 결과 확인 사용자 ↔ 시스템 =====
    System -->|분석 결과<br/>개선 전후 비교 이미지| Viewer
    Viewer -->|피드백<br/>개선 효과 평가| System

    %% ===== 외부 라이브러리 ↔ 시스템 =====
    System -->|이미지 분석 요청<br/>랜드마크 검출 등| Library
    Library -->|랜드마크 좌표<br/>이미지 처리 결과| System

    %% ===== 색상 =====
    style Photographer fill:#FADBD8,stroke:#C0392B,stroke-width:2px
    style Subject fill:#FCF3CF,stroke:#D4AC0D,stroke-width:2px

    style System fill:#D6EAF8,stroke:#2874A6,stroke-width:3px

    style Storage fill:#D5F5E3,stroke:#239B56,stroke-width:2px
    style Viewer fill:#E8DAEF,stroke:#7D3C98,stroke-width:2px

    style Library fill:#E5E7E9,stroke:#5D6D7E,stroke-width:2px

<img width="1184" height="713" alt="image" src="https://github.com/user-attachments/assets/957f843f-7f54-42fe-a5e6-a93823fadc06" />

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/63cf9916-0f02-4c14-9931-05054cdeabe6" />
