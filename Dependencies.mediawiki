[Link to Graphviz](https://dreampuf.github.io/GraphvizOnline)

digraph G {
  //
  "minitwit.java" -> "Queries.java";
  "minitwit.java" -> "Hashing.java";
  "minitwit.java" -> "Failure.java";
  
  "minitwit.java" -> "java.util.Hashmap";
  
  "minitwit.java" -> "com.google.common.base.Charsets";
  "minitwit.java" -> "com.google.common.io.Resources";
  
  "minitwit.java" -> "Jinjava";
  
  "minitwit.java" -> "Spark"; 
  "minitwit.java" -> "spark.Request";
  "minitwit.java" -> "spark.Response";
  
  "minitwit.java" -> "org.json";
  "minitwit.java" -> "org.eclipse.jetty.http.HttpStatus";
  
  //done
  "Hashing.java" -> "java.security.*";
  "Hashing.java" -> "java.nio.charset.StandardCharsets";
  "Hashing.java" -> "java.util.*";
  
  //
  "Queries.java" -> "Result.java";
  "Queries.java" -> "Success.java";
  "Queries.java" -> "Failure.java";
  "Queries.java" -> "Tweet.java";
  "Queries.java" -> "User.java";
  "Queries.java" -> "Message.java";
  "Queries.java" -> "Follower.java";
  "Queries.java" -> "DB.java";
  
  //Model
  "User.java"     -> "javax.persistence"
  "Message.java"  -> "javax.persistence"
  "Follower.java" -> "javax.persistence"
  
  //DB
  "DB.java" -> "com.dieselpoint.norm.Database";
  
  
  //?? "Queries.java" -> "org.apache.ibatis.jdbc.ScriptRunner";
  
  "Queries.java" -> "java.io.FileReader";
  "Queries.java" -> "java.nio.charset.StandardCharsets";
  "Queries.java" -> "java.sql.*";
  "Queries.java" -> "java.text.SimpleDateFormat";
  "Queries.java" -> "java.util.*";
  
}