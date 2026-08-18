# 이동 공구 인식 및 전달 로봇

![ROS 2](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![Doosan Robotics](https://img.shields.io/badge/Doosan-M0609-005EB8)
![License](https://img.shields.io/badge/License-MIT-green.svg)

컨베이어 위에서 이동하는 공구를 인식·추적하고, 협동로봇이 실시간으로 파지해 작업자의 손으로 전달하는 ROS 2 기반 로봇 시스템입니다.

음성 또는 GUI로 공구를 요청하면 손목 카메라와 YOLO 기반 비전이 대상의 위치를 추정합니다. 로봇은 이동 중인 공구를 비주얼 서보로 따라가 파지하고, 작업자의 손을 추적해 안전하게 접근한 뒤 당김을 감지하여 그리퍼를 개방합니다.

## 시연 영상

[![이동 공구 인식 및 전달 로봇 시연 영상](https://img.youtube.com/vi/WvdL0fCqzR0/maxresdefault.jpg)](https://youtu.be/WvdL0fCqzR0)

> 이미지를 클릭하면 YouTube 시연 영상으로 이동합니다.

## 프로젝트 개요

| 구분 | 내용 |
| --- | --- |
| 프로젝트 기간 | 2026.07.01 - 2026.07.14 |
| 개발 형태 | 3인 팀 프로젝트 |
| 목표 | 이동 공구의 인식·추적부터 파지·작업자 전달까지 하나의 ROS 2 작업 흐름으로 통합 |
| 대상 공구 | 드라이버, 렌치, 망치, 병 |
| 로봇/그리퍼 | Doosan M0609, OnRobot RG2 |
| 비전 | 손목 장착 RealSense, YOLO 기반 공구 검출, MediaPipe 기반 손 추적 |
| 주요 소프트웨어 | ROS 2 Humble, Python, PyQt, OpenWakeWord, OpenAI Whisper API |

## 핵심 기능

### 1. 음성·GUI 통합 요청

- GUI 입력과 음성 명령을 `/user_command/text`로 통합
- 로컬 웨이크워드 `헬로 로키` 감지 후 음성을 텍스트로 변환
- 공구명과 STOP, RESET, RESUME 명령을 키워드 기반으로 해석
- GUI에서 작업 상태, 그리퍼 상태, Fault 및 카메라 영상을 확인

### 2. 이동 공구 검출 및 3차원 위치 추정

- YOLO 기반으로 공구 종류와 자세를 검출
- RealSense RGB·Depth와 카메라 내부 파라미터를 이용해 3차원 좌표 산출
- 이미지 촬영 시각의 TF를 적용해 카메라 좌표를 `base_link` 기준으로 변환
- 키포인트가 유효하면 두 점의 중점을 사용하고, 그렇지 않으면 검출 박스 중심으로 대체

### 3. 칼만 필터 기반 이동 예측과 비주얼 서보 파지

- 공구의 위치와 속도를 추정해 비전·통신 지연 동안의 이동량을 보상
- 고정 좌표로 한 번에 접근하지 않고, 최신 추적값을 반영하는 PBVS 방식으로 로봇 속도를 연속 갱신
- 근거리에서 Depth가 일시적으로 유실되면 RGB 기반 XY 추적과 마지막 유효 Z를 사용해 접근을 지속
- 스트리밍 명령이 끊기면 Watchdog이 로봇 정지 명령을 실행

### 4. 작업자 손 추적과 안전 전달

- MediaPipe 손 추적을 별도 Docker 컨테이너로 실행
- 손 위치를 연속 추적하며 로봇이 전달 위치까지 접근
- 전달 구간에서 컴플라이언스 제어와 외력 감지를 사용
- 작업자의 당김을 확인한 후 RG2 그리퍼를 열어 공구를 전달

### 5. Task Manager 기반 작업·복구 관리

- ROS 2 Action으로 작업 실행과 결과를 관리
- 상태 머신으로 검출, 추적, 파지, 전달, 복귀 순서를 제어
- STOP, RESET, RESUME 명령과 안전 상태를 연동
- 중단 위치에 따라 이어서 진행하거나 파지 단계부터 안전하게 재시도

## 시스템 동작 흐름

```mermaid
flowchart LR
    A[음성 또는 GUI 요청] --> B[명령 해석]
    B --> C[감시 자세 이동]
    C --> D[공구 검출·추적]
    D --> E[이동 예측]
    E --> F[비주얼 서보 파지]
    F --> G{파지 확인}
    G -- 실패 --> D
    G -- 성공 --> H[안전 자세 이동]
    H --> I[작업자 손 추적]
    I --> J[컴플라이언스 전달]
    J --> K[당김 감지·그리퍼 개방]
    K --> L[Home 복귀]
```

## 시스템 아키텍처

```mermaid
flowchart TB
    subgraph Input[사용자 입력]
        GUI[operator_gui]
        STT[stt_node]
    end

    TM[task_manager<br/>명령 해석·상태 머신]

    subgraph Vision[비전 시스템]
        RS[RealSense]
        YOLO[tool_detection_node]
        VT[vision_node<br/>3D 변환·추적]
        MP[MediaPipe Docker<br/>손 추적]
    end

    RC[robot_control<br/>Action Server·Servo·Safety]
    ROBOT[Doosan M0609]
    RG2[OnRobot RG2]

    GUI -->|/user_command/text| TM
    STT -->|/user_command/text| TM
    TM -->|RobotTask Action| RC
    RS --> YOLO --> VT
    RS --> VT
    VT -->|ToolTrack| RC
    MP -->|HandTrack| RC
    RC --> ROBOT
    RC --> RG2
    RC -->|상태·결과| TM
    RC -->|상태·Fault| GUI
```

## 작업 상태 머신

```text
IDLE
  -> MOVE_TO_WATCH
  -> DETECT_TRACK
  -> SERVO_PICK
  -> VERIFY_GRASP
  -> MOVE_SAFE
  -> APPROACH_HAND
  -> WAIT_PULL
  -> HOME
  -> IDLE
```

| 상태 | 역할 |
| --- | --- |
| `IDLE` | 요청 대기 및 명령 검증 |
| `MOVE_TO_WATCH` | 공구를 관찰할 수 있는 감시 자세로 이동 |
| `DETECT_TRACK` | 요청 공구 검출 및 추적값 안정화 |
| `SERVO_PICK` | 공구의 이동을 예측하며 비주얼 서보 파지 |
| `VERIFY_GRASP` | 그리퍼 상태를 이용해 파지 성공 여부 확인 |
| `MOVE_SAFE` | 전달 전 안전 자세로 이동 |
| `APPROACH_HAND` | 작업자의 손을 추적하며 전달 위치로 접근 |
| `WAIT_PULL` | 컴플라이언스 제어 중 당김 감지 |
| `HOME` | 전달 완료 후 초기 자세로 복귀 |

## 패키지 구성

| 패키지 | 주요 역할 |
| --- | --- |
| `handover_interfaces` | `RobotTask.action`, 공구·손·그리퍼 메시지, 비전 모드 서비스 정의 |
| `operator_gui` | PyQt 기반 명령 입력, 상태·Fault·카메라 모니터링, 안전 제어 UI |
| `stt_node` | 웨이크워드 감지, 음성 녹음, Whisper API 기반 STT |
| `vision_node` | 공구 검출 결과 결합, RGB-D 3차원 변환, TF 변환, 공구·손 추적 |
| `task_manager` | 명령 해석, 상태 전이, Action 요청, STOP·RESET·RESUME 처리 |
| `robot_control` | M0609·RG2 제어, 비주얼 서보, 칼만 필터, 안전 감시, 전달 동작 |

## 주요 ROS 2 인터페이스

### Action

`handover_interfaces/action/RobotTask.action`

| Task type | 설명 |
| --- | --- |
| `move_named` | 미리 정의한 로봇 자세로 이동 |
| `servo_pick` | 공구 추적값을 이용한 이동 물체 파지 |
| `handover_approach` | 작업자 손을 추적하며 전달 위치로 접근 |
| `handover_hold` | 외력·당김을 감지하며 공구 전달 |
| `release_and_retry` | 공구를 놓고 파지 과정을 재시도 |

### 사용자 정의 메시지·서비스

| 인터페이스 | 용도 |
| --- | --- |
| `ToolTrack.msg` | 공구 종류, 자세, 신뢰도, 접근 여부, Depth·Yaw 유효성 전달 |
| `HandTrack.msg` | 작업자 손 위치와 주먹 상태 전달 |
| `GripperState.msg` | 그리퍼 상태와 파지 여부 전달 |
| `VisionTiming.msg` | 비전 처리 지연 측정 |
| `Detection2D.msg`, `DetectionArray.msg` | 2D 검출 결과 전달 |
| `SetVisionMode.srv` | 작업 단계에 맞게 비전 처리 모드 전환 |

## 핵심 구현

### 지연을 고려한 이동 공구 추적

이동 중인 공구는 검출 시점과 로봇 명령 실행 시점의 위치가 다릅니다. `robot_control`은 칼만 필터로 `[x, y, z, vx, vy]` 상태를 추정하고, 측정·처리 지연을 반영한 선행 위치를 계산합니다. 공구가 방향을 급격히 바꾸면 속도 추정의 영향을 줄여 잘못된 예측이 오래 유지되지 않도록 처리합니다.

### 근거리 Depth 유실 대응

카메라와 공구가 가까워지면 Depth 값이 불안정해질 수 있습니다. 이때 전체 추적을 즉시 중단하지 않고 최신 RGB 검출로 XY를 갱신하며, Z는 마지막 유효값을 유지합니다. 유효성 정보는 `ToolTrack`에 함께 전달해 제어기가 상황별로 판단할 수 있게 했습니다.

### 연속 명령 안전 감시

비주얼 서보는 짧은 주기의 속도 명령이 계속 전달되어야 합니다. `SpeedlWatchdog`은 스트림이 정해진 시간 안에 갱신되지 않으면 정지 명령을 내려 통신·노드 오류가 로봇의 지속 이동으로 이어지지 않게 합니다.

### 단계별 복구 정책

STOP 이후 모든 작업을 처음부터 반복하지 않습니다. 안전 자세 이동 이후 단계는 저장한 상태에서 이어서 진행하고, 파지·검증 단계에서 중단되었으면 공구 검출과 파지를 다시 수행합니다. RESET은 작업 상태를 초기화하며, 안전 조건이 충족되지 않으면 동작을 허용하지 않는 fail-closed 정책을 사용합니다.

## 문제와 해결 방법

| 문제 | 해결 방법 |
| --- | --- |
| 고정 좌표 접근 중 공구가 이동 | 최신 추적 좌표를 반영하는 PBVS 비주얼 서보 적용 |
| 비전 처리·통신 지연으로 파지 위치가 뒤처짐 | 칼만 필터 속도 추정과 지연 보상으로 선행 위치 계산 |
| 근거리에서 Depth가 순간적으로 유실됨 | RGB 기반 XY 갱신과 마지막 유효 Z 유지 |
| 공구 이동 방향 전환 시 예측 오차가 커짐 | 방향 변화 감지 시 속도 추정의 신뢰도를 낮춰 재수렴 유도 |
| 속도 명령 스트림이 끊길 수 있음 | Watchdog 타임아웃 시 로봇 정지 |
| 작업자가 공구를 받기 전 그리퍼가 열릴 위험 | 컴플라이언스 제어와 외력·당김 확인 후 개방 |
| Fault 또는 STOP 이후 작업 재개 기준이 불명확 | 상태 스냅샷과 단계별 RESUME·재파지 정책 적용 |

## 학습 모델 결과

저장된 학습 로그 `model/results.csv`의 300 epoch 결과입니다.

| 지표 | 값 |
| --- | ---: |
| Precision | 0.9943 |
| Recall | 0.9784 |
| mAP50 | 0.9914 |
| mAP50-95 | 0.8476 |

> 위 수치는 저장된 데이터셋 기준 객체 검출 학습 지표이며, 전체 로봇 시스템의 파지 성공률을 의미하지 않습니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Robot Middleware | ROS 2 Humble, rclpy, Action, Topic, Service, TF2 |
| Robot Control | Doosan M0609, DRFL, PBVS, SpeedL, Compliance Control |
| Gripper | OnRobot RG2, Modbus TCP |
| Vision | Intel RealSense, YOLO, OpenCV, MediaPipe |
| Tracking | Kalman Filter, RGB-D 3D Projection, Timestamp TF |
| Interface | PyQt |
| Voice | OpenWakeWord, OpenAI Whisper API |
| Language | Python |

## 프로젝트 구조

```text
rokey_proj_02/
├── docs/
│   ├── 실행방식.md
│   └── 전체 계획.md
├── model/
│   ├── best.pt
│   ├── results.csv
│   └── 학습 결과 이미지
├── src/
│   ├── handover_interfaces/   # Action·Message·Service 정의
│   ├── operator_gui/          # PyQt 운영자 화면
│   ├── robot_control/         # 로봇·그리퍼·서보·안전 제어
│   ├── stt_node/              # 웨이크워드·STT
│   ├── task_manager/          # 작업 상태 머신
│   └── vision_node/           # 공구·손 검출 및 추적
├── LICENSE
└── README.md
```

## 설치 및 실행

<details>
<summary><strong>사전 준비</strong></summary>

실물 M0609를 제어하려면 `doosan-robot2`의 `dsr_msgs2`와 DRFL 라이브러리를 별도 워크스페이스에 설치하고 source해야 합니다. 이 저장소에는 해당 드라이버가 포함되어 있지 않습니다.

- ROS 2 Humble 및 colcon 환경
- Intel RealSense와 `realsense2_camera`
- Doosan M0609 연결 환경
- OnRobot RG2 및 Modbus TCP 설정
- 카메라-그리퍼 Hand-Eye Calibration 결과
- MediaPipe 손 추적용 Docker
- 음성 기능 사용 시 `OPENAI_API_KEY`

컴퓨터별 드라이버 경로, 컨트롤러 이름, 보정값은 로컬 파라미터 파일에서 설정해야 합니다.

</details>

<details>
<summary><strong>의존성 설치 및 빌드</strong></summary>

```bash
rosdep install --from-paths src --ignore-src -y

pip install -r src/operator_gui/requirements.txt
pip install -r src/robot_control/requirements.txt
pip install -r src/stt_node/requirements.txt
pip install -r src/vision_node/requirements.txt

colcon build --symlink-install
source install/setup.bash
```

테스트용 GUI 의존성은 별도로 설치합니다.

```bash
pip install -r src/operator_gui/test-requirements.txt
```

</details>

<details>
<summary><strong>전체 시스템 실행</strong></summary>

ROS 2 시스템을 실행합니다.

```bash
ros2 launch task_manager handover_system.launch.py
```

MediaPipe 손 추적은 별도 터미널의 Docker 컨테이너에서 실행합니다.

```bash
docker build -t vision-mediapipe:dev -f src/vision_node/docker/Dockerfile .
docker run --rm --network host -e ROS_DOMAIN_ID=74 vision-mediapipe:dev
```

`stt_node`는 전체 launch 파일에 포함되어 있지 않으므로 음성 입력이 필요할 때 별도로 실행합니다.

```bash
ros2 launch stt_node stt_node.launch.py
```

ROS 2 배포판이나 Doosan 드라이버 포크가 다른 환경은 로컬 파라미터 파일을 지정합니다.

```bash
ros2 launch task_manager handover_system.launch.py \
  local_params_file:=/absolute/path/to/local_params.yaml
```

세부 실행 및 노드별 디버깅 명령은 [docs/실행방식.md](docs/실행방식.md)를 참고하세요.

</details>

## 현재 구현 범위와 고려 사항

- 공구 요청, 비전 추적, 이동 공구 파지, 손 추적, 당김 기반 전달을 ROS 2 작업 흐름으로 통합했습니다.
- 컨베이어 자체의 속도 제어는 시스템 범위에 포함하지 않으며, 비전 추적과 로봇 제어가 이동 중인 대상에 대응합니다.
- 로봇 좌표, 감시 자세, Hand-Eye 변환, 힘·토크 임계값은 실제 장비와 작업 환경에 맞게 보정해야 합니다.
- 음성 인식은 외부 Whisper API를 사용하므로 네트워크와 API 키가 필요합니다. GUI 입력은 음성 기능과 독립적으로 사용할 수 있습니다.
- 비전과 제어를 서로 다른 컴퓨터에서 실행할 경우 시간 동기화와 동일한 `ROS_DOMAIN_ID` 설정이 필요합니다.

## 개선 방향

- 공구별 파지 성공률과 전체 작업 시간의 정량 평가 자동화
- 조명·가림·반사 조건을 확장한 데이터셋 구축 및 모델 경량화
- 컨베이어 속도 피드백을 결합한 추적·선행 위치 예측 고도화
- STT 로컬 추론 옵션을 추가해 외부 네트워크 의존성 완화
- 공구 종류와 파지 전략을 분리해 새로운 공구 등록 절차 단순화
- 카메라·로봇·그리퍼 상태를 포함한 통합 진단 및 로그 시각화

## 문서

- [실행 방식](docs/실행방식.md)
- [전체 계획](docs/전체%20계획.md)

## License

This project is licensed under the [MIT License](LICENSE).
