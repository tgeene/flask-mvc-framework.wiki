Database Config File: `/application/config/database.py`

Initiate DB: `from application.libraries.database import db`

Install PyMongo:

    pip install pymongo

Example MongoDB Config:

    db_config = {
        'driver': 'mongodb',
        'host': '127.0.0.1',
        'port': '27017',
        'database': 'flask-mvc-framework',
        'authorize': False,
        'username': '',
        'password': ''
    }

Install PyMySQL:

    pip install pymysql

Example MySQL Config:

	db_config = {
		'driver': 'mysql',
		'host': '127.0.0.1',
		'port': 3306,
		'database': 'flask_mvc_framework',
		'authorize': True,  # ignore for mysql
		'username': 'tester',
		'password': 'password'
	}