
In order to open and close conections to our mysql database, we have a Persistance class with the necesary methods.

We define the credentials

`     private static String login = "root";`
     `private static String password = "pass";`
     `private static String url = "jdbc:mysql://localhost:3306/**dbname**?serverTimezone=UTC";`
     `private static Connection conection = null;`


The method to return a conection. Keep in mind that it can throw some exceptions, so we have to control them.

`    public static Connection createConnection() {`
        `if (conection == null) {`
            `try {`
                `Class.forName("com.mysql.jdbc.Driver").newInstance();`
                `conn = DriverManager.getConnection(url, login, password);`
            `} catch (ClassNotFoundException e) {`
                `System.out.println(e);`
            `} catch (SQLException e) {`
                `System.out.println(e);`
            `} catch (java.lang.InstantiationException e) {`
                `System.out.println(e);`
            `} catch (java.lang.IllegalAccessException e) {`
                `System.out.println(e);`
            `}`
        `}`
        `return conection;`
    `}`

Once we have finished with our connection, me must close it:

`    public static void closeConnection() {`
        `try {`
            `if(conection!=null){`
                `conection.close();`
                `conection=null;`
            `}`
        `} catch (SQLException ex) {`
            `Logger.getLogger(Persistance.class.getName()).log(Level.SEVERE, null, ex);`
        `}`
    `}`