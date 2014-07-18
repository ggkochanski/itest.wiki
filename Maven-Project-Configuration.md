1. Download _itest_ project : <code>$ git clone https://github.com/ggkochanski/itest.git</code>
2. Install _itest_ project in your maven repository. `$ cd itest; mvn install`
3. Edit your project **pom.xml** adding two dependencies:

		<dependency>
			<groupId>org.itest</groupId>
			<artifactId>itest-annotation</artifactId>
			<version>1.0.0-SNAPSHOT</version>
		</dependency>
		<dependency>
			<groupId>org.itest</groupId>
			<artifactId>itest-executor</artifactId>
			<version>1.0.0-SNAPSHOT</version>
			<scope>test</scope>
		</dependency>

