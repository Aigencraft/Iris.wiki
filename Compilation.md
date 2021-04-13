## Requirements
- Have BuildTools installed, and used it to compile 1.16.5 of Spigot. This pushes the artifact to your local maven repository so it can be used for NMS compilation.
    -> If you don't know how to do this, then check this guide here: https://www.spigotmc.org/wiki/buildtools/
- Have maven installed on your computer, if you don't know how to do this, then check these Install guide: https://maven.apache.org/install.html, Download link: https://maven.apache.org/download.cgi

Step 1
Clone/download the Iris repository on your PC(You can download the ZIP or use git clone, it doesn't matter as long as you got the source code located in a folder. You can get it from: https://github.com/VolmitSoftware/Iris

Step 2
Replace the pom.xml in the root folder of your Iris installation with this one: `<project xmlns="http://maven.apache.org/POM/4.0.0"`
	`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
	`xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">`
	`<modelVersion>4.0.0</modelVersion>`
	`<groupId>com.volmit</groupId>`
	`<artifactId>Iris</artifactId>`
	`<version>1.3.3.15D</version>`
	`<name>Iris</name>`
	`<properties>`
		`<skip.copy>false</skip.copy>`
		`<secretary.build>package</secretary.build>`
		`<maven.compiler.source>1.8</maven.compiler.source>`
		`<maven.compiler.target>1.8</maven.compiler.target>`
		`<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>`
	`</properties>`
	`<build>`
		`<resources>`
			`<resource>`
				`<directory>src/main/resources</directory>`
				`<filtering>true</filtering>`
				`<includes>`
					`<include>**/*.xml</include>`
					`<include>**/*.yml</include>`
					`<include>**/*.txt</include>`
					`<include>**/*.properties</include>`
					`<include>**/*.json</include>`
				`</includes>`
			`</resource>`
		`</resources>`
		`<plugins>`
			`<plugin>`
				`<groupId>org.apache.maven.plugins</groupId>`
				`<artifactId>maven-shade-plugin</artifactId>`
				`<version>3.1.0</version>`
				`<executions>`
					`<execution>`
						`<phase>package</phase>`
						`<goals>`
							`<goal>shade</goal>`
						`</goals>`
						`<configuration>`
							`<minimizeJar>false</minimizeJar>`
						`</configuration>`
					`</execution>`
				`</executions>`
			`</plugin>`
			`<plugin>`
				`<groupId>org.apache.maven.plugins</groupId>`
				`<artifactId>maven-compiler-plugin</artifactId>`
				`<configuration>`
					`<compilerVersion>1.8</compilerVersion>`
					`<source>1.8</source>`
					`<target>1.8</target>`
				`</configuration>`
			`</plugin>`
		`</plugins>`
	`</build>`
	`<repositories>`
		`<repository>`
			`<id>volmit</id>`
			`<url>http://repo.volmit.com/repository/volmit/</url>`
		`</repository>`
		`<repository>`
			`<id>papermc</id>`
			`<url>https://papermc.io/repo/repository/maven-public/</url>`
		`</repository>`
		`<repository>`
			`<id>mg-repo</id>`
            `<url>https://ci.mg-dev.eu/plugin/repository/everything</url>`
		`</repository>`
		`<repository>`
			`<id>enginehub</id>`
			`<url>https://maven.enginehub.org/repo/</url>`
		`</repository>`
		`<repository>`
			`<id>nexus</id>`
			`<name>Lumine Releases</name>`
			`<url>https://mvn.lumine.io/repository/maven-public/</url>`
		`</repository>`
	`</repositories>`
	`<dependencies>`
		`<dependency>`
			`<groupId>io.timeandspace</groupId>`
			`<artifactId>smoothie-map</artifactId>`
			`<version>2.0.2</version>`
		`</dependency>`
		`<!-- Spigot API -->`
		`<dependency>`
			`<groupId>org.spigotmc</groupId>`
			`<artifactId>spigot-api</artifactId>`
			`<version>1.16.1-R0.1-SNAPSHOT</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<!-- Paper API -->`
		`<dependency>`
			`<groupId>io.papermc</groupId>`
			`<artifactId>paperlib</artifactId>`
			`<version>1.0.5</version>`
			`<scope>compile</scope>`
		`</dependency>`
		`<!-- NMS -->`
		`<dependency>`
			`<groupId>org.spigotmc</groupId>`
			`<artifactId>spigot</artifactId>`
			`<version>1.16.5-R0.1-SNAPSHOT</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<!-- Hooks -->`
		`<dependency>`
			`<groupId>com.bergerkiller.bukkit</groupId>`
			`<artifactId>BKCommonLib</artifactId>`
			`<version>1.16.4-v2</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<dependency>`
			`<groupId>com.sk89q.worldedit</groupId>`
			`<artifactId>worldedit-bukkit</artifactId>`
			`<version>7.2.0-SNAPSHOT</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<dependency>`
			`<groupId>io.lumine.xikage</groupId>`
			`<artifactId>MythicMobs</artifactId>`
			`<version>4.9.1</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<!-- Utilities -->`
		`<dependency>`
			`<groupId>com.github.ben-manes.caffeine</groupId>`
			`<artifactId>caffeine</artifactId>`
			`<version>2.8.5</version>`
		`</dependency>`
		`<dependency>`
			`<groupId>org.projectlombok</groupId>`
			`<artifactId>lombok</artifactId>`
			`<version>1.18.10</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<dependency>`
			`<groupId>com.google.code.gson</groupId>`
			`<artifactId>gson</artifactId>`
			`<version>2.8.5</version>`
			`<scope>provided</scope>`
		`</dependency>`
		`<dependency>`
			`<groupId>org.zeroturnaround</groupId>`
			`<artifactId>zt-zip</artifactId>`
			`<version>1.14</version>`
		`</dependency>`
	`</dependencies>`
`</project>`

Step 3
Delete this folder and Java class: ./src/main/java/com/volmit/iris/nms/v16_2/NMSBinding16_2.java

Step 4
Edit the INMS.java file located in ./src/main/java/com/volmit/iris/nms/ and replace the contents of that file with this: https://gist.github.com/YourPalJake/b0a7e430b731a9307bf2a49808d28ce0

Step 5
Make sure you used BuildTools to compile Spigot 1.16.5 since you're gonna need it for the next step.

Step 6
Open a command line terminal and change your directory to the folder where you got your Iris source code located, and execute the following command: "mvn clean package".

Step 7
If you did everything correctly a folder called /target/ will appear, with 2 jar files. The one without the "original-" at the beginning of the file name, is the one you can place in your plugins directory!

Downside
In order to make this setup work I had to remove compatibility for NMS with 1.16.3 or lower, but you can still use this version of the plugin on 1..6.4 & 1.16.5 and it will work just fine. 

Enjoy your download!
