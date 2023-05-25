이 문서는 https://mreinhold.org/blog/jigsaw-complete 를 한글로 번역한 것입니다.

# Project Jigsaw: Complete!
2017/09/21 12:20:19 -07:00

긴 여정이었지만 마침내 퍼즐이 완성되었습니다. 오늘 우리는 [JDK 9](http://openjdk.java.net/projects/jdk9/)의 한 부분으로 일반적인 용도로 [Pro­ject Jig­saw](http://openjdk.java.net/projects/jigsaw/)를 제공했습니다.

Jigsaw는 모듈 시스템을 [Java SE 플랫폼](http://openjdk.java.net/projects/jdk9/spec/)과 참조 구현인 [JDK](http://openjdk.java.net/projects/jdk9/)에 추가하여 [대규모 프로그래밍](https://en.wikipedia.org/wiki/Programming_in_the_large_and_programming_in_the_small#Programming_in_the_large)을 지원하도록 Java를 향상시킵니다. 이제 해당 시스템의 주요 이점, 즉 [강력한 캡슐화](http://openjdk.java.net/projects/jigsaw/spec/sotms/#readability) 및 [안정적인 구성](http://openjdk.java.net/projects/jigsaw/spec/sotms/#accessibility)을 활용하여 [JAR 지옥에서 벗어나](https://mreinhold.org/blog/packaging-java-code) 재사용성과 장기적인 발전을 위해 코드를 더 잘 구성할 수 있습니다.

Jigsaw는 또한 보안, 무결성, 성능 및 확장성을 개선하기 위해 모듈 시스템을 플랫폼 자체와 [거대한 모놀리식 JDK](https://mreinhold.org/blog/massive-monolithic-jdk)에 적용합니다. 이러한 목표 중 마지막 목표는 원래 다운로드 시간을 줄이고 Java SE를 소형 장치로 축소하기 위한 것이었지만 오늘날에는 클라우드의 고밀도 배포와 관련이 있습니다. Java SE 9 API는 [26개의 표준 모듈](http://download.java.net/java/jdk9/docs/api/overview-summary.html)로 나뉩니다. JDK 9에는 일반적인 개발 및 서비스 가능성 도구, 서비스 공급자 및 JDK 관련 API를 위한 [수십 가지](http://openjdk.java.net/jeps/200)가 더 포함되어 있습니다. 결과적으로 이제 응용 프로그램에 필요한 모듈만 포함하는 [간소화된 Java 런타임 시스템](http://openjdk.java.net/projects/jigsaw/quick-start#linker)과 함께 Java 응용 프로그램을 제공할 수 있습니다.

우리는 언제나처럼 호환성에 대해 예리한 안목으로 이러한 모든 변경 사항을 적용했습니다. Java SE 플랫폼과 JDK는 이제 모듈식이지만 JDK 9 또는 그 축소 버전에서 실행하기 위해 당신의 코드를 모듈로 변환해야 한다는 의미는 아닙니다. 표준 Java SE 8 API만 사용하는 기존 클래스 경로 애플리케이션은 대부분 변경 없이 작동합니다.

JDK의 내부 구현 세부 사항에 의존하는 기존 라이브러리 및 프레임워크는 변경이 필요할 수 있으며 유지 관리자가 수정할 때까지 [런타임에 경고가 발생](http://openjdk.java.net/jeps/261#Relaxed-strong-encapsulation)할 수 있습니다. Maven, Gradle, Ant를 포함한 일부 인기 있는 라이브러리, 프레임워크 및 도구가 이 범주에 속했지만 이미 수정되었으므로 반드시 최신 버전으로 업그레이드하세요.

**앞을 보십시오** Jigsaw를 제공하기까지 긴 여정을 거쳐왔으며 널리 채택되기까지는 먼 여정이 될 것으로 예상합니다. 많은 개발자들이 자신의 코드에서 모듈 시스템을 사용하기 훨씬 전에 플랫폼의 새로운 모듈식 특성을 활용할 것이며, 기존 코드보다 새로운 코드에 모듈 시스템을 사용하는 것이 더 쉬울 것입니다.

기존 소프트웨어 시스템을 모듈화하는 것은 실제로 어려울 수 있습니다. 때때로 그것은 노력할 가치가 없을 것입니다. 그러나 Jigsaw는 [모듈로의 하향식 및 상향식 마이그레이션](http://openjdk.java.net/projects/jigsaw/spec/sotms/#compatibility--migration)을 모두 지원하여 이러한 노력을 쉽게 해줍니다. 따라서 관리자가 종속성을 모듈화하기 훨씬 전에 자신의 애플리케이션을 모듈화하기 시작할 수 있습니다. 라이브러리나 프레임워크를 유지 관리하는 경우 모든 종속성이 모듈화될 때까지는 아니지만 가능한 한 빨리 모듈화된 버전을 게시하는 것이 좋습니다.

Java SE 플랫폼과 JDK를 모듈화하는 것은 매우 어려웠지만 노력할 가치가 있음을 증명할 것이라고 확신합니다. 이는 Java의 미래를 위한 강력한 기반을 마련합니다. 플랫폼의 모듈식 특성으로 인해 [더 이상 사용되지 않는 모듈을 제거](http://cr.openjdk.java.net/~iris/se/9/java-se-9-pfd-spec/#APIs-proposed-for-removal)하고 초기 테스트를 위해 [인큐베이터 모듈](http://openjdk.java.net/jeps/11)에서 아직 최종이 아닌 새 API를 제공할 수 있습니다. [내부 API의 강력한 캡슐화](http://openjdk.java.net/jeps/260)로 가능해진 플랫폼의 향상된 무결성은 라이브러리, 프레임워크 및 애플리케이션이 빠르게 변화하는 내부 구현 세부 사항에 의존하지 않도록 함으로써 [Java를 보다 빠르게 발전](https://mreinhold.org/blog/forward-faster)시킬 수 있도록 합니다.

**더 알아보십시오** Jigsaw를 만든 사람은 물론 그 과정에서 도움을 준 사람들로부터 지금까지 Jigsaw에 대해 배울 수 있는 방법이 많이 있습니다.

시간이 제한되어 있는 경우 다음 중 하나 이상을 고려하십시오.

* [The State of the Mod­ule Sys­tem](http://openjdk.java.net/projects/jigsaw/spec/sotms) 는 모듈 시스템에 대한 간결하고 비공식적인 서면 개요입니다. (약간 오래된 정보입니다. 곧 업데이트하겠습니다.)
* [Make Way for Mod­ules!](https://www.youtube.com/watch?v=l1s7R85GF1A), Devoxx Belgium 2015의 기조 연설은 많은 고급 정보를 30분 안에 담았습니다. 저는 1년 후 Jigsaw의 주요 기능에 대한 빠른 [라이브 데모](https://www.youtube.com/watch?v=e9eSPtpiGkA)를 선보였습니다.
* Devoxx US 2017에서 Alex Buckley의 [Mod­u­lar De­vel­op­ment with JDK 9](https://www.youtube.com/watch?v=rfOjch4p0Po)는 1시간도 채 안 되는 시간 동안 필수 요소를 더 깊이 다룹니다.


정말로 깊이 들어가고 싶다면:

* 삽질을 바로 시작하시려면, [JDK 9를 다운로드](http://jdk.java.net/9/)한 다음 Alan Bateman의 [빠른 시작 가이드](http://openjdk.java.net/projects/jigsaw/quick-start)에 있는 예제를 따르십시오. IDE를 사용하는 경우 모듈을 컴파일하고 패키징하려면 최신 버전으로 업그레이드해야 합니다.
* [Open­JDK Com­mu­nity](http://openjdk.java.net/)의 [Pro­ject Jig­saw](http://openjdk.java.net/projects/jigsaw/) 페이지는 모든 Jigsaw에 대한 신뢰할 수 있는 소스입니다. 여기에는 6개의 Jigsaw JEP([JDK En­hance­ment Pro­pos­als](http://openjdk.java.net/jeps/)), [모듈 시스템용 JSR](http://openjdk.java.net/projects/jigsaw/spec/), 주요 플랫폼 사양의 Java SE 9 버전 및 [기타 여러 회의 프레젠테이션](http://openjdk.java.net/projects/jigsaw/talks) 녹음에 대한 링크가 포함되어 있습니다.
* [Sander Mak](https://twitter.com/Sander_Mak)과 [Paul Bakker](https://twitter.com/pbakker)가 저술한 [Java 9 Mod­u­lar­ity](https://javamodularity.com/)는 모듈 시스템과 모듈식 JDK 모두에 대한 포괄적이고 실용적인 가이드입니다.
* Kirk Knoernschild의 [Java Ap­pli­ca­tion Ar­chi­tec­ture](https://www.amazon.com/Java-Application-Architecture/dp/B007KOGS5U/ref=la_B001KD7Q26_1_1)는 Jigsaw보다 먼저 나왔지만 모듈식 소프트웨어 시스템을 구축하기 위한 명확한 원칙을 제공합니다.

[jig­saw-dev](mailto:jigsaw%20dash%20dev%20at%20openjdk%20dot%20java%20dot%20net) 메일링 리스트에서 의견, 질문 및 제안을 환영합니다. (아직 해당 목록을 구독하지 않은 경우 [먼저 구독](http://mail.openjdk.java.net/mailman/listinfo/jigsaw-dev)하십시오. 그렇지 않으면 메시지가 스팸으로 처리됩니다.)

**감사합니다!** Project Jigsaw는 9년에 걸친 연장되고 짜릿하며 때로는 기진맥진한 노력이었습니다. Alan Bateman, Alex Buckley, Mandy Chung, Jonathan Gibbons, Karen Kinnear와 같은 거의 처음부터 놀라운 핵심 팀과 함께 일하게 된 것은 정말 행운이었습니다. 여러분 모두에게: 깊은 감사를 드립니다.

나중에 [Sun­dar Athi­je­gan­nathan](https://twitter.com/sundararajan_a), Chris Hegarty, Lois Foltan, Magnus Ihse Bursie, [Erik Joels­son](https://twitter.com/gosefnutt), [Jim Laskey](https://twitter.com/wickund), Jan Lahoda, [Claes Re­destad](https://twitter.com/cl4es), [Paul San­doz](https://twitter.com/PaulSandoz), Harold Seigel이 주요 기여를 했습니다.

Jigsaw는 Jayaprakash Artanareeswaran, [Paul Bakker](https://twitter.com/pbakker), Martin Buchholz, [Stephen Cole­bourne](https://twitter.com/jodastephen), Andrew Dinn, [Christoph En­gel­bert](https://twitter.com/noctarius2k), Rémi Forax, [Brian Fox](https://twitter.com/Brian_Fox), [Tr­isha Gee](https://twitter.com/trisha_gee), [Brian Goetz](https://twitter.com/BrianGoetz), Mike Hearn, Stephan Herrmann, [Juer­gen Hoeller](https://twitter.com/springjuergen), Peter Levart, [Sander Mak](https://twitter.com/Sander_Mak), [Gun­nar Mor­ling](https://twitter.com/gunnarmorling), Simon Nash, [Nico­lai Par­log](https://twitter.com/nipafx), Michael Rasmussen, [John Rose](https://twitter.com/JohnRose00), [Uwe Schindler](https://twitter.com/thetaph1), [Robert Scholte](https://twitter.com/rfscholte), Bill Shannon, [Alek­sey Shipilëv](https://twitter.com/shipilev), Jochen Theodorou, Weijun Wang, Tom Watson 및 [Rafael Win­ter­hal­ter](https://twitter.com/rafaelcodes)를 포함한 많은 사람들의 비판적 의견과 제안으로부터 큰 도움을 받았습니다.

크고 작은 기여를 해주신 모든 분들께: 감사합니다!

이 항목의 초안에 대한 의견을 주신 Alan Bateman과 Alex Buckley에게 감사드립니다.