이 문서는 https://openjdk.org/projects/jigsaw/spec/sotms/ 를 한글로 번역한 것입니다.

# The State of the Module System
AUTOMATIC EDITION

Mark Reinhold

2016/3/8 08:18 -0800 [e36c992f7fd1]  
Copyright © 2016 Oracle and/or its affiliates · All Rights Reserved  
This version: http://openjdk.java.net/projects/jigsaw/spec/sotms/2016-03-08  
Latest version: http://openjdk.java.net/projects/jigsaw/spec/sotms/  
Comments to: [jpms-spec-comments@openjdk.java.net](http://mail.openjdk.java.net/mailman/listinfo/jpms-spec-comments)

> 이 문서는 약간 오래된 것입니다. 기본 개념은 변경되지 않았지만 requires public directive가 requires transitive로 이름이 변경되었으며 몇 가지 추가 기능이 추가되었습니다. 업데이트가 준비 중이며 준비되면 여기에 게시됩니다.

이것은 [Project Jigsaw](http://openjdk.java.net/projects/jigsaw/)에서 프로토타이핑되고 [JSR 376: The Java Platform Module System](http://openjdk.java.net/projects/jigsaw/spec/)에 대해 제안된 Java SE 플랫폼의 향상된 기능에 대한 비공식 개요입니다. [관련 문서](http://openjdk.java.net/jeps/261)에서는 JSR의 범위를 벗어나는 JDK 관련 도구 및 API의 개선 사항에 대해 설명합니다.

[JSR](http://openjdk.java.net/projects/jigsaw/spec/)에 설명된 대로 모듈 시스템의 특정 목표는 다음을 제공하는 것입니다.

* 깨지기 쉽고 오류가 발생하기 쉬운 class-path 메커니즘을 프로그램 구성 요소가 서로에 대한 명시적 종속성을 선언하는 수단으로 대체하는 신뢰할 수 있는 구성
* 강력한 캡슐화: 구성 요소가 다른 구성 요소에서 액세스할 수 있는 공개 유형과 액세스할 수 없는 유형을 선언할 수 있도록 합니다.

이러한 기능은 확장 가능한 플랫폼, 더 큰 플랫폼 무결성 및 향상된 성능을 가능하게 하므로 응용 프로그램 개발자, 라이브러리 개발자 및 Java SE 플랫폼 자체의 구현자에게 직간접적으로 도움이 됩니다.

## Contents


이것은 이 문서의 두 번째 버전입니다. [초판](http://openjdk.java.net/projects/jigsaw/spec/sotms/2015-09-08)에 비해 이 판은 [호환성 및 마이그레이션](https://openjdk.org/projects/jigsaw/spec/sotms/#compatibility--migration)에 대한 자료를 소개하고, [reflective readability](https://openjdk.org/projects/jigsaw/spec/sotms/#reflective-readability)에 대한 설명을 수정하고, 내러티브의 흐름을 개선하기 위해 텍스트를 재정렬하고, 더 쉽게 탐색할 수 있도록 섹션 및 하위 섹션의 2단계 계층 구조로 구성됩니다.

디자인에는 아직 [해결되지 않은 문제](http://openjdk.java.net/projects/jigsaw/spec/issues/)가 많이 있으며 해결 방법은 이 문서의 향후 버전에 반영될 것입니다.


# 1 MODULE 정의(DEFINING MODULES)
개발자에게 접근 가능하고 기존 tool chain에서 지원 가능한 방식으로 안정적인 구성과 강력한 캡슐화를 제공하기 위해 우리는 module을 근본적인 새로운 종류의 Java 프로그램 구성 요소로 취급합니다. _module_은 이름이 지정되고 자체 설명적인 코드 및 데이터 모음입니다. 코드는 type, 즉 Java class 및 interface를 포함하는 package 세트로 구성됩니다. 해당 데이터에는 resource 및 기타 종류의 정적 정보가 포함됩니다.

## 1.1 모듈 선언(Module declarations)
모듈의 자체 설명은 Java 프로그래밍 언어의 새로운 구성인 _모듈 선언_으로 표현됩니다. 가능한 가장 간단한 모듈 선언은 단순히 모듈의 이름을 지정합니다:
```java
module com.foo.bar { }
```
하나 이상의 require 절을 추가하여 모듈이 compile-time과 run-time 모두에서 이름으로 다른 모듈에 종속됨을 선언할 수 있습니다.
```java
module com.foo.bar {
    requires org.barz.qux;
    exports com.foo.bar.alpha;
    exports com.foo.bar.beta;
}
```
모듈의 선언에 exports 절이 포함되어 있지 않으면 어떤 유형도 다른 모듈로 내보내지 않습니다.

모듈 선언의 소스 코드는 규칙에 따라 모듈 소스 파일 계층 구조의 루트에 있는 module-info.java라는 파일에 배치됩니다. 예를 들어 com.foo.bar 모듈의 소스 파일에는 다음이 포함될 수 있습니다.

```java
module-info.java
com/foo/bar/alpha/AlphaFactory.java
com/foo/bar/alpha/Alpha.java
...

```
모듈 선언은 규칙에 따라 module-info.class라는 파일로 컴파일되며 class-file 출력 디렉터리에 유사하게 배치됩니다.

모듈 이름은 패키지 이름처럼 충돌하지 않아야 합니다. 모듈 이름을 지정하는 데 권장되는 방법은 패키지 이름 지정에 오랫동안 권장되는 역방향 도메인 이름 패턴을 사용하는 것입니다. 따라서 모듈 이름은 내보낸 패키지 이름의 접두사가 되는 경우가 많지만 이 관계는 필수는 아닙니다.

모듈의 선언에는 버전 문자열이 포함되지 않으며 의존하는 모듈의 버전 문자열에 대한 제약도 포함되지 않습니다. 이것은 의도적인 것입니다. 버전 선택 문제를 해결하는 것은 모듈 시스템의 [목표가 아니며](http://openjdk.java.net/projects/jigsaw/spec/reqs/02#version-selection), 이 문제는 build tool들과 container application들에게 남겨두는 것이 가장 좋습니다.

모듈 선언은 몇 가지 이유로 자체 언어나 표기법이 아니라 Java 프로그래밍 언어의 일부입니다. 가장 중요한 것 중 하나는 [_단계에 걸쳐 충실도_](http://openjdk.java.net/projects/jigsaw/spec/reqs/02#fidelity-across-all-phases)를 달성하기 위해, 즉 모듈 시스템이 compile time과 run time 모두에서 동일한 방식으로 작동하도록 하기 위해 compile time과 run time 모두에서 모듈 정보를 사용할 수 있어야 한다는 것입니다. 따라서 많은 종류의 오류를 방지하거나 적어도 진단 및 복구가 더 쉬운 compile time에 더 일찍 보고될 수 있습니다.

모듈의 다른 소스 파일과 함께 JVM(Java Virtual Machine)에서 사용하기 위한 클래스 파일로 컴파일되는 소스 파일의 모듈 선언을 표현하는 것은 충실도를 확립하는 자연스러운 방법입니다. 이 접근 방식은 개발자에게 즉시 친숙할 것이며 IDE 및 빌드 도구가 지원하는 데 어렵지 않습니다. 특히 IDE는 구성 요소의 프로젝트 설명에서 이미 사용할 수 있는 정보에서 requires 절을 합성하여 기존 구성 요소에 대한 초기 모듈 선언을 제안할 수 있습니다.

## 1.2 모듈 아티펙트(Module artifacts)
기존 도구는 이미 JAR 파일을 생성, 조작 및 사용할 수 있으므로 채택 및 마이그레이션을 쉽게 하기 위해 _modular JAR 파일_을 정의합니다. modular JAR 파일은 루트 디렉토리에 module-info.class 파일도 포함한다는 점을 제외하면 모든 면에서 일반 JAR 파일과 같습니다. 예를 들어 위의 com.foo.bar 모듈에 대한 modular JAR 파일에는 다음 내용이 있을 수 있습니다.
```
META-INF/
META-INF/MANIFEST.MF
module-info.class
com/foo/bar/alpha/AlphaFactory.class
com/foo/bar/alpha/Alpha.class
...
```
modular JAR 파일을 모듈로 사용할 수 있으며, 이 경우 module-info.class 파일은 모듈 선언을 포함합니다. 또는 일반 class-path에 배치할 수 있으며 이 경우 해당 module-info.class 파일은 무시됩니다. modular JAR 파일을 사용하면 라이브러리 관리자가 Java SE 9 이상에서 모듈로 작동하고 모든 릴리스에서 class-path에서 일반 JAR 파일로 작동하는 단일 아티팩트를 제공할 수 있습니다. jar 도구를 포함하는 Java SE 9의 구현은 modular JAR 파일을 쉽게 생성할 수 있도록 해당 도구를 향상시킬 것으로 기대합니다.

Java SE 플랫폼의 참조 구현인 JDK를 모듈화하기 위해 JAR 파일을 넘어서는 새로운 아티팩트 형식을 도입하여 네이티브 코드, 구성 파일 및 JAR 파일과는 전혀 맞지 않는 기타 종류의 데이터를 수용합니다. 이 형식은 소스 파일에서 모듈 선언을 표현하고 클래스 파일로 컴파일하는 또 다른 이점을 활용합니다. 즉, 클래스 파일은 특정 아티팩트 형식과 독립적입니다. 잠정적으로 "JMOD"라고 명명된 이 새로운 형식을 표준화해야 하는지 여부는 아직 결정되지 않았습니다.

## 1.3 모듈 디스크립터(Module descriptors)
모듈 선언을 클래스 파일로 컴파일하는 것의 마지막 이점은 클래스 파일이 [이미 정확하게 정의되고 확장 가능한 형식](http://docs.oracle.com/javase/specs/jvms/se8/html/jvms-4.html#jvms-4.7.1)을 가지고 있다는 것입니다. 따라서 우리는 module-info.class 파일을 더 일반적이고 가벼운 _module descriptors_로 간주할 수 있습니다. 이 디스크립터는 소스 수준 모듈 선언의 컴파일된 형식뿐만 아니라 초기 컴파일시에 삽입되어 class-file 속성(attributes)으로 기록된 추가적인 종류의 정보도 포함합니다.

예를 들어 IDE 또는 빌드 타임 패키징 도구는 모듈의 버전, 제목, 설명 및 라이센스와 같은 문서 정보가 포함된 속성을 삽입할 수 있습니다. 이 정보는 문서화, 진단 및 디버깅에 사용하기 위해 모듈 시스템의 리플렉션 기능을 통해 컴파일 타임과 런타임에 읽을 수 있습니다. 또한 OS별 패키지 아티팩트 구성의 다운스트림 도구에서 사용할 수도 있습니다. 특정 속성 세트는 표준화되지만 Java class-file 형식은 확장 가능하므로 다른 도구 및 프레임워크에서 필요에 따라 추가 속성을 정의할 수 있습니다. 비표준 속성은 모듈 시스템 자체의 동작에 영향을 미치지 않습니다.

## 1.4 플랫폼 모듈(Platform modules)
Java SE 9 플랫폼 사양은 모듈 시스템을 사용하여 플랫폼을 일련의 모듈로 나눕니다. Java SE 9 플랫폼의 구현에는 모든 플랫폼 모듈이 포함될 수도 있고 일부만 포함될 수도 있습니다.

어쨌든 모듈 시스템에 특별히 알려진 유일한 모듈은 java.base라는 기본 모듈입니다. 기본 모듈은 모듈 시스템 자체를 포함하여 플랫폼의 모든 핵심 패키지를 정의하고 내보냅니다.
```java
module java.base {
    exports java.io;
    exports java.lang;
    exports java.lang.annotation;
    exports java.lang.invoke;
    exports java.lang.module;
    exports java.lang.ref;
    exports java.lang.reflect;
    exports java.math;
    exports java.net;
    ...
}
```
base 모듈은 항상 존재합니다. 다른 모든 모듈은 base 모듈에 암시적으로 의존하지만 base 모듈은 다른 모듈에 의존하지 않습니다.

나머지 플랫폼 모듈은 네이밍에 "java." 접두어를 공유합니다. 예를 들어 데이터베이스 연결을 위한 java.sql, XML 처리를 위한 java.xml 및 로깅을 위한 java.logging 등이 있습니다. Java SE 9 플랫폼 사양에 정의되지 않았지만 JDK에 포함되는 모듈은 규칙에 따라 네이밍에 "jdk." 접두어를 공유합니다.

# 2 모듈 사용(USING MODULES)
개별 모듈은 모듈 아티팩트에서 정의하거나 컴파일 타임 또는 런타임 환경에 내장할 수 있습니다. 각 단계에서 이들을 사용하려면 모듈 시스템은 이들을 찾은 다음 신뢰할 수 있는 구성과 강력한 캡슐화를 제공하기 위해 서로 어떻게 관련되는지 결정해야 합니다.

## 2.1 모듈 패스(The module path)
아티팩트에 정의된 모듈을 찾기 위해 모듈 시스템은 호스트 시스템에서 정의한 _module path_를 검색합니다. module path는 각 요소가 모듈 아티팩트이거나 모듈 아티팩트를 포함하는 디렉토리인 시퀀스입니다. module path의 요소는 적절한 모듈을 정의하는 첫 번째 아티팩트에 대해 순서대로 검색됩니다.

module path는 class path와 실질적으로 다르며 더 강력합니다. class path의 고유한 취약성은 경로의 모든 아티팩트에서 개별 type을 찾는 수단이며 아티팩트 자체를 구별하지 않는 수단이라는 사실에 기인합니다. 이로 인해 아티팩트가 누락된 것을 미리 알 수 없습니다. 이것은 또한 서로 다른 아티팩트에서 같은 package에 같은 이름의 type을 정의할 수 있게 허용해줍니다. 동일한 논리적 프로그램 컴포넌트의 다른 버전의 아티펙트에서나 완전히 다른 컴포넌트의 아티팩트인 경우조차 가능합니다.

반대로 module path는 개별 type이 아닌 전체 모듈을 찾는 수단입니다. 모듈 시스템이 module path의 아티팩트로 특정 종속성을 충족할 수 없거나 동일한 이름의 모듈을 정의하는 동일한 디렉토리에서 두 개의 아티팩트를 발견하면 컴파일러 또는 가상 머신이 오류를 보고하고 종료됩니다.

컴파일 타임 또는 런타임 환경에 내장된 모듈은 module path의 아티팩트에 의해 정의된 모듈과 함께 통합적으로 _관찰 가능한 모듈_의 유니버스라고 합니다.

The modules built-in to the compile-time or run-time environment, together with those defined by artifacts on the module path, are collectively referred to as the universe of observable modules.

## 2.2 Resolution
위의 com.foo.bar 모듈과 플랫폼의 java.sql 모듈을 사용하는 애플리케이션이 있다고 가정합니다. 응용 프로그램의 핵심부를 포함하는 모듈은 다음과 같이 선언됩니다.
```java
module com.foo.app {
    requires com.foo.bar;
    requires java.sql;
}
```
이 초기 응용 프로그램 모듈이 주어지면 모듈 시스템은 그러한 종속성을 이행하기 위해 관찰 가능한 추가 모듈을 찾아 requires 절에 표현된 종속성을 해결한 다음 모든 모듈의 모든 종속성이 충족될 때까지 이러한 모듈의 종속성을 해결하는 식으로 진행합니다. 이 전이 폐쇄 계산의 결과는 다른 모듈에 의해 충족되는 종속성이 있는 각 모듈에 대해 첫 번째 모듈에서 두 번째 모듈로 향하는 에지를 포함하는 _module graph_입니다.

com.foo.app 모듈에 대한 module graph를 구성하기 위해 모듈 시스템은 다음과 같은 java.sql 모듈의 선언을 검사합니다.
```java
module java.sql {
    requires java.logging;
    requires java.xml;
    exports java.sql;
    exports javax.sql;
    exports javax.transaction.xa;
}
```
또한 위에 이미 표시된 com.foo.bar 모듈의 선언과 org.baz.qux, java.logging 및 java.xml 모듈의 선언도 검사합니다. 간결하게 하기 위해 마지막 세 개는 다른 모듈에 대한 종속성을 선언하지 않기 때문에 여기에 표시되지 않습니다.

이러한 모든 모듈 선언을 기반으로 com.foo.app 모듈에 대해 계산된 그래프에는 다음 노드와 에지가 포함됩니다.

![Module graph](https://github.com/ohkwon79/mywiki/assets/85176864/93ff3993-4787-4e65-8bce-c8f46d3460f2)

이 그림에서 진한 파란색 선은 requires 절에 표현된 명시적 종속 관계를 나타내고 밝은 파란색 선은 base 모듈에 대한 모든 모듈의 암시적 종속성을 나타냅니다.

## 2.3 가시성(Readability)
한 모듈이 모듈 그래프에서 다른 모듈에 직접 의존하는 경우 첫 번째 모듈의 코드는 두 번째 모듈의 유형을 참조할 수 있습니다. 따라서 우리는 첫 번째 모듈이 두 번째 모듈을 _읽거나_ 두 번째 모듈을 첫 번째 모듈에서 _읽을 수 있다_고 말합니다. 따라서 위의 그래프에서 com.foo.app 모듈은 com.foo.bar 및 java.sql 모듈을 읽지만 org.baz.qux, java.xml 또는 java.logging 모듈은 읽지 않습니다. java.logging 모듈은 java.sql 모듈에서 읽을 수 있지만 다른 모듈에서는 읽을 수 없습니다. (모든 모듈은 정의상 스스로 읽습니다.)

모듈 그래프에 정의된 Readability 관계는 _신뢰할 수 있는 구성(Reliable Configuration)_의 기초입니다. 모듈 시스템은 모든 종속성이 정확히 하나의 다른 모듈에 의해 충족되고, 모듈 그래프가 비순환적이며, 모든 모듈이 주어진 패키지를 정의하는 최대 하나의 모듈을 읽도록 보장합니다. 동일한 이름의 패키지를 정의하는 모듈은 서로 간섭하지 않습니다.

신뢰할 수 있는 구성(Reliable Configuration)은 단순히 더 안정적이지 않습니다. 그것은 또한 더 빠를 수 있습니다. 모듈의 코드가 패키지의 유형을 참조할 때 해당 패키지는 해당 모듈 또는 해당 모듈에서 읽은 모듈 중 정확히 하나에서 정의되도록 보장됩니다. 따라서 특정 type의 정의를 찾을 때 여러 모듈에서 또는 전체 class path를 따라 검색할 필요가 없습니다.

## 2.4 Accessibility
모듈 선언의 exports 절과 결합된 모듈 그래프에 정의된 Readability 관계는 _강력한 캡슐화_의 기초입니다. Java 컴파일러와 가상 머신은 한 모듈의 패키지에 있는 public type을 다른 모듈의 코드에서 _액세스할 수 있는(accessible)_ 것으로 간주합니다. 위에 정의된 의미에서 두 번째 모듈이 첫 번째 모듈을 읽을 수 있고 첫 번째 모듈이 해당 패키지를 내보낼 때(export)만 가능합니다. 즉, 두 가지 type S와 T가 서로 다른 모듈에 정의되어 있고 T가 public이면 S의 코드는 다음과 같은 경우 T에 _access_할 수 있습니다.
1. S의 모듈은 T의 모듈을 읽고,
1. T의 모듈은 T의 패키지를 내보냅니다

모듈 경계를 넘어 참조된 type은 이러한 방식으로 액세스할 수 없으며, private 메서드나 필드를 사용할 수 없는 것처럼 사용할 수 없습니다. 이를 사용하려고 하면 컴파일러에서 오류가 보고되거나 JVM(Java Virtual Machine)에 의해 IllegalAccessError가 발생하거나 리플렉션 런타임 API에 의해 IllegalAccessException이 발생합니다. 따라서 type이 public으로 선언된 경우에도 모듈 선언에서 해당 패키지를 export하지 않으면 해당 모듈의 코드에서만 액세스할 수 있습니다.

모듈 경계를 넘어 참조되는 메서드 또는 필드는 이러한 의미에서 해당 엔클로징 type에 액세스할 수 있고 멤버 자체의 선언에서도 액세스를 허용하는 경우 액세스할 수 있습니다.

위 module graph의 경우 강력한 캡슐화가 어떻게 작동하는지 확인하기 위해 각 모듈에 내보내는 패키지로 레이블을 지정합니다.

![Module graph, with exports](https://github.com/ohkwon79/mywiki/assets/85176864/0f5c8aad-6dbe-420a-8ec3-5dcd769cd180)

com.foo.app 모듈의 코드는 com.foo.app이 com.foo.bar 모듈을 의존하고 읽기 때문에 그리고, com.foo.bar 모듈은 com.foo.bar.alpha 패키지를 exports 하고 있기 때문에 com.foo.bar.alpha 패키지에 선언된 public type에 액세스할 수 있습니다. com.foo.bar가 내부 패키지 com.foo.bar.internal을 포함하는 경우 com.foo.bar가 그 패키지를 내보내지 않기 때문에 com.foo.app의 코드는 해당 패키지의 모든 type에 액세스할 수 없습니다. com.foo.app이 org.baz.qux 모듈에 의존하지 않기 때문에 com.foo.app의 코드는 org.baz.qux 패키지의 type을 참조할 수 없고, 읽지 않습니다.

## 2.5 암시적 가시성(Implied readability)
한 모듈이 다른 모듈을 읽으면 어떤 상황에서는 논리적으로 다른 모듈도 읽어야 합니다.


예를 들어 플랫폼의 java.sql 모듈은 java.logging 및 java.xml 모듈에 의존하는데, 이는 해당 모듈의 유형을 사용하는 구현 코드를 포함할 뿐만 아니라 서명이 해당 모듈의 유형을 참조하는 유형을 정의하기 때문입니다. 특히 java.sql.Driver 인터페이스는 다음 public 메소드를 선언합니다.
```java
public Logger getParentLogger();
```
여기서 Logger는 java.logging 모듈이 내보낸 java.util.logging 패키지에 선언된 type입니다.

예를 들어, com.foo.app 모듈의 코드가 logger를 획득한 다음 메시지를 기록하기 위해 이 메서드를 호출한다고 가정합니다.
```java
String url = ...;
Properties props = ...;
Driver d = DriverManager.getDriver(url);
Connection c = d.connect(url, props);
d.getParentLogger().info("Connection acquired");
```

com.foo.app 모듈이 위와 같이 선언되면 작동하지 않습니다. getParentLogger 메소드는 com.foo.app 모듈에서 읽을 수 없는 java.logging 모듈에서 선언된 유형인 Logger를 반환합니다. 따라서 Logger 클래스의 info 메서드 호출은 해당 클래스와 해당 메서드에 액세스할 수 없기 때문에 compile time과 run time 모두에서 실패합니다.

이 문제에 대한 한 가지 해결책은 java.sql 모듈에 의존하고 getParentLogger 메서드에 의해 반환된 Logger 객체를 사용하는 코드를 포함하는 모든 모듈의 모든 작성자가 java.logging 모듈에 대한 종속성을 선언하는 것을 기억하기를 바라는 것입니다. 물론 이 접근 방식은 "최소한의 놀라움" 원칙을 위반하기 때문에 신뢰할 수 없습니다. 한 모듈이 두 번째 모듈에 의존하는 경우 두 번째 모듈에서 유형이 정의되더라도 모든 유형이 첫 번째 모듈을 사용해야 한다고 예상하는 것은 당연합니다. 모듈은 첫 번째 모듈에만 의존하는 모듈에 즉시 액세스할 수 있습니다.

따라서 우리는 모듈 선언을 확장하여 하나의 모듈이 종속된 추가 모듈에 종속된 모든 모듈에 대한 가독성을 부여할 수 있습니다. 이러한 _암시적 가시성(implied readability)_은 requires 절에 public 한정자를 포함하여 표현됩니다. java.sql 모듈의 선언은 실제로 다음과 같습니다.
```java
module java.sql {
    requires public java.logging;
    requires public java.xml;
    exports java.sql;
    exports javax.sql;
    exports javax.transaction.xa;
}
```
public 한정자는 java.sql 모듈에 의존하는 모든 모듈이 java.sql 모듈뿐만 아니라 java.logging 및 java.xml 모듈도 읽는다는 것을 의미합니다. 따라서 위에 표시된 com.foo.app 모듈에 대한 모듈 그래프에는 두 개의 추가 진한 파란색 가장자리가 포함되어 있으며 녹색 가장자리로 java.sql 모듈에 암시되어 있으므로 해당 모듈에 연결됩니다.

![Module graph, with implied reads](https://github.com/ohkwon79/mywiki/assets/85176864/8e41cb4a-9f9d-4ddc-950e-6e98d373268d)

com.foo.app 모듈은 이제 선언에는 해당 모듈이 언급되지 않더라도 java.logging 및 java.xml 모듈의 exported 패키지에 있는 모든 public 유형에 액세스하는 코드를 포함할 수 있습니다.

일반적으로 한 모듈이 메서드 signature에 두 번째 모듈의 패키지를 참조하는 type을 포함하는 패키지를 내보내는 경우 첫 번째 모듈의 선언에는 두 번째 모듈에 대한 public 종속성이 필요합니다. 이렇게 하면 첫 번째 모듈에 의존하는 다른 모듈이 자동으로 두 번째 모듈을 읽을 수 있으므로 해당 모듈의 exported 패키지에 있는 모든 유형에 액세스할 수 있습니다.

# 3 호환성 및 마이그레이션(COMPATIBILITY & MIGRATION)
지금까지 모듈을 처음부터 정의하고 모듈 아티팩트로 패키징하고 플랫폼에 내장되어 있거나 아티팩트에 정의된 다른 모듈과 함께 사용하는 방법을 살펴보았습니다.

물론 대부분의 Java 코드는 모듈 시스템이 도입되기 전에 작성되었으며 변경 없이 오늘날과 같이 계속 작동해야 합니다. 따라서 모듈 시스템은 플랫폼 자체가 모듈로 구성되어 있어도 class path에서 JAR 파일로 구성된 애플리케이션을 컴파일하고 실행할 수 있습니다. 또한 기존 애플리케이션을 유연하고 점진적인 방식으로 모듈 형식으로 마이그레이션할 수 있습니다.

## 3.1 이름 없는 모듈(The unnamed module)
어떤 알려진 모듈에도 정의 되지 않은 패키지의 type을 로드하도록 요청하면 모듈 시스템이 class path에서 로드를 시도합니다. 이것이 성공하면 type은 모든 type이 일부 모듈과 연관되도록 하기 위해 _이름 없는 모듈(the unnamed module)_로 알려진 특수 모듈의 구성원으로 간주됩니다. 이름 없는 모듈(the unnamed module)은 상위 수준에서 이름 없는 패키지([the unnamed package](http://docs.oracle.com/javase/specs/jls/se8/html/jls-7.html#jls-7.4.2))의 기존 개념과 유사합니다. 물론 다른 모든 모듈에는 이름이 있으므로 이후에는 이러한 모듈을 _명명된 모듈(named module)_이라고 합니다.

이름 없는 모듈은 다른 모든 모듈을 읽습니다. 따라서 class path에서 로드된 모든 type의 코드는 기본적으로 이름이 지정된 모든 built-in 플랫폼 모듈을 포함하는 다른 모든 읽을 수 있는 모듈의 exported type에 액세스할 수 있습니다. 따라서 Java SE 8에서 컴파일 및 실행되는 기존 class path 애플리케이션은 deprecated 되지 않은 표준 Java SE API만 사용하는 한 Java SE 9에서 정확히 동일한 방식으로 컴파일 및 실행됩니다.

이름 없는 모듈은 모든 패키지를 내보냅니다. 이것은 아래에서 볼 수 있듯이 유연한 마이그레이션을 가능하게 합니다. 그러나 명명된 모듈의 코드가 이름 없는 모듈의 형식에 액세스할 수 있음을 의미하지는 않습니다. 실제로 명명된 모듈은 이름 없는 모듈에 대한 종속성을 선언할 수도 없습니다. 명명된 모듈이 class path의 임의 콘텐츠에 의존하도록 허용하면 신뢰할 수 있는 구성이 불가능하기 때문에 이 제한은 의도적입니다.

패키지가 명명된 모듈과 이름 없는 모듈 모두에서 정의된 경우 이름 없는 모듈의 패키지는 무시됩니다. 이는 class path의 혼돈에도 불구하고 안정적인 구성을 유지하여 모든 모듈이 여전히 주어진 패키지를 정의하는 최대 하나의 모듈을 읽도록 합니다. 위의 예에서 class path의 JAR 파일에 com/foo/bar/alpha/AlphaFactory.class라는 클래스 파일이 포함되어 있으면 com.foo.bar 모듈이 com.foo.bar.alpha 패키지를 내보내므로 해당 파일이 로드되지 않습니다.

## 3.2 상향식 마이그레이션(Bottom-up migration)
class path에서 로드된 type을 이름 없는 모듈의 구성원으로 취급하면 기존 애플리케이션의 구성 요소를 JAR 파일에서 모듈로 증분식(incremental) 상향식(bottom-up) 방식으로 마이그레이션할 수 있습니다.

예를 들어, 위에 표시된 애플리케이션이 원래 class path에 배치된 유사한 이름의 JAR 파일 세트로 Java SE 8용으로 빌드되었다고 가정하십시오. Java SE 9에서 그대로 실행하면 JAR 파일의 type이 이름 없는 모듈에 정의됩니다. 이 모듈은 모든 built-in 플랫폼 모듈을 포함하여 다른 모든 모듈을 읽습니다. 단순화를 위해 이전에 표시된 java.sql, java.xml, java.logging 및 java.base 모듈로 제한된다고 가정합니다. 따라서 우리는 다음과 같은 모듈 그래프를 얻습니다.

![Module graph, with class path](https://github.com/ohkwon79/mywiki/assets/85176864/75db9f35-7e05-470c-a491-11cac6ad83b5)

우리는 org-baz-qux.jar이 이름 없는 모듈에 남겨진 다른 두 JAR 파일의 어떤 type도 참조하지 않는다는 것을 알기 때문에 명명된 모듈로 즉시 변환할 수 있습니다. (우연히 원래 예제에서 이것을 알게 되었지만 아직 알지 못했다면 [jdeps](http:/##TBD)와 같은 도구의 도움으로 찾을 수 있습니다.) org.baz.qux에 대한 모듈 선언을 작성하고 모듈을 위한 소스 코드로 추가하고, 컴파일하고 결과를 모듈식 JAR 파일로 패키징합니다. 그런 다음 해당 JAR 파일을 module path에 배치하고 나머지는 class path에 남겨두면 개선된 모듈 그래프를 얻을 수 있습니다.

![Module graph, with class path + org.baz.qux as a module](https://github.com/ohkwon79/mywiki/assets/85176864/f32da38e-af07-45ab-aaf2-5abd897a3501)

이름 없는 모듈이 이제 새 org.baz.qux 모듈을 포함하는 모든 명명된 모듈을 읽기 때문에 com-foo-bar.jar 및 com-foo-app.jar의 코드는 계속 작동합니다.

com-foo-bar.jar과 com-foo-app.jar의 모듈화도 유사하게 진행할 수 있으며, 결국 이전에 표시된 의도한 모듈 그래프로 끝납니다.

![Module graph, with implied reads](https://github.com/ohkwon79/mywiki/assets/85176864/524bbf74-0e52-4fc2-b7eb-df65eebbd9f9)

물론 원본 JAR 파일의 type에 대해 수행할 작업을 알면 세 가지 모두를 단일 단계에서 모듈화할 수 있습니다. 그러나 org-baz-qux.jar이 완전히 다른 팀이나 조직에 의해 독립적으로 유지 관리되는 경우 다른 두 구성 요소보다 먼저 모듈화할 수 있으며 마찬가지로 com-foo-bar.jar는 foo-app.jar 보다 먼저 모듈화할 수 있습니다.

## 3.3 자동 모듈(Automatic modules)
상향식 마이그레이션은 단순하지만 항상 가능한 것은 아닙니다. org-baz-qux.jar의 관리자가 아직 적절한 모듈로 변환하지 않았거나 아예 변환하지 않을 수도 있지만 우리는 com-foo-app.jar 및 com-foo-bar.jar 컴포넌트를 모듈화해야 할 수도 있습니다.

우리는 이미 com-foo-bar.jar의 코드가 org-baz-qux.jar의 type을 참조한다는 것을 알고 있습니다. com-foo-bar.jar을 명명된 모듈 com.foo.bar로 변환하지만 class path에 org-baz-qux.jar을 그대로 두면 해당 코드는 더 이상 작동하지 않습니다. org-baz-qux.jar은 이름 없는 모듈에서 계속 정의되지만 명명된 모듈인 com.foo.bar는 이름 없는 모듈에 대한 종속성을 선언할 수 없습니다.

결국 com.foo.bar가 의존할 수 있도록 org-baz-qux.jar이 명명된 모듈로 나타나도록 어떻게든 배열해야 합니다. 우리는 org.baz.qux의 소스 코드를 fork하고 모듈화할 수 있지만 유지 관리자가 해당 변경 사항을 업스트림 저장소에 병합하지 않으려는 경우 필요한 만큼 fork를 유지해야 합니다.

대신에 org-baz-qux.jar을 class path가 아닌 module path에 수정되지 않은 상태로 배치하여 _자동 모듈(automatic module)_로 취급할 수 있습니다. 이것은 이름이 org.baz.qux인 관찰 가능한 모듈을 다른 비자동 모듈(non-automatic module)이 일반적인 방식으로 의존할 수 있도록 정의하며, 모듈이름은 JAR file에서 파생됩니다.

![Module graph, with org.baz.qux as an automatic module](https://github.com/ohkwon79/mywiki/assets/85176864/8322f52d-05af-4c87-b1d8-ba3fd63d1d15)

자동 모듈은 모듈 선언이 없기 때문에 암시적으로 정의된 명명된 모듈입니다. 대조적으로 일반 명명된 모듈은 모듈 선언으로 명시적으로 정의됩니다. 앞으로는 이러한 모듈을 _명시적(explicit)_ 모듈이라고 합니다.

자동 모듈이 의존할 수 있는 다른 모듈을 미리 알 수 있는 실질적인 방법은 없습니다. 따라서 모듈 그래프가 확인된 후 자동 모듈은 자동이든 명시적이든 다른 모든 명명된 모듈을 읽도록 만들어집니다.

![Module graph, with org.baz.qux as an automatic module + read edges](https://github.com/ohkwon79/mywiki/assets/85176864/1ef13afe-b4c3-40de-8a0f-3a07ccb08078)

(이러한 새로운 가시성 에지는 모듈 그래프에서 cycle을 생성하므로 추론하기가 다소 어려워지지만 일반적으로 보다 유연한 마이그레이션을 가능하게 하는 일시적인 결과로 이를 허용할 수 있습니다.)

유사하게, 자동 모듈의 어떤 패키지가 다른 모듈이나 아직 class path에 있는 클래스에서 사용하도록 의도되었는지 알 수 있는 실질적인 방법이 없습니다. 따라서 자동 모듈의 모든 패키지는 실제로 내부용으로만 사용되는 경우에도 내보낸 것으로 간주됩니다.

![Module graph, with org.baz.qux exporting all packages](https://github.com/ohkwon79/mywiki/assets/85176864/d3f09f30-31d5-445c-8ffd-5b55b56ea640)

마지막으로 자동 모듈에서 내보낸 패키지 중 하나의 signature에 다른 자동 모듈에서 정의된 type을 참조하는 type이 포함되어 있는지 여부를 알 수 있는 실질적인 방법이 없습니다. 예를 들어 com.foo.app을 먼저 모듈화하고 com.foo.bar와 org.baz.qux를 모두 자동 모듈로 취급하면 다음과 같은 그래프가 표시됩니다.

![Module graph, with com.foo.bar + org.baz.qux as automatic modules](https://github.com/ohkwon79/mywiki/assets/85176864/abf44276-ecde-42f0-868a-e2fa5e50a4a5)

com.foo.bar의 public type이 org.baz.qux에 정의된 리턴 type의 public 메소드를 선언하는지 여부를 해당 JAR 파일 모두에서 모든 클래스 파일을 읽지 않고는 알 수 없습니다. 따라서 자동 모듈은 다른 모든 자동 모듈에 암시적 가시성을 부여합니다.

![Module graph, with com.foo.bar granting implied readability to org.baz.qux](https://github.com/ohkwon79/mywiki/assets/85176864/6e4d4283-27e9-474d-822e-6db51842e23e)

이제 com.foo.app의 코드는 org.baz.qux의 유형에 액세스할 수 있지만 실제로는 그렇지 않다는 것을 알고 있습니다.

자동 모듈은 class path의 혼돈과 명시적 모듈 규율 사이의 중간 지점을 제공합니다. JAR 파일로 구성된 기존 애플리케이션을 위에 표시된 것처럼 하향식 또는 하향식과 상향식 접근 방식을 조합하여 모듈로 마이그레이션할 수 있습니다. 일반적으로 class path에 있는 임의의 JAR 파일 구성 요소 집합으로 시작하고 [jdeps](http:/##TBD)와 같은 도구를 사용하여 상호 종속성을 분석하고, 소스 코드를 제어하는 ​​구성 요소를 명시적 모듈로 변환하고 이를 다음과 as-is 상태로 남아있는 나머지 JAR 파일과 함께 module path에 배치할 수 있습니다. 소스 코드가 제어되지 않는 구성 요소의 JAR 파일도 명시적 모듈로 변환될 때까지 자동 모듈로 취급됩니다.

## 3.4 Bridges to the class path
많은 기존 JAR 파일을 자동 모듈로 사용할 수 있지만 일부는 사용할 수 없습니다. class path에 있는 두 개 이상의 JAR 파일이 동일한 패키지 안의 type을 포함하는 경우 모듈 시스템은 여전히 ​​모든 명명된 모듈이 지정된 패키지를 정의하는 최대 하나의 명명된 모듈을 읽도록 보장하기 때문에 그 중 최대 하나만 자동 모듈로 사용할 수 있습니다. 동일한 이름의 패키지를 정의하는 명명된 모듈은 서로 간섭하지 않습니다. 이러한 상황에서는 JAR 파일 중 하나만 실제로 필요한 경우가 종종 있습니다. 다른 항목이 중복되거나 거의 중복되어 실수로 class path에 배치된 경우 하나는 자동 모듈로 사용할 수 있고 나머지는 버릴 수 있습니다. 그러나 class path의 여러 JAR 파일이 의도적으로 동일한 패키지 안의 type을 포함하는 경우 class path에 남아 있어야 합니다.

일부 JAR 파일을 자동 모듈로 사용할 수 없는 경우에도 마이그레이션을 가능하게 하기 위해 자동 모듈이 명시적 모듈의 코드와 여전히 class path에 있는 코드 사이의 브리지 역할을 할 수 있도록 합니다. 이름 없는 모듈을 읽으려면. 예를 들어 애플리케이션의 원래 class path에 JAR 파일 org-baz-fiz.jar 및 org-baz-fuz.jar도 포함된 경우의 그래프는 다음과 같습니다.

![Module graph, with other org.baz components left on class path](https://github.com/ohkwon79/mywiki/assets/85176864/7095eaf8-54bf-43d1-afaa-0cafe9d6e443)

이름 없는 모듈은 앞에서 언급한 대로 모든 패키지를 내보내므로 자동 모듈의 코드는 class path에서 로드된 모든 public type에 액세스할 수 있습니다.

명시적 모듈은 이름 없는 모듈에 대한 종속성을 선언할 수 없기 때문에 class path의 type을 사용하는 자동 모듈은 해당 type을 의존하는 명시적 모듈에 노출해서는 안 됩니다. 예를 들어 명시적 모듈 com.foo.app의 코드가 com.foo.bar의 public type을 참조하고 해당 type의 signature가 아직 class path에 있는 JAR 파일 중 하나의 type을 참조하는 경우 com.foo.app에 있는 코드는 해당 유형에 액세스할 수 없습니다. 명시적 모듈 com.foo.app은 이름이 없는 모듈에 의존할 수 없기 때문입니다. class path의 관련 JAR 파일이 자동 모듈로 취급되거나 명시적 모듈로 변환될 때까지, com.foo.app를 일시적으로 자동 모듈로 처리하여 해당 코드가 class path의 유형에 액세스할 수 있도록 하여 해결할 수 있습니다.

# 4 서비스(SERVICES)
서비스 인터페이스와 서비스 공급자를 통한 프로그램 구성 요소의 느슨한 결합은 대규모 소프트웨어 시스템을 구축하는 강력한 도구입니다. Java는 run time에 class path를 검색하여 서비스 공급자를 찾는 [java.util.ServiceLoader](http://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html) 클래스를 통해 오랫동안 서비스를 지원해 왔습니다. 모듈에 정의된 서비스 공급자의 경우 관찰 가능한 모듈 세트 사이에서 해당 모듈을 찾고, 해당 종속성을 해결하고, 해당 서비스를 사용하는 코드에서 공급자를 사용할 수 있도록 하는 방법을 고려해야 합니다.

예를 들어, 우리의 com.foo.app 모듈이 MySQL 데이터베이스를 사용하고 MySQL JDBC 드라이버가 다음과 같은 선언이 있는 관찰 가능한 모듈에 제공된다고 가정합니다.
```java
module com.mysql.jdbc {
    requires java.sql;
    requires org.slf4j;
    exports com.mysql.jdbc;
}
```
여기서 org.slf4j는 드라이버에서 사용하는 로깅 라이브러리이고 com.mysql.jdbc는 java.sql.Driver 서비스 인터페이스의 구현을 포함하는 패키지입니다. (실제로 드라이버 패키지를 내보낼 필요는 없지만 여기에서는 명확성을 위해 그렇게 합니다.)

java.sql 모듈이 이 드라이버를 사용하려면 ServiceLoader 클래스가 리플렉션을 통해 드라이버 클래스를 인스턴스화할 수 있어야 합니다. 이를 위해서는 모듈 시스템이 드라이버 모듈을 모듈 그래프에 추가하고 종속성을 해결해야 합니다.

![Module graph, with JDBC module](https://github.com/ohkwon79/mywiki/assets/85176864/b8e0ee61-f2d2-4e1c-bf20-14179536f33c)

이를 달성하기 위해 모듈 시스템은 이전에 확인된 모듈의 서비스 사용을 식별한 다음 관찰 가능한 모듈 집합 내에서 공급자를 찾아 해결할 수 있어야 합니다.

모듈 시스템은 ServiceLoader::load 메서드 호출에 대한 모듈 아티팩트의 클래스 파일을 스캔하여 서비스 사용을 식별할 수 있지만 이는 느리고 신뢰할 수 없습니다. 모듈이 특정 서비스를 사용한다는 것은 해당 모듈 정의의 근본적인 측면이므로 효율성과 명확성을 위해 모듈 선언에서 다음과 같이 use 절을 ​​사용합니다.
```java
module java.sql {
    requires public java.logging;
    requires public java.xml;
    exports java.sql;
    exports javax.sql;
    exports javax.transaction.xa;
    uses java.sql.Driver;
}
```
모듈 시스템은 오늘날 ServiceLoader 클래스가 하는 것처럼 META-INF/서비스 리소스 항목에 대한 모듈 아티팩트를 스캔하여 서비스 공급자를 식별할 수 있습니다. 모듈이 특정 서비스의 구현을 제공하는 것도 마찬가지로 기본적이므로 모듈 선언에서 provides 절을 사용하여 다음과 같이 표현합니다.
```java
module com.mysql.jdbc {
    requires java.sql;
    requires org.slf4j;
    exports com.mysql.jdbc;
    provides java.sql.Driver with com.mysql.jdbc.Driver;
}
```
이제 이러한 모듈의 선언을 읽는 것만으로 그 중 하나가 다른 하나에서 제공하는 서비스를 사용한다는 것을 매우 쉽게 알 수 있습니다.

모듈 선언에서 서비스 제공 및 서비스 사용 관계를 선언하면 효율성과 명확성 향상 이상의 이점이 있습니다. 두 종류의 서비스 선언은 서비스 제공자와 서비스 사용자 모두가 서비스 인터페이스(예: java.sql.Driver)에 액세스할 수 있도록 compile time에 해석될 수 있습니다. 서비스 제공자 선언은 제공자(예: com.mysql.jdbc.Driver)가 선언된 서비스 인터페이스를 실제로 구현하도록 추가로 해석될 수 있습니다. 마지막으로 서비스 사용 선언은 관찰 가능한 공급자가 run time 전에 적절하게 컴파일되고 링크되도록 하기 위해 사전 컴파일 및 링크 도구로 해석될 수 있습니다.

마이그레이션을 위해 자동 모듈을 정의하는 JAR 파일에 META-INF/services 리소스 항목이 포함되어 있으면 이러한 각 항목은 해당 모듈의 가상 선언에 있는 해당 제공 절인 것처럼 처리됩니다. 자동 모듈은 사용 가능한 모든 서비스를 사용하는 것으로 간주됩니다.

# 5 ADVANCED TOPICS
이 문서의 나머지 부분에서는 중요하지만 대부분의 개발자에게 관심이 없을 수 있는 고급 주제를 다룹니다.

## 5.1 Reflection
런타임에 리플렉션을 통해 모듈 그래프를 사용할 수 있도록 하기 위해 java.lang.reflect 패키지에 Module 클래스를 정의하고 새 패키지 java.lang.module에 일부 관련 type을 정의합니다. Module 클래스의 인스턴스는 run time에 단일 모듈을 나타냅니다. 모든 type은 모듈에 있으므로 모든 Class 객체에는 새로운 Class::getModule 메서드가 반환하는 연결된 Module 객체가 있습니다.

Module 개체에 대한 필수 작업은 다음과 같습니다.
```java
package java.lang.reflect;

public final class Module {
    public String getName();
    public ModuleDescriptor getDescriptor();
    public ClassLoader getClassLoader();
    public boolean canRead(Module target);
    public boolean isExported(String packageName);
}
```
여기서 ModuleDescriptor는 java.lang.module 패키지의 클래스이며 인스턴스는 모듈 설명자를 나타냅니다. getClassLoader 메서드는 모듈의 클래스 로더를 반환합니다. canRead 메소드는 모듈이 대상 모듈을 읽을 수 있는지 여부를 알려줍니다. isExported 메소드는 모듈이 주어진 패키지를 내보내는지 여부를 알려줍니다.

java.lang.reflect 패키지는 플랫폼의 유일한 리플렉션 기능이 아닙니다. 어노테이션 프로세서 및 문서화 도구를 지원하기 위해 compile time javax.lang.model 패키지에 유사한 항목이 추가됩니다.

## 5.2 Reflective readability
프레임워크는 리플렉션을 사용하여 run time에 다른 클래스를 로드, 검사 및 인스턴스화하는 기능입니다. Java SE 플랫폼 자체에 있는 프레임워크의 예는 서비스 로더, 리소스 번들, 동적 프록시 및 직렬화이며 물론 데이터베이스 지속성, 종속성 주입 및 테스트와 같은 다양한 목적을 위한 많은 인기 있는 외부 프레임워크 라이브러리가 있습니다.

run time에 발견된 클래스가 주어지면 프레임워크는 클래스를 인스턴스화하기 위해 해당 생성자 중 하나에 액세스할 수 있어야 합니다. 그러나 현재 상태로는 일반적으로 그렇지 않습니다.

예를 들어 플랫폼의  [streaming XML parser](http://docs.oracle.com/javase/8/docs/api/javax/xml/stream/package-summary.html)는 정의된 경우 ServiceLoader 클래스를 통해 검색할 수 있는 공급자보다 우선하여 시스템 속성 javax.xml.stream.XMLInputFactory로 명명된 [XMLInputFactory](http://docs.oracle.com/javase/8/docs/api/javax/xml/stream/XMLInputFactory.html) 서비스의 구현을 [로드하고 인스턴스화합니다](http://docs.oracle.com/javase/8/docs/api/javax/xml/stream/XMLInputFactory.html#newFactory--). 예외 처리 및 보안 검사를 무시하면 대략 다음과 같이 코드가 읽힙니다.
```java
String providerName
    = System.getProperty("javax.xml.stream.XMLInputFactory");
if (providerName != null) {
    Class providerClass = Class.forName(providerName, false,
                                        Thread.getContextClassLoader());
    Object ob = providerClass.newInstance();
    return (XMLInputFactory)ob;
}
// Otherwise use ServiceLoader
...
```
modular 설정에서 Class::forName 호출은 공급자 클래스를 포함하는 패키지가 컨텍스트 클래스 로더에 알려진 한 계속 작동합니다. 그러나 reflective newInstance 메서드를 통한 공급자 클래스의 생성자 호출은 작동하지 않습니다. 공급자는 class path에서 로드될 수 있으며, 이 경우 이름 없는 모듈에 있거나 일부 명명된 모듈에 있을 수 있지만 두 경우 모두 프레임워크 자체는 java.xml 모듈에 있습니다. 해당 모듈은 기본 모듈에만 의존하므로 기본 모듈을 읽으므로 다른 모듈의 공급자 클래스는 프레임워크에 액세스할 수 없습니다.

공급자 클래스를 프레임워크에 액세스할 수 있게 하려면 공급자의 모듈을 프레임워크의 모듈에서 읽을 수 있도록 만들어야 합니다. 우리는 모든 프레임워크가 [이 문서의 이전 버전](http://openjdk.java.net/projects/jigsaw/spec/sotms/2015-09-08#increasing-readability)에서와 같이 run time 시 모듈 그래프에 필요한 가시성 에지를 명시적으로 추가하도록 명령할 수 있지만 경험상 이러한 접근 방식은 번거롭고 마이그레이션에 장애가 되는 것으로 나타났습니다.

따라서 우리는 대신 어떤 type을 reflection하는 모든 코드가 해당 type을 정의하는 모듈을 읽을 수 있는 모듈에 있다고 가정하기 위해 리플렉션 API를 수정합니다. 이렇게 하면 위의 예제 및 이와 유사한 다른 코드가 변경 없이 작동할 수 있습니다. 이 접근 방식은 강력한 캡슐화를 약화시키지 않습니다. 컴파일된 코드에서든 리플렉션을 통해든 정의 모듈 외부에서 액세스하려면 public type이 여전히 exported 패키지에 있어야 합니다.

## 5.3 Class loaders
모든 type은 모듈에 있고 run time에 모든 모듈에는 클래스 로더가 있지만 클래스 로더는 하나의 모듈만 로드합니까? 실제로 모듈 시스템은 모듈과 클래스 로더 간의 관계에 거의 제한을 두지 않습니다. 클래스 로더는 모듈이 서로 간섭하지 않고 특정 모듈의 모든 type이 단 하나의 로더에 의해 로드되는 한 하나의 모듈 또는 여러 모듈에서 type을 로드할 수 있습니다.

이러한 유연성은 플랫폼의 기존 내장 클래스 로더 계층 구조를 유지할 수 있기 때문에 호환성에 매우 중요합니다. 부트스트랩 및 확장 클래스 로더는 여전히 존재하며 플랫폼 모듈에서 type을 로드하는 데 사용됩니다. 애플리케이션 클래스 로더도 여전히 존재하며 모듈 경로에서 발견된 아티팩트에서 type을 로드하는 데 사용됩니다.

이러한 유연성은 위임 패턴을 반드시 변경하지 않고도 모듈의 로드 type으로 업그레이드할 수 있기 때문에 이미 정교한 계층 구조 또는 사용자 정의 클래스 로더의 그래프를 구성하는 기존 애플리케이션을 모듈화하는 것을 더 쉽게 만듭니다.

## 5.4 Unnamed modules
우리는 이전에 type이 명명된 관찰 가능한 모듈에 정의되지 않은 경우 이름 없는 모듈의 구성원으로 간주되는 것을 배웠습니다. 이름 없는 모듈과 연결된 클래스 로더는 무엇입니까?

모든 클래스 로더에는 새로운 ClassLoader::getUnnamedModule 메서드에 의해 반환되는 고유한 이름 없는 모듈이 있습니다. 클래스 로더가 명명된 모듈에 정의되지 않은 type을 로드하면 해당 type은 해당 로더의 이름 없는 모듈에 있는 것으로 간주됩니다. 즉, 유형의 Class 개체의 getModule 메서드는 로더의 이름 없는 모듈을 반환합니다. 구어체로 "unnamed module"이라고 하는 모듈은 알려진 모듈에 의해 정의되지 않은 패키지에 있을 때 class path에서 type을 로드하는 응용 프로그램 클래스 로더의 이름 없는 모듈입니다.

## 5.5 Layers
모듈 시스템은 모듈과 클래스 로더 간의 관계를 지시하지 않지만 특정 type을 로드하려면 어떻게든 적절한 로더를 찾을 수 있어야 합니다. 따라서 런타임에 모듈 그래프의 인스턴스화는 그래프의 각 모듈을 해당 모듈에 정의된 type을 로드하는 고유한 클래스 로더에 매핑하는 레이어를 생성합니다. 부트 레이어는 앞에서 설명한 것처럼 관찰 가능한 모듈에 대해 애플리케이션의 초기 모듈을 확인하여 시작 시 JVM(Java Virtual Machine)에 의해 생성됩니다.

대부분의 응용 프로그램과 확실히 모든 기존 응용 프로그램은 부팅 계층 이외의 계층을 사용하지 않습니다. 그러나 애플리케이션 서버, IDE 및 테스트 도구와 같은 플러그인 또는 컨테이너 아키텍처가 있는 정교한 애플리케이션에서는 여러 계층을 사용할 수 있습니다. 이러한 응용 프로그램은 지금까지 설명한 동적 클래스 로딩 및 reflective module-system API를 사용하여 하나 이상의 모듈로 구성된 호스팅된 응용 프로그램을 로드하고 실행할 수 있습니다. 그러나 다음과 같은 두 가지 추가적인 유연성이 종종 필요합니다.

* 호스팅된 애플리케이션에는 이미 존재하는 다른 버전의 모듈이 필요할 수 있습니다. 예를 들어 Java EE 웹 애플리케이션은 run time 환경에 내장된 것과는 다른 버전의 JAX-WS 스택을 필요로 할 수 있습니다. 이 스택은 java.xml.ws 모듈에 있습니다.
* 호스팅된 응용 프로그램에는 이미 검색된 공급자 이외의 서비스 공급자가 필요할 수 있습니다. 호스팅된 응용 프로그램은 자체 선호 공급자를 포함할 수도 있습니다. 예를 들어 웹 애플리케이션은 [Woodstox streaming XML parser](https://github.com/FasterXML/woodstox)의 선호하는 버전 사본을 포함할 수 있으며, 이 경우 ServiceLoader 클래스는 다른 공급자보다 우선적으로 해당 공급자를 반환해야 합니다.

컨테이너 애플리케이션은 관찰 가능한 모듈의 다른 유니버스에 대해 해당 애플리케이션의 초기 모듈을 확인하여 기존 계층 위에 호스팅된 애플리케이션에 대한 새 계층을 생성할 수 있습니다. 이러한 유니버스에는 업그레이드 가능한 플랫폼 모듈의 대체 버전과 하위 계층에 이미 있는 기타 비플랫폼 모듈이 포함될 수 있습니다. 리졸버는 이러한 대체 모듈에 우선 순위를 부여합니다. 이러한 유니버스에는 하위 계층에서 이미 검색된 것과 다른 서비스 공급자가 포함될 수도 있습니다. ServiceLoader 클래스는 하위 계층에서 공급자를 반환하기 전에 이러한 공급자를 로드하고 반환합니다.

레이어를 쌓을 수 있습니다. 부트 레이어 위에 새 레이어를 만든 다음 그 위에 또 다른 레이어를 만들 수 있습니다. 정상적인 해석 프로세스의 결과로 주어진 계층의 모듈은 해당 계층 또는 하위 계층의 모듈을 읽을 수 있습니다. 따라서 레이어의 모듈 그래프는 그 아래에 있는 모든 레이어의 모듈 그래프를 참조로 포함하는 것으로 간주할 수 있습니다.

## 5.6 Qualified exports
때때로 일부 type들은 한 셋의 모듈에서는 액세스할 수 있지만 나머지 다른 모듈들은 액세스할 수 없도록 배치되어야 합니다.

예를 들어 표준 java.sql 및 java.xml 모듈의 JDK 구현에 있는 코드는 java.base 모듈에 있는 내부 sun.reflect 패키지에 정의된 유형을 사용합니다. 이 코드가 sun.reflect 패키지의 유형에 액세스하려면 java.base 모듈에서 다음과 같이 해당 패키지를 내보낼 수 있습니다.
```java
module java.base {
    ...
    exports sun.reflect;
}
```
그러나 이렇게 하면 모든 모듈이 java.base를 읽을 수 있기 때문에 모든 모듈이 sun.reflect 패키지의 모든 type에 액세스할 수 있으며 해당 패키지의 일부 클래스는 권한이 있고 보안에 민감한 메서드를 정의하므로 바람직하지 않습니다.

따라서 모듈 선언을 확장하여 패키지를 하나 이상의 구체적으로 명명된 모듈로 내보내고 다른 모듈로는 내보낼 수 없도록 합니다. java.base 모듈의 선언은 실제로 sun.reflect 패키지를 특정 JDK 모듈 세트로만 내보냅니다.
```java
module java.base {
    ...
    exports sun.reflect to
        java.corba,
        java.logging,
        java.sql,
        java.sql.rowset,
        jdk.scripting.nashorn;
}
```
이러한 한정된 내보내기는 패키지에서 내보내는 특정 모듈로 다른 유형의 에지(여기서는 금색)를 추가하여 모듈 그래프에서 시각화할 수 있습니다.

![Module graph, with qualified exports](https://github.com/ohkwon79/mywiki/assets/85176864/15de7cfc-1b4e-4bb4-be76-1937622566a8)

앞서 언급한 접근성 규칙은 다음과 같이 세분화됩니다. 두 가지 유형 S와 T가 서로 다른 모듈에 정의되어 있고 T가 public이면 S의 코드는 다음과 같은 경우 T에 액세스할 수 있습니다.

1. S의 모듈은 T의 모듈을 읽고,
1. T의 모듈은 S의 모듈로 직접 또는 모든 모듈로 T의 패키지를 내보냅니다.

또한 패키지가 모든 모듈이 아닌 특정 모듈로 내보내졌는지 여부를 알려주는 메서드를 사용하여 reflective Module 클래스를 확장합니다.
```java
public final class Module {
    ...
    public boolean isExported(String packageName, Module target);
}
```
한정된 내보내기는 의도하지 않은 모듈에서 내부 type에 액세스할 수 있도록 부주의하게 만들 수 있으므로 주의해서 사용해야 합니다. 예를 들어 공격자는 sun.reflect 패키지의 type에 액세스하기 위해 모듈 이름을 java.corba로 지정할 수 있습니다. 이를 방지하기 위해 우리는 빌드 시 관련 모듈 세트를 분석하고 각 모듈의 설명자에 의존하고 한정된 내보내기를 사용할 수 있는 모듈 콘텐츠의 해시(hash)를 기록할 수 있습니다. 확인하는 동안 다른 모듈의 한정된 내보내기에 이름이 지정된 모든 모듈에 대해 해당 콘텐츠의 해시가 두 번째 모듈의 해당 모듈 이름에 대해 기록된 해시와 일치하는지 확인합니다. 한정된 내보내기는 이를 선언하고 사용하는 모듈이 이러한 방식으로 함께 연결되어 있는 한 신뢰할 수 없는 환경에서 안전하게 사용할 수 있습니다.


# 요약
여기에 설명된 모듈 시스템에는 많은 측면이 있지만 대부분의 개발자는 정기적으로 그 중 일부만 사용하면 됩니다. 모듈 선언, modular JAR 파일, module path, 가시성(readability), 접근성(accessibility), 이름 없는 모듈(unnamed module), 자동 모듈(automatic module) 및 모듈식 서비스(modular service)의 기본 개념이 향후 대부분의 Java 개발자에게 상당히 친숙해질 것으로 기대합니다. 대조적으로 reflective readability, 레이어(layer) 및 한정 내보내기(qualified export)의 고급 기능은 상대적으로 소수에 의해 필요합니다.

# ACKNOWLEDGEMENTS
This document includes contributions from Alan Bateman, Alex Buckley, Mandy Chung, Jonathan Gibbons, Chris Hegarty, Karen Kinnear, and Paul Sandoz.
