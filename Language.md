# Language
This is an interface that will be used to parse string from the language file.

It's okay to create separate classes for the languages, but more ideal way to do that is using enum.

Look at this example:

    public enum MyPluginLanguage implements Language{
        Command_Kick_Description("Kick a player"),
        Command_Kick_Usage1("&5/mmc kick <player>&8- &7kick the player named <player>"),
        ;

        private final String[] def;
        private MyPluginLanguage(String... def){
            this.def = def;
        }

        @Override
        public String[] getEngDefault(){
            return def; 
        }
    }

If you are not used to enum at all, just copy all the codes except the Command_Kick blah blah part. It will still work without problem.

But if you are experienced with enum, the example makes a enum constructor (the private one) with varargs as argument. In this way, you can put any number of Strings without creating the array every time. Then, the getEngDefault() method is implemented from the Language interface, and this method will be used when a new language file should be created. 

Once everything is done, you might wonder how do you use it. It's very simple. The PluginBase contains useful instances that can help you, and one of them is called PluginLanguage. However, before even going there, you need to register your languages upon plugin enables.