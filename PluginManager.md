# PluginManager

This is an abstract class that is responsible for single functionality. Even though you can do whatever you want with this class, it has made to fulfill the SOLID principal's Single Responsibility Principal. To simply put, we create a class that is responsible for just one work. You may find more information about SOLID principal by googling.

## Creating New Class

Lets look at the usage one by one.

### Initialize it with the constructor.

    public class MyPluginManager extends PluginManager<MyPlugin>{
        public MyPluginManager(MyPlugin base, int priority){
            super(base, priority);
        }

        @Override
        protected void onEnable(){
        }

        @Override
        protected void onReload(){
        }

        @Override
        protected void onDisable(){
        }
    }

First of all, PluginManager accepts a generic type 'T extends PluginBase,' in the triangle bracket <>. This means that you can put any class type that extends PluginBase into this generic type. And if you remember how we made MyPlugin class in PluginBase section of the WIKI, we extends PluginBase for MyPlugin. For that reason, we can put MyPlugin in the generic type specifier like PluginManager<MyPlugin>.

Next, your class needs to invoke super constructor with two parameters: First parameter of T and second parameter of priority. 

1. The T part will be change into whatever you put in the bracket<>, and it's MyPlugin in our case. I suggest to leave it in the constructor just like the example above, so you can pass MyPlugin instance when you are registering the manager.

2. And the priority is just integer, yet the range of number should be accurate. The range is 0 to 10 all inclusive, and smaller the number means earlier it will be initialized on plugin enables. Some of them are defined as constant in PluginManager class as static field, so you may use it too. However, just like the T parameter, I suggest you to leave it in the constructor so you can pass it when you are registering the class. This will give you more control in one place (I will tell you later in this section what it means)

### 