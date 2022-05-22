1) Open a new file in VS Code and save it as SqlParam.bicep Type the below code in the VS Code file and save it.

![image](https://user-images.githubusercontent.com/105535143/169685605-708b4c6f-7b76-45c8-8095-5084eb162031.png)

2) Type the below code in a new VS code file and save it as sqldb.bicep

![image](https://user-images.githubusercontent.com/105535143/169685628-1cef53d1-502a-418c-a5f2-b510fd586793.png)

3) Execute the code **az deployment sub create --template-file "SqlParam.bicep"** in the terminal. You should receive the "Succeeded" message as shown below.
![image](https://user-images.githubusercontent.com/105535143/169685328-6d6712a0-9dcd-4e4d-9237-daac88b686c2.png)

4) To confirm if the deployment is successfully, you could login to Azure portal and under the newly created resource group you will find the database is created.

![image](https://user-images.githubusercontent.com/105535143/169685839-a5285a20-a591-4a5e-a672-3cdb0f398af7.png)
