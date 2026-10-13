# Deliverable 4: How I'm preparing for the practical exam:
To prepare for the practical exam, I have been making extensive step-by-step guides for each lab, including detailed screenshots. This has helped me remember how to complete the labs, both in terms of the memory benefits of writing things down and having documentation written specifically for me. I use red squares in the snipping tool quick markup mode to highlight relevant stuff in screenshots which helps me a lot when I can't find something when looking at relatively unfamiliar software or UIs. Additionally, it lets me customize the steps and included information. To be more specific, there was a lab where the steps had been reduced, with cabling no longer being hand-fed, so I added it myself to my tech journal. This is one of the less detailed lab guides I've made; the other ones covering more difficult or lengthy processes are more descriptive. 

## Network Diagram

<img width="961" height="645" alt="Screenshot 2026-10-01 203832" src="https://github.com/user-attachments/assets/b3df72fd-7a12-468d-a957-2353cdc6a9b6" />

# Step 1: OU Structure Creation
* ON AD01 VM in Server Manager, click Tools in the top right and select "active directory users and computers"
 
<img width="320" height="162" alt="image" src="https://github.com/user-attachments/assets/181dd375-612b-4152-be82-7d3e98199126" />

* Create a new organizational unit in ronan.local named SYS255 

<img width="615" height="438" alt="image" src="https://github.com/user-attachments/assets/571d54fb-976c-4867-ba2d-83d1078a1fee" />

* Create these 3 folders in SYS255

<img width="137" height="95" alt="image" src="https://github.com/user-attachments/assets/11a10087-899a-4cda-9749-711e90fa22f6" />

* In "accounts" create users alice, bob and charlie

<img width="432" height="469" alt="image" src="https://github.com/user-attachments/assets/938e152e-9c65-46b6-b857-65cf37fa0233" />

* Drag wks01 or 02 from yourname.local\Computers to SYS255\Computers
* In the groups folder, make a Global Security group named "custom-desktop" and add alice and bob to it

<img width="373" height="416" alt="image" src="https://github.com/user-attachments/assets/8f41d359-303f-497d-bd9f-40f4f1a531d0" />

<img width="446" height="430" alt="image" src="https://github.com/user-attachments/assets/fff39ddd-043f-482b-8a8a-82eae8bdb9d1" />

<img width="462" height="396" alt="image" src="https://github.com/user-attachments/assets/4d320cbe-8003-4736-9baf-974b4979f9a5" />

# Step 2: Group Policy - User
* On server manager in the top right, tools --> Group Policy Managment
* Create a GPO called sys255-desktop like so, then double click it 

<img width="371" height="428" alt="image" src="https://github.com/user-attachments/assets/115d792d-40d1-45a3-95db-790ea44fbf76" />

* Once opened, under Security Filtering, press "Add" and add the "custom-desktop" group from earlier and "Domain Computers", also remove Authenticated Users

<img width="600" height="411" alt="image" src="https://github.com/user-attachments/assets/12761cf9-1917-49a4-93d9-328ae9fbccac" />

* Now go to the Delegation tab (previously on scope) and click Advanced, then for Domain Computers, uncheck "Apply group policy" setting to deny

<img width="321" height="416" alt="image" src="https://github.com/user-attachments/assets/c0b6730f-1412-4f84-8a61-d108a993ee7a" />

# Step 3: Nuking the Recycling bin
* right-click Edit on sys255-desktop

<img width="301" height="393" alt="image" src="https://github.com/user-attachments/assets/8e1bd748-3ad0-4ffc-bb26-92395bada84e" />

* Under User Configuration, drop-down policies --> Administrative Templates --> Desktop and look for "Remove Recycle Bin icon from desktop"

<img width="635" height="460" alt="image" src="https://github.com/user-attachments/assets/2edf0804-78e8-4e45-9600-b0981658c8b7" />

* Click Edit Policy, then Enable and apply

<img width="209" height="207" alt="image" src="https://github.com/user-attachments/assets/5c00f74f-c7fb-49d8-8513-250de9a9e779" />

# Step 4: Disable Last Login
* In Group Policy Management, right-click on computers under sys255 and create a new GPO named DisableLastLogin

<img width="387" height="430" alt="image" src="https://github.com/user-attachments/assets/81ab8b77-257e-439b-a596-bb1f7375464e" />

* Under Computer Configurations, policies --> Windows Settings --> Security Settings --> Local Policies --> Security options

<img width="322" height="449" alt="image" src="https://github.com/user-attachments/assets/87106241-28a9-4351-ab94-611da5027ff6" />

* Then look for "Interactive logon: Don't display last signed in" (scroll til i) and enable it the same way (Apply)

<img width="317" height="173" alt="image" src="https://github.com/user-attachments/assets/74368286-b417-43f5-a67d-00f171dae31b" />



