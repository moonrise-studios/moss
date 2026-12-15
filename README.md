
# moss

> **Spring-powered dependency injection and lifecycle management for Minecraft plugins**  
> PaperMC · BungeeCord · Velocity

Source repo: https://github.com/moonrise-studios/moss  
Organization: https://github.com/moonrise-studios

`moss` is a tiny library that embeds a Spring `ApplicationContext` inside your Minecraft plugin and wires everything together for you.

Instead of:
- Huge monolithic main classes  
- Static singletons everywhere  
- Manual wiring of listeners, services, commands  

…you get:
- Constructor injection with real DI  
- Lifecycle hooks for loading, enabling, and disabling beans
- Simple helpers to invoke and register beans across your plugin

This repository contains:
- Core Spring integration (`moss`)
- Platform bootstraps for Paper, BungeeCord, and Velocity
- Fully working example plugins for each platform

---

## Example Use-Cases:
* [Bungeecord Example](./example-plugins/bungeecord-plugin)
* [PaperMC Example](./example-plugins/paper-plugin)
* [Velocity Example](./example-plugins/velocity-plugin)

## Table of Contents
1. [Requirements](#requirements)
2. [Installation](#installation)
   - [Gradle (Groovy)](#gradle-groovy)
   - [Gradle (Kotlin DSL)](#gradle-kotlin-dsl)
   - [Maven](#maven)
3. [Core Concepts](#core-concepts)
   - [`@SpringComponent`](#springcomponent)
   - [Lifecycle interfaces](#lifecycle-interfaces)
   - [Reloading](#reloading)
   - [`invokeBeans(...)`](#invokebeans)
4. [Building from Source](#building-from-source)

---

## Requirements

The installation examples use Moss 1.2.3, Java 21, and Spring Context 6.2.13. Choose a Java runtime supported by your server or proxy. The Gradle examples use Shadow 9.2.2 and require Gradle 8.11 or later.

| Platform | Moss artifact | Platform API used by the examples | Plugin base class |
| --- | --- | --- | --- |
| Paper | `moss-paper` | `io.papermc.paper:paper-api:1.21.4-R0.1-SNAPSHOT` | `MossPaper` |
| BungeeCord | `moss-bungeecord` | `net.md-5:bungeecord-api:1.20-R0.2` | `MossBungee` |
| Velocity | `moss-velocity` | `com.velocitypowered:velocity-api:3.4.0-SNAPSHOT` | `MossVelocity` |

---

## Installation

Bundle your platform’s Moss artifact and `spring-context` in your plugin JAR. Relocate `gg.moonrise.moss` into your own plugin’s namespace when shading. Declare the server or proxy API as `compileOnly` in Gradle or `provided` in Maven.

Moss 1.2.3 is available from [Maven Central](https://central.sonatype.com/namespace/gg.moonrise.moss) under `gg.moonrise.moss`. For earlier releases or snapshots, use the [Moonrise releases repository](https://repo.moonrise.gg/repository/maven-releases/) or the [snapshots repository](https://repo.moonrise.gg/repository/maven-snapshots/).

Each platform artifact includes the common Moss types. Use `moss-common` in a separate platform-neutral module that needs those types.

### Gradle (Groovy)

```groovy
plugins {
    id 'java'
    id 'com.gradleup.shadow' version '9.2.2'
}

group = 'com.example.myplugin'
version = '1.0.0'

repositories {
    mavenCentral()
    maven {
        url = uri('https://repo.papermc.io/repository/maven-public/')
    }
}

dependencies {
    // Platform API
    compileOnly "io.papermc.paper:paper-api:1.21.4-R0.1-SNAPSHOT"

    // Spring
    implementation "org.springframework:spring-context:6.2.13"

    // Moss (Paper platform)
    implementation "gg.moonrise.moss:moss-paper:1.2.3"
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

tasks.named('shadowJar') {
    relocate "gg.moonrise.moss", "${project.group}.libs.moss"
}
```

### Gradle (Kotlin DSL)

```kotlin
plugins {
    java
    id("com.gradleup.shadow") version "9.2.2"
}

group = "com.example.myplugin"
version = "1.0.0"

repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:1.21.4-R0.1-SNAPSHOT")

    implementation("org.springframework:spring-context:6.2.13")
    implementation("gg.moonrise.moss:moss-paper:1.2.3")
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

tasks.shadowJar {
    relocate("gg.moonrise.moss", "${project.group}.libs.moss")
}
```

Run `./gradlew shadowJar` and copy the `-all.jar` from `build/libs/` into the server or proxy’s `plugins/` directory.

### Maven

Add the repository for the Paper API and include these dependencies in your `pom.xml`.

```xml
<repositories>
    <repository>
        <id>papermc</id>
        <url>https://repo.papermc.io/repository/maven-public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>io.papermc.paper</groupId>
        <artifactId>paper-api</artifactId>
        <version>1.21.4-R0.1-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>gg.moonrise.moss</groupId>
        <artifactId>moss-paper</artifactId>
        <version>1.2.3</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.2.13</version>
    </dependency>
</dependencies>
```

Set `maven.compiler.release` to `21`. Bind the Maven Shade plugin to `package`, relocate `gg.moonrise.moss` to your plugin’s namespace, and keep JAR minimization disabled for Spring’s runtime discovery. Run `mvn package` and install the shaded JAR from `target/`.

For BungeeCord, swap in the BungeeCord dependencies and add the [Minecraft libraries repository](https://libraries.minecraft.net/) for Brigadier. For Velocity, use the PaperMC repository and also declare the Velocity API as an annotation processor to generate `velocity-plugin.json`.

---

## Core Concepts

### `@SpringComponent`

```java
package gg.moonrise.moss.spring;

import org.springframework.stereotype.Component;

import java.lang.annotation.*;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Component
public @interface SpringComponent {
    String value() default "";
}
```

`@SpringComponent` is a thin wrapper around Spring’s `@Component`. You use it on any class that should be created and managed by the Spring `ApplicationContext` inside your plugin:

* Listeners
* Commands
* Services / Managers
* Repositories, etc.

**Important:**
Moss scans the package of your main plugin class and its sub-packages:

```java
private String basePackage() {
    return this.getClass().getPackageName();
}
```

So make sure your components live under the same package root as your main class, e.g.:

* Main plugin class: `com.example.myplugin.MyPlugin`
* Components: `com.example.myplugin.listener.*`, `com.example.myplugin.service.*`, etc.

---

### Lifecycle Interfaces

All lifecycle interfaces live in `gg.moonrise.moss.spring`:

#### `Loadable`

```java
public interface Loadable {
    void onLoad(GenericApplicationContext context);
}
```

Moss calls this hook after refreshing the Spring context. Use it for early initialization that needs the context. Paper and BungeeCord do this during plugin load. Velocity 1.2.3 does it during `ProxyInitializeEvent`. On the `snapshot` branch at `710d192`, Velocity loads the context in the base-class constructor.

To register a bean that another bean needs during construction, override `loadInitialComponents(AnnotationConfigApplicationContext context)`. Call `super.loadInitialComponents(context)` to keep the platform beans, then register your dependencies before component scanning and context refresh.

#### `Enableable`

```java
public interface Enableable {
    void onEnable();
}
```

Moss calls this hook during plugin enable on Paper and BungeeCord, or during `ProxyInitializeEvent` on Velocity. Use it to start services, schedule work, or register commands. Register Spring-managed listeners explicitly on Paper and BungeeCord. On Velocity, Moss registers beans that implement `gg.moonrise.moss.velocity.spring.Listener`.

#### `Disableable`

```java
public interface Disableable {
    void onDisable();
}
```

Moss calls this hook during plugin disable or `ProxyShutdownEvent`, before it closes the Spring context. Use it to flush data, close connections, or stop background work.

### Reloading

Calling `reload()` on the platform base class runs the disable phase, closes the context, creates a new context, and runs the load and enable phases. Look up beans again after reload to use the new instances. When overriding platform lifecycle methods, call the superclass methods so Moss can run its hooks.

---

### `invokeBeans(...)`

All platform base classes expose:

```java
public <T> void invokeBeans(
        Class<T> clazz,
        Consumer<T> consumer,
        BiConsumer<T, Exception> onFailure
)

public <T> void invokeBeans(
        Class<T> clazz,
        Consumer<T> consumer
)
```

* Finds **all** beans of type `clazz` in the Spring context.
* Invokes `consumer.accept(bean)` for each bean.
* If `consumer` throws, the overload with a failure handler calls it and continues if the handler returns normally. The two-argument overload stops processing the remaining beans.

Typical use cases:

* Register every `Listener` with the platform’s event system
* Register every `CommandExecutor` or similar
* Run an initialization pass over multiple services

---

## Building from Source

Clone the repository and run:

```bash
./gradlew publishToMavenLocal
```

To build one of the example plugins (shaded JAR):

```bash
# Paper example plugin
./gradlew :example-plugins:paper-plugin:build

# Bungee example plugin
./gradlew :example-plugins:bungeecord-plugin:build

# Velocity example plugin
./gradlew :example-plugins:velocity-plugin:build
```

The shaded JARs will be in `example-plugins/<module>/build/libs`.

## Publishing to Maven Central

Push the same new release version to all four library modules on the `release` branch. GitHub Actions tests the build and publishes the signed Common, Paper, BungeeCord, and Velocity artifacts. The **Maven Central** workflow can also be run manually against `release`.

GitHub Actions uses `MAVEN_CENTRAL_USERNAME` and `MAVEN_CENTRAL_PASSWORD` from a Sonatype user token with publishing access to `gg.moonrise`. Set `MAVEN_CENTRAL_SIGNING_KEY` to the ASCII-armored private key and `MAVEN_CENTRAL_SIGNING_PASSWORD` to its passphrase. The public key must be available from a keyserver supported by Central.

---

## AI runtime files

This repository now carries shared Moonrise runtime files for:

- `AGENTS.md`
- `CLAUDE.md`
- `GEMINI.md`
- `.github/copilot-instructions.md`
- `.github/agents/*.agent.md`
- `.claude/agents/*.md`
- `.gemini/agents/*.md`
