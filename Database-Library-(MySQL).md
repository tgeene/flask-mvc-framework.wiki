## Using MySQL

Install Nessicary Requirements:

    pip install pymysql

Example Config:

	db_config = {
		'driver': 'mysql',
		'host': '127.0.0.1',
		'port': 3306,
		'database': 'flask_mvc_framework',
		'authorize': True,  # ignore for mysql
		'username': 'tester',
		'password': 'password'
	}

### Example Usage

	insert = {
		'example_field_1': "test string",
		'example_field_2': 3,
		'example_field_3: False
	}
	insert = database_helper.clean_dict(insert)
	insert_id = db.insert_one('example_db_table', insert)