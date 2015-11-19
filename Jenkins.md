* gmail : lineagesneo@gmail.com / ps123!@#
* github : lineagesneo / ps123!@#
* github 윈도우 버전 설치 : https://desktop.github.com/
* + 누르고 Add, Create, Clone 중에 Clone 선택하고 LineageS/UnrealEngine 선택.
* jenkins 설치 : http://mirrors.jenkins-ci.org/windows/latest
* http://localhost:8080/configure 접속
* Jenkins Location -> Jenkins URL : localhost를 실제 IP로 변경
* Jenkins Location -> System Admin e-mail address : Jenkins <seongil@netmarble.com> 이런식으로 변경
* http://localhost:8080/pluginManager/ 에서 Perforce Plugin 설치
* https://www.perforce.com/ko/downloads/helix#plugins-integrations 에서 P4VS 설치
* services.msc -> Jenkins 더블 클릭 -> 로그온 -> 계정 지정에서 .\Hanael 처럼 .\다음에 윈도우 계정을 넣고   암호 입력하고 서비스 재시작. 안 그러면 젠킨스에서 계정 내의 파일들을 마음껏 접근 못함.

Perforce
P4PORT : 175.207.8.117:1666
Username : hanael
Workspace : hanael_jenkins
Client View Type
View Map : //depot/Trunk/Client/...

Perforce Software
(hanael:175.207.8.117:1666)
Static (static view, master only)
Character Set : utf8
Workspace name : hanael_jenkins

Polling build filters
Exclude changes from Depot path
Perforce Depot path : //depot/Trunk/Server

Exclude changes from user
Perforce user : art

Exclude changes from Depot path
Perforce Depot path : //depot/Trunk/Shared

빌드 유발
Poll SCM
Schedule : H/10 * * * *

Execute Windows batch command
@echo off

set SERVER=175.207.8.117:1666
set USER=hanael
set WORKSPACE=hanael_jenkins
set DIR=C:\Program Files (x86)\Jenkins\jobs\LineageS\workspace

set COMMAND=p4 -C utf8 -c %WORKSPACE% -p %SERVER% -u %USER%

%COMMAND% revert -a "%DIR%\Trunk\Client"\... > log
%COMMAND% sync "%DIR%\Trunk\Client"\... > log
%COMMAND% edit -c default "%DIR%\Trunk\Client\Binaries\Win64"\... > log

call "D:\Program Files\Epic Games\4.8\Engine\Build\BatchFiles\Build.bat" LineageSEditor Win64 Development "%DIR%/Trunk/Client/LineageS.uproject" -rocket

Execute Windows batch command
@echo off

set SERVER=175.207.8.117:1666
set USER=hanael
set WORKSPACE=hanael_jenkins
set DIR=C:\Program Files (x86)\Jenkins\jobs\LineageS\workspace

set COMMAND=p4 -C utf8 -c %WORKSPACE% -p %SERVER% -u %USER%

%COMMAND% edit -c default "%DIR%\Trunk\Client\Binaries\Win64"\... > log
%COMMAND% revert -a "%DIR%\Trunk\Client\Binaries\Win64"\... > log
%COMMAND% submit -d "latest dll by jenkins" //depot/Trunk/Client/Binaries/Win64/*.dll







안드로이드 빌드할 때
BuildCommand.Execute: ERROR: BUILD FAILED
Program.Main: ERROR: AutomationTool terminated with exception:
Program.Main: ERROR: Exception in UnrealBuildTool: ERROR: GetBuildPlatform: No BuildPlatform found for Android
Stacktrace:    위치: UnrealBuildTool.UEBuildPlatform.GetBuildPlatform(UnrealTargetPlatform InPlatform, Boolean bInAllowFailure)
   위치: Project.CreateDeploymentContext(ProjectParams Params, Boolean InDedicatedServer, Boolean DoCleanStage)
   위치: Project.CopyBuildToStagingDirectory(ProjectParams Params)
   위치: BuildCookRun.DoBuildCookRun(ProjectParams Params)
   위치: BuildCommand.Execute()
   위치: AutomationTool.Automation.Execute(List`1 CommandsToExecute, CaselessDictionary`1 Commands)
   위치: AutomationTool.Automation.Process(String[] CommandLine)
   위치: AutomationTool.Program.MainProc(Object Param)
   위치: AutomationTool.InternalUtils.RunSingleInstance(MainProc Main, Object Param)
   위치: AutomationTool.Program.Main()
Program.Main: ERROR: ERROR: GetBuildPlatform: No BuildPlatform found for Android
ProcessManager.KillAll: Trying to kill 0 spawned processes.
Program.Main: AutomationTool exiting with ExitCode=1
Domain_ProcessExit
ProcessManager.KillAll: Trying to kill 0 spawned processes.
copying UAT log files...
RunUAT.bat ERROR: AutomationTool was unable to run successfully.
BUILD FAILED

이게 나오면 
언리얼 에디터에서 세팅 -> 프로젝트 세팅 -> 안드로이드 SDK로 가서 빈칸 설정

- Console 쪽은 한글이 잘 나오는데 퍼포스 로그는 깨져서 나온다.
Perforce Charset Options의 P4COMMANDCHARSET을 utf8로 하고 JAVA_TOOL_OPTIONS을 -Dfile.encoding=utf8 로 설정하니까 퍼포스 로그는 잘 나오는데 Console 쪽이 깨진다.
둘다 cp949로 맞추니까 잘된다.