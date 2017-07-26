First, deploy KH engine:

    ./khrun engine

And then immediately stop it:

    ./khrun engine stop

Next, edit KH domain configuration (likely to be found in here: `../glassfish4/glassfish/domains/kernelhive-domain/config/domain.xml`), by changing:

    server=y,suspend=n

to:

    server=n,suspend=y

Then, ensure that KH project is using JDK 8 (use `File -> Project Structure`).

![IntelliJ project structure](http://i.imgur.com/oa5a3CN.png)

Afterwards, prepare debug configuration, by selecting `hive-engine` project in project menu and launching Debug (`Run -> Debug...`). IntelliJ will ask you for editing configuration - proceed with that. Another window will appear. Expand the `Default` list on the left hand side of the window and select `GlassFish Server -> Local` element. On the right hand side of the window, configuration settings will show up. 

Set the `Application server` to your GlassFish location.

Ensure, that JRE is set to 1.8 version and select `Server Domain` as `kernelhive-domain`.

![IntelliJ GlassFish configuration](http://i.imgur.com/6A2sNkg.png)

Then, add the new configuration:

![IntelliJ add new Debug configuration](http://imgur.com/Al7eJDg.png)

It is not necessary to change anything there. You may change configuration name from `Unnamed` to something more descriptive.