# Getting started on Windows

- [Production](#production)
- [Development](#development)

## Production

* Deploying with [Docker](https://docs.docker.com/docker-for-windows/) is **highly recommended** and trivial to setup. Please follow the link to install Docker on Windows. There is a tested Dockerfile that will run the API server on port 5100 with a Gunicorn server.

### 1. Get the source code

```powershell
git clone https://github.com/haolinnie/Self-Service-Database-Server.git
cd Self-Service-Database-Server
```

### 2. Configure the database

* Modify the mssql_url field in `credentials.config` to plug in your database. Only modify username, password, url, port and database name.
`mssql_url = <SQL dialect>+<SQL driver>://<username>:<password>@<url>:<port>/<database name>`

### 3. Build the docker image

* Go to the project root directory and run the following command to build a Docker image tagged as `ssd_server:latest`

```powershell
docker build -t ssd_server:latest .
```

### 4. Start the container

*Execute the following command to run this docker image detached in a container named `ssd_container`, exposing port 5100. This container will destroy itself when it is stopped (preferred for stateless apps).

```powershell
docker run -d --rm -p 5100:5100 --name ssd_container ssd_server
```

* Ideally the IP of this container(s) should be shielded behind a reverse proxy like [NGINX](https://www.nginx.com/). Configuration of a reverse proxy depends on the use case is thus not provided.

## Development

### Setup

* For debug purposes, the following procedure to setup the app is tested on Windows 10 **Powershell**. Make sure you set the following in Powershell so python virtual environments can be properly activated. 

```powershell
Set-ExecutionPolicy RemoteSigned
```

### 1. Get the source code

```powershell
git clone https://github.com/haolinnie/Self-Service-Database-Server.git
cd Self-Service-Database-Server
```

### 2. Add database configurations

* Edit the credentials.config file to plug in your MS SQL Server database credentials. OR keep the configuration as is and run the following command to start a development database server in a container named `sql1` initialized with sample data in Docker.

```powershell
docker run --rm -e 'ACCEPT_EULA=Y' -e 'MSSQL_SA_PASSWORD=yourStrong(!)Password' \
   -p 1433:1433 --name sql1 \
   -d mcr.microsoft.com/mssql/server:2019-GA-ubuntu-16.04

docker cp data/create_sample_database_mssql.sql sql1:/tmp
docker exec -it sql1 /opt/mssql-tools/bin/sqlcmd \
   -S localhost -U SA -P "yourStrong(!)Password" \
   -i '/tmp/create_sample_database_mssql.sql'
```

### 3. Create a python virtual environment

```powershell
python3 -m venv venv
.\venv\Scripts\Activate.ps1
```

* At this point you should see the `(venv)` prefix on your PowerShell prompt.

### 4. Install dependencies

```powershell
pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

### 5. Run the development server

```powershell
$env:FLASK_APP = "api:create_app()"
$env:FLASK_RUN_PORT = 5100
flask run
```

### 6. Play around

* Go to `http://127.0.0.1:5100/` in a browser to test out the debugger :)

