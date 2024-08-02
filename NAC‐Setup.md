# NAC-Setup

- Step 1: Installation
    1. Clone Github Repository
        1. `git clone https://github.com/UKB-IT-Sec/NAC-Service-Portal.git`
    2. Create Virtual Environment
        1. `python3 -m venv venv`
        2. `source venv/bin/activate`
        3. `cd NAC-Service-Portal/src`
        4. `pip3 install -r requirements.txt`
    3. Setup and Start Server
        1. `python manage.py makemigrations`
        2. `python manage.py migrate`
        3. `python manage.py runserver`
- Step 2: Create Superuser
    1. `python manage.py createsuperuser`
        1. prompts for Username, Email address and password
            
            ![createsuperuser](https://github.com/user-attachments/assets/6ceb740f-f07a-482a-9576-47f8889e9336)
            
- Step 3: Create Security Group, Area and User
    1. Login as Admin/Superuser 
        1. start Server with `python manage.py runserver`
        2. Go to [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
        3. Login with Username and Password of the superuser created in Step 2
            
            ![Login_as_admin](https://github.com/user-attachments/assets/67f34869-1a54-4e54-9ce3-4e9d5d61e014)
            
            ![Django_admin-page](https://github.com/user-attachments/assets/7e246dc1-bd73-405b-845c-49263399d117)
            
    2. Add Security Group
        1. Input name, click SAVE
            
            ![Security_group](https://github.com/user-attachments/assets/fa7dc2d3-6f01-4bf9-b9b8-786a712aaf44)
            
    3. Add Area
        1. Input name, click on the corresponding Security group (it is possible to select more than one, selected Security Groups have different background), click SAVE
            
            ![Area](https://github.com/user-attachments/assets/5d442532-f2d6-4d74-8d14-ddf472a57087)
            
    4. Add User
        1. Input Username, Password and Email address, click on the corresponding Area, click SAVE
            
            ![User](https://github.com/user-attachments/assets/d82a7770-5e93-43f1-a2ef-2404c2039c26)
            
    5. Login
        1. Go to [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
        2. Login with user credentials

            ![Login](https://github.com/user-attachments/assets/c32ec8c8-8f9e-436c-96e7-f6883f3b1907)