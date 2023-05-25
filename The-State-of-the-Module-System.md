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

A module’s declaration does not include a version string, nor constraints upon the version strings of the modules upon which it depends. This is intentional: It is [not a goal](http://openjdk.java.net/projects/jigsaw/spec/reqs/02#version-selection) of the module system to solve the version-selection problem, which is best left to build tools and container applications.

Module declarations are part of the Java programming language, rather than a language or notation of their own, for several reasons. One of the most important is that module information must be available at both compile time and run time in order to achieve [fidelity across phases](http://openjdk.java.net/projects/jigsaw/spec/reqs/02#fidelity-across-all-phases), i.e., to ensure that the module system works in the same way at both compile time and run time. This, in turn, allows many kinds of errors to be prevented or, at least, reported earlier—at compile time—when they are easier to diagnose and repair.

Expressing module declarations in a source file which is compiled, along with the other source files in a module, into a class file for consumption by the Java virtual machine is the natural way in which to establish fidelity. This approach will be immediately familiar to developers, and not difficult for IDEs and build tools to support. An IDE, in particular, could suggest an initial module declaration for an existing component by synthesizing requires clauses from information already available in the component’s project description.