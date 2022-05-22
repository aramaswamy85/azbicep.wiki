1) Open a new file in VS Code and save it as SqlParam.bicep Type the below code in the VS Code file and save it.

![image](https://user-images.githubusercontent.com/105535143/169685238-d2e53d7d-aec3-4c85-937e-6883caf4afb5.png)

2) Type the below code in a new VS code file and save it as sqldb.bicep

![image](https://user-images.githubusercontent.com/105535143/169685290-bf9e79c0-6fac-4d00-aef6-3cb57015164c.png)

3) Execute the code **az deployment sub create --template-file "SqlParam.bicep"** in the terminal. You should receive the "Succeeded" message as shown below.
![image](https://user-images.githubusercontent.com/105535143/169685328-6d6712a0-9dcd-4e4d-9237-daac88b686c2.png)

4) To confirm if the deployment is successfully, you could login to Azure portal and under the newly created resource group you will find the database is created is created.

![image](https://user-images.githubusercontent.com/105535143/169685350-50150d62-3bd2-48d8-880f-114e72519072.png)
