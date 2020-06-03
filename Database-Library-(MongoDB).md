## Using MongoDB

Install Nessicary Requirements:

    pip install pymongo

Example Config:

    db_config = {
        'driver': 'mongodb',
        'host': '127.0.0.1',
        'port': '27017',
        'database': 'flask-mvc-framework',
        'authorize': 'admin',
        'username': '',
        'password': ''
    }

### Example Usage

	insert = {
		'example_field_1': "test string",
		'example_field_2': 3,
		'example_field_3: False
	}
	insert = database_helper.clean_dict(insert)
	insert_id = db.insert_one('example_db_table', insert)