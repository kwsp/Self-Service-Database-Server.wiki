# Getting started on Unix (Linux, MacOS)

- [Development](#development)
- [Production](#production)

## Development

### Prerequisites

  * Python 3.6+
  * Docker
  * MS SQL Server (Docker image works, script to generate a sample database is provided)

### 1. Download the source code

```bash
git clone https://github.com/haolinnie/Self-Service-Database-Server.git
cd Self-Service-Database-Server
```

### 2. Create a sample MS SQL database in docker

* This pulls a MS SQL Server Ubuntu image from docker, starts a container and dumps sample data into the MS SQL Server.

```bash
make start_dev_db
```

* Alternatively, use your existing database server. If so, you must modify the `mssql_url` field in `credentials.config`. The format is given below. Only modify username, password, url, port and database name. 

```mssql_url = <SQL dialect>+<SQL driver>://<username>:<password>@<url>:<port>/<database name>```



### 3. Create a virtual environment and install python dependencies

```bash
make setup
source ./venv/bin/activate
```

### 4. Run tests

```bash
make test
```


## Production

### Prerequisites

  * Docker

### 1. Download the source code

```bash
git clone https://github.com/haolinnie/Self-Service-Database-Server.git
cd Self-Service-Database-Server
```

### 2. Configure the database

* Modify the `mssql_url` field in `credentials.config` to plug in your database. Only modify username, password, url, port and database name

`mssql_url = <SQL dialect>+<SQL driver>://<username>:<password>@<url>:<port>/<database name>`

Alternatively, save a SQL dump of your database in `data/create_sample_database_mssql.sql`, keep the default settings and use the provided script to generate a dev database.

```bash
make start_dev_db
```

### 3. Build the docker image

```bash
make build_api_docker
```

### 4. Run the docker image in a container

```bash
make run_api_docker
```

### Note
* The app runs on port 5100 by default. To change the port, modify both the `Dockerfile` and the `docker run` port number.

### 5. Stop the containers
```bash
make destroy_api_docker
make destroy_dev_db
```