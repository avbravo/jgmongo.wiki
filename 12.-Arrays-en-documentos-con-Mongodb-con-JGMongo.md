# Arrays en documentos con Mongodb con JGMongo
Un documento en MongoDB, es una estructura compuesta por pares (key, value).

![](https://4.bp.blogspot.com/-mYzvzejQJnQ/WG0Of7JSOOI/AAAAAAAAICA/1Q5nNvqET0AbYmKrQIE9lceMpeQOqJSiQCLcB/s1600/arrays.png)


En esta ocasión mostrare como manejar Arrays de documentos mediante jgmongo 

![](https://4.bp.blogspot.com/-ySKZk8G4lHw/WG0PJj2oKJI/AAAAAAAAICE/JVP69OJWtV45jwtcf_xFsMlz64YvsvGJwCLcB/s1600/sedes.png)

Documentos de Paises y Sedes.

![](https://2.bp.blogspot.com/-Tp5xoHhsJLQ/WG0QKB9QmJI/AAAAAAAAICY/_xKLUKYpgAclpJ_NcrJCab1Tg9qJzXOuACLcB/s320/s.png)


## Tenemos dos colecciones: paises con información como esta:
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



![](https://1.bp.blogspot.com/-X333HjSBH_0/WG0PeSxg1RI/AAAAAAAAICM/JFueq3r8WZIiWkKCCA8yM6lnElXLWkQnACLcB/s320/pasies.png)



y el documento sedes:

@Getter

@Setter

public class Sedes extends GenericBeans {

    @Id
    @SerializedName("Idsede")

    private String idsede;

    @SerializedName("Sede")

    private String sede;

@SerializedName("Paises")

    private List<Paises> paises;





# Programa Principal
  public static void main(String[] args) {

        // TODO code application logic here

        try {

            PaisesFacade paisesFacade = new PaisesFacade();

            SedesFacade sedesFacade = new SedesFacade();

            List<Paises> list = new ArrayList<>();

            list = paisesFacade.findAll();

            if (!list.isEmpty()) {

                Sedes sedes = new Sedes();

                sedes.setIdsede("s-1");

                sedes.setSede("Sede 1");

                sedes.setPaises(list);

                sedesFacade.save(sedes);

            }

        
        } catch (Exception e) {

            System.out.println("error " + e.getLocalizedMessage());

        }

    }


![](https://4.bp.blogspot.com/-QjjwVTNSbP8/WG0TDjM672I/AAAAAAAAICo/Wd_Z3PZxJ9UkI7xBvouOV3-sHI79tJWoACLcB/s320/sedes.png)
