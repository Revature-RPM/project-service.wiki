# SPRING AOP

Spring AOP is Spring's implementation of Aspect Oriented Programming. The main keywords to know include aspect, joinpoint, pointcut, and advice. Within the RPM, Spring AOP is used for basic logging. As of batch 190422-USF-JAVA, the auth-service and project-service implement an AuthAspects.java and ProjectAspects.java within their com.revature.aop packages. The current classes are a framework for future batches to modify and currently prints info to the console. These prints can be replaced with logging to persist information out of the console and into an external file. The product owner has mentioned wanting to use this in conjunction with SLF4J, or Simple Logging Facade 4 Java (a simpler version of Log4j). Each class is documented explicitly with Java docs.

# Aspect

The "aspect" is the singular concern of AOP, similar to how objects are the single units of OOP. An aspect is a single task that may be repeated in multiple methods and layers of the application. A simple example may include printing out to the console the names of methods being called. A more useful version of this would be to log inputs and outputs of methods being called.

Within RPM there are two aspects: AuthAspects in the auth-service; ProjectAspects in the project-service. A more intuitive name may be "AuthLoggingAspects" because these aspects are for logging, but the name is left generic because no other aspects are planned in the backlog.

# Joinpoint

A "joinpoint" is a point during the execution of a program, such as execution of a method or the handling of an exception. In Spring AOP, a JoinPoint always represents a method execution. Joinpoints are determined by the "pointcut" and are more conceptual than concrete objects. Joinpoints aren't explicitly defined by a developer, and are instead discovered by a pointcut.

# Pointcut

"A Pointcut is a predicate that helps match an Advice to be applied by an Aspect at a particular JoinPoint." (This expression is the technical way that pointcuts are often described but it is hard to understand without already conceptually understanding the concept of a predicate, such as the Predicate interface from lambda expressions in Java [(link 1)](https://www.boraji.com/java-8-predicate-example). A simpler way of thinking about a pointcut is analogous to a regex or regular expression [(link 2)](https://en.wikipedia.org/wiki/Regular_expression).)

A pointcut is an expression that works as a filter during runtime. It will designate what packages and methods to look for during runtime and only reacts when the criteria for the expression is met. In the RPM, there are two pointcuts (one for each aspect) but more can be used as necessary. Currently, they are predefined using the @Pointcut annotation, which is optional:

    @Pointcut("execution(* com.revature..*(..))")
        public void logAll() {
    }

Where "logAll()" is the reference to call this pointcut. The * acts as a wild card, so this expression is filtering for the execution of any method in any package within the com.revature directory.

# Advice 

An "advice" is an action taken by an aspect at a particular joinpoint. 
    Different types of advice include “around,” “before,” and “after” advice.
    If the method contains logic for printing to the console, the advice will determine whether
    the the printout occurs before or after the methods is executed during runtime.

Here is an example from the RPM auth-service:

    @Before("logAll()")
	public void beforeExec(JoinPoint jp) {
		System.out.println("[LOG] - [auth-service]");
		System.out.println("	Timestamp: "+LocalTime.now());
		System.out.println("	Before method: "+jp.getSignature().getName());
		System.out.println("	Input arguments: "+Arrays.toString(jp.getArgs()));
	}

# Summary

For a simplified overview of Spring AOP, see this: [(link 3)](https://www.baeldung.com/spring-aop) For the complete documentation, see this: [(link 4)](https://docs.spring.io/spring/docs/2.0.x/reference/aop.html)

# Links
1. [https://www.boraji.com/java-8-predicate-example](https://www.boraji.com/java-8-predicate-example)
2. [https://en.wikipedia.org/wiki/Regular_expression](https://en.wikipedia.org/wiki/Regular_expression)
3. [https://www.baeldung.com/spring-aop](https://www.baeldung.com/spring-aop)
4. [https://docs.spring.io/spring/docs/2.0.x/reference/aop.html](https://docs.spring.io/spring/docs/2.0.x/reference/aop.html)



    
