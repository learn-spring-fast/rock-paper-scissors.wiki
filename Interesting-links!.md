## Jenkins!

Let's continuously integrate this:

https://github.com/learn-spring-fast/self-contained.git

## DevOps culture?

What do you think of these articles:

[The DevOps Culture Myth](https://devopsagenda.techtarget.com/opinion/Be-wary-of-DevOps-evangelists-preaching-a-culture-change)

[Debunking the culture and collaboration myths](https://www.theserverside.com/blog/Coffee-Talk-Java-News-Stories-and-Opinions/The-DevOps-encompasses-culture-and-collaboration-myth-destroyed)


## Please fill out an eval or two!

218496-2266 

http://webagesolutions.com/eval



## WRITE TO THE DB!!!

		String documentId = UUID.randomUUID().toString();

		JsonObject obj = JsonObject.empty()

				.put("clientGesture", "paper")

				.put("serverGesture", "rock")

				.put("result", "win").put("date", new java.util.Date().toString());

		JsonDocument doc = JsonDocument.create(documentId, obj);

		//context.getLogger().log("Doing it!");

		Bucket bucket = getBucket();

		try {

			bucket.insert(doc);

		} catch (Exception e) {

			e.printStackTrace();

			return null;

		}





# Couchbase!!!

		<dependency>

			<groupId>org.springframework.boot</groupId>

			<artifactId>spring-boot-starter-data-couchbase</artifactId>

		</dependency>

		<dependency>

			<groupId>org.springframework.boot</groupId>

			<artifactId>spring-boot-starter-data-rest</artifactId>

		</dependency>

		<dependency>


			<groupId>org.springframework.boot</groupId>

			<artifactId>spring-boot-starter-test</artifactId>

			<scope>test</scope>

		</dependency>

## Connection

	static String COUCHBASE_IP = "34.212.100.222";

	static String COUCHBASE_BUCKET = "gs";

http://34.212.100.222:8091/ui/index.html

## Getting the buckets!

	public static Bucket getBucket() {

		CouchbaseEnvironment env = DefaultCouchbaseEnvironment.builder().build();

		CouchbaseCluster cluster = CouchbaseCluster.create(env, COUCHBASE_IP);

		Bucket bucket = cluster.openBucket(COUCHBASE_BUCKET, "wasadmin");

		return bucket;

	}



## Writing data!

	public static Bucket getBucket() {

		CouchbaseEnvironment env = DefaultCouchbaseEnvironment.builder().build();

		CouchbaseCluster cluster = CouchbaseCluster.create(env, COUCHBASE_IP);

		Bucket bucket = cluster.openBucket(COUCHBASE_BUCKET, "wasadmin");

		return bucket;

	}



## application.properties

spring.datasource.url=jdbc:mysql://wasadmin.c1wf0kylvvkg.us-east-2.rds.amazonaws.com/wasadmin

spring.datasource.driver-class-name=com.mysql.jdbc.Driver

spring.datasource.username=cameronmcnz

spring.datasource.password=85

spring.thymeleaf.enabled=true

## POM ADDITIONS

		<dependency>

			<groupId>org.springframework.boot</groupId>

			<artifactId>spring-boot-starter-data-jpa</artifactId>

		</dependency>

## More POM Additions!

		<dependency>

			<groupId>mysql</groupId>

			<artifactId>mysql-connector-java</artifactId>

			<scope>runtime</scope>

		</dependency>

		<dependency>

			<groupId>org.hibernate</groupId>

			<artifactId>hibernate-entitymanager</artifactId>

			<version>5.2.10.Final</version>

			<scope>runtime</scope>

		</dependency>


## Score decorations

@Entity

@Table(name = "score", schema="wasadmin")

@NamedQuery(query = "select s from Score s", name = "query_find_all_scores")


##Now look at this file:

https://github.com/learn-spring-fast/rock-paper-scissors/blob/master/sample.txt



************

	@Autowired

	private ScoreRepository scoreRepository;

	@RequestMapping(value = "/score", method=RequestMethod.GET)

	public Score getScore() {

		System.out.println("Finding Score");

		return scoreRepository.findScore();

	}









Here is the [cloud native landscape](https://cdn-images-1.medium.com/max/1600/1*wzt-mF3yXbhQZru2Tq61Zw.jpeg)



Spring is taking a new look at data access with [Spring Data JDBC](https://spring.io/blog/2018/09/17/introducing-spring-data-jdbc)


Here's how to create a neat little [Spring Web MVC example](https://www.theserverside.com/tutorial/Spring-MVC-tutorial-How-Spring-Boot-aids-Java-web-development)


Here's a [RESTful APIs tutorial](https://www.theserverside.com/video/A-RESTful-APIs-tutorial-Learn-key-web-service-design-principles) for getting web services right

Is there a little too much [microservices fear mongering](https://www.theserverside.com/opinion/Questioning-the-advocacy-of-EIP-patterns-and-microservices-design) out there?

Some [sample DevOps interview questions](https://www.theserverside.com/video/Tackle-these-10-sample-DevOps-interview-questions-and-answers) and answers

Tough [Jenkins interview questions](https://www.theserverside.com/video/10-tough-Jenkins-interview-questions-for-DevOps-engineers) with answers

Learn these [basic git commands](https://www.theserverside.com/tutorial/Five-basic-Git-commands-every-beginner-needs-to-know)