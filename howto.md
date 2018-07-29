Write source code
-------

Navigate by url https://gist.github.com/sloria/7001839 to read about best practices we follow to write source code

Develop command-acceptor
-----

1. Navigate to folder ```xmind-telegram\command-acceptor```
1. Create virtualenv for python3 ```python -m venv venv```
1. Activate environment ```venv\Scripts\activate.bat .```
1. Install packages from requirements file ```pip install -r requirements.txt```
1. Run specific unit tests ```python -m unittest tests\user_controller_tests.py```