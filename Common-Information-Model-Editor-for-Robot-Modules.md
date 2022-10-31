# How to run Common Information Model Editor
1. Run CIM Editor.exe
   Open Module: view and change already made common information model
   New Module: create a new common information model for robots

![image](https://user-images.githubusercontent.com/72057646/198524330-9cf5d265-dd7a-49ad-bde5-a8e3723405ff.png)   
New Module 버튼을 눌렀을 경우에는 입력 에디터가 바로 열린다. Open Module 버튼을 눌렀을 경우에는 파일 탐색기가 먼저 열리며, 사용자는 열고자 하는 xml 파일을 선택할 수 있고, 선택된 xml 파일의 정보가 입력된 상태로 에디터가 열린다.   
아래는 해당 과정을 보여주기 위한 예시 영상이다. 

https://user-images.githubusercontent.com/72057646/198545467-57937e77-2de8-4579-a970-d8d66ce16da1.mp4


## 에디터 입력 방법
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
   - OS, Compiler 정보는 포함된 json 파일을 통해서 관리되고 있으며, 사용자가 원하는 타입이나 버전이 없다면 json 파일을 추가시키면 자동으로 적용이 되어 입력할 수 있다. json 파일에 새로운 타입이나 버전을 추가시킬 경우에는 순서에 맞게 추가해야한다.
![image](https://user-images.githubusercontent.com/72057646/198527939-7a0d424c-5b66-41ee-afc4-ddf7a1b421ed.png)
![image](https://user-images.githubusercontent.com/72057646/198528014-41f11074-21c6-41f4-bde1-2054d8153d69.png)

- Execution Type
   - 모듈의 실행 정보를 입력할 수 있다.  
![image](https://user-images.githubusercontent.com/72057646/198528053-acf6e636-1383-445a-8369-196a3ce65ae5.png)

- Libraries
   - 모듈이 사용하는 소프트웨어 정보를 입력할 수 있다.
![image](https://user-images.githubusercontent.com/72057646/198528101-272069b7-5b07-4a23-b8ce-18774df0ad8c.png)

### IOVariables Page
모듈의 입출력 정보를 입력하는 페이지이다.
input, output, inout 정보를 구분해서 추가해야하기 때문에, 사용자는 입력할 정보의 트리뷰어를 먼저 선택해야 한다.   
사용자가 입력한 정보는 현재 선택한 트리뷰어와 실제 모듈의 입출력 변수에 입력이 된다.
![image](https://user-images.githubusercontent.com/72057646/198154959-129bf5ad-330a-46cb-9bab-537f30343fc2.png)
### Services Page
모듈이 지원하는 메소드(또는 기능)를 입력하는 페이지이다.   
처음 입력으로 서비스 프로파일을 추가해야 메소드를 하위에 추가할 수 있다. 마찬가지로 메소드를 추가해야 하위에 ArgSpec 정보를 추가할 수 있다.
![image](https://user-images.githubusercontent.com/72057646/198535062-27fd1220-85d0-449e-8892-8bfc5d804b35.png)

### InfraStructure Page
모듈이 지원하는 인프라 정보를 입력하는 페이지이다.   
![image](https://user-images.githubusercontent.com/72057646/198156476-9f466c11-c3d4-423d-bd9e-97222b18d435.png)

### SafeSecure Page
모듈이 제공하는 안전, 보안 레벨 정보를 입력하는 페이지이다.
![image](https://user-images.githubusercontent.com/72057646/198156589-7ada2280-e444-4140-b471-d0b6fd47bea6.png)

### Modeling Page
시뮬레이션을 위해 모듈이 지원하는 모델링 관련 정보를 입력하는 페이지이다.
![image](https://user-images.githubusercontent.com/72057646/198535784-7b337eac-72fa-4497-8174-44df362595c4.png)

### ExecutableForm Page
모듈의 목적을 달성하거나 지원하기 위해 실행되는 프로그램 관련 정보를 제공하기 위해 입력받는 페이지이다.   
exe파일의 URL이나 파일 경로, 실행하기 위한 셀 명령어 등이 입력된다.
![image](https://user-images.githubusercontent.com/72057646/198156879-762cc54e-7026-4319-b853-17fa9e82b341.png)
![image](https://user-images.githubusercontent.com/72057646/198156906-d9c00e75-097d-4250-9292-e5d23728946d.png)

### XML 파일 저장
모든 페이지를 입력하거나 입력 중간에 XML 파일로 저장을 하고 싶다면 Finish 버튼을 통해서 XML 파일로 저장이 가능하다.   
사용자는 저장할 위치를 지정하면, 해당 위치에 모듈이름.xml 파일로 저장이 된다.
