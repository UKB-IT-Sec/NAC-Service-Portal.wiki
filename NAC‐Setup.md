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

![Django_admin-page](https://github.com/user-attachments/assets/8c321bef-99d4-4723-ac2b-6e4f392b84a4)
    
4. Add a DeviceRoleProd

![DeviceRoleProd](https://github.com/user-attachments/assets/ca480560-3e3e-4339-a4a6-9186726e6c81)

5. Add a DeviceRoleInst

![DeviceRoleInst](https://github.com/user-attachments/assets/6f3be062-20ea-4225-8183-521996a983a9)

6. Add an AuthorizationGroup

![AuthorizationGroup](https://github.com/user-attachments/assets/bae1bc69-0923-4cab-82ae-1f8e804cfa8f)

7. Add a User

![User](https://github.com/user-attachments/assets/23d3d7dd-dd9c-4216-96c2-5e243aac34f3)

## Login
1. Go to [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
2. Login with user credentials
![Login](https://github.com/user-attachments/assets/c32ec8c8-8f9e-436c-96e7-f6883f3b1907)
