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