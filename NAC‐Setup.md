# NAC-Setup

## Installation
1. Clone Github Repository
```
git clone https://github.com/UKB-IT-Sec/NAC-Service-Portal.git
```
2. Create Virtual Environment
```
cd NAC-Service-Portal/src
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
```
3. Setup
```
python3 manage.py makemigrations
python3 manage.py migrate
```
## Create Superuser
```
python3 manage.py createsuperuser
```
![createsuperuser](https://github.com/user-attachments/assets/6ceb740f-f07a-482a-9576-47f8889e9336)

## Create Device Roles, Authorization Groups and Users
1. Start server
```
python3 manage.py runserver
```
2. Go to [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
3. Login with your superuser

![Login_as_admin](https://github.com/user-attachments/assets/67f34869-1a54-4e54-9ce3-4e9d5d61e014)

![Django_admin-page](https://github.com/user-attachments/assets/7e246dc1-bd73-405b-845c-49263399d117)
       
4. Add a DeviceRoleProd

![DeviceRoleProd](https://github.com/user-attachments/assets/fa7dc2d3-6f01-4bf9-b9b8-786a712aaf44)

5. Add a DeviceRoleInst

![DeviceRoleInst](https://github.com/user-attachments/assets/fa7dc2d3-6f01-4bf9-b9b8-786a712aaf44)

6. Add an AuthorizationGroup

![AuthorizationGroup](https://github.com/user-attachments/assets/5d442532-f2d6-4d74-8d14-ddf472a57087)

7. Add a User

![User](https://github.com/user-attachments/assets/d82a7770-5e93-43f1-a2ef-2404c2039c26)

## Login
1. Go to [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
2. Login with user credentials
![Login](https://github.com/user-attachments/assets/c32ec8c8-8f9e-436c-96e7-f6883f3b1907)
