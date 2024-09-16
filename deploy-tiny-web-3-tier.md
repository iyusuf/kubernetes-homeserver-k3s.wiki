# Step-by-Step Guide to Building Your Web Application

This tutorial will guide you through building a full-stack web application with the components you requested, using Kubernetes, Docker, Python, FastAPI, PostgreSQL.

## Install Kubernetes K3s and Docker 

[Installation instruction is provided in another wiki page](K3S-Kubernetes-Installation-and-Configuration)

## First setup namespace and service account 

- cd to kubernetes-administration directory
- Run the following deployment files to create namespace that our applications will be using inside Kubernetes environment.

  ```bash
  kubectl apply -f namespace-serviceaccount.yaml 
  ```

- **NOTE**: If you receive a service account 'default' not found or something, please uncomment lines in yaml file and run it again.

- Check if namespace was created

  ```bash
  kubectl get namespaces
  ```

- You should get an output as follows:

  ```bash
  NAME              STATUS   AGE
  barebone-html     Active   2m52s
  default           Active   5d5h
  kube-node-lease   Active   5d5h
  kube-public       Active   5d5h
  kube-system       Active   5d5h
  ```

## Set Up PostgreSQL Database**

- Change directory to dbserver

- **Create a Dockerfile for PostgreSQL**:

    ```dockerfile
      FROM postgres:14
      ENV POSTGRES_USER=myuser
      ENV POSTGRES_PASSWORD=mypassword
      ENV POSTGRES_DB=mydatabase

      COPY init.sql /docker-entrypoint-initdb.d/
    ```

- **Create an `init.sql` file**:
  
   ```sql
    -- Create the persons table
    CREATE TABLE persons (
        id SERIAL PRIMARY KEY,
        first_name VARCHAR(50),
        last_name VARCHAR(50)
    );

    -- Insert three test rows into the persons table
    INSERT INTO persons (first_name, last_name) VALUES ('John', 'Doe');
    INSERT INTO persons (first_name, last_name) VALUES ('Jane', 'Smith');
    INSERT INTO persons (first_name, last_name) VALUES ('Emily', 'Johnson');

   ```

- **Build and Push the PostgreSQL Docker Image**

  > [[todo]]
  > **Docker container build file explanation**

- Build Kubernetes deployment and service file.

  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: pg-db
    namespace: tinyweb3tier
  spec:
    replicas: 1
    selector:
      matchLabels:
        app: pg-db
    template:
      metadata:
        labels:
          app: pg-db
      spec:
        containers:
        - name: pg-db
          image: iyusuf/dbserver:latest
          ports:
          - containerPort: 5432
          env:
          - name: POSTGRES_USER
            value: "myuser"
          - name: POSTGRES_PASSWORD
            value: "mypassword"
          - name: POSTGRES_DB
            value: "mydatabase"
  ---
  apiVersion: v1
  kind: Service
  metadata:
    name: pg-db-service
    namespace: tinyweb3tier
  spec:
    selector:
      app: pg-db
    ports:
      - protocol: TCP
        port: 5432      # The port that the Service will expose
        targetPort: 5432 # The port on the container to which the Service should forward traffic
    type: ClusterIP
  ```

> [[todo]]
> **Kubernetes deployment yaml explanation**

- Change directory to 'dbserver' and invoke following commands.
- Build Docker image and push to Docker Hub registry.

  ```bash
    docker build -t iyusuf/dbserver  -f Dockerfile-db .
    docker tag iyusuf/dbserver  iyusuf/dbserver:latest
    docker push iyusuf/dbserver:latest
  ```

- Deploy to Kubernetes

  ```bash
    kubectl apply -f database-pg-db.yaml
  ```

- Verify database in Kubernetes

  ```bash
    k get services -n tinyweb3tier
  ```

- If you want to make sure Postgres container is running and your database is loaded then do this step.
- Log in to pod and start psql to verify database data rows.

  ```bash
    > k get pods -n tinyweb3tier

      NAME                     READY   STATUS    RESTARTS   AGE
      pg-db-5f4b47c988-l4w9g   1/1     Running   0          82m

    > kubectl exec -it pg-db-5f4b47c988-l4w9g -n tinyweb3tier -- /bin/bash

      # root@pg-db-5f4b47c988-l4w9g:/# psql -U myuser -d mydatabase
  ```

- Database is functioning error free.

## **Set Up FastAPI Backend**

Here's a step-by-step guide to creating and running your FastAPI app named `fastapi-backend`, which will connect to a PostgreSQL database running in a Docker container:

- Create the FastAPI Application

- **Project Directory Structure**:
- Create the directory structure for your FastAPI project:
- It is a simple app with just two Python file. 
- main.py will act as a controller and a db.py file to communicate with a database.

   ```bash
   mkdir fastapi-backend
   cd fastapi-backend
   mkdir app
   touch app/main.py
   touch app/db.py
   ```

- **Create and Populate `app/main.py`**:

   This file contains the main entry point for your FastAPI application.

   ```python
   from fastapi import FastAPI, Depends
   from fastapi.middleware.cors import CORSMiddleware

   from app import db

   # Initialize the FastAPI app
   app = FastAPI()

   # Enable CORS
   app.add_middleware(
      CORSMiddleware,
      allow_origins=["*"],  # Allows all origins
      allow_credentials=True,
      allow_methods=["*"],  # Allows all methods
      allow_headers=["*"],  # Allows all headers
   )

   @app.get("/api/persons/")
   def get_persons():
      persons = db.get_data()
      return persons

   @app.get("/api/heartbeat/")
   def get_version():
      return "I am alive!!"
   ```

- **Create and Populate `app/db.py`**:
- This file handles the database connection setup.

   ```python
  import psycopg2
  import json

  def get_data():

      # Connect to your PostgreSQL database
      conn = psycopg2.connect(
          dbname="mydatabase",
          user="myuser",
          password="mypassword",
          host="pg-db-service", # host is the server address. In this case, it's the service name deinfed in the Kubernetes manifest file
          port="5432"
      )

      # Create a cursor object
      cursor = conn.cursor()

      # Execute a query to retrieve data from a table
      cursor.execute("SELECT * FROM persons")
      rows = cursor.fetchall()

      # Get the column names
      columns = [desc[0] for desc in cursor.description]

      # Convert the rows into a list of dictionaries
      data = [dict(zip(columns, row)) for row in rows]

      # Close the cursor and the connection
      cursor.close()
      conn.close()
      
      return data
   ```

- Create a `Dockerfile` for the FastAPI app:

   ```Dockerfile
      # Use the official PostgreSQL image from the Docker Hub
      FROM postgres:14

      # Set environment variables for the database
      ENV POSTGRES_USER=myuser
      ENV POSTGRES_PASSWORD=mypassword
      ENV POSTGRES_DB=mydatabase

      # Copy the SQL script to create the table into the Docker image
      COPY init.sql /docker-entrypoint-initdb.d/
   ```

- Create a `requirements.txt` file that lists the dependencies:

   ```text
      fastapi
      uvicorn
      sqlalchemy
      psycopg2-binary
   ```

- Assuming you have generated required Docker images and Python files please follow following instruction to deploy to Kubernetes. 

- **Build and Push the FastAPI Docker Image**:

```bash
  docker build -t fastapi-backend -f Dockerfile .
  docker tag fastapi-backend iyusuf/fastapi-backend:latest
  docker push iyusuf/fastapi-backend:latest
  # Apply the kubernetes deployment
  kubectl apply -f Deployment_fastapi.yaml
