@Embedded

Especifica documentos embebidos dentro de Otro.

En este ejemplo el contenido de Pais se almacena dentro del documento Provincias

public class Provincias extends GenericBeans {

    @Id

    @SerializedName("idprovincia")

    private String idprovincia;

    @SerializedName("provincia")

    private String provincia;

   **@Embedded**

    @SerializedName("Paises")

    private Paises paises;

    

   