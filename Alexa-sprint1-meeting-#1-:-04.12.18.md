##  General details of our user in Amazon-Alexa:
We've created an Amazon-developer account in https://developer.amazon.com/alexa with the following acoount properties:
* Email: team5.yearlyproject@gmail.com
* Password: *********** (contact Shalev or Shaked for the real one)

We've created a temporary Amazon Web-service account in https://console.aws.amazon.com with the following account properties:
* Email: team5.yearlyproject@gmail.com
* Password: *********** (contact Shalev or Shaked for the real one)

We need to talk to Itay Dabran about creating a user in the AWS, funded by SSDL.

One may want to follow the next guide https://alexa-skills-kit-sdk-for-java.readthedocs.io/en/latest/Developing-Your-First-Skill.html , which leads you step-by-step in the development of skills for Alexa.

We add here a list of dependencies required for each Alexa skill project, that should be added to its pom.xml file:

<dependency>
			<groupId>com.amazon.alexa</groupId>
			<artifactId>ask-sdk</artifactId>
			<version>2.9.2</version>
		</dependency>
		<dependency>
			<groupId>com.amazon.alexa</groupId>
			<artifactId>ask-sdk-core</artifactId>
			<version>2.9.2</version>
		</dependency>
		<dependency>
			<groupId>com.amazon.alexa</groupId>
			<artifactId>ask-sdk-lambda-support</artifactId>
			<version>2.9.2</version>
		</dependency>
		<dependency>
			<groupId>com.amazon.alexa</groupId>
			<artifactId>ask-sdk-servlet-support</artifactId>
			<version>2.9.2</version>
		</dependency>
		<dependency>
			<groupId>com.amazon.alexa</groupId>
			<artifactId>ask-sdk-dynamodb-persistence-adapter</artifactId>
			<version>2.9.2</version>
		</dependency>
		<dependency>
			<groupId>com.amazon.alexa</groupId>
			<artifactId>ask-sdk-apache-client</artifactId>
			<version>2.9.2</version>
		</dependency>