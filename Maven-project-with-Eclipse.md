## 1. Check your Java version
1. Make sure JRE version 1.6 or later is installed.
2. Check settings in Eclipse **'Project > Properties > Java compiler'**

[[images/eclipse_java_compiler_tab.png]]

## 2. Add a dependency for multiline-string
1. Add a declaration for the repository 'pom.xml'.

        <repositories>
        ....
            <repository>
                <id>multiline-release-repo</id>
                <url>https://raw.github.com/benelog/multiline/master/maven-repository</url>
                <snapshots>
                    <enabled>false</enabled>
                </snapshots>
            </repository>
        </repositories>	
2. Add a dependency in 'pom.xml'.

		<dependency>
			<groupId>org.adrianwalker</groupId>
			<artifactId>multiline-string</artifactId>
			<version>0.1.1</version>
		</dependency>

## 4. Add the jar file to 'Factory Path'
1. Go to **'Project > Properties > Java compiler > Annotation Processing > Factroy Path'** 
2. add 'multiline-string-0.1.1.jar' file by 'add JARS..' or 'add External JARs..' button.

[[images/eclipse_factorypath.png]]

## 5. Check options about annotation processing in Eclipse.
1. Go to **'Project > Properties > Java compiler > Annotation Processing '** 
2. Make sure that 'Enable Annotation Processing' is checked.
[[images/eclipse_annotation_processing.png]]

## 6. Test
Create a class for test and run it. The following example shows how to use the @Multiline annotation.

    import org.adrianwalker.multilinestring.Multiline;
    
    public class Hello {
	
        /**
         Hello!
         Multiline-string!!
        */
        @Multiline private static String msg;
    
        public static void main(String[] args) {
            System.out.println(msg);
        }
    }

It will write the following message to the console.

    Hello!
    Multiline-string!!
