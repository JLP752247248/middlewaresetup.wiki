# 动态代理
## jdk动态代理
InvocationHandler 
Object proxy = Proxy.newProxyInstance(classLoader, interfaces, this);

## cglibs动态代理
MethodInterceptor
Enhancer enhancer = new Enhancer();
//1.创建Enhancer
Enhancer enhancer = new Enhancer();
//2.传递目标对象的class
enhancer.setSuperclass(target.getClass());
//3.设置回调操作
enhancer.setCallback(this);
object proxy = enhancer.create();