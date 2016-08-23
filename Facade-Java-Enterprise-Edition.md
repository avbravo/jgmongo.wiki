**Crear el Singleton MongoProvider**

Permitira administrar las conexiones 

import javax.annotation.PostConstruct;

import javax.ejb.ConcurrencyManagement;

import javax.ejb.ConcurrencyManagementType;

import javax.ejb.Lock;

import javax.ejb.LockType;

import javax.ejb.Singleton;

import com.mongodb.MongoClient;

@Singleton
@ConcurrencyManagement(ConcurrencyManagementType.CONTAINER)
public class MongoClientProvider {
    private MongoClient mongoClient = null;
		
	@Lock(LockType.READ)
	public MongoClient getMongoClient(){	
		return mongoClient;
	}
	
	@PostConstruct
	public void init() {
            try {
                mongoClient = new MongoClient();
            } catch (Exception e) {
                JSFUtil.addErrorMessage("init() "+e.getLocalizedMessage());
            }
				
	}		
}



**Crear el Facade**


import com.avbravo.rosterplay.entity.Paises;

import com.avbravo.rosterplay.provider.MongoClientProvider;

import com.jgmongo.persistence.AbstractFacade;

import com.mongodb.MongoClient;

import java.util.ArrayList;

import java.util.List;

import java.util.logging.Level;

import java.util.logging.Logger;

import javax.ejb.EJB;

import javax.ejb.Stateless;

import org.bson.Document;

/**
 *
 * @author avbravo
 */
@Stateless

public class PaisesFacade extends AbstractFacade<Paises> {

   @EJB

    MongoClientProvider mongoClientProvider;

    List<Paises> list = new ArrayList<>();

    Paises paises = new Paises();


  @Override

    protected MongoClient getMongoClient() {

        return mongoClientProvider.getMongoClient();

    }

    public PaisesFacade() {      

        super(Paises.class, "fmydatabasae", "paises");
    }

 
}