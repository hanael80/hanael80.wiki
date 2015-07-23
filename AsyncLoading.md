* DefaultEngine.ini에 아래를 넣으면 된다.

> [Core.System]<br/>
> AsyncLoadingThreadEnabled=True

를 넣으면 기본적으로 FAsyncLoadingThread::IsMultithreaded()가 true가 된다.
* FAsyncLoadingThread::IsMultithreaded()가 true 이여야 다른 쓰레드에서 로딩을 할 수 있는 것 같다. 이를 위해선 아래의 조건이 필요하다.
 * 위의 AsyncLoadingThreadEnabled가 true여야 한다.
 * WITH_EDITORONLY_DATA 가 0이어야 한다. WITH_EDITORONLY_DATA가 0이려면 에디터에서 선택된 뷰포트나 모바일 프리뷰로 실행하지 않고 실행 버튼으로 실행해야 된다.
* StreamableManager
 * 이상하게 RequestAyncLoad를 호출하면 함수 안에서 바로 완료 콜백이 호출돼 버린다. 뭐지?
```cpp
FStringAssetReference StringAssetReference;
StringAssetReference.AssetLongPathname = ResourcePath;
TAssetPtr< ACharacterBase > AssetPtr;
AssetPtr = StringAssetReference;
AssetPtrArray.Add( AssetPtr );
FStreamableDelegate StreamableDelegate =
	FStreamableDelegate::CreateUObject( this, &UObjectManager::OnAsyncLoaded );
StreamableManager.RequestAsyncLoad( StringAssetReference, StreamableDelegate );
```

* [비동기 에셋 로딩 언리얼 문서](https://docs.unrealengine.com/latest/KOR/Programming/Assets/AsyncLoading/index.html)
* 랜드스케이프 패치 당 64개의 컴포넌트가 적당하다고 하는데.. [url](https://answers.unrealengine.com/questions/67378/how-to-use-fstreamlevelaction-function-and-load-le.html)
* Async Loading Time Limit 을 조정해 보는건 어떨까.. [url](https://forums.unrealengine.com/showthread.php?59258-Level-Streaming-setting-for-smooth-unload)
* [UNREAL SUMMIT 2015 - UE4 tools for open world games](http://www.unrealsummit.co.kr/pdf/%EB%84%93%EC%9D%80%20%EC%98%A4%ED%94%88%20%EC%9B%94%EB%93%9C%20%EB%A0%88%EB%B2%A8%20%EA%B2%8C%EC%9E%84%EC%9D%84%20%EC%9C%84%ED%95%9C%20%EA%B8%B0%EB%8A%A5%EB%93%A4_Dmitriy%20Dyomin.pdf)
* FStreamLevelAction::ActivateLevel()
 * bLoading == true : 로딩
 * bLoading == false : 언로딩