```

- Verify services got deployed to Kubernetes

   ```bash
  ❯ k get services -n barebone-html
  NAME                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
  fastapi-backend-service   NodePort    10.43.175.125   <none>        8080:30099/TCP   8s
  pg-db-service             ClusterIP   10.43.82.122    <none>        5432/TCP         20m

  ❯ curl http://localhost:30099/api/persons/
  [{"id":1,"first_name":"John","last_name":"Doe"},{"id":2,"first_name":"Jane","last_name":"Smith"},{"id":3,"first_name":"Emily","last_name":"Johnson"}]
   ```

## **Set Up a barebone HTML and pure Javascript based Web App**

- Build a html page with Javascript

  ```html
  <!DOCTYPE html>
  <html lang="en">
  <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>FastAPI Frontend</title>
      <script>
          async function fetchPersons() {
              const response = await fetch('/api/persons');
              const data = await response.json();
              let result = '';
              data.forEach(person => {
                  result += `<li>${person.first_name} ${person.last_name}</li>`;
              });
              document.getElementById('persons').innerHTML = result;
          }

      </script>
  </head>
  <body>
      <h1>Persons List 2</h1>
      <ul id="persons"></ul>
      <script>
          fetchPersons();
      </script>
  </body>
  </html>
  ```

- Create a Dockerfile

  ```Dockerfile
    # Use the official Nginx image as the base image
    FROM nginx:latest

    # Copy custom HTML file to the default Nginx directory
    COPY index.html /usr/share/nginx/html/index.html
  ```

- Create a Kubernetes Deployment file.
- Content of `Dockerfile_webpage.yaml`

  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: web-server1
    namespace: tinyweb3tier
  spec:
    replicas: 1
    selector:
      matchLabels:
        app: web-server1
    template:
      metadata:
        labels:
          app: web-server1
      spec:
        containers:
        - name: web-server1
          image: iyusuf/web-server1-image:latest
          imagePullPolicy: Always
          ports:
          - containerPort: 80
  ---
  apiVersion: v1
  kind: Service
  metadata:
    name: web-server1-service
    namespace: tinyweb3tier
  spec:
    selector:
      app: web-server1
    ports:
      - protocol: TCP
        port: 8080 # The port that the Service will expose (pod port)
        targetPort: 80 # The port on the container to which the Service should forward traffic
        nodePort: 30001
    type: NodePort
  ```

- Build Docker image and deploy to Kubernetes.

  ```bash
    #Web server 1 deployment
    docker build -t web-server1-image -f Dockerfile .
    docker tag web-server1-image iyusuf/web-server1-image:latest
    docker push iyusuf/web-server1-image:latest

    # Deploy to Kubernetes
    kubectl apply -f Deployment_webpage.yaml
  ```

## Setup Ingress to expose the web page

- Build Kubernetes manifests 

  ```yaml
  apiVersion: networking.k8s.io/v1
  kind: Ingress
  metadata:
    name: app-ingress
    namespace: tinyweb3tier
    annotations:
      traefik.ingress.kubernetes.io/router.entrypoints: web
  spec:
    rules:
    - http:
        paths:
        - path: /api
          pathType: Prefix
          backend:
            service:
              name: fastapi-backend-service
              port:
                number: 8000
        - path: /
          pathType: Prefix
          backend:
            service:
              name: web-server1-service
              port:
                number: 8080  # Ensure it matches the service definition
  ```

- Make sure port matches to your Kubernetes service definition file.
- Deploy to Kubernetes

```bash
  kubectl apply -f Ingress.yaml 
```

### Test your web app

- In this example Kubernetes node IP is 192.168.0.107
- Type http://192.168.0.107/ in a browser and you should be presented with the following web page. 

![image](webpage.png)

- Sample deployment diagram.
![image](image_diagram.png)