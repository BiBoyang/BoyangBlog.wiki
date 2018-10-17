# @property属性相关
# 如果没有特殊标明，下面的所有代码都是在ARC环境下。
[官方文档](https://developer.apple.com/library/archive/releasenotes/ObjectiveC/ModernizationObjC/AdoptingModernObjective-C/AdoptingModernObjective-C.html#//apple_ref/doc/uid/TP40014150-CH1-SW13)
## @property的用法原因
在不使用属性的时候，我们往往会如下创建对象
```
@implementation ViewController
{
    NSString *aaa;   
}
```
但是这里有个问题，在于对象布局在编译期已经被固定了。当你访问这个变量的时候，编译器就会将其替换为指针偏移量。这个偏移量是硬编码的，表示变量距离存放对象的内存区域的起始地址有多远。但是假如又加了一个变量，就要重新编译。
这种问题有两种解决方案:
1.把实例变量当做一种存储偏移量的特殊变量交给类对象保管，然后偏移量会被在运行期中查找，如果类定义变了，那么偏移量也就变了；
2.就是属性的方法。不直接访问实例变量，通过存取方法来处理。

## 关键字
默认状况下，关键字是 **strong**, **atomic**, **readwrite**。

用@property的时候会自动创建创建实例变量和setter、getter方法。
我们写一个属性:
```
@property (nonatomic, copy) NSString *Balaeniceps_rex;
```
然后利用 **class_copyPropertyList** 和 **class_copyMethodList**方法查看属性和方法
```
    unsigned int propertyCount;
    objc_property_t *propertyList = class_copyPropertyList([self class], &propertyCount);
    for (unsigned int i = 0; i< propertyCount; i++)
    {
        const char *name = property_getName(propertyList[i]);
        NSLog(@"__%@",[NSString stringWithUTF8String:name]);
        objc_property_t property = propertyList[i];
        const char *a = property_getAttributes(property);
        NSLog(@"属性信息__%@",[NSString stringWithUTF8String:a]);
    }

    u_int methodCount;
    NSMutableArray *methodList = [NSMutableArray array];
    Method *methods = class_copyMethodList([self class], &methodCount);
    for (int i = 0; i < methodCount; i++)
    {
        SEL name = method_getName(methods[i]);
        NSString *strName = [NSString stringWithCString:sel_getName(name) encoding:NSUTF8StringEncoding];
        [methodList addObject:strName];
    }
    free(methods);
    
    NSLog(@"方法列表:%@",methodList);
```
打印出来结果
```
属性信息__T@"NSString",C,N,V_Balaeniceps_rex
方法列表:(
    "Balaeniceps_rex",
    "setBalaeniceps_rex:",
    ".cxx_destruct",
    viewDidLoad
    )
```
然后通过[官方文档](https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/ObjCRuntimeGuide/Articles/ocrtPropertyIntrospection.html)，查阅到T表示类型，C表示copy，N表示nonatomic，V表示实例变量。
这里多出来一个 **.cxx_destruct**，可以查看sunnyxx的[ARC下dealloc过程及.cxx_destruct的探究](http://blog.sunnyxx.com/2014/04/02/objc_dig_arc_dealloc/)来理解。
这个方法简单来讲作用如下
> 1.只有在ARC下这个方法才会出现（试验代码的情况下）         
2.只有当前类拥有实例变量时（不论是不是用property）这个方法才会出现，且父类的实例变量不会导致子类拥有这个方法      
3.出现这个方法和变量是否被赋值，赋值成什么没有关系





