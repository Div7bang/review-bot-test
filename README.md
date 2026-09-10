# review-bot-test
   public String getUser(String id) {
       String query = "SELECT * FROM users WHERE id = " + id;
       return db.execute(query);
   }
