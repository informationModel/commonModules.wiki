# How to create new Common Information Model's XML file
# How to run Common Information Model Editor
먼저 CIM Editor.exe를 실행한다.
에디터는 새로운 정보를 입력할 수도 있고, 기존 XML 파일을 열 수도 있다.
새로운 정보를 입력하고 싶다면 "입력" 버튼을, 기존 XML 파일을 열고 싶다면 "열기" 버튼을 누르면 된다.
## 
모듈의 정보를 입력하기 위한 페이지는 9개가 있다.
### General Information Page

https://user-images.githubusercontent.com/72057646/198150011-42a628be-e74b-4d71-be09-d8bfd3764c3e.mp4


- 모듈의 기본 정보를 입력하고 모듈 아이디를 생성하기 위한 페이지다.
- 사용자는 모듈의 기본 정보와 모듈 아이디를 생성하기 위한 정보를 입력한 후에, Create ModuleID 버튼을 누르면 모듈아이디가 생성이 된다.
### IDnType Page
- 모듈 아이디와 관련된 정보를 입력하는 페이지다.
- 이 페이지는 General Information Page에서 입력 받은 몇몇 정보들이 사전에 미리 입력이 되어있다.
- ID Type이 Basic이면 하드웨어나 소프트웨어 Aspects를 가질 수 없기 때문에 종속되는 하드웨어, 소프트웨어 모듈 정보를 추가할 수 있는 리스트가 나타나지 않고, Composite이면 리스트가 나타나게 된다.
### Properties Page
모듈의 프로퍼티 정보를 입력하는 페이지다. Property, OS Type, Compiler Type, Execution Type, Libraries로 나누어져 있기 때문에 사용자는 입력하고 싶은 탭을 선택한 후 입력하면 된다.
- Property Tab
 - dkdk