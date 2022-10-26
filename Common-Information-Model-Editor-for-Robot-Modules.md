# How to run Common Information Model Editor
먼저 CIM Editor.exe를 실행한다.
에디터는 새로운 정보를 입력할 수도 있고, 기존 XML 파일을 열 수도 있다.
새로운 정보를 입력하고 싶다면 "입력" 버튼을, 기존 XML 파일을 열고 싶다면 "열기" 버튼을 누르면 된다.
## 에디터 사용 방법
모듈의 정보를 입력하기 위한 페이지는 9개가 있고, 각 페이지에 대한 입력 방법에 대한 설명과 예시 사진이다.
### General Information Page
모듈의 기본 정보를 입력하고 모듈 아이디를 생성하기 위한 페이지다.   
사용자는 모듈의 기본 정보와 모듈 아이디를 생성하기 위한 정보를 입력한 후에, Create ModuleID 버튼을 누르면 모듈아이디가 생성이 된다.

![image](https://user-images.githubusercontent.com/72057646/198153986-963f18a2-e86e-4e37-848f-da3fc46e205c.png)

### IDnType Page
모듈 아이디와 관련된 정보를 입력하는 페이지다.   
이 페이지는 General Information Page에서 입력 받은 몇몇 정보들이 사전에 미리 입력이 되어있다.   
ID Type이 Basic이면 하드웨어나 소프트웨어 Aspects를 가질 수 없기 때문에 종속되는 하드웨어, 소프트웨어 모듈 정보를 추가할 수 있는 리스트가 나타나지 않고, Composite이면 리스트가 나타나게 된다.   
사용자가 리스트에 등록할 모듈은 SW-HW 모듈 Repository를 보고 추가할 수 있다.
![image](https://user-images.githubusercontent.com/72057646/198154101-b8eeefe8-1905-498c-9f71-87475a5b4a56.png)

### Properties Page
모듈의 프로퍼티 정보를 입력하는 페이지다.   
Property, OS Type, Compiler Type, Execution Type, Libraries로 나누어져 있기 때문에 사용자는 입력하고 싶은 탭을 선택한 후 입력하면 된다.   
- Property Tab
   - 선택 사항이며, 모듈에 추가할 프로퍼티 정보가 있다면 정보를 알맞게 입력한 뒤에 Add 버튼을 통해 추가하면 된다, 추가한 정보는 트리뷰어에 등록되고 트리뷰어에서 선택한 정보에 대해서 갱신과 삭제가 가능하다.
   - 정확한 입력 영상은 다음 URL을 통하여 확인을 할 수 있다. https://user-images.githubusercontent.com/72057646/198152928-2be963d4-ede3-472b-b201-b5380e5b48f8.mp4
![image](https://user-images.githubusercontent.com/72057646/198154476-d0d06ff4-8f01-4dbb-86e6-a64f9a1b3429.png)

- OS Type, Compiler Type
   - 모듈의 운영체제와 컴파일러 정보를 입력할 수 있다.
- Execution Type
   - 모듈의 실행 정보를 입력할 수 있다.
- Libraries
   - 모듈이 사용하는 소프트웨어 정보를 입력할 수 있다.
### IOVariables Page
모듈의 입출력 정보를 입력하는 페이지이다.
input, output, inout 정보를 구분해서 추가해야하기 때문에, 사용자는 입력할 정보의 트리뷰어를 먼저 선택해야 한다.   
사용자가 입력한 정보는 현재 선택한 트리뷰어와 실제 모듈의 입출력 변수에 입력이 된다.
![image](https://user-images.githubusercontent.com/72057646/198154959-129bf5ad-330a-46cb-9bab-537f30343fc2.png)
### Services Page
FileUpload 기능 비활성화로 인한 추후 작성 예정
### InfraStructure Page
모듈이 지원하는 인프라 정보를 입력하는 페이지이다.   
![image](https://user-images.githubusercontent.com/72057646/198156476-9f466c11-c3d4-423d-bd9e-97222b18d435.png)

### SafeSecure Page
모듈이 제공하는 안전, 보안 레벨 정보를 입력하는 페이지이다.
![image](https://user-images.githubusercontent.com/72057646/198156589-7ada2280-e444-4140-b471-d0b6fd47bea6.png)

### Modeling Page
FileUpload 기능 비활성화로 인한 추후 작성 예정
### ExecutableForm Page
모듈의 목적을 달성하거나 지원하기 위해 실행되는 프로그램 관련 정보를 제공하기 위해 입력받는 페이지이다.   
exe파일의 URL이나 파일 경로, 실행하기 위한 셀 명령어 등이 입력된다.
![image](https://user-images.githubusercontent.com/72057646/198156879-762cc54e-7026-4319-b853-17fa9e82b341.png)
![image](https://user-images.githubusercontent.com/72057646/198156906-d9c00e75-097d-4250-9292-e5d23728946d.png)

### XML 파일 저장
모든 페이지를 입력하거나 입력 중간에 XML 파일로 저장을 하고 싶다면 Finish 버튼을 통해서 XML 파일로 저장이 가능하다.   
사용자는 저장할 위치를 지정하면, 해당 위치에 모듈이름.xml 파일로 저장이 된다.
