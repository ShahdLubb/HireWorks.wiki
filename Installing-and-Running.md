## Installation and running

**1-** First of all, make sure that **Python** is downloaded on your device. Preferably, **Python3.7** or higher, you can download Python from [here](https://www.python.org/downloads/).

**2-** Next, install pip if you don't have it on your device from [here](https://pip.pypa.io/en/stable/installation/).

**3-** Create a new folder and clone the repository on that folder using this command:
   
      git clone https://github.com/ShahdLubb/HireWorks.git

**4-** it's recommended to run the project in a virtual environment, you can read more about the virtual environment [here](https://docs.python.org/3/tutorial/venv.html).
 - to create a virtual environment called "job-board-platform-env" run the following command:
  
       python -m venv job-board-platform-env
     
 - to activate the virtual environment use this command:
     
        pipenv shell
     
 **Note:** the above commands work well on Windows, if you're using Linux or Mac they may not work.

5- all the required dependencies are added to **requirements.txt**, to install them run:
     
     cd  HireWorks

     pip install -r requirments.txt

6- at this moment you need to have the database called **_HireWorks_** which was assumed to be **MYSQL** database running on the localhost on port 3306, if you whish to change these settings navigate the **settings.py ** file and change the **DATABASES**  settings.

7- to ensure that you've a fully functional project run the following command to create the database tables:
 
     python manage.py makemigrations HireWorks 

     python manage.py migrate HireWorks --database=HireWorks

     python manage.py migrate

8- Finally you can run the project using this command:
 
    python manage.py runserver

     

