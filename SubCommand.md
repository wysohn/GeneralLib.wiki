# SubCommand
This is an abstract class which help developers to make organized commands.

To make a command, you make your own command class and let it implement SubCommand class.

    public class Kick extends SubCommand{
            
    }

And like any other classes, you will need to initialize SubCommand with its constructor. Simply call super() constructor to do so.

    public class Kick extends SubCommand{
        public Kick(PluginBase base, String permission){
            super(base, permission,
                
        }
    }