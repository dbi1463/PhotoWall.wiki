You can use the PhotoWall from the source code or download the executable JAR from [here](https://github.com/dbi1463/PhotoWall/releases/tag/1.0.0-snapshot)

### Build from source code

Clone the repository and use Maven to build the executable JAR:

```
mvn clean compile assembly:single
```

### Start the PhotoWall server

#### Prerequisite

- The PhotoWall requires **Java 8**.
- The PhotoWall listens the port `4567` (Spark default port) and please make sure that the fire wall allows the port before running the server.

Run the server in the background on Linux:

```
nohup java -jar [single-executable-jar-file.jar] &
```