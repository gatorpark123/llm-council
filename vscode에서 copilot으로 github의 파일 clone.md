ParaView에서 U 속도장을 보려면 아래 순서대로 하면 됩니다.



1\) 파일 열기

\- ParaView 실행

\- File → Open

\- `case/VTK/case\_1000/internal.vtu` 선택

\- 또는 `case\_900`, `case\_1000` 등 다른 시간 단계 선택



2\) 데이터 로드

\- “Apply” 클릭

\- 내부 볼륨이 보이면 성공



3\) U 속도장 표시

\- 왼쪽 “Properties” 패널에서

&#x20; - “Color” 또는 “Color By” 선택

&#x20; - `U` 선택

\- 보통 `U`는 벡터 필드라서 색이 벡터 크기(magnitude)로 나타납니다

\- “Magnitude” 항목을 선택하면 속도 크기 분포를 볼 수 있습니다



4\) 속도 벡터 표시

\- 상단 메뉴에서:

&#x20; - Filters → Glyph

\- 입력:

&#x20; - Input: 현재 데이터

&#x20; - Scale Factor: 적당히 조절

&#x20; - Glyph Type: Arrow

\- “Color”는 `U`로 유지

\- 이걸 하면 흐름 방향과 세기를 화살표로 볼 수 있습니다



5\) 단면 슬라이스 보기

\- Filters → Slice

\- Normal: 보통 X, Y, Z 중 선택

\- Slice Offset / Position 조절

\- “Color By” → `U`

\- 이렇게 하면 내부의 속도 분포를 2D 단면으로 볼 수 있음



6\) 등고선 / contour 보기

\- Filters → Contour

\- “Contour By” → `U` 또는 `p`

\- “Value” 설정

\- 속도 크기 분포를 등고선으로 볼 수 있음



7\) 유선도( streamline ) 보기

\- Filters → Stream Tracer

\- Seed Type: Point Source 또는 High Resolution Line Source

\- Seed 위치 지정

\- “Vectors” → `U`

\- 유동 경로를 따라가는 유선도 확인



8\) 해상도/조명 조정

\- “Representation”에서:

&#x20; - Surface

&#x20; - Wireframe

&#x20; - Volume

&#x20; - Glyph

&#x20; - Slice

\- 원하는 표현을 선택

\- 색 범위 조정:

&#x20; - Color Map → Choose preset

&#x20; - Scalar Bar 활성화



9\) 애니메이션

\- Open 파일이 여러 time step이면:

&#x20; - 시간 축(Time) 선택

&#x20; - Play 버튼 눌러서 시계열 애니메이션 재생



중요 포인트:

\- `internal.vtu`는 전체 내부 볼륨

\- `boundary/\*.vtp`는 경계면 파일

\- U 속도장은 보통 `internal.vtu`에서 보는 게 맞습니다



추천 시각화 조합:

\- 가장 기본: `Color By = U`, `Representation = Surface`

\- 흐름 확인: `Glyph` + `U`

\- 단면 분석: `Slice` + `U`

\- 압력 확인: `Contour` + `p`



만약 정확히 다음 화면에서 무엇을 눌러야 하는지 더 자세히 원하면,

\- “Color By에서 U 선택하는 화면”

\- “Glyph 설정 화면”

\- “Slice 설정 화면”

처럼 단계별 캡처 형태로 다시 설명해드릴게요.



Windows에서 ParaView 실행 명령은 보통 아래처럼 합니다.



1\) ParaView가 PATH에 등록된 경우

```powershell

paraview

```



2\) 설치 경로를 직접 지정한 경우

예시:

```powershell

"C:\\Program Files\\ParaView 5.12.0\\bin\\paraview.exe"

```



3\) WSL에서 실행하려는 경우

WSL 안에 ParaView가 설치되어 있지 않다면 보통 안 됩니다. 보통은 Windows 쪽에서 직접 실행하는 게 맞습니다.



4\) 현재 상황에서 가장 현실적인 실행 방법

이 PC에는 ParaView가 자동으로 PATH에 잡혀 있지 않은 것으로 보입니다. 그래서 보통은:

\- ParaView 설치 폴더를 찾거나

\- 설치 프로그램을 실행해서

\- 실행 파일 경로를 직접 호출



예시:

```powershell

\& "C:\\Program Files\\ParaView 5.12.0\\bin\\paraview.exe"

```



혹은 설치 위치를 모르시면 PowerShell에서 검색해볼 수 있습니다:

```powershell

Get-ChildItem "C:\\Program Files" -Recurse -Filter "paraview.exe" -ErrorAction SilentlyContinue

Get-ChildItem "C:\\Program Files (x86)" -Recurse -Filter "paraview.exe" -ErrorAction SilentlyContinue

```



