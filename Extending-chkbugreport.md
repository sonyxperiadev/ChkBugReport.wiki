[[Home]]

If you have get the source code, you can create your own plugin as well:

* Create a project in eclipse and add the **ChkBugReport** project to the java build path
* Create a subclass of Plugin which implements ExternalPlugin (for example call it FoobarPlugin)
* Implement initExternalPlugin like this (this will activate your plugin only when processing bugreports and not when processing traceview dumps):

        @Override
        public void initExternalPlugin(Module mod) {
            if (mod instanceof BugReportModule) {
                mod.addPlugin(this);
            }
        }
* implement `getPrio` to return a number between 0 and 100. This will determine when will your plugin execute compared to other plugins. If you are dependent on data from other plugins, you should have a higher number.
* implement `reset`, `load` and `generate` (see below for more details)
* Creating a jar file and add a "ChkBugReport-Plugin" manifest key with your plugin class name as value
* place the jar file into **~/.chkbugreport-plugins** folder.

Executing the plugins are done in 3 steps:
* first, each plugins **reset** method is called to reset their internal state
* then **load** is called on each plugin to load the raw data into memory, and if possible even do some processing
* finally **generate** is called on each plugin to finish processing and generate the report

More details will follow later on, for now use the source as documentation.
