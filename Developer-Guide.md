This document is for all developers / contributors of Shogi Playground.

## Getting Started

Here we introduce how to set up your local environment.

### 1. Install Prerequisites

- (Optional) [GNU Make](https://www.gnu.org/software/make/)

Some build commands are written in `Makefile`. You will need the `make` command to help automate the development process. Development commands are designed to be run on Mac OS.

- [Java SE Development Kit 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

The following development tools require Java 8 or later. From Oracle's website, install the latest version of Java Development Kit (JDK) on your platform.

Make sure to have JDK 8+ installed (output may vary).

```
$ java -version
java version "1.8.0_201"
Java(TM) SE Runtime Environment (build 1.8.0_201-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.201-b09, mixed mode)
```

Note: Please avoid using older versions than Java 8 u101. They will cause https certificate issues when `sbt` attempts to download dependencies.

- [sbt](https://www.scala-sbt.org/)

Shogi Playground is developed with Scala and the build tool `sbt`. Install the latest version of `sbt` from the link above.

Make sure to have `sbt` installed (output may vary). The version must be 1.0.0 or later.

```
$ sbt sbtVersion
[warn] No sbt.version set in project/build.properties, base directory: /proj/mogproject
[info] Set current project to mogproject (in build file:/proj/mogproject/)
[info] 1.2.8
```

- [Node.js](https://nodejs.org/en/download/)

Node.js and `npm` are required for unit-testing. Install the latest version of Node.js from the official website.

Make sure to have `npm` installed (output may vary).

```
$ npm -v
6.4.1
```

- [Python 3](https://www.python.org/downloads/)

We use Python 3 to launch a local web server for testing. Make sure that `python3` command is available on your platform.

```
$ python3 --version
Python 3.7.2
```

### 2. Clone Repositories

Shogi Playground depends on the follwoing repositories.

- [mog-core-scala](https://github.com/mogproject/mog-core-scala)

`mog-core-scala` is a library for core shogi functionalities and input / output definitions. The mate solver is included in this library. The library should work with both Scala and Scala.js.

Used for: Shogi Playground, Shogi Playground Live!, Shogi Bot, Shogi Playground APIs, [mog-image](https://github.com/mogproject/mog-image)

- [mog-frontend](https://github.com/mogproject/mog-frontend)

`mog-frontend` is a front-end library for Shogi Playground and Shogi Playground Live! Using the `git` command, please clone this repository.

Example: `git clone git@github.com:mogproject/mog-frontend.git`

Used for: Shogi Playground, Shogi Playground Live!

- mog-playground (this repository)

In most cases, you will not need to update the code in `mog-playground`.


### 3. Build mog-frontend



### Dependencies

| Library       | Purpose      | URL  |
|:--------------|:-------------|:-----|
|ecl_new.js     |Japanese character set decoder|http://www.drk7.jp/MT/archives/001324.html |

### For developers

##### Development

```
npm install jsdom
sbt gen-idea  # workaround
```

##### Testing

```
sbt
```

- In the `sbt` console

```
> ~fastOptJS
```

- In another terminal

```
make local
```

##### Publishing

```
make publish
```
