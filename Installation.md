
Standard installation
---------------------
You can download and install Go-Web by following these steps:
1. Download Go-Web release from [GitHub](https://github.com/RobyFerro/go-web/releases)
2. Extract the content in you project root
3. Rename the `config.yaml.example` file in the project root by removing the `.example` suffix
4. Download all dependencies by executing `go mod download` in project root
5. Build CLI utility with `make build-cli`
6. Execute `./alfred show:commands` to see all available commands
6. Execute `go run .` to runs the http server

Docker
---------------------
Go-Web provides a docker-compose.yml file that allows developers to easily set up a new development environment: this requires both Docker and Docker-compose installed on the development system.


_The docker-compose.yml defines several services, i.e. it is configured for providing instances of MySQL, Redis, MongoDB and ElasticSearch; if needed, instances of other services may be added by modifying the docker-compose.yml file._

Compile and run
---------------------

If you'd like to run Go-web in order to try your new implementation you can run the following command:

`make run`

To compile the entire project you just need to run:

`make build`

Then to start you can simply run of your Go-Web commands:

`./goweb`

The server will start listening on port defined in file config.yml.



