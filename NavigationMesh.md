* 네비게이션 메쉬를 이용한 테이블 참조 방식은 노아에서도 사용했던 방식인듯 하다.
* A* 알고리즘과 더불어 D* 라는 것도 있나 보다.
* 참고 사이트 
	* [cell](https://gurubehc.wordpress.com/2013/12/)
	* [astart](https://gurubehc.wordpress.com/2013/12/08/astar/)
	* [초보자를 위한 A* 알고리즘 (기초개념 설명 및 소스) 인공지능…](http://egloos.zum.com/voova/v/67955)
	* [테이블 참조 방식](http://www.gpgstudy.com/forum/viewtopic.php?t=5230)
	* [aimaster-LandMaster](http://www.aimaster.com/)
	* [길찾기 코드](http://mantdu.tistory.com/747)
	* [A* & D* 알고리즘](http://airkims.tistory.com/51)
	* [recastnavigation](https://code.google.com/p/recastnavigation/)
	* [언리얼 네비게이션 컴포넌트](https://docs.unrealengine.com/latest/INT/Engine/Components/Navigation/index.html)
	* [언리얼 네비메쉬 예제](https://docs.unrealengine.com/latest/INT/Resources/ContentExamples/NavMesh/index.html)

* 언리얼 
	* UPathFollowingComponent::UpdatePathSegment 에서 틱에 따라 실제 이동을 하는 듯
	* MovementComponent와 Controller의 관게는 뭘까?
	* static UNavigationSystem::SimpleMoveToLocation 
		* -> UNavigationSystem::FindPathSync
		* -> ARecastNavMesh::FindPath
		* -> FPImplRecastNavMesh::FindPath
		* -> dtNavMeshQuery::findPath 하면 dtQueryResult에 결과가 나옴
	* dtPoly는 하나의 폴리곤을 얘기하는듯. dtMeshTile은 뭐지. dtLink도. dtNavMesh에 타일을 추가하네.
 	* dtMeshTile 안에 버텍스 정보들(verts)이 있고 dtPoly는 verts 내의 인덱스 정보를 가지고 있음. dtLink는 dtPoly를 연결
	* RecastMesh와 DetourMesh의 차이는? Recast는 Detour의 네비게이션 메쉬를 생성하기 위한 메쉬 데이터… Detour를 통해 길을 찾는다. [관련 자료](http://www.gamedev.net/blog/33/entry-2210775-more-recast-and-detour/)
	* Load 1단계 : FLinkerLoad 객체 생성 
		* FLinkerLoad::CreateLinker
		* -> FLinkerLoad::Tick
		* -> FLinkerLoad::CreateLoader
	* Load 2단계 : FLinkerLoad 객체로 로드 
		* FLinkerLoad::Preload
		* ARecastNaviMesh::Serialize
		* ARecastNaviMesh::SerializeRecastNaviMesh
		* FPImplRecastNavMesh::Serialize
		* dtNavMesh::init
	* Detour는 길을 막아서 돌아가게 하는 그런거
* "RecastNavMesh" 문자열에 대한 인덱스는 7308
* Export.ClassIndex에 해당하는 클래스는 파일 내에서 Export.SerialOffset부터 Export.SerialSize 크기만큼 저장돼 있다.
* 길찾기 붙인 후 내 자리에서 돌려보니 1초에 7천번 정도 가능했다.
* 길찾기 붙이기 전에 로비 서버가 사용했던 메모리는 6MB 였고 길찾기 붙이니까 18MB가 됐고, 해법 테이블을 적용 시키니 65MB가 됐다.
