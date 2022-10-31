# How to run Common Information Model Editor
## Software Requirement <br>
Download and install JAVA 17 at [NFTC OracleJDK](https://www.oracle.com/kr/java/technologies/downloads/#jdk17-windows) <br>
Tip: Using the installer or MSI in the link is simple. 

## Download CIM
**Built Code: CIM Editor 0.9.1** <br>
**Source Code: Common Information Model 20221031**

## Run CIM Editor.exe <br>
**Open Module** : view and change already made common information model .xml format files <br>
**New Module** : create a new common information model for robots <br>
![image](https://user-images.githubusercontent.com/72057646/198524330-9cf5d265-dd7a-49ad-bde5-a8e3723405ff.png)   

   A video clip for how to use the editor is available in the link. <br> 
https://user-images.githubusercontent.com/72057646/198545467-57937e77-2de8-4579-a970-d8d66ce16da1.mp4

## How to enter the information model
There are 9 pages for entering the information for a module.

### General Information Page
it is for the basic information for a module and creates the module id. <br>   
After entering the information the for module id, press **Create ModuleID** button for automatic id generation.

![image](https://user-images.githubusercontent.com/72057646/198153986-963f18a2-e86e-4e37-848f-da3fc46e205c.png)

### IDnType Page
It is for the module id and related information. <br>   
Some of information from the General Information Page is inserted. <br>   
If ID Type is Basic then entering HW Aspects and SW Aspects are allowed only for Composite ID Type. <br>
Entering those Aspects are not activated in Basic ID type. <br>   
Users refer the SW-HW module Repository for the module IDs in the Aspects.

![image](https://user-images.githubusercontent.com/72057646/198154101-b8eeefe8-1905-498c-9f71-87475a5b4a56.png)

### Properties Page
It is for entering information for module properties. <br>   
There are five taps for the information: **Property, OS Type, Compiler Type, Execution Type, Libraries**   
- Property Tab
   - It is an optional item. After entering the information, pressing Add button to save it. <br> 
     The entered information is displayed in the tree form viewer. <br> 
     For changing and removing the property, select the item in the viewer.
   - For further ussage for this item, refer following video clip https://user-images.githubusercontent.com/72057646/198152928-2be963d4-ede3-472b-b201-b5380e5b48f8.mp4
![image](https://user-images.githubusercontent.com/72057646/198154476-d0d06ff4-8f01-4dbb-86e6-a64f9a1b3429.png)

- OS Type, Compiler Type
   - It is for OS for running modules and the compiler information.
   - The candidates of the OS, Compiler in the editor are manged in CompilerList.json and OSList.json files. <br>
     Adding the additional OS or compilers int the json file helps displaying in the editor for easy creating of information model for modules. 
![image](https://user-images.githubusercontent.com/72057646/198527939-7a0d424c-5b66-41ee-afc4-ddf7a1b421ed.png)
![image](https://user-images.githubusercontent.com/72057646/198528014-41f11074-21c6-41f4-bde1-2054d8153d69.png)

- Execution Type
   - It is for executing types of the module such as periodic execution, event driven execution, real-time execution etc.
![image](https://user-images.githubusercontent.com/72057646/198528053-acf6e636-1383-445a-8369-196a3ce65ae5.png)

- Libraries
   - It is for SW libraries of the module.
![image](https://user-images.githubusercontent.com/72057646/198528101-272069b7-5b07-4a23-b8ce-18774df0ad8c.png)

### IOVariables Page
It is for input and output variables of the module. <br>
For the classification of each data as **input, output, inout**, select a tap from the tree form viewer.   
The viewer shows all the entered variables.
![image](https://user-images.githubusercontent.com/72057646/198154959-129bf5ad-330a-46cb-9bab-537f30343fc2.png)

### Services Page
It is for information of services /functions that the module provide. <br>   
Selecting a service profile is the first step to add the services. The adding ArgSpec is allowed after the adding services. 
![image](https://user-images.githubusercontent.com/72057646/198535062-27fd1220-85d0-449e-8892-8bfc5d804b35.png)

### Infrastructure Page
It is for information of infrastructures for module required. 
![image](https://user-images.githubusercontent.com/72057646/198156476-9f466c11-c3d4-423d-bd9e-97222b18d435.png)

### SafeSecure Page
It is for information of safety and security levels of the module.
![image](https://user-images.githubusercontent.com/72057646/198156589-7ada2280-e444-4140-b471-d0b6fd47bea6.png)

### Modeling Page
It is for information of simulation modeling of the module.
![image](https://user-images.githubusercontent.com/72057646/198535784-7b337eac-72fa-4497-8174-44df362595c4.png)

### ExecutableForm Page
It is for information of running the program of the module. such as .exe file name, URL, file path, execution commands with options etc.
![image](https://user-images.githubusercontent.com/72057646/198156879-762cc54e-7026-4319-b853-17fa9e82b341.png)
![image](https://user-images.githubusercontent.com/72057646/198156906-d9c00e75-097d-4250-9292-e5d23728946d.png)

### Save XML format file
At the end or the middle of the entering the information, pressing **Finish** buttons saves the information as XML file format in CIM Editor 0.9.1\workspace\module.   
User can specified a location or directory for saving XML format files.
