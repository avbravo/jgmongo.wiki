@Embedded

Especifica documentos embebidos dentro de Otro.

public class Provincias extends GenericBeans {

    @Id

    @SerializedName("idprovincia")

    private String idprovincia;

    @SerializedName("provincia")

    private String provincia;

   ** @Embedded**

    @SerializedName("Paises")

    private Paises paises;

    

   