추가로, OpenFOAM 기반 결과를 바로 ParaView에서 보려면:

```powershell

wsl.exe bash -lc "source /usr/lib/openfoam/openfoam2412/etc/bashrc; cd /mnt/c/Users/user/test1/case; foamToVTK"

```



그 다음 Windows에서 ParaView를 열고:

\- `case/VTK/case\_1000/internal.vtu`

를 선택하면 됩니다.



즉, 요약하면:

\- 실행 명령: `paraview`

\- 없으면 설치 위치 직접 지정

\- 결과 파일 경로는 `case/VTK/case\_1000/internal.vtu`



원하면 제가 다음으로

\- ParaView 설치 경로 찾는 PowerShell 명령

\- 또는 설치가 안 되어 있을 때 대안(예: Python으로 U 속도장 이미지 생성)

까지 바로 정리해드릴게요.





cd C:\\Users\\user\\test1

powershell -ExecutionPolicy Bypass -File .\\run\_paraview.ps1



Ran terminal command: $paths = @(

&#x20; 'C:\\',

&#x20; 'D:\\',

&#x20; 'E:\\',

&#x20; 'F:\\'

)

foreach ($root in $paths) {

&#x20; if (Test-Path $root) {

&#x20;   $items = Get-ChildItem $root -Filter 'paraview.exe' -Recurse -ErrorAction SilentlyContinue | Select-Object -First 20 -ExpandProperty FullName

&#x20;   if ($items) { $items | ForEach-Object { Write-Host $\_ } }

&#x20; }

}



$dirs = Get-ChildItem 'C:\\Program Files\*' -ErrorAction SilentlyContinue | Where-Object { $\_.Name -match 'Para|para' } | Select-Object -ExpandProperty FullName

if ($dirs) { $dirs | ForEach-Object { Write-Host "DIR: $\_" } }



Read Terminal

Completed with input: {

&#x20; "shellId": "27",

&#x20; "delay": 20

}



Stop Terminal Session

Completed with input: {

&#x20; "shellId": "27"

}



Ran terminal command: Get-ChildItem 'C:\\Program Files\*' -ErrorAction SilentlyContinue | Select-Object Name,FullName | Where-Object { $\_.Name -match 'Para|para|OpenFOAM|openfoam' } | Format-Table -AutoSize



Edit 



맞습니다. 핵심은 두 가지입니다.



\- ParaView는 GUI 프로그램이라, WSL/VS Code 터미널에서 띄워도 조작이 불가능할 수 있습니다.

\- 지금 이 PC에는 ParaView가 설치되어 있지 않은 상태입니다.

&#x20; - 확인 결과, 보통 설치 경로인 `C:\\Program Files\*` 안에도 `paraview.exe`가 없습니다.

&#x20; - 그래서 `paraFoam`도 `Invalid $PV\_PLUGIN\_PATH` 오류가 납니다. 이건 OpenFOAM에서 ParaView 플러그인 경로가 없어서 생기는 표준 오류입니다.



즉, 지금 상태는:

\- OpenFOAM 계산은 완료됨

\- 결과 파일은 생성됨

\- 하지만 ParaView GUI가 설치/실행되지 않아 화면으로 볼 수 없음



이제 해야 할 일:

1\. Windows 로컬 PowerShell에서 ParaView를 설치

2\. 설치 후 실제 Windows PowerShell에서 실행

3\. 결과 파일 열기



먼저 설치 여부를 직접 찾는 명령:

```powershell

Get-ChildItem "C:\\Program Files\*" -Recurse -Filter "paraview.exe" -ErrorAction SilentlyContinue

Get-ChildItem "C:\\Program Files (x86)" -Recurse -Filter "paraview.exe" -ErrorAction SilentlyContinue

```



설치가 안 되어 있으면, 공식 ParaView 설치 파일을 다운로드해서 설치하세요.

설치 후 보통 경로 예시는:

```powershell

"C:\\Program Files\\ParaView 5.12.0\\bin\\paraview.exe"

```

또는 버전에 따라 다른 경로가 있을 수 있습니다.



실행 명령:

```powershell

\& "C:\\Program Files\\ParaView 5.12.0\\bin\\paraview.exe"

```



결과 파일 열기:

```powershell

\& "C:\\Program Files\\ParaView 5.12.0\\bin\\paraview.exe" "C:\\Users\\user\\test1\\case\\VTK\\case\_1000\\internal.vtu"

```



그리고 제가 정리한 스크립트는 다음 경로에 있습니다:

