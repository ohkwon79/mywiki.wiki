이 문서는 https://openjdk.org/projects/jigsaw/quick-start 를 한글로 번역한 것입니다.

# Project Jigsaw: Module System Quick-Start Guide
이 문서는 개발자가 모듈을 시작할 수 있도록 몇 가지 간단한 예를 제공합니다.

예제의 파일 경로는 슬래시를 사용하고 경로 구분 기호는 콜론입니다. Microsoft Windows의 개발자는 경로 구분 기호로 백슬래시와 세미콜론이 있는 파일 경로를 사용해야 합니다.

* [Greetings](#greetings)
* [Greetings world](#greetingsworld)
* [Multi-module compilation](https://openjdk.org/projects/jigsaw/quick-start#multimodulecompile)
* [Packaging](https://openjdk.org/projects/jigsaw/quick-start#packaging)
* [Missing requires or missing exports](https://openjdk.org/projects/jigsaw/quick-start#missing)
* [Services](https://openjdk.org/projects/jigsaw/quick-start#services)
* [The linker](https://openjdk.org/projects/jigsaw/quick-start#linker)
* [--patch-module](https://openjdk.org/projects/jigsaw/quick-start#xoverride)

## Greetings
첫 번째 예제는 단순히 "Greetings!"를 출력하는 com.greetings라는 모듈입니다. 모듈은 모듈 선언(module-info.java)과 기본 클래스의 두 가지 소스 파일로 구성됩니다.

규칙에 따라 모듈의 소스 코드는 모듈 이름인 디렉터리에 있습니다.

> src/com.greetings/com/greetings/Main.java  
> src/com.greetings/module-info.java

```
$ cat src/com.greetings/module-info.java
module com.greetings { }

$ cat src/com.greetings/com/greetings/Main.java
package com.greetings;
public class Main {
    public static void main(String[] args) {
        System.out.println("Greetings!");
    }
}
```
소스 코드는 다음 명령을 사용하여 mods/com.greetings 디렉토리로 컴파일됩니다.

```
$ mkdir -p mods/com.greetings

$ javac -d mods/com.greetings \
    src/com.greetings/module-info.java \
    src/com.greetings/com/greetings/Main.java
```

이제 다음 명령을 사용하여 예제를 실행합니다.
```
$ java --module-path mods -m com.greetings/com.greetings.Main
```
--module-path는 모듈 경로이며 해당 값은 모듈을 포함하는 하나 이상의 디렉토리입니다. -m 옵션은 기본 모듈을 지정하며 슬래시 뒤의 값은 모듈에 있는 기본 클래스의 클래스 이름입니다.

## Greetings world
이 두 번째 예는 모듈 선언을 업데이트하여 모듈 org.astro에 대한 종속성을 선언합니다. 모듈 org.astro는 API 패키지 org.astro를 내보냅니다.
```
src/org.astro/module-info.java
src/org.astro/org/astro/World.java
src/com.greetings/com/greetings/Main.java
src/com.greetings/module-info.java

$ cat src/org.astro/module-info.java
module org.astro {
    exports org.astro;
}

$ cat src/org.astro/org/astro/World.java
package org.astro;
public class World {
    public static String name() {
        return "world";
    }
}

$ cat src/com.greetings/module-info.java
module com.greetings {
    requires org.astro;
}

$ cat src/com.greetings/com/greetings/Main.java
package com.greetings;
import org.astro.World;
public class Main {
    public static void main(String[] args) {
        System.out.format("Greetings %s!%n", World.name());
    }
}
```
모듈은 한 번에 하나씩 컴파일됩니다. 모듈 com.greetings를 컴파일하기 위한 javac 명령은 모듈 경로를 지정하여 모듈 org.astro에 대한 참조와 내보낸 패키지의 유형을 확인할 수 있습니다.
```
$ mkdir -p mods/org.astro mods/com.greetings

$ javac -d mods/org.astro \
    src/org.astro/module-info.java src/org.astro/org/astro/World.java

$ javac --module-path mods -d mods/com.greetings \
    src/com.greetings/module-info.java src/com.greetings/com/greetings/Main.java
```
예제는 첫 번째 예제와 정확히 같은 방식으로 실행됩니다.
```
$ java --module-path mods -m com.greetings/com.greetings.Main
Greetings world!
```

## Multi-module compilation
이전 예제에서 com.greetings 모듈과 org.astro 모듈은 별도로 컴파일되었습니다. 하나의 javac 명령으로 여러 모듈을 컴파일하는 것도 가능합니다.
```
$ mkdir mods

$ javac -d mods --module-source-path src $(find src -name "*.java")

$ find mods -type f
mods/com.greetings/com/greetings/Main.class
mods/com.greetings/module-info.class
mods/org.astro/module-info.class
mods/org.astro/org/astro/World.class
```

## Packaging
지금까지의 예에서 컴파일된 모듈의 내용은 파일 시스템에 분산됩니다. 운송 및 배치 목적을 위해 일반적으로 모듈을 modular JAR로 패키징하는 것이 더 편리합니다. modular JAR은 최상위 디렉토리에 module-info.class가 있는 일반 JAR 파일입니다. 다음 예제는 mlib 디렉토리에 org.astro@1.0.jar 및 com.greetings.jar을 생성합니다.
```
$ mkdir mlib

$ jar --create --file=mlib/org.astro@1.0.jar \
    --module-version=1.0 -C mods/org.astro .

$ jar --create --file=mlib/com.greetings.jar \
    --main-class=com.greetings.Main -C mods/com.greetings .

$ ls mlib
com.greetings.jar   org.astro@1.0.jar
```
이 예에서 모듈 org.astro는 해당 버전이 1.0임을 나타내도록 패키징됩니다. 모듈 com.greetings는 기본 클래스가 com.greetings.Main임을 나타내도록 패키징되었습니다. 이제 메인 클래스를 지정할 필요 없이 com.greetings 모듈을 실행할 수 있습니다.
```
$ java -p mlib -m com.greetings
Greetings world!
```
--module-path의 대안으로 -p를 사용하여 명령줄도 단축됩니다.
jar 도구에는 많은 새 옵션(jar -help 참조)이 있으며 그 중 하나는 modular JAR로 패키징된 모듈에 대한 모듈 선언을 print하는 것입니다.
```
$ jar --describe-module --file=mlib/org.astro@1.0.jar
org.astro@1.0 jar:file:///d/mlib/org.astro@1.0.jar/!module-info.class
exports org.astro
requires java.base mandated
```

## Missing requires or missing exports
이제 com.greetings 모듈 선언에서 requires를 실수로 생략했을 때 이전 예제에서 어떤 일이 발생하는지 살펴보겠습니다.
```
$ cat src/com.greetings/module-info.java
module com.greetings {
    // requires org.astro;
}

$ javac --module-path mods -d mods/com.greetings \
    src/com.greetings/module-info.java src/com.greetings/com/greetings/Main.java
src/com.greetings/com/greetings/Main.java:2: error: package org.astro is not visible
    import org.astro.World;
              ^
  (package org.astro is declared in module org.astro, but module com.greetings does not read it)
1 error
```
이제 이 모듈 선언을 수정하지만 다른 실수를 도입합니다. 이번에는 org.astro 모듈 선언에서 exports를 생략합니다.
```
$ cat src/com.greetings/module-info.java
module com.greetings {
    requires org.astro;
}
$ cat src/org.astro/module-info.java
module org.astro {
    // exports org.astro;
}

$ javac --module-path mods -d mods/com.greetings \
    src/com.greetings/module-info.java src/com.greetings/com/greetings/Main.java
$ javac --module-path mods -d mods/com.greetings \
    src/com.greetings/module-info.java src/com.greetings/com/greetings/Main.java
src/com.greetings/com/greetings/Main.java:2: error: package org.astro is not visible
    import org.astro.World;
                  ^
  (package org.astro is declared in module org.astro, which does not export it)
1 error
```

## Services
Services allow for loose coupling between service consumers modules and service providers modules.
This example has a service consumer module and a service provider module:

module com.socket exports an API for network sockets. The API is in package com.socket so this package is exported. The API is pluggable to allow for alternative implementations. The service type is class com.socket.spi.NetworkSocketProvider in the same module and thus package com.socket.spi is also exported.
module org.fastsocket is a service provider module. It provides an implementation of com.socket.spi.NetworkSocketProvider. It does not export any packages.
The following is the source code for module com.socket .
    $ cat src/com.socket/module-info.java
    module com.socket {
        exports com.socket;
        exports com.socket.spi;
        uses com.socket.spi.NetworkSocketProvider;
    }

    $ cat src/com.socket/com/socket/NetworkSocket.java
    package com.socket;

    import java.io.Closeable;
    import java.util.Iterator;
    import java.util.ServiceLoader;

    import com.socket.spi.NetworkSocketProvider;

    public abstract class NetworkSocket implements Closeable {
        protected NetworkSocket() { }

        public static NetworkSocket open() {
            ServiceLoader<NetworkSocketProvider> sl
                = ServiceLoader.load(NetworkSocketProvider.class);
            Iterator<NetworkSocketProvider> iter = sl.iterator();
            if (!iter.hasNext())
                throw new RuntimeException("No service providers found!");
            NetworkSocketProvider provider = iter.next();
            return provider.openNetworkSocket();
        }
    }


    $ cat src/com.socket/com/socket/spi/NetworkSocketProvider.java
    package com.socket.spi;

    import com.socket.NetworkSocket;

    public abstract class NetworkSocketProvider {
        protected NetworkSocketProvider() { }

        public abstract NetworkSocket openNetworkSocket();
    }
The following is the source code for module org.fastsocket .
    $ cat src/org.fastsocket/module-info.java
    module org.fastsocket {
        requires com.socket;
        provides com.socket.spi.NetworkSocketProvider
            with org.fastsocket.FastNetworkSocketProvider;
    }

    $ cat src/org.fastsocket/org/fastsocket/FastNetworkSocketProvider.java
    package org.fastsocket;

    import com.socket.NetworkSocket;
    import com.socket.spi.NetworkSocketProvider;

    public class FastNetworkSocketProvider extends NetworkSocketProvider {
        public FastNetworkSocketProvider() { }

        @Override
        public NetworkSocket openNetworkSocket() {
            return new FastNetworkSocket();
        }
    }

    $ cat src/org.fastsocket/org/fastsocket/FastNetworkSocket.java
    package org.fastsocket;

    import com.socket.NetworkSocket;

    class FastNetworkSocket extends NetworkSocket {
        FastNetworkSocket() { }
        public void close() { }
    }
For simplicity, we compile both modules together. In practice then the service consumer module and service provider modules will nearly always be compiled separately.
    $ mkdir mods
    $ javac -d mods --module-source-path src $(find src -name "*.java")
Finally we modify our module com.greetings to use the API.

    $ cat src/com.greetings/module-info.java
    module com.greetings {
        requires com.socket;
    }

    $ cat src/com.greetings/com/greetings/Main.java
    package com.greetings;

    import com.socket.NetworkSocket;

    public class Main {
        public static void main(String[] args) {
            NetworkSocket s = NetworkSocket.open();
            System.out.println(s.getClass());
        }
    }


    $ javac -d mods/com.greetings/ -p mods $(find src/com.greetings/ -name "*.java")
Finally we run it:
    $ java -p mods -m com.greetings/com.greetings.Main
    class org.fastsocket.FastNetworkSocket
The output confirms that the service provider has been located and that it was used as the factory for the NetworkSocket.
The linker
jlink is the linker tool and can be used to link a set of modules, along with their transitive dependences, to create a custom modular run-time image (see [JEP 220](http://openjdk.java.net/jeps/220)).
The tool currently requires that modules on the module path be packaged in modular JAR or JMOD format. The JDK build packages the standard and JDK-specific modules in JMOD format.

The following example creates a run-time image that contains the module com.greetings and its transitive dependences:

    jlink --module-path $JAVA_HOME/jmods:mlib --add-modules com.greetings --output greetingsapp
The value to --module-path is a PATH of directories containing the packaged modules. Replace the path separator ':' with ';' on Microsoft Windows.
$JAVA_HOME/jmods is the directory containing java.base.jmod and the other standard and JDK modules.

The directory mlib on the module path contains the artifact for module com.greetings.

The jlink tool supports many advanced options to customize the generated image, see jlink --help for more options.

--patch-module
Developers that checkout java.util.concurrent classes from Doug Lea's CVS will be used to compiling the source files and deploying those classes with -Xbootclasspath/p.
-Xbootclasspath/p has been removed, its module replacement is the option --patch-module to override classes in a module. It can also be used to augment the contents of module. The --patch-module option is also supported by javac to compile code "as if" part of the module.

Here's an example that compiles a new version of java.util.concurrent.ConcurrentHashMap and uses it at run-time:

    javac --patch-module java.base=src -d mypatches/java.base \
        src/java.base/java/util/concurrent/ConcurrentHashMap.java

    java --patch-module java.base=mypatches/java.base ...
More information
[The State of the Module System](https://openjdk.org/projects/jigsaw/spec/sotms/)
[JEP 261: Module System](http://openjdk.java.net/jeps/261)
[Project Jigsaw](http://openjdk.java.net/projects/jigsaw/)
Feedback
Please send usage questions and experience reports to the [jigsaw-dev](http://mail.openjdk.java.net/mailman/listinfo/jigsaw-dev) list. Specific suggestions about the design of the module system should be sent to the JSR 376 Expert Group's [comments list](mailto:jpms-spec-comments@openjdk.java.net).