[Link to graph generator](https://bit.ly/2OEqXwi)

digraph minitwitDependencyGraph {

  /// umiddelbart done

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
  
  
  /// Done

  "Hashing.java" -> "java.security.*";

  "Hashing.java" -> "java.nio.charset.StandardCharsets";

  "Hashing.java" -> "java.util.*";
  

  /// umiddelbart done

  "Queries.java" -> "Result.java";

  "Queries.java" -> "Success.java";

  "Queries.java" -> "Failure.java";

  "Queries.java" -> "Tweet.java";

  "Queries.java" -> "User.java";
  
  "Queries.java" -> "java.io.FileReader";

  "Queries.java" -> "java.nio.charset.StandardCharsets";

  "Queries.java" -> "java.sql.*";

  "Queries.java" -> "java.text.SimpleDateFormat";

  "Queries.java" -> "java.util.*";

  "Queries.java" -> "org.apache.ibatis.jdbc.ScriptRunner";
  
}