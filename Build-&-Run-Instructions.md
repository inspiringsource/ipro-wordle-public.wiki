# Build & Run Instructions

Standard Maven run

## build and run:

```bash
mvn clean package
java -jar target/wordle-1.0-SNAPSHOT.jar
```

Alternatively:

```bash
mvn clean package exec:java
```

⸻

## Run Script (macOS / Linux)

To simplify starting the application, create a small shell script.

### Create the script

In the project root directory:

```bash
touch runWordle.sh
```

### Add the following content:

```nano
#!/bin/bash
mvn clean package && java -jar target/wordle-1.0-SNAPSHOT.jar
```


### Make the script executable

```bash
chmod +x runWordle.sh
```

⸻

### Run the application

```bash
./runWordle.sh
```