\- `run\_paraview.ps1`



Windows 로컬 PowerShell에서 실행:

```powershell

cd C:\\Users\\user\\test1

powershell -ExecutionPolicy Bypass -File .\\run\_paraview.ps1

```



중요:

\- 이 명령은 WSL 안에서 실행하지 말고, Windows의 기본 PowerShell/Windows Terminal에서 실행해야 합니다.

\- VS Code 통합 터미널이나 WSL에서 실행하면 GUI가 보이지 않습니다.



그래서 지금 가장 현실적인 결론은:

\- ParaView 설치가 먼저 필요

\- 설치 후 Windows PowerShell에서 실행

\- 결과 파일을 파일 열기 방식으로 로드



원하시면 다음으로 제가 바로

\- “ParaView 설치 경로 찾는 절차”

\- 또는 “설치 이후 U 속도장 보이는 정확한 클릭 순서”

까지 이어서 정리해드릴게요.



cd C:\\Users\\user\\test1

powershell -ExecutionPolicy Bypass -File .\\run\_paraview.ps1







좋습니다. 둘 다 설명드릴게요.



방법 1: GitHub Desktop으로 올리는 순서



1\) GitHub Desktop 실행

2\) 좌측 상단 또는 메인 화면에서

&#x20;  - “Add existing repository”

&#x20;  - 또는 “File” → “Add local repository”

3\) 경로 선택

&#x20;  - C:\\Users\\user\\test1

4\) 저장소가 로드되면

&#x20;  - 왼쪽 하단 또는 상단에 “Publish repository” 버튼이 보입니다

5\) 누르면

&#x20;  - Repository name: 원하는 이름 입력

&#x20;  - Description: 선택

&#x20;  - Public / Private 선택

&#x20;  - GitHub 계정 선택

6\) “Publish” 클릭

7\) 업로드 완료 후

&#x20;  - “View on GitHub” 또는 브라우저에서 확인



참고:

\- GitHub Desktop이 이미 설치되어 있으니, 이 경로를 선택하면 됩니다.

\- 저장소 루트는 `C:/Users/user/test1`

\- 이 폴더 안에 .git이 있으므로 GitHub Desktop이 인식합니다



방법 2: git remote 기반으로 직접 푸시



PowerShell에서 아래 순서를 실행하면 됩니다.



1\) GitHub 저장소 생성

\- GitHub 웹에서 새 Repository 생성

\- 예: `openfoam-case`



2\) 원격 저장소 연결

```powershell

cd C:\\Users\\user\\test1

C:\\Program Files\\Git\\cmd\\git.exe remote add origin https://github.com/<your-user-name>/<your-repo-name>.git

```



예시:

```powershell

C:\\Program Files\\Git\\cmd\\git.exe remote add origin https://github.com/jsmith/openfoam-case.git

```



3\) 브랜치 확인

```powershell

C:\\Program Files\\Git\\cmd\\git.exe branch

```



4\) 푸시

```powershell

C:\\Program Files\\Git\\cmd\\git.exe push -u origin main

```



만약 인증이 요구되면:

\- GitHub 아이디/토큰 입력

\- 보통 PAT(personal access token) 사용

\- 2단계 인증이 걸려 있으면 토큰이 필요



추가로, 현재 저장소 상태는 clean이라서 바로 푸시 가능합니다. 확인 명령:

```powershell

cd C:\\Users\\user\\test1

C:\\Program Files\\Git\\cmd\\git.exe status

```



정리:

\- GitHub Desktop 사용: 가장 쉬운 방법

\- git remote push: 좀 더 직접적이고 고급 방법



추천:

\- “GitHub Desktop으로 올리기”가 가장 쉽습니다. 이미 설치되어 있고, 현재 폴더도 저장소로 초기화된 상태입니다.



원하시면 다음으로 제가 바로

\- GitHub Desktop에서 버튼 이름 그대로 적은 “실제 클릭 순서” 문장으로 정리

\- 또는 git push용 실제 URL 예시 형태로 정리

해드릴게요.



\## GitHub Desktop 클릭 순서



1\. GitHub Desktop을 엽니다.

2\. \*\*File → Add Local Repository…\*\*를 클릭합니다.  

&#x20;  시작 화면에 이 항목이 보이면 \*\*Add an Existing Repository from your Local Drive…\*\*를 눌러도 됩니다.

3\. \*\*Choose…\*\*를 눌러 아래 폴더를 선택합니다.

&#x20;  ```text

&#x20;  C:\\Users\\user\\test1

&#x20;  ```

&#x20;  `case` 폴더가 아니라 `.git` 폴더가 들어 있는 `test1` 폴더를 선택하세요.

