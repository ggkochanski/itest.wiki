# Edit your project **pom.xml**:
* add compile itest-annotation dependency:

		<dependency>
			<groupId>org.itest</groupId>
			<artifactId>itest-annotation</artifactId>
			<version>1.1.0</version>
		</dependency>

* add test itest-engine dependency:

		<dependency>
			<groupId>org.itest</groupId>
			<artifactId>itest-engine</artifactId>
			<version>1.1.0</version>
			<scope>test</scope>
		</dependency>

* add sonatype repository to repositories section:

		<repository>
			<id>sonatype-releases</id>
			<url>https://oss.sonatype.org/content/repositories/releases/</url>
			<releases>
				<enabled>true</enabled>
				<updatePolicy>never</updatePolicy>
				<checksumPolicy>fail</checksumPolicy>
			</releases>
			<snapshots>
				<enabled>false</enabled>
			</snapshots>
		</repository>

