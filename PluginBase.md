# PluginBase
An abstract class that extends JavaPlugin. It's the first class you always have to deal with for every plugins.

## Description
I assume you already have the prior plugin development(at least printing Hello World! maybe). PluginBase is the abstract class that extends JavaPlugin. This means that **letting your main class to extend the PluginBase will make it also a JavaPlugin**.

For example)

    public class MyPlugin extends PluginBase{
        
    }

And as you already know, this is not done. **You have to specify where your 'main' class is** in the plugin.yml right? The same thing goes here.

In plugin.yml

    main: com.some.package.MyPlugin

this is just an example, and you will have to use the package name and class name you created just like you did with the JavaPlugin.

Probably at this point, most IDE like Eclipse or IntelliJ will complain about unimplemented method. But before even we go there, we need one more thing to do.

In order **for the PluginBase to work properly, you need to initialize it with its constructor**. To do so, you just call the super constructor inside your plugin's main class constructor.

    public class MyPlugin extends PluginBase{
        public MyPlugin(){
            super(new MyPluginConfig(), "mymaincommand", "myadminpermission")
        }
    }

It seems confusing, but it actually is not. I will go one by one.

1. You have to notice that I used default(no argument) constructor, which is public MyPlugin(){blah blah...}.

This is because when Bukkit API initialize your 'main' class, it looks for the default constructor. So to be found out by Bukkit API, a default constructor(no args) must be present in your plugin's main class. And like I already said, you have to call constructor of PluginBase in order to initialize the PluginBase, so the above code is the most ideal for any cases.

2. You are probably wondering what these arguments passed to the super() constructor.

**Arg0** - I will skip the MyPluginConfig() thingy for now as I want to focus on it later.

**Arg1** - The second argument is the main command that will be used to execute the commands. For example, I've put "mymaincommand" in the second argument; later after creating .jar and loading it in your Bukkit/Spigot server, you will be able to execute any commands you made by /mymaincommand <subcommand name> <args...>. And if you didn't notice, there is a overloaded constructor that accepts array of String instead of single String, so if your plugin will have more than one main command, to something like this

    super(new MyPluginConfig(), new String[]{"mymaincommand", "mymaincommand2"}, "my.admin.permission");

And don't forget! just like how you made your plugin by extending JavaPlugin, you still have to put your commands in the plugin.yml

    main: ...
    commands:
        mymaincommand:
            aliases: ["mmc", "mycmd"]

**Arg2** - The last argument is the admin permission that can override any permissions, but GeneralLib currently not using this. I might add some use of it later, but currently, it's just there because that's how constructor was made. Just put some reasonable permission name here and you are all good.

# PluginConfig
This is an abstract class which is made to make config.yml more easy to use.

## Description
The current FileConfiguration system in bukkit uses plain text to access the values. For example, you access the value Plugin.Enabled in config.yml

    Plugin:
        Enabled: true

Like this

    config.getBoolean("Plugin.Enabled", false);

But one thing I really hated about it is that you have to remember all the names like Plugin.Enable in order to use those values. That's the motivation I got to make PluginConfig class.

If you use PluginConfig class, the PluginConfig class is capable of save the public fields of itself into the config.yml file and vice versa. Now all you need to do is create your public field in your child class extending PluginConfig, and the rest will be handled by PluginConfig.

An Example:

    public class MyPluginConfig extends PluginConfig{
        public int My_Config_Value = 1;
    }

The benefit of this is that unlike just using get() or set() method of the FileConfiguration, you now have the java field; therefore, you can benefit the auto-finishing functions of most Java IDEs like Eclipse or IntelliJ as those IDEs will show you the list of available public fields. That's way convenience than go to config.yml, read name, use get() method, etc.

_**Though, there are two things to keep in mind.**_

First, PluginConfig class will replace _ to .(dot) upon saving it into config.yml and vice versa. So whenever you create a public field in your child class, **do not leave dangling _ signs.** 

Good example:

    public int Time_Ticks = 20;

Bad examples:

    public int _Time_Ticks = 20;
    public int Time_Ticks_ = 20;
    public int _Time_Ticks_ = 20;
    private int Time_Ticks = 20; //even though it doesn't make error, it will not be used as it's not public field.
                                 //so technically, it's not a bad example but be cautious about the field accessor.

Second, PluginConfig replace _ to .(dot), so **you need to careful about the collision**. Depends on how you name the fields, there are some possibility of make collision.

For example:

    public int Time = 10;
    public int Time_Enabled = true;


In this case, because Time_Enabled will be translate into Time.Enabled, it's now in big trouble. If you think about the .yml file structure, it's something like this:

    Time:
        Enabled: true


However, as we can see from the example, we have a 'int' field named Time. So internally, when PluginConfig get the value of 'Time', it will be a ConfigurationSection, not integer. In that case, plugin will fail as ConfigurationSection cannot be cast into 'int'. So be careful when you name the public field. 

