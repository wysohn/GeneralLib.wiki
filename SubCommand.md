# SubCommand
This is an abstract class which help developers to make organized commands.

To make a command, you make your own command class and let it implement SubCommand class.

    public class Kick extends SubCommand{
            
    }

And like any other classes, you will need to initialize SubCommand with its constructor. Simply call super() constructor to do so.

    public class Kick extends SubCommand{
        public Kick(PluginBase base, String permission){
            super(base, permission,
                MyPluginLanguage.Command_Kick_Description,
                new MyPluginLanguage[]{
                    MyPluginLanguage.Command_Kick_Usage1,
                },
                1,
                "kick",
                "k", "kc", "kk");
                
        }
    }

And again, let go through one by one

Arg0 -- The first argument will be a little bit ambiguous if you have no idea what polymorphism is. If you don't know what is that, think about what we did when we have created the 'main' class. Didn't we 'extends' PluginBase? If some class 'extends' something, it can be stored in the parent type variable. In this case, the first argument is expecting PluginBase, you also can put any class that 'extends' PluginBase. In our case, MyPlugin; right? But we are going to use the input value from the constructor as we will instanciate the commands in our 'main' class.