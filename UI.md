# UI

## 목차

- [타이틀과 맵 선택](#타이틀과-맵-선택)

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

---

## 일시정지

- 게임 중에 게임을 멈추고 일시정지 메뉴를 여는 것 구현

---

## 결과창

- 게임이 끝나고 게임 결과를 표시하는 결과창 구현

---