4\. \*\*Add Repository\*\*를 클릭합니다.

5\. 저장소가 열리면 상단의 \*\*Publish repository\*\*를 클릭합니다.

6\. 게시 대화상자에서 저장소 이름과 공개 여부를 정하고 \*\*Publish Repository\*\*를 클릭합니다.

7\. 업로드가 끝나면 \*\*View on GitHub\*\*를 눌러 확인할 수 있습니다.



\## Git 명령으로 직접 푸시하기



GitHub 웹사이트에서 새 저장소를 만든 후 \*\*Code → HTTPS\*\*에서 URL을 복사합니다. 형식은 다음과 같습니다.



```text

https://github.com/<GitHub사용자명>/<저장소이름>.git

```



예를 들어 아래 URL은 \*\*형식 설명용 가상 예시\*\*입니다.



```text

https://github.com/minji-kim/openfoam-case.git

```



PowerShell에서 실제 사용자명과 저장소 이름으로 바꿔 실행하세요.



```powershell

Set-Location 'C:\\Users\\user\\test1'



\& 'C:\\Program Files\\Git\\cmd\\git.exe' remote add origin 'https://github.com/<GitHub사용자명>/<저장소이름>.git'

\& 'C:\\Program Files\\Git\\cmd\\git.exe' push -u origin main

```



이미 `origin`이 등록되어 있다는 오류가 나오면 다음처럼 주소를 갱신하세요.



```powershell

\& 'C:\\Program Files\\Git\\cmd\\git.exe' remote set-url origin 'https://github.com/<GitHub사용자명>/<저장소이름>.git'

\& 'C:\\Program Files\\Git\\cmd\\git.exe' push -u origin main

```



GitHub Desktop에서 \*\*Publish repository\*\*를 이미 완료했다면 별도로 `remote add`를 실행할 필요는 없습니다.







Add project README







Search Tools



Search Tools



Search repositories

Completed with input: {

&#x20; "query": "llm council in:name",

&#x20; "perPage": 10,

&#x20; "minimal\_output": true

}



Search Tools



Get file or directory contents

Completed with input: {

&#x20; "owner": "karpathy",

&#x20; "repo": "llm-council",

&#x20; "path": "README.md"

}



Get file or directory contents

Completed with input: {

&#x20; "owner": "karpathy",

&#x20; "repo": "llm-council",

&#x20; "path": ".gitignore"

}



