    public ObjectEntity read(String pk) {
        ObjectEntity o = null;
        
        String sql = "SELECT * FROM entities WHERE pk = " + pk;

        try {
            Statement stmt = Persistance.createConnection().createStatement();
            ResultSet res = stmt.executeQuery(sql);
			
			String attribute1 = res.getString("attribute1");
			String attribute2 = res.getString("attribute2");
			String attribute3 = res.getString("attribute3");

            o = new ObjectEntity(attribute1, attribute2, attribute3);

        } catch (SQLException ex) {
            System.out.println(ex);
        } finally {
            Persistance.closeConnection();
        }
        return o;       
    }