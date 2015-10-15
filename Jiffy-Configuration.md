# Configuring Jiffy

If you want to configure your jiffy server to have different properties, it is possible to do so in code. All you need to do is use the setter methods of the configuration object to set the server's properties.

## Creating a Jiffy Configuration in Code

```java
JiffyConfig configuration = new JiffyConfiguration();

configuration.setPort(9999);
configuration.setProtocol("https");

//Now we can use our JiffyConfig and supply it to the server
JiffyServer server = new JiffyServer(configuration);
```

## Creating Configuration from a File

You can also write configuration files to set your `JiffyConfig`!

It's quite simple. All you need to do is create a utf-8 encoded text file (your average text file), and on separate lines provide the name of the jiffy property and the value that you wish to set. See the following:

```
{jiffy-property} {property-value}
```

So for example, we can to set the port we can include the following:
```
# This will set the port for our jiffy server
jiffy.port 4567
```
 
Take note that you can comment inside of the file by beginning each line that you wish to comment with the `#`. The file is read line by line and will attempt to set any properties in the file so long as they are valid property names.

It might also be useful to note that there are some properties that can only be set within the configuration file, which cannot be set programatically in the Java implementation.

Then once you created and saved a file for your application you can simply use the `readConfigFile()` method to read your file and populate the configuration properties.

```java
JiffyConfig = conf = new JiffyConfig();
conf.readConfigFile("/path/to/config/file")
```
