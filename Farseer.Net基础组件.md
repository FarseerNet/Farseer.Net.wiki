## 前言
* 在这个框架中。 我们引入了模块的概念，即我们封装的功能都是一个个模块。
* 而大家的系统中需要使用该功能（模块）时，需要在你的项目启动时，初始化它。

## 模块化的好处
1. 解藕。（按需引用，按需加载）
2. 层级关系。（有多少模块，分别他们层级是什么关系）
3. 模块依赖关系（更加明确）

## 启动器
* 在项目启动时，是利用启动器（FarseerBootstrapper）这个类来启动模块并初始化的。
* 一个功能即是一个模块，比如一个Kafka组件、一个Redis组件、一个Log4net日志组件。都是模块。
* 当我们需要Redis组件时（Farseer.Net.Cache组件），我们需要加载Redis模块：FS.Cache.Redis.RedisModule 才能使用Redis。
### 启动器的使用：
        public static void Main()
        {
            FarseerBootstrapper.Create<StartupModule>().Initialize();
        }
如果你是WEB项目。启动器放在Global.asax.cs中的 Applaction_Start()中。
这里的泛型  StartupModule  是一个类，是你定义的模块类。
在下篇中有介绍