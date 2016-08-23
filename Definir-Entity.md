# Denifir Entity
**Reglas:**
* La clase debe extender de GenericsBeans
* Implementar @Getter /@Setter
* Cada atributo debe ser definido con la anotación @SerializedName
* @Id idenficar el PrimaryKey
* Crear método toDocument()
* Crear método toPojo()


**Ejemplo:**

import com.google.gson.annotations.SerializedName;

import com.jgmongo.anotaciones.Id;

import com.jgmongo.services.GenericBeans;

import lombok.Getter;

import lombok.Setter;

import org.bson.Document;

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
    @SerializedName("Poblacion")
    private Integer poblacion;

    public Document toDocument(Paises paises) {
        return toDoc(paises);
    }

    public Paises toPojo(Document doc) {
        return (Paises) toJava(doc, Paises.class);

    }

    @Override
    public String toString() {
        return "Paises{" + "siglas=" + siglas + ", pais=" + pais + ", logo=" + logo + ", poblacion=" + poblacion + '}';
    }

}
