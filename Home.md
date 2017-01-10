# JGMongo
Java  Object Mapper for MongoDB

#Based in:
* Java Driver for MongoDB 
* GSon

It works similar to JPA, 
<a href="https://github.com/avbravo/jgmongo/wiki">visit Wiki for Documentation</a>

**## Indice**
 [00.Dependencias](https://github.com/avbravo/jgmongo/wiki/00.-Dependencias)

 [01. Definir Entity](https://github.com/avbravo/jgmongo/wiki/01.-Definir-Entity)

 [02. Facade Java Enterprise Edition](https://github.com/avbravo/jgmongo/wiki/02.-Facade-Java-Enterprise-Edition)

[03. Facade Java Standar Edition](https://github.com/avbravo/jgmongo/wiki/03.-Facade-Java-Standar-Edition)

[04. Insert](https://github.com/avbravo/jgmongo/wiki/04.-Insert)

[05. Query](https://github.com/avbravo/jgmongo/wiki/05.-Query)

[06. Helpers](https://github.com/avbravo/jgmongo/wiki/06.-Helpers)

[07. Filters](https://github.com/avbravo/jgmongo/wiki/07.-Filters)

[08. Remove](https://github.com/avbravo/jgmongo/wiki/08.-Remove)

[09. Update](https://github.com/avbravo/jgmongo/wiki/09.-Update)

[10. CreateIndex](https://github.com/avbravo/jgmongo/wiki/10.-CreateIndex)

[11. Fechas](https://github.com/avbravo/jgmongo/wiki/11.-Fechas)

[12. Arrays-en-documentos-](https://github.com/avbravo/jgmongo/wiki/12.-Arrays-en-documentos)

[13. FindOneAndUpdate Ejemplo-con-autoincrementable](https://github.com/avbravo/jgmongo/wiki/13.-FindOneAndUpdate--Ejemplo-con-autoincrementable)

[14. Utilidades](https://github.com/avbravo/jgmongo/wiki/14--Utilidades)

***







# JGMongo
**1.Add to pom.xml**

    <repositories>

		<repository>

		  <id>jitpack.io</id>

		   <url>https://jitpack.io</url>

		</repository>

	</repositories>

      
    <dependencies>
         <dependency>
	    <groupId>com.github.avbravo</groupId>
	    <artifactId>jgmongo</artifactId>
	    <version>0.3</version>
	</dependency>
    </dependencies>

**2. Create beans**


@Getter

@Setter

public class Paises extends GenericBeans {

    @Id  
    
    @SerializedName("Siglas")
    
    private String siglas;
    
    @SerializedName("Pais")
    
    private String pais;
    
    @SerializedName("Logo")
    
    private String logo;
   

     public Document toDocument(Paises paises) { 
    
        return toDoc(paises);
        
    }

    public Paises toPojo(Document doc) { 
    
        return (Paises) toJava(doc, Paises.class);
        
    }

    @Override
    
    public String toString() {
    
        return "Paises{" + "siglas=" + siglas + ", pais=" + pais + '}';
        
    }
    
}


## **A. For Java Standar Edition**


## Create Facade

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

** Example**

   PaisesFacade paisesFacade =new PaisesFacade();
        
        Paises paises = new Paises();
        paises.setSiglas("pa");
        paises.setPais("Panama");
        paises.setLogo("");
        //save document
        paisesFacade.save(paises);
        //list all document
        List<Paises> list = paisesFacade.findAll();
        list.stream().forEach((p) -> {
            System.out.println(p.toString());
        });

## **B. For Java Enterprise Edition**
### **Create  MongoClientProvider**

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

### Create Facade

@Stateless

public class PaisesFacade extends AbstractFacade<Paises> {


    @EJB

     MongoClientProvider mongoClientProvider;


   @Override

    protected MongoClient getMongoClient() {

         return mongoClientProvider.getMongoClient();

    }

    public PaisesFacade() {      

         super(Paises.class, "mydatabase", "paises");

    }

}

**Example**

@Named

@ViewScoped

public class PaisesController implements Serializable {

@Inject

PaisesFacade paisesFacade;

public Boolean save(Paises paises){

       return paisesFacade.save(paises);

}


public List<Paises> getPaises(){ 

      return paisesFacade.findAll();
}
