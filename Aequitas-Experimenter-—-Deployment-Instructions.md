## Introduction

The Aequitas Experimenter is a Web application aimed at helping AI practitioners willing to create fair AI systems.

As a Web application, it is composed by a frontend and a backend Web services.
Both must be up and running, and properly configured to interact with each others, for the Experimenter to work correctly.

The frontend and backend services are implemented as a JavaScript and Python project, respectively, and their source code is hosted by two different GitHub repositories, namely:
- [`aequitas-frontend`](https://github.com/aequitas-aod/aequitas-frontend)
- [`aequitas-backend`](https://github.com/aequitas-aod/aequitas-backend)

Here we explain how to deploy them both, altogether, as a single coherent system which is presented to the user as the Aequitas Experimenter.

## On-premise vs. On-cloud

These deployment instructions are actually good for both the on-premise or on-cloud setups.

In the on-cloud setup, the Experimenter is installed onto one or more virtual machines, hosted by some IaaS provider of choice, and exposed to the public internet to make it usable from the general public. This implies data management responsibilities for the deployer.

Conversely, in the on-premise setup, the Experimenter is installed onto the user's machine(s), and it is accessed by local users only.

## Deployment steps

### Conceptual overview

Here's an overview of the infrastructural components of the Aequitas Experimenter:
1. the `frontend` service
2. ... which must be started after the `backend` service, and informed about the `backend`'s URL upon startup 
3. in turns, the `backend` service requires:
    1. an instance of the [Neo4J](https://neo4j.com/) graph database to be up and running, and to be informed about its URL and admin credentials upon startup
    2. an instance of the [Apache Kafka](https://kafka.apache.org/) event streamer to be up and running, and to be informed about its URL
4. Apache Kafka, in turns, requires an instance of the [Apache Zookeeper](https://zookeeper.apache.org/) distributed registry to be up and running, and to be informed about its address and port.

To account for these constraints, the startup order should be 4, 3.i and 3.ii, 3, 2, 1, and each item in the list should only be started after the previous one is healthy.

This procedure is hard and error-prone to be performed manually, and this is why we rely on [Docker Compose](https://docs.docker.com/compose/).

### Quick on-premise deployment with Docker Compose

So, put simply, the deployment steps are as simple as the following ones:

1. select the machine that should host the `backend` service
    - this machine should have enough computational power (CPU+memory) to host Neo4J, Kafka, Zookeeper, as well as any fair machine learning pipeline that the Experimenter's user may want to run via the Experimenter itself
    - this machine should also have Docker and Docker Compose installed on it
    - unless the user is fine with accessing the Experimenter via an URL such as `http://localhost`, this machine should also have a fixed IP address (and possibly DNS name) in order for the `frontend` service to be able to reach it

2. clone the [`aequitas-backend`](https://github.com/aequitas-aod/aequitas-backend) repository onto that machine (just the last commit is sufficient), via the following command
    ```bash
    git clone https://github.com/aequitas-aod/aequitas-backend --depth 1
    ```

    this shall create a local folder named `aequitas-backend`, and any subsequent step/command should be executed in there.

3. deploy the whole system via Docker Compose (this may require several minutes, on the very first run, as caches are being populated), ensuring that updated images are always being used, via the following command:
    ```bash
    docker compose up --pull always -d
    ```

4. that's it. You should now be able to see the Experimenter's UI in your browser, by browsing to the link <http://localhost:3213>. 
This would of course only work on a Web browser running the current machine, i.e. the one where Docker Compose was launched.
To make it work on other browsers too, follow the instructions in the next section.

5. To turn off the system, just run 
    ```bash
    docker compose down
    ```

    this will **not** delete the database and the data therein contained, so the next time you perform step 3 to start the system, the data would still be there.

    To tear down the system in such a way that the next startup is completely virgin, you should run
    ```bash
    docker compose down -v
    ```

### Assigning the Experimenter with a human-readable URL

1. Choose a target URL, say `http://experimenter.aequitas.yourdomain.eu`

2. Assign that domain name (`experimenter.aequitas.yourdomain.eu`) to the IP of the machine upon which the deployment instructions above are being executed

3. **Before** running `docker compose up ...` (i.e., before step 3 above): 
    1. Edit the `docker-compose.yml` file in such a way that, in the `frontend` section, the `NEXT_PUBLIC_BACKEND_URL` is assigned to your target URL, e.g.:
        ```bash
        # ...
        frontend:
          image: aequitaseu/frontend:latest
          container_name: ${AEQUITAS_FRONTEND_HOST}
          ports:
            - "${AEQUITAS_FRONTEND_PORT}:80"
          environment:
            NEXT_PUBLIC_BACKEND_URL: http://experimenter.aequitas.yourdomain.eu:${AEQUITAS_BACKEND_PORT}
          depends_on:
            backend:
              condition: service_healthy
        # ...
        ```

    2. Edit the `.env` file in such a way that the AEQUITAS_FRONTEND_PORT is set to `80`, e.g.:
        ```bash
        # ...
        AEQUITAS_FRONTEND_PORT=80
        # ...
        ```
