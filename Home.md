Welcome to the BibliotecaUniversitaria wiki!
## 1.	¿Cuál es la diferencia entre una clase y un objeto dentro de su solución?

Una clase es la estructura que define las características y comportamientos que tendrán los objetos. Por ejemplo, Libro es una clase que define atributos como autor y prestado, además de métodos como prestar(), devolver() y mostrarInformacion().

## 2.	¿Por qué los atributos principales se definieron con acceso restringido?

Los atributos se definieron como private para aplicar el encapsulamiento. Esto evita que otras clases puedan modificar directamente el estado interno de los objetos.

## 3.	¿Qué diferencia existe entre sobrecarga y sobrescritura? Identifique un ejemplo de cada una en el laboratorio.

La sobrecarga ocurre cuando una misma clase tiene varios métodos o constructores con el mismo nombre, pero con diferentes parámetros.

## 4.	¿Qué miembro static implementó y por qué no debería pertenecer a cada objeto individual?

Implementamos el miembro “private static int cantidadTotalMateriales = 0;”, en MaterialBibliografico, Este contador aumenta cada vez que se crea un material

## 5.	¿Cuál es la relación de herencia principal de su modelo y por qué cumple una relación “es un”?

<img width="217" height="115" alt="image" src="https://github.com/user-attachments/assets/65691e8f-49bc-46e6-9f7b-d39c97133aae" />


La relación cumple el concepto "es un" porque:

•	Un Libro es un MaterialBibliografico. 

•	Una Revista es un MaterialBibliografico. 

•	Un LibroDigital es un MaterialBibliografico.

## 6.	¿Por qué la clase general de materiales puede ser abstracta?

MaterialBibliografico puede ser abstracta porque representa un concepto general y no un material concreto.

## 7.	¿Qué diferencia práctica existe entre la clase abstracta y las interfaces utilizadas?

La clase abstracta MaterialBibliografico representa la base común de todos los materiales. Contiene atributos y comportamientos que comparten: codigo, 
titulo, año publicacion, y define el metodo abstrato “mostrarInformacion()”
En cambio, las interfaces representan capacidades específicas que solamente algunos materiales poseen, tenemos:

```text
public interface Prestable {
    void prestar();
    void devolver();
}
```

Por eso:
Libro       → Prestable

Revista     → Prestable

LibroDigital → Descargable

En resumen:
Clase abstracta: representa lo que los materiales tienen en común.

Interfaz: representa una capacidad que un material puede tener.

## 8.	¿Dónde se evidencia el polimorfismo en la aplicación?

El polimorfismo se evidencia principalmente en la colección: 

```text
“List<MaterialBibliografico> listaMateriales;”, En ella podemos almacenar diferentes tipos:
listaMateriales.add(libro);
listaMateriales.add(revista);
listaMateriales.add(libroDigital);
```

## 9.	¿Qué tendría que cambiar para agregar un nuevo tipo de material llamado Tesis?

Para agregar Tesis, primero crearíamos una nueva clase, Después agregaríamos los atributos y métodos propios que necesite la tesis. Si una tesis pudiera prestarse, podríamos implementar:” implements Prestable”, Si tuviera alguna capacidad adicional, podríamos crear o implementar la interfaz correspondiente.
También tendríamos que agregar en Main una opción para registrar una tesis, y crear el objeto para registrarlo

## 10.	¿Su ciclo para mostrar todos los materiales tendría que modificarse al agregar Tesis? Justifique.

No tendría que modificarse, actualmente tenemos:

```text
for (MaterialBibliografico material : listaMateriales) {
    material.mostrarInformacion();
}
```

Si agregamos una Tesis a la lista: “listaMateriales.add(tesis);”
el mismo ciclo podrá recorrerla.
Cuando llegue al objeto Tesis, Java ejecutará automáticamente su propia implementación de: “mostrarInformacion()”
Esto es posible gracias al polimorfismo y la sobrescritura.

