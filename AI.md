# AI

## 목차

- [AI 구현](#AI-구현)

- [AI 퍼셉션](#AI-퍼셉션)

- [인바이런먼트 쿼리 시스템](#인바이런먼트-쿼리-시스템)

---

## AI 구현

- ShootThemUp에서 적과 아군 AI 캐릭터의 구현 설명

1. 봇 캐릭터는 GameMode에서 지정한 캐릭터의 수 - 1(플레이어)만큼 생성한다.

2. 생성할 때 적, 아군, 적 순으로 번갈아가면서 생성한다. 4일 경우 2:2 게임이 된다.

3. 게임이 시작할 때 봇들은 AI 컨트롤러를 얻으면서 플레이어 스타트 위치에서 생성된다.

4. 라운드가 재시작할 때는 RestartPlayer() 함수로 초기화한다.

5. 봇들은 4가지의 상태를 가지며, 상태와 상관없이 서비스를 통해서 지속적으로 타겟을 대상으로 사격하거나, 더 나은 타겟(가깝거나 자신을 때린 타겟)을 AI 퍼셉션을 통해서 찾는다.(비헤이비어 트리 사용)

    1. 체력이 60%보다 낮아지면 EQS 쿼리를 통해 가장 높은 점수(보이고, 가깝고, 도달할 수 있는)를 가지는 체력 아이템으로 이동한다.

    2. 탄약이 부족한 상태면 EQS 쿼리를 통해 위와 같은 조건으로 높은 점수의 탄약 아이템으로 이동한다.

    3. 타겟이 있는 상태면 서비스를 통해 3초마다 80% 확률로 무기를 교체하며, EQS 쿼리를 통해 타겟의 주변 위치로 랜덤하게 이동한다.

    4. 타겟이 없는 상태면 EQS 쿼리를 통해 400거리 내의 랜덤 위치로 이동한다.

6. 죽으면 AI 컨트롤러를 중단시킨다.

7. 리스폰 컴포넌트를 통해서 GameMode에서 지정한 리스폰 타임만큼 지나면 RestartPlayer()로 다시 초기화시킨다.

<details>
<summary>STUGameModeBase.cpp</summary>

```c++
// 게임이 시작될 때 봇들을 스폰
void ASTUGameModeBase::SpawnBots()
{
	if (!GetWorld()) return;

	// GameData.PlayersNum - 1(플레이어)만큼 봇을 생성
	const int32 Num = GameData.PlayersNum - 1;
	for (int32 i = 0; i < Num; ++i)
	{
		FActorSpawnParameters SpawnInfo;
		SpawnInfo.SpawnCollisionHandlingOverride = ESpawnActorCollisionHandlingMethod::AlwaysSpawn;

		AAIController* STUAIController = GetWorld()->SpawnActor<AAIController>(AIControllerClass, SpawnInfo);
		RestartPlayer(STUAIController);
	}
}

// 라운드 재시작할 때 컨트롤러 초기화
void ASTUGameModeBase::ResetOnePlayer(AController* Controller)
{
	if (Controller && Controller->GetPawn())
	{
		Controller->GetPawn()->Reset();
	}

	RestartPlayer(Controller);
	SetPlayerColor(Controller);
}

// 봇이 죽으면 리스폰 수행
void ASTUGameModeBase::Killed(AController* KillerController, AController* VictimController)
{
	ASTUPlayerState* KillerPlayerState = KillerController ? Cast<ASTUPlayerState>(KillerController->PlayerState) : nullptr;
	ASTUPlayerState* VictimPlayerState = VictimController ? Cast<ASTUPlayerState>(VictimController->PlayerState) : nullptr;

	if (KillerPlayerState)
	{
		KillerPlayerState->AddKill();
	}

	if (VictimPlayerState)
	{
		VictimPlayerState->AddDeath();
	}

	StartRespawn(VictimController);
}

void ASTUGameModeBase::RespawnRequest(AController* Controller)
{
	ResetOnePlayer(Controller);
}
```

</details>

<details>
<summary>STUAICharacter.cpp</summary>

```c++
// 봇이 죽으면 AI 컨트롤러를 중단
void ASTUAICharacter::OnDeath()
{
	Super::OnDeath();

	AAIController* STUController = Cast<AAIController>(Controller);
	if (STUController && STUController->BrainComponent)
	{
		STUController->BrainComponent->Cleanup();
	}
}
```

</details>

<details>
<summary>STURespawnComponent.cpp</summary>

```c++
// 봇이 죽으면 리스폰 컴포넌트를 통해서 리스폰 수행
void USTURespawnComponent::Respawn(const int32 RespawnTime)
{
	if (!GetWorld()) return;

	RespawnCountDown = RespawnTime;
	GetWorld()->GetTimerManager().SetTimer(RespawnTimerHandle, this, &USTURespawnComponent::RespawnTimerUpdate, 1.f, true);
}

// 타이머가 끝나면 GameMode에게 리스폰 요청
void USTURespawnComponent::RespawnTimerUpdate()
{
	if (--RespawnCountDown == 0)
	{
		if (!GetWorld()) return;

		GetWorld()->GetTimerManager().ClearTimer(RespawnTimerHandle);

		ASTUGameModeBase* GameMode = Cast<ASTUGameModeBase>(GetWorld()->GetAuthGameMode());
		if (!GameMode) return;

		GameMode->RespawnRequest(Cast<AController>(GetOwner()));
	}
}
```

</details>

<details>
<summary>Image</summary>

<img width="1379" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/528794e1-f2d8-42a4-9e2d-5a30183efdf9">

- 비헤이비어 트리. 4가지 상태로 분기된다.

</details>

---

## AI 퍼셉션

- PawnSensingComponent보다 더 많은 감각(냄새, 데미지)를 부여하고 환경을 이해하는 기능이 더 추가된 감각 부여 기능

- AI 액터에게 시각으로 타겟을 포착하는 기능과 데미지를 입었을 때 데미지를 준 액터도 타겟으로 포착하는 기능 구현

<details>
<summary>STUAIController.h</summary>

```c++
// AI 컨트롤러에 AI 퍼셉션 컴포넌트 추가
class SHOOTTHEMUP_API ASTUAIController : public AAIController
{
...
	UPROPERTY(VisibleAnywhere, BlueprintReadWrite, Category = "Components")
	USTUAIPerceptionComponent* STUAIPerceptionComponent;
...
};
```

</details>

<details>
<summary>STUAIPerceptionComponent.cpp</summary>

```c++
// 가장 가까운 적을 우선시하고, 보이는 적이 없을 때 데미지를 입힌 적이 있다면 해당 타겟을 대상으로 한다.
AActor* USTUAIPerceptionComponent::GetClosetEnemy() const
{
    TArray<AActor*> PercieveActors;

    // UAISense_Sight로 보이는 액터들을 대상으로 가져온다.
    GetCurrentlyPerceivedActors(UAISense_Sight::StaticClass(), PercieveActors);
    if (PercieveActors.Num() == 0)
    {
        // 만약 보이는 액터가 없는 상황에서 UAISense_Damage로 데미지를 입힌 타겟이 있다면, 대상으로 가져온다.
        GetCurrentlyPerceivedActors(UAISense_Damage::StaticClass(), PercieveActors);
        if (PercieveActors.Num() == 0) return nullptr;
    }

...

    float BestDistance = MAX_FLT;
    AActor* BestPawn = nullptr;

    for (AActor* PercieveActor : PercieveActors)
    {
        USTUHealthComponent* HealthComponent = STUUtils::GetSTUPlayerComponent<USTUHealthComponent>(PercieveActor);

        APawn* PercievePawn = Cast<APawn>(PercieveActor);
        const bool bAreEnemies = PercievePawn && STUUtils::AreEnemies(Controller, PercievePawn->Controller);

        // 죽지 않은 상태이면서, 적인 대상을 타겟으로 한다.
        if (HealthComponent && !HealthComponent->IsDead() && bAreEnemies)
        {
            const float CurrentDistance = (PercieveActor->GetActorLocation() - Pawn->GetActorLocation()).Size();
            // 가장 가까운 타겟이 우선 타겟
            if (CurrentDistance < BestDistance)
            {
                BestDistance = CurrentDistance;
                BestPawn = PercieveActor;
            }
        }
    }

    return BestPawn;
}
```

</details>

<details>
<summary>STUFindEnemyService.cpp</summary>

```c++
// 위 AI 퍼셉션은 STUFindEnemyService 서비스를 통해서 작동하며, 얻어온 타겟은 블랙보드에 저장한다.
void USTUFindEnemyService::TickNode(UBehaviorTreeComponent& OwnerComp, uint8* NodeMemory, float DeltaSeconds)
{
...
	USTUAIPerceptionComponent* PerceptionComponent = STUUtils::GetSTUPlayerComponent<USTUAIPerceptionComponent>(Controller);
	if (!PerceptionComponent) return;

	// AI 퍼셉션으로 얻어온 타겟을 블랙보드에 저장
	Blackboard->SetValueAsObject(EnemyActorKey.SelectedKeyName, PerceptionComponent->GetClosetEnemy());
}
```

</details>

<details>
<summary>STUHealthComponent.cpp</summary>

```c++
// 체력 컴포넌트에서 데미지를 입었을 때 데미지를 입힌 타겟을 UAISense_Damage에 전달한다.
void USTUHealthComponent::ReportDamageEvent(const float Damage, AController* InstigatedBy)
{
	if (!GetWorld() || !InstigatedBy || !GetOwner() || !InstigatedBy->GetPawn()) return;

	UAISense_Damage::ReportDamageEvent(GetWorld(), GetOwner(), InstigatedBy->GetPawn(), Damage, InstigatedBy->GetPawn()->GetActorLocation(), GetOwner()->GetActorLocation());
}
```

</details>

<details>
<summary>Image</summary>

<img width="463" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/6ebe63d5-f2bc-4853-bf96-9eebc6f44999">

- AI 퍼셉션 설정. AISense_Sight(시각)과 AISense_Damage(데미지) 사용

<img width="444" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/8428bacf-1e8f-43bb-a536-9dafb321a1ef">

- 게임 내에서 시야의 범위를 디버깅할 수 있다.

</details>

---

## 인바이런먼트 쿼리 시스템

- 주변 환경으로부터 데이터를 수집해서 그것을 토대로 AI의 행동을 제어하는 시스템

- 체력이 낮은 상태에서는 주변의 체력 아이템으로, 탄약이 없는 상태에서 주변의 탄약 아이템으로 이동하도록 구현

---