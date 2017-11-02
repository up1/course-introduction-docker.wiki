## Docker images
* [OpenJDK](https://hub.docker.com/_/openjdk/)

## Example
```
public class Hello {
  public static void main(String... args) {
    System.out.println("Hello World");
  }
}
```

## Run java with Docker

Compile java
```
docker container run --rm -v $(pwd):/somkiat/src \
 -w /somkiat/src \
 openjdk:8u131-jdk-alpine \
 javac Hello.java
```

Run java
```
docker container run --rm -v $(pwd):/somkiat/src \
 -w /somkiat/src \
 openjdk:8u131-jdk-alpine \
 java Hello
```
