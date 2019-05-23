### CREATE

    public void create(ObjectEntity entity) {
        String sql = "insert into entities(attribute1,attribute2,attribute3) values (?,?,?)";
        try {
            PreparedStatement stm = Persistance.createConnection().prepareStatement(sql);
            String attribute1 = entity.getAttribute1();
            String attribute2 = entity.getAttribute2();
            String attribute3 = entity.getAttribute3();

            stm.setString(1, attribute1);
            stm.setString(2, attribute2);
            stm.setString(3, attribute3);

            stm.execute();

        } catch (SQLException e) {
            System.out.println(e);
        } finally {
            Persistance.closeConnection();
        }
    }


### READ

    public ObjectEntity read(String pk) {
        ObjectEntity o = null;
        
        String sql = "SELECT * FROM entities WHERE pk = " + pk;

        try {
            Statement stmt = Persistance.createConnection().createStatement();
            ResultSet res = stmt.executeQuery(sql);
	    if (res.next()) {
			String attribute1 = res.getString("attribute1");
			String attribute2 = res.getString("attribute2");
			String attribute3 = res.getString("attribute3");

                         o = new ObjectEntity(attribute1, attribute2, attribute3);
            }

        } catch (SQLException ex) {
            System.out.println(ex);
        } finally {
            Persistance.closeConnection();
        }
        return o;       
    }

### UPDATE

The same as create but different sql:

`String sql = "update entities set attribute1=?, attribute2=?, attribute3=? where PK like ?";`

And different execute method:

`stm.executeUpdate();`

### DELETE

    public void delete(ObjectEntity entity) {
        String sql = "DELETE FROM entities where PK=?" + entity.getPK();
        try {
            PreparedStatement stmt = Persistance.createConnection().prepareStatement(sql);
            stmt.setString(1, entity.getPK());
            stmt.executeUpdate();
        } catch (SQLException e) {
            System.out.println(e);
        } finally {
            Persistance.closeConnection();
        }
    }