How to generate ticks in Java to support a kind of metronome?

**keywords: timer, interval, duration, precision timing, real-time**

> Timing in modern OSes is never precise, unless you use a language/framework that was explicitly designed for this. You   can however work with a reasonable uncertainty in most operation systems. But "reasonable" depends on the problem you are trying to solve.
>
> In Java Thread.sleep is a very basic implementation that is way too overused in my opinion. Java offers these basic threading tools not because they are the best solution, but because they are basic tools. Java as well offers many other, more sophisticated tools, that might suit your needs much better.
>
> In example if you want "precise" timing, you can instead use a ScheduledExecutorService, which uses the OS scheduling service to offer a precision of at least milliseconds, and often even nanoseconds. Although it is not exact to the nanosecond (despite the offer), it will usually be much more accurate than Thread.sleep. But both will not be accurate on a heavily overloaded system. If this is sufficient for your problem, then you should go with this. Otherwise you need a different language/execution environment.
[Source](https://stackoverflow.com/questions/23169557/thread-sleep-and-precise-timing)

[ScheduledExecutorService - OracelDocumentation](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ScheduledExecutorService.html)

[ScheduledExecutorService - Rheinwerk Computing](http://openbook.rheinwerk-verlag.de/javainsel9/javainsel_14_004.htm#mj2f866e14a50f07accd817e14e068e022)

[ScheduledExecutorService - Tutorial Jenkov](http://tutorials.jenkov.com/java-util-concurrent/scheduledexecutorservice.html)

[Duration Object - OracelDocumentationTutorial](https://docs.oracle.com/javase/tutorial/datetime/iso/period.html)

[Duration Object - OracelDocumentation](https://docs.oracle.com/javase/8/docs/api/java/time/Duration.html)

[Instant Object - OracleDocumentation](https://docs.oracle.com/javase/8/docs/api/java/time/Instant.html)

[How to schedule a task to run in an interval](https://blog.ajduke.in/2014/03/31/java-how-to-schedule-a-task-to-run-in-an-interval/)