아래는 \*\*Andrej Karpathy의 \[LLM Council 저장소](https://github.com/karpathy/llm-council)\*\* 기준입니다. 기존 `test1` 프로젝트와 섞이지 않도록 별도 폴더에 받으세요.



\### 1. GitHub Desktop에서 저장소 복제



1\. GitHub Desktop에서 \*\*File → Clone repository…\*\*

2\. \*\*URL\*\* 탭을 선택하고 아래 주소를 입력합니다.

&#x20;  ```text

&#x20;  https://github.com/karpathy/llm-council.git

&#x20;  ```

3\. 로컬 경로는 예를 들어 다음처럼 지정합니다.

&#x20;  ```text

&#x20;  C:\\Users\\user\\llm-council

&#x20;  ```

4\. \*\*Clone\*\*을 클릭합니다.



\### 2. 필요한 도구 설치



Windows에 \*\*Node.js LTS\*\*를 설치하세요: \[nodejs.org](https://nodejs.org/)



PowerShell에서 `uv`도 설치합니다:

```powershell

powershell -ExecutionPolicy Bypass -c "irm https://astral.sh/uv/install.ps1 | iex"

```



설치 후 PowerShell을 새로 열고 확인합니다:

```powershell

uv --version

node --version

npm --version

```



\### 3. 프로젝트 의존성 설치



PowerShell에서 실행합니다:

```powershell

Set-Location 'C:\\Users\\user\\llm-council'

uv sync



Set-Location '.\\frontend'

npm install

Set-Location ..

```



\### 4. OpenRouter API 키 설정



LLM Council은 여러 모델을 사용하기 위해 OpenRouter API 키가 필요합니다. \[OpenRouter](https://openrouter.ai/)에서 키를 발급받고 필요한 크레딧이 있는지 확인하세요.



프로젝트 루트에서 `.env` 파일을 엽니다.

```powershell

Set-Location 'C:\\Users\\user\\llm-council'

notepad .env

```



파일에 다음을 입력하고 실제 발급받은 키로 바꿔 저장합니다.

```text

OPENROUTER\_API\_KEY=여기에\_발급받은\_API\_키

```



API 키는 공개 저장소나 채팅에 올리지 마세요. 이 프로젝트의 `.gitignore`는 `.env`를 Git에서 제외합니다.



\### 5. 앱 실행



PowerShell 창 1에서 백엔드를 실행합니다.

```powershell

Set-Location 'C:\\Users\\user\\llm-council'

uv run python -m backend.main

```



PowerShell 창 2에서 프런트엔드를 실행합니다.

```powershell

Set-Location 'C:\\Users\\user\\llm-council\\frontend'

npm run dev

```



브라우저에서 다음 주소를 엽니다:

```text

http://localhost:5173

```



공식 저장소 안내에 따르면 이 프로젝트는 제공 상태 그대로인 실험용 앱이며, OpenRouter 사용에는 비용이 발생할 수 있습니다. 자세한 내용은 \[공식 README](https://github.com/karpathy/llm-council#readme)를 참고하세요.







Fetched \[https://docs.npmjs.com/cli/v11/commands/npm-install-scripts](https://docs.npmjs.com/cli/v11/commands/npm-install-scripts)

Completed with input: {"url":"https://docs.npmjs.com/cli/v11/commands/npm-install-scripts/"}



Fetched \[https://docs.npmjs.com/cli/v11/commands/npm-approve-scripts](https://docs.npmjs.com/cli/v11/commands/npm-approve-scripts)

Completed with input: {"url":"https://docs.npmjs.com/cli/v11/commands/npm-approve-scripts/"}



`npm.cmd install`은 \*\*정상 완료\*\*됐습니다. `added 236 packages`가 설치 성공을 뜻합니다. 다른 두 메시지는 주의사항입니다.



\### esbuild 설치 스크립트 확인



현재 `frontend` 폴더에서 먼저 확인하세요.



```powershell

npm.cmd install-scripts ls

```



목록에 `esbuild@0.25.12`가 나오고, 공식 저장소에서 받은 프로젝트를 신뢰한다면 해당 패키지만 허용한 뒤 다시 빌드합니다.



```powershell

npm.cmd install-scripts approve esbuild

npm.cmd rebuild esbuild

```



이 승인 과정은 `frontend\\package.json`을 수정할 수 있습니다.



\### 취약점 알림



17개 취약점은 설치 실패가 아니라 의존성 검사 결과입니다. 우선 앱을 실행해보고, 상세 내용은 다음으로 확인하세요.



```powershell

npm.cmd audit

```



지금은 `npm audit fix`를 바로 실행하지 않는 편이 좋습니다. 의존성 버전이 바뀌어 앱 동작에 영향을 줄 수 있습니다.



\### 앱 실행



백엔드는 새 PowerShell 창에서 실행합니다.



```powershell

Set-Location 'C:\\Users\\user\\llm-council'

uv sync

uv run python -m backend.main

```



현재 창은 `frontend` 폴더에 그대로 두고 프런트엔드를 시작합니다.



```powershell

npm.cmd run dev

```



그다음 브라우저에서 `http://localhost:5173`을 여세요. 백엔드 실행 전 루트 폴더에 OpenRouter 키가 들어 있는 `.env` 파일도 설정해야 합니다.





목록을 잘 조회했습니다. 다음은 2단계: backend/config.py에서 위원 모델과 의장 모델만 무료 모델로 바꾸기입니다.



PowerShell에서 파일을 엽니다.



notepad 'C:\\Users\\user\\llm-council\\backend\\config.py'

파일 안의 COUNCIL\_MODELS와 CHAIRMAN\_MODEL 부분만 아래처럼 교체하세요. 다른 설정은 그대로 두고 저장한 뒤 닫습니다.



COUNCIL\_MODELS = \[

"baidu/ernie-5.5-flash-preview:free",

"thinkingmachines/inkling-2-small:free",

]



CHAIRMAN\_MODEL = "baidu/ernie-5.5-flash-preview:free"

이 값들은 방금 조회한 무료 모델 목록에 나온 ID입니다. 수정이 끝났는지, 또는 편집 중 오류가 났는지 알려 주세요. 다음에는 제목 생성 모델을 확인하겠습니다.



저장 완료라고 적거나, 오류가 났다면 오류 메시지를 입력하세요. API 키는 입력하지 마세요.



Ask User

Completed with input: {

&#x20; "message": "좋아요. 한 단계씩 진행하겠습니다.\\n\\n\*\*1단계: 현재 사용할 수 있는 무료 모델을 조회합니다.\*\* PowerShell에 아래 명령 전체를 붙여넣고 Enter를 누르세요. 이 명령은 공개 모델 목록만 조회하며 API 키는 필요하지 않습니다.\\n\\n```powershell\\n$models = (Invoke-RestMethod 'https://openrouter.ai/api/v1/models').data\\n$models | Where-Object { $\_.id.EndsWith(':free') -and $\_.endpoints -contains '/api/v1/chat/completions' } | Select-Object -First 10 id, name | Format-Table -AutoSize\\n```\\n\\n출력된 모델 ID와 이름을 아래 입력란에 붙여넣어 주세요. 그 결과를 확인한 뒤 다음 단계 하나만 안내하겠습니다.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "model\_list\_output": {

&#x20;       "type": "string",

&#x20;       "title": "PowerShell 출력",

&#x20;       "description": "표시된 무료 모델 ID와 이름을 붙여넣으세요. API 키는 포함하지 마세요."

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "목록을 잘 조회했습니다. 다음은 \*\*2단계: `backend/config.py`에서 위원 모델과 의장 모델만 무료 모델로 바꾸기\*\*입니다.\\n\\nPowerShell에서 파일을 엽니다.\\n```powershell\\nnotepad 'C:\\\\Users\\\\user\\\\llm-council\\\\backend\\\\config.py'\\n```\\n\\n파일 안의 `COUNCIL\_MODELS`와 `CHAIRMAN\_MODEL` 부분만 아래처럼 교체하세요. 다른 설정은 그대로 두고 저장한 뒤 닫습니다.\\n\\n```python\\nCOUNCIL\_MODELS = \[\\n    \\"baidu/ernie-5.5-flash-preview:free\\",\\n    \\"thinkingmachines/inkling-2-small:free\\",\\n]\\n\\nCHAIRMAN\_MODEL = \\"baidu/ernie-5.5-flash-preview:free\\"\\n```\\n\\n이 값들은 방금 조회한 무료 모델 목록에 나온 ID입니다. 수정이 끝났는지, 또는 편집 중 오류가 났는지 알려 주세요. 다음에는 제목 생성 모델을 확인하겠습니다.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "step\_result": {

&#x20;       "type": "string",

&#x20;       "title": "2단계 결과",

&#x20;       "description": "저장 완료라고 적거나, 오류가 났다면 오류 메시지를 입력하세요. API 키는 입력하지 마세요."

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "보내주신 로그에는 여전히 예전 모델 ID(`google/gemini-3-pro-preview`, `x-ai/grok-4`, `openai/gpt-5.1`)가 나타납니다. 그래서 무료 모델 설정은 아직 적용되지 않은 상태입니다. 한 단계씩 진행하겠습니다.\\n\\n\*\*지금은 백엔드만 중지하세요.\*\* 백엔드가 실행 중인 PowerShell 창을 클릭하고 `Ctrl+C`를 누르세요. 아직 다른 명령은 실행하지 마세요.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "backend\_stopped": {

&#x20;       "type": "boolean",

&#x20;       "title": "백엔드 중지",

&#x20;       "description": "Ctrl+C를 눌러 백엔드가 멈추면 선택하세요.",

&#x20;       "default": false

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "좋습니다. 백엔드가 중지됐습니다.\\n\\n\*\*다음 한 단계: `backend/config.py`의 모델 설정만 교체합니다.\*\* PowerShell에서 아래 명령을 실행해 파일을 여세요.\\n\\n```powershell\\nnotepad 'C:\\\\Users\\\\user\\\\llm-council\\\\backend\\\\config.py'\\n```\\n\\n파일에서 `COUNCIL\_MODELS = \[...]`와 `CHAIRMAN\_MODEL = ...` 부분만 찾아 아래 내용으로 바꾸고 저장하세요. 다른 줄은 수정하지 마세요.\\n\\n```python\\nCOUNCIL\_MODELS = \[\\n    \\"baidu/ernie-5.5-flash-preview:free\\",\\n    \\"thinkingmachines/inkling-2-small:free\\",\\n]\\n\\nCHAIRMAN\_MODEL = \\"baidu/ernie-5.5-flash-preview:free\\"\\n```\\n\\n저장 후 Notepad를 닫고 완료 여부를 알려 주세요. 아직 백엔드를 다시 실행하지 마세요.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "config\_saved": {

&#x20;       "type": "boolean",

&#x20;       "title": "config.py 저장 완료",

&#x20;       "description": "모델 설정을 교체하고 저장했으면 선택하세요.",

&#x20;       "default": false

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "설정 저장 확인했습니다.\\n\\n\*\*다음 한 단계: 대화 제목 생성 모델도 무료 모델로 바꿉니다.\*\* PowerShell에서 엽니다.\\n\\n```powershell\\nnotepad 'C:\\\\Users\\\\user\\\\llm-council\\\\backend\\\\council.py'\\n```\\n\\n`google/gemini-2.5-flash`라는 모델 ID를 찾아서 다음 ID로만 바꿉니다.\\n\\n```text\\nbaidu/ernie-5.5-flash-preview:free\\n```\\n\\n파일을 저장하고 닫으세요. 그다음 확인을 받기 전까지 다른 코드는 수정하지 않아도 됩니다.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "title\_model\_saved": {

&#x20;       "type": "boolean",

&#x20;       "title": "council.py 저장 완료",

&#x20;       "description": "제목 생성 모델 ID를 바꾸고 파일을 저장했으면 선택하세요.",

&#x20;       "default": false

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "아직 저장되지 않은 것 같아요. 막힌 부분을 확인한 뒤 한 단계만 안내하겠습니다.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "blocker": {

&#x20;       "type": "string",

&#x20;       "title": "어디에서 막혔나요?",

&#x20;       "oneOf": \[

&#x20;         {

&#x20;           "const": "파일을 열지 못함",

&#x20;           "title": "파일을 열지 못함"

&#x20;         },

&#x20;         {

&#x20;           "const": "모델 ID를 찾지 못함",

&#x20;           "title": "모델 ID를 찾지 못함"

&#x20;         },

&#x20;         {

&#x20;           "const": "수정 또는 저장 오류",

&#x20;           "title": "수정 또는 저장 오류"

&#x20;         },

&#x20;         {

&#x20;           "const": "다른 문제",

&#x20;           "title": "다른 문제"

&#x20;         }

&#x20;       ]

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "문제는 파일 열기였군요. PowerShell에서 아래 한 줄만 실행해 보세요. 지정한 경로의 `council.py`를 메모장으로 엽니다.\\n\\n```powershell\\nnotepad.exe 'C:\\\\Users\\\\user\\\\llm-council\\\\backend\\\\council.py'\\n```\\n\\n메모장에 Python 코드가 보이는지 확인한 뒤 알려 주세요.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "opened": {

&#x20;       "type": "boolean",

&#x20;       "title": "파일이 열렸나요?",

&#x20;       "description": "메모장에 council.py의 코드가 보이면 예를 선택하세요.",

&#x20;       "default": false

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "좋습니다. 이제 열린 메모장에서 제목 생성 모델 ID를 교체합니다.\\n\\n1. `Ctrl+H`를 누릅니다.\\n2. \*\*찾을 내용\*\*에 `google/gemini-2.5-flash`를 입력합니다.\\n3. \*\*바꿀 내용\*\*에 `baidu/ernie-5.5-flash-preview:free`를 입력합니다.\\n4. \*\*모두 바꾸기\*\*를 누르고 `Ctrl+S`로 저장합니다.\\n\\n교체가 완료되면 알려 주세요. 다음 단계에서만 백엔드를 다시 실행하겠습니다.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "replacement\_done": {

&#x20;       "type": "boolean",

&#x20;       "title": "교체 및 저장 완료",

&#x20;       "description": "모델 ID를 바꾸고 Ctrl+S로 저장했으면 선택하세요.",

&#x20;       "default": false

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "설정 두 파일을 저장했습니다. 이제 \*\*백엔드를 다시 시작\*\*합니다.\\n\\n백엔드용 PowerShell 창에서 아래 명령을 실행하세요.\\n\\n```powershell\\nSet-Location 'C:\\\\Users\\\\user\\\\llm-council'\\nuv run python -m backend.main\\n```\\n\\n`Uvicorn running on http://0.0.0.0:8001`이 나오면 성공입니다. 그 상태로 창을 열어 두세요.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "backend\_start\_result": {

&#x20;       "type": "string",

&#x20;       "title": "백엔드 실행 결과",

&#x20;       "description": "표시된 실행 완료 메시지나 오류를 입력하세요. API 키는 입력하지 마세요."

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "백엔드가 정상 실행됐습니다. 이제 \*\*한 번만 시험 요청\*\*합니다.\\n\\n1. 프런트엔드가 실행 중인 PowerShell 창은 그대로 둡니다.\\n2. 브라우저에서 정확히 `http://localhost:5173`을 열고 새로고침합니다. `127.0.0.1` 주소는 사용하지 마세요.\\n3. 새 대화에서 `2+2는 얼마야?`라고 보내세요.\\n\\n화면에 답이 왔는지, 또는 오류가 표시됐는지 결과를 알려 주세요. 백엔드 로그를 보낼 때 API 키는 포함하지 마세요.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "test\_result": {

&#x20;       "type": "string",

&#x20;       "title": "시험 요청 결과",

&#x20;       "description": "답변이 왔는지 또는 오류 메시지만 입력하세요. 비밀키는 절대 입력하지 마세요."

&#x20;     }

&#x20;   }

&#x20; }

}



Ask User

Completed with input: {

&#x20; "message": "`ERR\_CONNECTION\_REFUSED`는 브라우저 문제가 아니라 \*\*프런트엔드 서버가 실행 중이지 않다\*\*는 뜻입니다. 백엔드 창은 그대로 켜 두고, 새 PowerShell 창에서 프런트엔드만 시작하세요.\\n\\n```powershell\\nSet-Location 'C:\\\\Users\\\\user\\\\llm-council\\\\frontend'\\nnpm.cmd run dev\\n```\\n\\n터미널에 `Local: http://localhost:5173/`이 표시되면 그 창을 열어 둔 채 브라우저에서 주소를 다시 여세요. 명령 실행 결과를 보내 주세요. 키는 보내지 마세요.",

&#x20; "requestedSchema": {

&#x20;   "properties": {

&#x20;     "frontend\_result": {

&#x20;       "type": "string",

&#x20;       "title": "프런트엔드 실행 결과",

&#x20;       "description": "표시된 Vite Local 주소나 오류 메시지를 입력하세요. API 키는 입력하지 마세요."

&#x20;     }

&#x20;   }

&#x20; }

}



잘됐습니다! 이제 백엔드와 프런트엔드가 모두 실행 중입니다. 앱을 사용하는 동안 두 PowerShell 창을 열어 두세요. 무료 모델은 제공자별 호출 한도에 걸릴 수 있으니, 나중에 오류가 나오면 그 메시지를 확인하면 됩니다.





**비용 없이 먼저 시험하려면 현재 목록에 표시되는 :free 모델을 사용하도록 backend/config.py의 COUNCIL\_MODELS와 CHAIRMAN\_MODEL을 바꾸고, backend/council.py의 대화 제목 생성 모델(google/gemini-2.5-flash)도 사용 가능한 무료 모델로 바꿔야 합니다. 무료 모델은 호출 한도나 제공 여부가 달라질 수 있으니 목록에서 Free 표시와 현재 모델 ID를 확인하는 방법을 차레대로 알려줘**





아래 순서로 현재 OpenRouter에서 쓸 수 있는 무료 모델 ID를 확인하고, 프로젝트에 적용하면 됩니다. 모델 목록은 바뀔 수 있으므로 실행 직전에 확인하세요.



1\. 무료 모델 ID 확인하기

쉬운 방법은 OpenRouter 모델 목록을 여는 것입니다.



모델 목록에서 가격 필터를 Free로 설정합니다.

사용할 모델을 열어 ID가 제공자/모델명:free 형식인지 확인합니다.

Chat Completions 지원 여부도 확인합니다. 이 앱은 해당 API를 사용합니다.

더 확실히 확인하려면 PowerShell에서 공개 모델 목록을 조회할 수 있습니다.



$models = (Invoke-RestMethod 'https://openrouter.ai/api/v1/models').data

$models |

&#x20; Where-Object { $\_.id.EndsWith(':free') -and $\_.endpoints -contains '/api/v1/chat/completions' } |

&#x20; Select-Object -First 20 id, name





2\. 모델 설정 바꾸기

config.py를 엽니다.



notepad 'C:\\Users\\user\\llm-council\\backend\\config.py'



COUNCIL\_MODELS에는 목록에서 확인한 무료 모델 ID를 하나 이상 넣고, CHAIRMAN\_MODEL에도 그중 하나를 지정합니다. 예를 들면:



COUNCIL\_MODELS = \[

&#x20;   "baidu/ernie-5.5-flash-preview:free",

&#x20;   "thinkingmachines/inkling-2-small:free",

]







CHAIRMAN\_MODEL = "baidu/ernie-5.5-flash-preview:free"



COUNCIL\_MODELS = \[

&#x20;   "baidu/ernie-5.5-flash-preview:free",

&#x20;   "thinkingmachines/inkling-2-small:free",

]



CHAIRMAN\_MODEL = "baidu/ernie-5.5-flash-preview:free"



3\. 대화 제목 생성 모델도 바꾸기

сouncil.py를 열고 google/gemini-2.5-flash를 찾습니다.

notepad 'C:\\Users\\user\\llm-council\\backend\\council.py'



4\. 백엔드 재시작 및 시험

백엔드가 실행 중인 PowerShell 창에서 Ctrl+C를 누른 뒤 다시 실행합니다.



Set-Location 'C:\\Users\\user\\llm-council'

uv run python -m backend.main





