## 启动流程
https://zhuanlan.zhihu.com/p/344319052
### 几个关键接口和类
BeanFactory
ApplicationContext
DefaultListableBeanFactory
AbstractApplicationContext

spring启动入口是applicationContext.refresh()
### refresh里面的动作
obtainRefreshBeanFactory
prepareBeanFactory
initBeanFactoryPostProcessor
invokeBeanFactoryPostProcessor
registerBeanPostProcessors
initMessageSource
multicast.addListenters

## bean生命周期
开始创建bean实例
setBeanName
setBeanFactory
setApplicationContext
beanPostProcessorBeforeInitialization
init-method
beanPostProcessorAfterInitialization
destroy-method
销毁bean

## bean的作用域
singleton，prototype，request，session，gobalsession
## bean的自动装配方式


## 动态代理
### jdk动态代理
InvocationHandler 
Object proxy = Proxy.newProxyInstance(classLoader, interfaces, this);

### cglibs动态代理
MethodInterceptor
Enhancer enhancer = new Enhancer();
//1.创建Enhancer
Enhancer enhancer = new Enhancer();
//2.传递目标对象的class
enhancer.setSuperclass(target.getClass());
//3.设置回调操作
enhancer.setCallback(this);
object proxy = enhancer.create();
### 区别
jdk动态代理必须是实现了接口的类才能被代理，而cglibs是可以对类做代理
jdk动态代理是利用反射对接口的重新实现，cglibs则是利用字节码技术修改代理对象，前者生成代理效率高，执行效率慢，后者反之
