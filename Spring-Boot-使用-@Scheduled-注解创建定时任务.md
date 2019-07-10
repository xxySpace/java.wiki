Spring Boot 默认已经实现了定时任务，只需要添加相应的注解即可完成

1、pom.xml

<dependencies>

	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
	</dependency>
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-test</artifactId>
		<scope>test</scope>
	</dependency>
     <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
	</dependency>
</dependencies>

2、在启动类上面加上 @EnableScheduling 注解

@EnableScheduling

@SpringBootApplication

public class SchedulingApplication {
	public static void main(String[] args) {

		SpringApplication.run(SchedulingApplication.class, args);

	}
}

3、编写定时任务

@Component

public class ScheduledTask {

    @Scheduled(initialDelay=1000, fixedDelay = 1000)
    public void task1() {
        System.out.println("延迟1000毫秒后执行，任务执行完1000毫秒之后执行！");
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    @Scheduled(fixedRate = 2000)
    public void task2() {
        System.out.println("延迟1000毫秒后执行，之后每2000毫秒执行一次！");
    }

}

拓展： @Scheduled支持 cron 表达式

@Scheduled(cron = "*/2 * * * * ?")

public void task3() {

    System.out.println("每2秒执行一次！");

}

cron 表达式语法：

Seconds Minutes Hours DayofMonth Month DayofWeek Year

Seconds Minutes Hours DayofMonth Month DayofWeek

举例：

*/2 * * * * ?  表示每2秒执行一次！

0 0 2 1 * ? *  表示在每月的1日的凌晨2点调度任务 

0 15 10 ? * MON-FRI 表示周一到周五每天上午10：15执行作业 

0 15 10 ? 6L 2002-2006 表示2002-2006年的每个月的最后一个星期五上午10:15执行作

cron表达式可参考：https://www.cnblogs.com/javahr/p/8318728.html