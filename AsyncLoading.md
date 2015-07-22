* DefaultEngine.ini에 아래를 넣으면 된다.

> [Core.System]<br/>
> AsyncLoadingThreadEnabled=True

를 넣으면 기본적으로 FAsyncLoadingThread::IsMultithreaded()가 true가 된다.
* FAsyncLoadingThread::IsMultithreaded()가 true 이여야 다른 쓰레드에서 로딩을 할 수 있는 것 같다. 이를 위해선 아래의 조건이 필요하다.
 * 위의 AsyncLoadingThreadEnabled가 true여야 한다.
 * WITH_EDITORONLY_DATA 가 0이어야 한다. WITH_EDITORONLY_DATA가 0이려면 에디터에서 선택된 뷰포트나 모바일 프리뷰로 실행하지 않고 실행 버튼으로 실행해야 된다.
* StreamableManager는 뭘까?
* [비동기 에셋 로딩 언리얼 문서](https://docs.unrealengine.com/latest/KOR/Programming/Assets/AsyncLoading/index.html)
* 랜드스케이프 패치 당 64개의 컴포넌트가 적당하다고 하는데.. [url](https://answers.unrealengine.com/questions/67378/how-to-use-fstreamlevelaction-function-and-load-le.html)
* Async Loading Time Limit 을 조정해 보는건 어떨까.. [url](https://forums.unrealengine.com/showthread.php?59258-Level-Streaming-setting-for-smooth-unload)