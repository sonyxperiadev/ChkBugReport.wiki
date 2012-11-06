[[Home]]

## Java plugin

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
* place the jar file into **~/.chkbugreport** folder.

Executing the plugins are done in 3 steps:
* first, each plugins **reset** method is called to reset their internal state
* then **load** is called on each plugin to load the raw data into memory, and if possible even do some processing
* finally **generate** is called on each plugin to finish processing and generate the report

More details will follow later on, for now use the source as documentation.

## XML Plugin

If you just want to plot some values based on some logs, it's much easier to create an xml "plugin".
For example save the following xml file as **~/.chkbugreport/example.xml**:

    <plugin name="ExamplePlugin">
        <generate>
            <chapter name="Example/Test 1">
                <text>This is just some example test</text>
                <logchart name="Battery level" file="ex_battery_level">
                    <dataset id="level" name="Battery level" type="plot" min="0" max="100" />
                    <dataset id="screen" name="Screen on" type="state" colors="#0f0,#ff0,#f00" />
                    <dataset id="am" name="ActivityManager" type="event" colors="#080,#f00" />
                    <filter log="event" matchTag="battery_level" matchMsg=".(.*),.*,.*\]" dataset="level" />
                    <filter log="event" matchTag="screen_toggled" matchMsg="(.)" dataset="screen" />
                    <filter log="event" matchTag="am_proc_start" dataset="am" value="0" />
                    <filter log="event" matchTag="am_proc_died" dataset="am" value="1" />
                 </logchart>
            </chapter>
        </generate>
    </plugin>

Format of the xml files:
* The plugin of course must have the "<plugin>" tag as root.
* Inside the <plugin> tag, there can be any number of <load> and <generate> tags, however the <load> tags are not implemented as of yet. The <load> tags are supposed to pre-load data, and the <generate> tag is supposed to create the report based on the pre-loaded data
* The <generate> tag can contain any number of <chapter> tags. The chapter names can contain the unix style path separator ('/') which can be used to create sub-chapters.
* The <chapter> nodes contain the actual report contents. Currently only <text> and <logchart> is supported. The <text> tag will simply add the defined text to the generated output. The <logchart> tag can create simple charts (like the example above) based on the log files.

The <logchart> tag requires one or more <dataset> and one or more <filter> tag. 

The <dataset> tag specifies a set of data to be plotted. It can be plotted in three different ways:
* If type="plot", then it will be plotted normally on a 2D plot, where the time is on the X axis and the extract value on the Y axis. This can be used to plot used memory or the battery level.
* If type="state", then it will be plotted below the main plot as a horizontal strip, who's background is filled according to the state value extracted. This can be used to plot the state of the screen (on or off) or the state of the data connection.
* If type="event", then it will be plotted also below the main plot, and for each data in the dataset a small vertical line will be drawn, to mark the position of an event on the timeline.

The <filter> tag is used to fill the datasets with data extracted from the log. It should contain at least one regexp pattern to match either the whole log line, the logtag or the message. If the log line matches, and one of the regexp patterns contain a group, then the value from the group is extracted, converted to integer and stored as data in the specified data set. If no groups are present, then the <filter> tag must define the values to insert at the given timestamp using the "value" attribute.