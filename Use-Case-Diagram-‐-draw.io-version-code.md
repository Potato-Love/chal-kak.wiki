flowchart LR

    %% ===== 외부 주체 =====
    Photographer[촬영자]
    Subject[피사체]
    Storage[사진 저장소]
    Viewer[결과 확인 사용자]
    Library[외부 라이브러리 / 서비스]

    %% ===== 시스템 영역 =====
    subgraph SYSTEM["인물 사진 촬영 보조 소프트웨어"]
        direction TB

        UC01([UC-01<br/>사진을 입력한다])
        UC02([UC-02<br/>인물 구도를 분석한다])
        UC03([UC-03<br/>촬영 개선 가이드를 확인한다])
        UC04([UC-04<br/>촬영 전후 사진을 비교한다])
    end

    %% ===== 사용자와 기능 관계 =====
    Photographer --> UC01
    Photographer --> UC02
    Photographer --> UC03

    Subject --> UC02
    Subject --> UC03

    Storage --> UC01
    Storage --> UC04

    Viewer --> UC04

    Library --> UC02

    %% ===== include 관계 =====
    UC03 -. "«include»" .-> UC02
    UC04 -. "«include»" .-> UC02

    %% ===== 색상 =====
    style Photographer fill:#FADBD8,stroke:#C0392B,stroke-width:2px
    style Subject fill:#FCF3CF,stroke:#D4AC0D,stroke-width:2px
    style Storage fill:#D5F5E3,stroke:#239B56,stroke-width:2px
    style Viewer fill:#E8DAEF,stroke:#7D3C98,stroke-width:2px
    style Library fill:#E5E7E9,stroke:#5D6D7E,stroke-width:2px

    style UC01 fill:#EAF2F8,stroke:#2E86C1,stroke-width:2px
    style UC02 fill:#EAF2F8,stroke:#2E86C1,stroke-width:2px
    style UC03 fill:#EAF2F8,stroke:#2E86C1,stroke-width:2px
    style UC04 fill:#EAF2F8,stroke:#2E86C1,stroke-width:2px

    style SYSTEM fill:#FFFFFF,stroke:#1F4E79,stroke-width:2px

<img width="1171" height="705" alt="image" src="https://github.com/user-attachments/assets/e94abec6-a4ca-4688-a891-81563eb4e588" />

<img width="891" height="802" alt="image" src="https://github.com/user-attachments/assets/bc456247-0ef0-43ea-8448-d484bce7c9bb" />
