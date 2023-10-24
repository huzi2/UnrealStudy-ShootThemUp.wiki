# UI

## 목차

- [타이틀과 맵 선택](#타이틀과-맵-선택)

- [메인 HUD](#메인-HUD)

- [일시정지](#일시정지)

- [결과창](#결과창)

---

## 타이틀과 맵 선택

- 메뉴 UI용 컨트롤러 사용과 게임 인스턴스를 통한 타이틀 구현과 맵을 선택해서 저장된 맵으로 이동하는 기능 구현

<details>
<summary>STUGameInstance.h</summary>

```c++
// 맵들의 정보는 GameInstance에서 관리
class SHOOTTHEMUP_API USTUGameInstance : public UGameInstance
{
...
	UPROPERTY(EditDefaultsOnly, Category = "Game", meta = (ToolTip = "Level names must be unique!"))
	TArray<FLevelData> LevelsData;
...
};
```

</details>

<details>
<summary>STUCoreTypes.h</summary>

```c++
// 맵 정보 구조체
struct FLevelData
{
	GENERATED_USTRUCT_BODY()

public:
	// 이동할 맵 이름
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "Game")
	FName LevelName = NAME_None;

	// UI에서 보일 이름
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "Game")
	FName LevelDisplayName = NAME_None;

	// UI에서 보일 썸네일
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "Game")
	UTexture2D* LevelThumb;
};

// 맵 버튼 눌렀을 때 실행할 델리게이트
DECLARE_MULTICAST_DELEGATE_OneParam(FOnLevelSelectedSignature, const FLevelData&);
```

</details>

<details>
<summary>STULevelItemWidget.h</summary>

```c++
// 맵 선택에서 맵 버튼 클래스
class SHOOTTHEMUP_API USTULevelItemWidget : public UUserWidget
{
...
protected:
	UPROPERTY(meta = (BindWidget))
	UButton* LevelSelectButton;

	UPROPERTY(meta = (BindWidget))
	UTextBlock* LevelNameTextBlock;

	UPROPERTY(meta = (BindWidget))
	UImage* LevelImage;

	UPROPERTY(meta = (BindWidget))
	UImage* FrameImage;

public:
	// 델리게이트 변수
	FOnLevelSelectedSignature OnLevelSelected;

private:
	// 맵 정보
	FLevelData LevelData;
};
```

</details>

<details>
<summary>STULevelItemWidget.cpp</summary>

```c++
// 맵 정보를 세팅한다. 맵 정보는 GameInstance에 저장되어있음
void USTULevelItemWidget::SetLevelData(const FLevelData& Data)
{
	LevelData = Data;

	if (LevelNameTextBlock)
	{
		LevelNameTextBlock->SetText(FText::FromName(Data.LevelDisplayName));
	}
	if (LevelImage)
	{
		LevelImage->SetBrushFromTexture(Data.LevelThumb);
	}
}

// 버튼을 누르면 델리게이트 Broadcast
void USTULevelItemWidget::OnLevelItemClicked()
{
	OnLevelSelected.Broadcast(LevelData);
}

// 버튼 위에 마우스를 올리면 프레임 이미지가 보이도록
void USTULevelItemWidget::OnLevelItemHovered()
{
	if (FrameImage)
	{
		FrameImage->SetVisibility(ESlateVisibility::Visible);
	}
}

void USTULevelItemWidget::OnLevelItemUnhovered()
{
	if (FrameImage)
	{
		FrameImage->SetVisibility(ESlateVisibility::Hidden);
	}
}

// 선택된 버튼은 빨갛게 표시
void USTULevelItemWidget::SetSelected(const bool bIsSelected)
{
	if (LevelImage)
	{
		LevelImage->SetColorAndOpacity(bIsSelected ? FLinearColor::Red : FLinearColor::White);
	}
}
```

</details>

<details>
<summary>Image</summary>

<img width="167" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/c863fd91-ccc5-4d87-a7a1-9c6b23c15742">
<img width="222" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/05e0c878-01dc-4d20-ac8f-92744c95b9bb">

- 맵 버튼 UI

</details>

<details>
<summary>STUMenuWidget.h</summary>

```c++
// 메뉴 위젯 클래스
class SHOOTTHEMUP_API USTUMenuWidget : public USTUBaseWidget
{
...
protected:
	UPROPERTY(meta = (BindWidget))
	UButton* StartGameButton;

	UPROPERTY(meta = (BindWidget))
	UButton* QuitGameButton;

	UPROPERTY(meta = (BindWidget))
	UHorizontalBox* LevelItemsBox;

	// 페이드 아웃하면서 사라지는 위젯 애니메이션
	UPROPERTY(meta = (BindWidgetAnim), Transient)
	UWidgetAnimation* HideAnimation;

	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "UI")
	TSubclassOf<UUserWidget> LevelItemWidgetClass;

	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "Sound")
	USoundCue* StartGameSound;

private:
	// 맵 정보를 TArray로 저장
	UPROPERTY()
	TArray<USTULevelItemWidget*> LevelItemWidgets;
};
```

</details>

<details>
<summary>STUMenuWidget.cpp</summary>

```c++
// GameInstance에서 맵 정보를 읽어서 맵 버튼과 LevelItemWidgets에 맵 정보를 저장
void USTUMenuWidget::InitLevelItems()
{
	USTUGameInstance* GameInstance = GetSTUGameInstance();
	if (!GameInstance) return;

	checkf(GameInstance->GetLevelsData().Num() != 0, TEXT("Levels data must not be empty!"));

	if (!LevelItemsBox) return;

	LevelItemsBox->ClearChildren();

	for (const FLevelData& LevelData : GameInstance->GetLevelsData())
	{
		USTULevelItemWidget* LevelItemWidget = CreateWidget<USTULevelItemWidget>(GetWorld(), LevelItemWidgetClass);
		if (!LevelItemWidget) continue;

		LevelItemWidget->SetLevelData(LevelData);
		LevelItemWidget->OnLevelSelected.AddUObject(this, &USTUMenuWidget::OnLevelSelected);

		LevelItemsBox->AddChild(LevelItemWidget);
		LevelItemWidgets.Add(LevelItemWidget);
	}

	if (GameInstance->GetStartupLevel().LevelName.IsNone())
	{
		OnLevelSelected(GameInstance->GetLevelsData()[0]);
	}
	else
	{
		OnLevelSelected(GameInstance->GetStartupLevel());
	}
}

// 맵을 선택한 상태. 이 상태에서 게임 시작 버튼을 눌러야 이동
void USTUMenuWidget::OnLevelSelected(const FLevelData& Data)
{
	USTUGameInstance* GameInstance = GetSTUGameInstance();
	if (!GameInstance) return;

	GameInstance->SetStartupLevel(Data);

	for (USTULevelItemWidget* LevelItemWidget : LevelItemWidgets)
	{
		if (LevelItemWidget)
		{
			const bool bIsSelected = Data.LevelName == LevelItemWidget->GetLevelData().LevelName;
			LevelItemWidget->SetSelected(bIsSelected);
		}
	}
}

// 게임 시작 버튼을 누르면 위젯 애니메이션과 사운드 재생
void USTUMenuWidget::OnStartGame()
{
	PlayAnimation(HideAnimation);

	if (GetWorld() && StartGameSound)
	{
		UGameplayStatics::PlaySound2D(GetWorld(), StartGameSound);
	}
}

// 위젯 애니메이션이 끝났을 때 선택한 맵으로 이동한다.
void USTUMenuWidget::OnAnimationFinished_Implementation(const UWidgetAnimation* Animation)
{
	if (Animation != HideAnimation) return;

	USTUGameInstance* GameInstance = GetSTUGameInstance();
	if (!GameInstance) return;

	UGameplayStatics::OpenLevel(this, GameInstance->GetStartupLevel().LevelName);
}

// 게임 종료
void USTUMenuWidget::OnQuitGame()
{
	UKismetSystemLibrary::QuitGame(this, GetOwningPlayer(), EQuitPreference::Quit, true);
}
```

</details>

<details>
<summary>Image</summary>

<img width="975" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/3f8c04b7-a700-47d0-97d9-b40c3ee80d73">
<img width="175" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/9e1a73c3-46cd-43d1-b103-f6abf20d7453">

- 타이틀 메뉴 UI

<img width="1440" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/d8898590-a6d7-487c-aa17-27df22f073b4">

- 게임 시작할 때는 페이드 인하면서 나오는 ShowAnimation

<img width="1069" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/c285f73a-209f-40aa-bd77-b967478fa2bc">
<img width="620" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/8dd3f8b9-bfc0-4f6c-b01d-debe694aa290">

- 게임 시작을 누르면 배경은 페이드 아웃하고 LOADING 글자를 띄우는 HideAnimation. 애니메이션이 끝나면 맵 이동

</details>

<details>
<summary>STUMenuHUD.h</summary>

```c++
// 타이틀에서 사용할 HUD 클래스
class SHOOTTHEMUP_API ASTUMenuHUD : public AHUD
{
...
protected:
	// 위에서 만든 메뉴 클래스를 사용
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "UI")
	TSubclassOf<UUserWidget> MenuWidgetClass;
};
```

</details>

<details>
<summary>STUMenuHUD.cpp</summary>

```c++
// 뷰포트에 위젯을 연결
void ASTUMenuHUD::BeginPlay()
{
	Super::BeginPlay();

	if (MenuWidgetClass)
	{
		USTUBaseWidget* MenuWidget = CreateWidget<USTUBaseWidget>(GetWorld(), MenuWidgetClass);
		if (MenuWidget)
		{
			MenuWidget->AddToViewport();
			MenuWidget->Show();
		}
	}
}
```

</details>

<details>
<summary>STUMenuPlayerController.cpp</summary>

```c++
// 메뉴에서 사용할 플레이어 컨트롤러. FInputModeUIOnly와 마우스 커서 사용
void ASTUMenuPlayerController::BeginPlay()
{
	Super::BeginPlay();

	SetInputMode(FInputModeUIOnly());
	bShowMouseCursor = true;
}
```

</details>

<details>
<summary>STUMenuGameModeBase.cpp</summary>

```c++
// 메뉴에서 사용할 GameMode. 위에서 만든 플레이어 컨트롤러와 HUD 클래스를 사용
ASTUMenuGameModeBase::ASTUMenuGameModeBase()
{
	PlayerControllerClass = ASTUMenuPlayerController::StaticClass();
	HUDClass = ASTUMenuHUD::StaticClass();
}
```

</details>

<details>
<summary>Result</summary>

<img width="1508" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/e77d5c38-2d8d-4660-bc16-f66b8b7db419">
<img width="1514" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/7a82f9df-74a8-43cb-ab35-da315043ec93">

</details>

---

## 메인 HUD

- 게임하면서 보일 HUD의 구성

- 메인 HUD는 3가지의 위젯(게임 위젯, 일시정지 위젯, 게임 오버(결과창) 위젯)을 스위칭하는 구조로 만듦

<details>
<summary>STUCoreTypes.h</summary>

```c++
// 메인 HUD의 상태를 Enum으로 구분
enum class ESTUMatchState : uint8
{
	WatingToStart = 0,
	InProgress,
	Pause,
	GameOver
};

// 메인 HUD의 스위칭이 발생했을 때 사용할 델리게이트
DECLARE_MULTICAST_DELEGATE_OneParam(FOnMatchStateChangedSignature, ESTUMatchState);
```

</details>

<details>
<summary>STUGameHUD.h</summary>

```c++
class SHOOTTHEMUP_API ASTUGameHUD : public AHUD
{
...
protected:
	// 게임을 진행하면서 보일 게임 위젯 클래스
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "UI")
	TSubclassOf<UUserWidget> PlayerHUDWidgetClass;

	// 게임을 일시정지했을 때 보일 일시정지 위젯 클래스
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "UI")
	TSubclassOf<UUserWidget> PauseWidgetClass;

	// 게임이 끝났을 때 띄울 게임 오버 위젯 클래스
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "UI")
	TSubclassOf<UUserWidget> GameOverWidgetClass;

private:
	// Map에 저장해서 ESTUMatchState Enum에 따라 체인지
	UPROPERTY()
	TMap<ESTUMatchState, USTUBaseWidget*> GameWidgets;

	// 현재 실행 중인 위젯에 대한 포인터
	UPROPERTY()
	USTUBaseWidget* CurrentWidget;
};
```

</details>

<details>
<summary>STUGameHUD.cpp</summary>

```c++
// 설정한 위젯들을 GameWidgets Map에 저장해서 관리한다. 
void ASTUGameHUD::BeginPlay()
{
	Super::BeginPlay();

	GameWidgets.Add(ESTUMatchState::InProgress, CreateWidget<USTUBaseWidget>(GetWorld(), PlayerHUDWidgetClass));
	GameWidgets.Add(ESTUMatchState::Pause, CreateWidget<USTUBaseWidget>(GetWorld(), PauseWidgetClass));
	GameWidgets.Add(ESTUMatchState::GameOver, CreateWidget<USTUBaseWidget>(GetWorld(), GameOverWidgetClass));

	for (auto GameWidgetPair : GameWidgets)
	{
		UUserWidget* GameWidget = GameWidgetPair.Value;
		if (GameWidget)
		{
			GameWidget->AddToViewport();
			GameWidget->SetVisibility(ESlateVisibility::Hidden);
		}
	}

	if (GetWorld())
	{
		// 위젯이 스위칭됬을 때 OnMatchStateChanged() 함수가 호출되도록 한다.
		ASTUGameModeBase* GameMode = Cast<ASTUGameModeBase>(GetWorld()->GetAuthGameMode());
		if (GameMode)
		{
			GameMode->OnMatchStateChangedSignature.AddUObject(this, &ASTUGameHUD::OnMatchStateChanged);
		}
	}
}

// 위젯이 스위칭됬을 때 사용
void ASTUGameHUD::OnMatchStateChanged(const ESTUMatchState State)
{
	// 현재 위젯은 가린다.
	if (CurrentWidget)
	{
		CurrentWidget->SetVisibility(ESlateVisibility::Hidden);
	}

	// 위젯을 스위칭
	if (GameWidgets.Contains(State))
	{
		CurrentWidget = GameWidgets[State];
	}

	// 스위칭한 위젯을 표시한다.
	if (CurrentWidget)
	{
		CurrentWidget->SetVisibility(ESlateVisibility::Visible);
		CurrentWidget->Show();
	}

	UE_LOG(LogSTUGameHUD, Display, TEXT("Match state changed : %s"), *UEnum::GetValueAsString(State));
}
```

</details>

<details>
<summary>STUGameModeBase.cpp</summary>

```c++
// GameMode를 통해서 위젯을 스위칭한다. 스위칭할 때 델리게이트를 Broadcast
void ASTUGameModeBase::SetMatchState(const ESTUMatchState State)
{
	if (MatchState == State) return;

	MatchState = State;
	OnMatchStateChangedSignature.Broadcast(MatchState);
}
```

</details>

<details>
<summary>Result</summary>

<img width="1502" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/46f3eedf-700a-4da3-b852-da2dda38af9a">

- 게임을 진행하면서 보일 게임 UI

<img width="1504" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/a2a38797-b8cf-4669-89d8-78be2c3659fb">

- 게임을 일시정지했을 때 보일 일시정지 UI

<img width="1503" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/07cf0324-9a08-426b-bc3b-fb35c006f81e">

- 게임이 끝났을 때 띄울 게임 오버 UI

</details>

---

## 일시정지

- 게임 중에 게임을 멈추고 일시정지 메뉴를 여는 것 구현

<details>
<summary>STUGoToMenuWidget.h</summary>

```c++
// 메뉴로 갈 수 있는 버튼 위젯 클래
class SHOOTTHEMUP_API USTUGoToMenuWidget : public UUserWidget
{
	GENERATED_BODY()
	
private:
	virtual void NativeOnInitialized() final;

private:
	UFUNCTION()
	void OnToToMenu();

protected:
	UPROPERTY(meta = (BindWidget))
	UButton* GoToMenuButton;
};
```

</details>

<details>
<summary>STUGoToMenuWidget.cpp</summary>

```c++
// 메뉴 버튼을 누르면 메뉴 레벨로 이동
void USTUGoToMenuWidget::OnToToMenu()
{
	if (!GetWorld()) return;

	USTUGameInstance* GameInstance = GetWorld()->GetGameInstance<USTUGameInstance>();
	if (!GameInstance) return;

	if (GameInstance->GetMenuLevelName().IsNone())
	{
		UE_LOG(LogSTUGoToMenuWidget, Error, TEXT("Menu level name is NONE"));
		return;
	}

	// 메뉴 레벨 정보는 GameInstance에 있다.
	UGameplayStatics::OpenLevel(this, GameInstance->GetMenuLevelName());
}
```

</details>

<details>
<summary>Image</summary>

<img width="177" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/85716f87-0115-4f27-82ee-456a16724a13">
<img width="167" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/4b57a8ad-d38b-4d1a-9dc9-e07293c0a155">

- 메뉴 버튼 UI

- 일시 정지 외에도 게임 결과 창에서도 사용하기에 따로 만들었다.

</details>

<details>
<summary>STUPauseWidget.h</summary>

```c++
// 일시정지 위젯 클래스
class SHOOTTHEMUP_API USTUPauseWidget : public USTUBaseWidget
{
	GENERATED_BODY()
	
private:
	virtual void NativeOnInitialized() final;

private:
	UFUNCTION()
	void OnClearPause();

protected:
	UPROPERTY(meta = (BindWidget))
	UButton* ClearPauseButton;
};
```

</details>

<details>
<summary>STUPauseWidget.cpp</summary>

```c++
// 컨티뉴 눌렀을 때 일시정지 해제
void USTUPauseWidget::OnClearPause()
{
	if (!GetWorld() || !GetWorld()->GetAuthGameMode()) return;

	GetWorld()->GetAuthGameMode()->ClearPause();
}
```

</details>

<details>
<summary>Image</summary>

<img width="435" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/6b8ca54b-ada4-4fb4-b7ae-f4132aff7f0b">
<img width="178" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/ea96f25f-c377-459a-9257-6b7183f54eba">

- 일시 정지 메뉴 UI

</details>

<details>
<summary>STUPlayerController.cpp</summary>

```c++
// 플레이어가 P 키를 누르면 일시정지 요청
void ASTUPlayerController::OnPauseGame()
{
	if (!GetWorld() || !GetWorld()->GetAuthGameMode()) return;

	GetWorld()->GetAuthGameMode()->SetPause(this);
}
```

</details>

<details>
<summary>STUGameModeBase.cpp</summary>

```c++
// 게임 일시정지는 GameMode의 SetPause() 함수로 수행
bool ASTUGameModeBase::SetPause(APlayerController* PC, FCanUnpause CanUnpauseDelegate)
{
	const bool bPauseSet = Super::SetPause(PC, CanUnpauseDelegate);

	if (bPauseSet)
	{
		// 모든 사격을 멈춘다.
		StopAllFire();
		SetMatchState(ESTUMatchState::Pause);
	}
	return bPauseSet;
}
```

</details>

<details>
<summary>Result</summary>

<img width="1085" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/f602ddef-f268-4bd5-ae79-7689801cf924">

- 일시정지 배경은 BackgroundBur의 블러 강도를 조절해서 흐릿하게

</details>

---

## 결과창

- 게임이 끝나고 게임 결과를 표시하는 결과창 구현

<details>
<summary>STUPlayerStatRowWidget.h</summary>

```c++
// 결과창에 표시할 플레이어 / 유저의 데이터
class SHOOTTHEMUP_API USTUPlayerStatRowWidget : public UUserWidget
{
...
protected:
	UPROPERTY(meta = (BindWidget))
	UTextBlock* PlayerNameTextBlock;

	UPROPERTY(meta = (BindWidget))
	UTextBlock* KillsTextBlock;

	UPROPERTY(meta = (BindWidget))
	UTextBlock* DeathsTextBlock;

	UPROPERTY(meta = (BindWidget))
	UTextBlock* TeamTextBlock;

	UPROPERTY(meta = (BindWidget))
	UImage* PlayerIndicatorImage;

	UPROPERTY(meta = (BindWidget))
	UImage* TeamImage;
};
```

</details>

<details>
<summary>Image</summary>

<img width="543" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/7cb7e602-cb1c-428b-8db5-6df0694762b2">
<img width="225" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/9c3dc168-12c8-4e66-9d6b-429b05156995">

- 플레이어 / 봇 정보. 이름, 킬 수, 데스 수, 팀 정보를 표시

</details>

<details>
<summary>STUGameOverWidget.h</summary>

```c++
// 게임 오버 위젯 클래스
class SHOOTTHEMUP_API USTUGameOverWidget : public USTUBaseWidget
{
...
protected:
	UPROPERTY(meta = (BindWidget))
	UVerticalBox* PlayerStatBox;

	UPROPERTY(meta = (BindWidget))
	UButton* ResetLevelButton;

	// 플레이어와 봇들의 결과 정보
	UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "UI")
	TSubclassOf<UUserWidget> PlayerStatRowWidgetClass;
};
```

</details>

<details>
<summary>STUGameOverWidget.cpp</summary>

```c++
// 리셋 레벨 버튼을 눌렀을 때 현재 레벨을 다시 연다.
void USTUGameOverWidget::OnResetLevel()
{
	const FString CurrentLevelName = UGameplayStatics::GetCurrentLevelName(this);
	UGameplayStatics::OpenLevel(this, FName(CurrentLevelName));
}
// PlayerState에서 데이터를 읽어서 결과 정보에 반영
void USTUGameOverWidget::UpdatePlayersStat()
{
	if (!GetWorld() || !PlayerStatBox) return;

	PlayerStatBox->ClearChildren();

	for (auto It = GetWorld()->GetControllerIterator(); It; ++It)
	{
		AController* Controller = It->Get();
		if (!Controller) continue;

		ASTUPlayerState* PlayerState = Cast<ASTUPlayerState>(Controller->PlayerState);
		if (!PlayerState) continue;

		USTUPlayerStatRowWidget* PlayerStatRowWidget = CreateWidget<USTUPlayerStatRowWidget>(GetWorld(), PlayerStatRowWidgetClass);
		if (!PlayerStatRowWidget) continue;

		PlayerStatRowWidget->SetPlayerName(FText::FromString(PlayerState->GetPlayerName()));
		PlayerStatRowWidget->SetKills(STUUtils::TextFromInt(PlayerState->GetKillsNum()));
		PlayerStatRowWidget->SetDeaths(STUUtils::TextFromInt(PlayerState->GetDeathsNum()));
		PlayerStatRowWidget->SetTeam(STUUtils::TextFromInt(PlayerState->GetTeamID()));
		PlayerStatRowWidget->SetPlayerIndicatorVisibility(Controller->IsPlayerController());
		PlayerStatRowWidget->SetTeamColor(PlayerState->GetTeamColor());

		PlayerStatBox->AddChild(PlayerStatRowWidget);
	}
}
```

</details>

<details>
<summary>Image</summary>

<img width="544" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/5a355713-c741-4f3e-9617-c5d11a373747">
<img width="229" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/59ee8e2d-4926-4be5-8e23-60035d70b803">

- 게임 결과창 UI

</details>

<details>
<summary>STUGameModeBase.cpp</summary>

```c++
// 라운드 타이머에서 라운드를 넘어서 타이머가 끝나면 게임 오버
void ASTUGameModeBase::GameTimerUpdate()
{
	if (--RoundCountDown == 0)
	{
		GetWorldTimerManager().ClearTimer(GamdRoundTimerHandle);

		if (CurrentRound + 1 <= GameData.RoundsNum)
		{
			++CurrentRound;
			ResetPlayers();
			StartRound();
		}
		else
		{
			GameOver();
		}
	}
}

// 게임이 끝나면 모든 캐릭터를 정지시키고 게임 오버 위젯으로 스위칭
void ASTUGameModeBase::GameOver()
{
	UE_LOG(LogSTUGameModeBase, Display, TEXT("---------- GAME OVER ----------"));
	LogPlayerInfo();

	for (APawn* Pawn : TActorRange<APawn>(GetWorld()))
	{
		if (Pawn)
		{
			Pawn->TurnOff();
			Pawn->DisableInput(nullptr);
		}
	}

	SetMatchState(ESTUMatchState::GameOver);
}
```

</details>

<details>
<summary>Result</summary>

<img width="938" alt="image" src="https://github.com/huzi2/UnrealStudy-ShootThemUp/assets/31639085/bdef29cf-f5a4-414d-9581-24bb9fa601ef">

</details>

---