The fastest way to modify code directly on the comma 2 device is to setup a ssh connection to the comma 2 and then use the sshfs extension on vscode.
![image](https://user-images.githubusercontent.com/104254025/204696198-c42812ed-f35c-43af-a04a-d781c1416600.png)

Setup instructions

1. Follow instructions to setup a ssh connection to the comma device. Test your connection by running `ssh root@<ip_address>` in command promt, terminal or powershell, ect.
2. Install the ssh fs extension in vscode. Its good to setup the IDE extensions that you want for python, c/c++ ect for code highlighting and enable autosave.
3. Configure the ssh fs extension. See the images below. Or add my settings to your settings.json file under %AppData%\Roaming\Code\User\settings.json (Windows)

`"sshfs.configs": [`
    `{`
        `"name": "c2",`
        `"host": "192.168.1.168",`
        `"username": "root",`
        `"privateKeyPath": "c:\\Users\\<username>\\.ssh\\id_ed25519",`
        `"root": "/data/openpilot/"`
    `}`
`], `


![image](https://user-images.githubusercontent.com/104254025/204697050-60202ad9-640e-45f1-a477-fc725529fdc1.png)

![image](https://user-images.githubusercontent.com/104254025/204697156-b44d04cc-76b5-466d-b646-028378ec2fba.png)

![image](https://user-images.githubusercontent.com/104254025/204697194-ac6c0bdb-3933-41a9-9286-776f428b0b3f.png)

![image](https://user-images.githubusercontent.com/104254025/204697239-0a8c47be-a4a5-41a1-b870-bbfec5fdf62c.png)

![image](https://user-images.githubusercontent.com/104254025/204697290-fcde7653-b30d-4d62-b4f4-aeae7f6bfa2f.png)

![image](https://user-images.githubusercontent.com/104254025/204697450-8211ab5d-a91c-43e6-a096-0553aadda84f.png)

![image](https://user-images.githubusercontent.com/104254025/204697524-e904df8e-5453-4974-870f-9c3af8ffd805.png)

Then connect

![image](https://user-images.githubusercontent.com/104254025/204697625-66512987-6105-4569-8aed-ff2668b801b0.png)

Then open as workspace 

![image](https://user-images.githubusercontent.com/104254025/204697716-3acd8a44-4ca7-4e66-b332-993c6d17a93f.png)

![image](https://user-images.githubusercontent.com/104254025/204697813-df5b1a47-3b99-4c2d-a897-afd11f856fd4.png)

Develop!






![image](https://user-images.githubusercontent.com/104254025/204696131-5c44d84b-005d-4b95-b84e-7c12acf5751b.png)
