# Zombillions

실시간 액션 전투와 타워 디펜스를 결합한 Unity 팀 프로젝트입니다.  
플레이어는 캐릭터를 선택해 스킬 기반 전투를 수행하고, 낮/밤 사이클에 맞춰 자원 확보와 타워 배치를 병행하며 웨이브를 버텨야 합니다.

## 프로젝트 요약

- 장르: Action + Tower Defense + Survival
- 엔진: Unity 2022.3.62f3
- 언어: C#
- 씬 흐름: `Title -> CharacterSelect -> GameStage00`

## 포트폴리오 관점 핵심 포인트

1. **손맛 있는 전투 + 전략 운영의 동시 진행**
- 플레이어 직접 조작(이동/회전/공격/스킬)과 타워 건설/해체를 동시에 요구합니다.
- 근접형(`SwordMaster`)과 원거리형(`Gunslinger`) 캐릭터를 제공해 플레이 스타일 차이를 만들었습니다.

2. **대량 전투를 버티기 위한 풀링 최적화**
- 탄환은 `BulletSpawner` 큐 풀링으로 관리합니다.
- 적 유닛/HPBar는 `ObjectManager` 태그 기반 풀링으로 관리합니다.
- 웨이브에서 수백 단위 적 스폰을 처리할 때 런타임 생성/삭제 부담을 줄이도록 설계했습니다.

3. **스킬 시스템을 non-MonoBehaviour 구조로 분리**
- 스킬은 `SkillBase` 파생 일반 C# 객체로 `new` 생성합니다.
- 플레이어가 스킬 객체를 주입받아 쿨다운/사용 처리 공통화를 수행합니다.
- 캐릭터별 스킬 조합 확장이 쉽도록 구성했습니다.

4. **낮/밤 루프 기반 게임 템포 설계**
- `GlobalTime`이 낮/밤 전환과 웨이브 카운트를 관리합니다.
- 시간대 변화는 Observer 인터페이스(`ITimeObserver`)로 라이트/사운드/웨이브에 전달됩니다.
- 낮에는 골드 마인 스폰, 밤에는 적 압박이 강해지는 구조로 플레이 리듬을 설계했습니다.

## 주요 기능

### 1) 플레이어 전투

- 입력 처리: `WASD`, 우클릭 이동, 마우스 방향 회전, `Space` 기본공격, `1~4` 스킬
- 스킬 UI는 각 스킬 아이콘/쿨타임을 실시간 반영
- 플레이어 사망/부활 로직(리스폰 지점, 부활 타이머) 포함

관련 코드:
- [PlayerInputHandler.cs](Assets/Scripts/Player/PlayerInputHandler.cs)
- [PlayerBase.cs](Assets/Scripts/Player/PlayerBase.cs)
- [Gunslinger.cs](Assets/Scripts/Player/Gunslinger.cs)
- [SwordMaster.cs](Assets/Scripts/Player/SwordMaster.cs)
- [Player/Skill 폴더](Assets/Scripts/Player/Skill)

### 2) 타워 운영

- 타워 스포너 선택 후 `Q/W/E`로 공격/방어/트리거 타워 건설
- `K`로 선택 타워 제거
- `TowerData`(ScriptableObject) 기반으로 비용/공격력/사거리/관통 등 데이터 관리

관련 코드:
- [TowerManager.cs](Assets/Scripts/Tower/TowerManager.cs)
- [TowerSpawner.cs](Assets/Scripts/Tower/TowerSpawner.cs)
- [Tower.cs](Assets/Scripts/Tower/Tower.cs)
- [TowerData.cs](Assets/Scripts/Tower/TowerData.cs)

### 3) 웨이브 및 적 AI

- 웨이브별 적 타입/수량/스폰 주기를 데이터로 구성
- 적은 타겟 우선순위(타워/플레이어/HQ)에 따라 추적
- 사망 시 풀에 반환하고, 재스폰 시 상태 초기화

관련 코드:
- [EnemySpawner.cs](Assets/Scripts/Enemy/EnemySpawner.cs)
- [EnemyBase.cs](Assets/Scripts/Enemy/EnemyBase.cs)
- [ObjectManager.cs](Assets/Scripts/Enemy/ObjectManager.cs)
- [GameStage00.unity](Assets/Scenes/GameStage00.unity) (웨이브/풀 설정)

### 4) 자원 루프(골드)

- 골드 마인 오브젝트 풀링 스폰/회수
- 파괴 시 골드 지급 + 플로팅 텍스트 UI 출력
- 타워 건설 비용 시스템과 직접 연결

관련 코드:
- [GoldMineSpawner.cs](Assets/Scripts/Resource/GoldMineSpawner.cs)
- [GoldMine.cs](Assets/Scripts/Resource/GoldMine.cs)
- [GoldManager.cs](Assets/Scripts/Manager/GoldManager.cs)
- [GoldUI.cs](Assets/Scripts/UI/GoldUI.cs)

## 기술 하이라이트

- **Object Pooling**
  - `BulletSpawner`: 탄환 풀링
  - `ObjectManager`: 적/HPBar 풀링
  - `GoldMineSpawner`: 자원 오브젝트 풀링
- **Data-driven Design**
  - `TowerData` ScriptableObject
  - `EnemySpawner.Wave` 직렬화 설정
- **Pattern**
  - Singleton (`GameManager`, `ObjectManager`, `TowerManager`)
  - Observer (`ITimeObserver` + `GlobalTime`)
  - Strategy 성격의 스킬 객체 구성 (`SkillBase` 계층)

## 조작법

- 이동: `W A S D`
- 마우스 우클릭: 지면 클릭 이동
- 기본 공격: `Space`
- 스킬: `1 2 3 4`
- 카메라 고정/자유 토글: `Y`
- 카메라 줌: 마우스 휠
- 타워 건설 메뉴에서 건설: `Q W E`
- 선택 타워 제거: `K`

## 실행 방법

1. Unity Hub에서 본 프로젝트를 `Unity 2022.3.62f3`로 엽니다.
2. `Assets/Scenes/Title.unity` 실행 후 캐릭터 선택 화면으로 이동합니다.
3. 캐릭터 선택 후 게임 스테이지에서 웨이브를 플레이합니다.

## 프로젝트 구조 (핵심 폴더)

- `Assets/Scripts/Player` : 플레이어/스킬/입력
- `Assets/Scripts/Enemy` : 적 AI/웨이브/풀링
- `Assets/Scripts/Tower` : 타워 건설/전투
- `Assets/Scripts/Resource` : 자원(골드 마인) 루프
- `Assets/Scripts/Manager` : 게임 전역 시스템
- `Assets/Scripts/UI` : HUD/결과 UI
