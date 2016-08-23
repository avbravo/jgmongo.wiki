Para la versión Standar Edition de Java definimos los Facade de manera sencilla

Pasos:
* En el constructor   invocar el método super(Clase.class,basedata,"clase")
  super(Pais.class, "mydatabase", "paises");
* Implementar el método getMongoClient() donde se indicara el objeto de conexión MongoClient()
protected MongoClient getMongoClient() { } 

}
**Ejemplo**

import com.avbravo.testjgmongo.beans.Paises;

import com.jgmongo.persistence.AbstractFacade;

import com.mongodb.MongoClient;


/**
 *
 * @author avbravo
 */
public class PaisesFacade extends AbstractFacade<Paises>{


    public PaisesFacade( ){

        super(Paises.class, "mydatabase", "paises");

    }

    @Override

    protected MongoClient getMongoClient() {

         MongoClient mongoClient = new MongoClient();

         return mongoClient;

    }
   
}
