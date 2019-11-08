# Spring Aspect Oriented Programming

Spring AOP is Spring's implementation of Aspect Oriented Programming. The main keywords to know include aspect, joinpoint, pointcut, and advice. Within RPM, Spring AOP is used for basic logging. As of batch 190422-USF-JAVA, the `auth-service` and `project-service` implement an AuthAspects.java and ProjectAspects.java within their `com.revature.rpm.aop` packages. The current aspect methods are a framework for future batches to modify. They currently print messages to the console as well as to a files called `ProjectService.log` and `AuthService.log` in the `logs` folder found at the root of the respective service. The aspects currently implement logging via SLF4J's logback. The logging configuration file can be found in `src/main/resources/logback.xml`. The log files currently use a rolling file appender with a rolling policy. Logs will be automatically moved into `logs/archived` and compressed into a .zip archive whenever specific conditions are met. Currently, files are archived every day at midnight. However, they will be archived prematurely once they reach 10MB in size. Archived logs are kept for a maximum of 60 days. If the total size of all archived logs combined reaches 20GB, they will be automatically deleted, with the oldest log taking precedence.

# Aspect

The "aspect" is the singular concern of AOP, similar to how objects are the single units of OOP. An aspect is a single task that may be repeated in multiple methods and layers of the application. A simple example may include printing out to the console the names of methods being called. A more useful version of this would be to log inputs and outputs of methods being called.

Within RPM there are two aspects: AuthAspects in the `auth-service` and ProjectAspects in the `project-service`. These log information before methods, after returning from methods, and whenever exceptions are thrown.

# Joinpoint

A "joinpoint" is a point during the execution of a program, such as execution of a method or the handling of an exception. In Spring AOP, a JoinPoint always represents a method execution. Joinpoints are determined by the "pointcut" and are more conceptual than concrete objects. Joinpoints aren't explicitly defined by a developer, and are instead discovered by a pointcut.

# Pointcut

"A Pointcut is a predicate that helps match an Advice to be applied by an Aspect at a particular JoinPoint." (This expression is the technical way that pointcuts are often described but it is hard to understand without already conceptually understanding the concept of a predicate, such as the Predicate interface from lambda expressions in Java [(link 1)](https://www.boraji.com/java-8-predicate-example). A simpler way of thinking about a pointcut is analogous to a regex or regular expression [(link 2)](https://en.wikipedia.org/wiki/Regular_expression).)

A pointcut is an expression that works as a filter during runtime. It will designate what packages and methods to look for during runtime and only reacts when the criteria for the expression is met. In the RPM, there are two pointcuts (one for each aspect) but more can be used as necessary. Currently, they are predefined using the @Pointcut annotation, which is optional:
```java
    @Pointcut("execution(* com.revature..*(..))")
        public void logAll() {
    }
```
Where "logAll()" is the reference to call this pointcut. The * acts as a wild card, so this expression is filtering for the execution of any method in any package within the com.revature directory.

# Advice 

An "advice" is an action taken by an aspect at a particular joinpoint. 
    Different types of advice include “around,” “before,” and “after” advice.
    If the method contains logic for printing to the console, the advice will determine whether
    the the printout occurs before or after the methods is executed during runtime.

Here is an example from the RPM auth-service:
```java
  @Before("logAll()")
  public void logMethodStart(JoinPoint jp) {
    String methodSig = jp.getTarget().getClass().toString() + "." + jp.getSignature().getName();
    String argStr = Arrays.toString(jp.getArgs());
    logger.info("{} invoked at {}", methodSig, LocalTime.now());
    logger.info("Input arguments: {}", argStr);
  }
```

# Resources on AOP

Baeldung provides a good, simplified [overview](https://www.baeldung.com/spring-aop) of Spring AOP. More in-depth information can be found in the official Spring AOP [documentation](https://docs.spring.io/spring/docs/2.0.x/reference/aop.html). For a complete overview of SLF4J's logback capabilities see its [documentation](http://logback.qos.ch/documentation.html).

# Other Links
1. [https://www.boraji.com/java-8-predicate-example](https://www.boraji.com/java-8-predicate-example)
2. [https://en.wikipedia.org/wiki/Regular_expression](https://en.wikipedia.org/wiki/Regular_expression)
3. [https://www.baeldung.com/spring-aop](https://www.baeldung.com/spring-aop)
4. [https://docs.spring.io/spring/docs/2.0.x/reference/aop.html](https://docs.spring.io/spring/docs/2.0.x/reference/aop.html)



    
