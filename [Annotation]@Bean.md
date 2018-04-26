- 1. 一般的，一个class会被加上注释@Configuration. 这样启动的时候，会创建对应的Bean
- 2. 如果一个Class没有加@Configuration, 那么该class内的@Bean被认为是"lite mode". 该模式下，创建是用 factory的方式创建bean的.
   如果是 class 内的@Bean method 调用另一个@Bean method. 走的是java里的method调用method，而不会走Spring的 代理拦截

- 3. 如果一个Class被申明为BeanFactoryPostProcessor ，由于 BeanFactoryPostProcessor 的类的初始化会在container 的生命周期的很早的阶段进行，所以他们会干扰 @Configuration 类中的 诸如 @Autowired,@Value 和@PostConstruct的注解. 为了避免这样的问题，在BeanFactoryPostProcessor 类中使用的@Bean的方法，需要生命为 static
```
 @Bean
     public static PropertyPlaceholderConfigurer ppc() {
         // instantiate, configure and return ppc ...
     }

```

原文如下：
>BeanFactoryPostProcessor-returning @Bean methods.
Special consideration must be taken for @Bean methods that return Spring BeanFactoryPostProcessor (BFPP) types. Because BFPP objects must be instantiated very early in the container lifecycle, they can interfere with processing of annotations such as @Autowired, @Value, and @PostConstruct within @Configuration classes. To avoid these lifecycle issues, mark BFPP-returning @Bean methods as static. 

