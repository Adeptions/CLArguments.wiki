By default, CLArguments assumes space delimited style command line args with a ```-``` argument name prefix.
For example, spaced delimited style arguments may look like...
```sbtshell
java -jar myApplication.jar -strarg "some string value" -flagarg 
```

To parse args in this 'standard' format...
```java
import com.adeptions.clarguments.*;
import com.adeptions.clarguments.definitions.*;

public class Application {
    public static void main(String[] args) throws BadArgException {
        // define arguments...
        ArgumentDefinitions argumentDefinitions = new ArgumentDefinitions(
            new StringArgumentDefinition("strarg", "Some string argument"),
            new FlagArgumentDefinition("flagarg", "Some flag argument")
        );
    
        // parse args...
        Arguments arguments = argumentDefinitions.parseArgs(args);
    
        // display arguments...
        System.out.println("strarg = " + arguments.get("strarg").getValue());
        System.out.println("flagarg = " + arguments.get("flagarg").getValue());
    }
}
```

___


To switch to using a different command line argument style, e.g.
```sbtshell
java -jar myApplication -strarg="some string value" -flagarg 
```
simply pass an alternative [ArgsParsingOptions](https://adeptions.github.io/CLArguments/index.html?com/adeptions/clarguments/ArgsParsingOptions.html) to the parsing, e.g.
```java
public class Application {
    public static void main(String[] args) throws BadArgException {
        // define arguments...
        ArgumentDefinitions argumentDefinitions = new ArgumentDefinitions(
            new StringArgumentDefinition("strarg", "Some string argument"),
            new FlagArgumentDefinition("flagarg", "Some flag argument")
        );

        // parse args...
        Arguments arguments = argumentDefinitions.parseArgs(args,
                new ArgsParsingOptions('=', "-", null));

        // display arguments...
        System.out.println("strarg = " + arguments.get("strarg").getValue());
        System.out.println("flagarg = " + arguments.get("flagarg").getValue());
    }
}
```

___

To switch off the default ```-``` prefixing but still use space delimited args, e.g.
```sbtshell
java -jar myApplication.jar strarg "some string value" flagarg 
```
simply change parsing options accordingly, e.g.
```java
public class Application {
    public static void main(String[] args) throws BadArgException {
        // define arguments...
        ArgumentDefinitions argumentDefinitions = new ArgumentDefinitions(
            new StringArgumentDefinition("strarg", "Some string argument"),
            new FlagArgumentDefinition("flagarg", "Some flag argument")
        );

        // parse args...
        Arguments arguments = argumentDefinitions.parseArgs(args,
                new ArgsParsingOptions(null, null, null));

        // display arguments...
        System.out.println("strarg = " + arguments.get("strarg").getValue());
        System.out.println("flagarg = " + arguments.get("flagarg").getValue());
    }
}
```

___


Another occasionally used command line argument style is tou use ```%``` as a prefix and suffix for argument names (but still with spaces between argument names and values), e.g.
```sbtshell
java -jar myApplication.jar %infile% "C:/temp/inputfile.xxx" %outfile% "C:/temp/outputfile.xxx"
```
just specify parsing options with the appropriate argument name prefix and suffix (which in this case are the same), e.g.
```java
public class Application {
    public static void main(String[] args) throws BadArgException {
        // define arguments...
        ArgumentDefinitions argumentDefinitions = new ArgumentDefinitions(
            new StringArgumentDefinition("infile", "The input file"),
            new StringArgumentDefinition("outfile", "The output file")
        );

        // parse args...
        Arguments arguments = argumentDefinitions.parseArgs(args,
                new ArgsParsingOptions(null, "%", "%"));

        // display arguments...
        System.out.println("infile = " + arguments.get("infile").getValue());
        System.out.println("outfile = " + arguments.get("outfile").getValue());
    }
}
```