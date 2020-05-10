# Metodo toString
El método toString() es un método de la clase Object. Como todos los objetos en Java heredan de dicha clase, todos ellos tienen acceso a este método. Siempre y cuando la referencia que utilices no apunte a null, llamar al método toString() va a compilar.

El método toString nos permite mostrar la información completa de un objeto, es decir, el valor de sus atributos.

Este método también se hereda de java.lang.Object, por lo que deberemos sobrescribir este método. Esta es su definición:

public String toString (){

        String mensaje="El empleado se llama "+nombre+" "+apellido+" con "+edad+" años " +

                "y un salario de "+salario;

        return mensaje;
    }

El mensaje puede ser como nosotros queramos.

Ejemplo practico:

public class EmpleadoApp {
 
    public static void main(String[] args) {
 
        //Creamos dos objetos distintos

        Empleado empleado1=new Empleado("Fernando", "Ureña", 23, 600);

        Empleado empleado2=new Empleado("Antonio", "Lopez", 28, 900);

        Empleado empleado3=new Empleado("Alvaro", "Perez", 19, 800);
 
        //Mostramos la informacion del objeto

        System.out.println(empleado1.toString());

        System.out.println(empleado2.toString());

        System.out.println(empleado3.toString());
    }
 
}

Algo a tener en cuenta, es que si tenemos un método toString definido, al mostrar el objeto sin mas (sin invocar nada), ejecutara por defecto este método, de forma que si modificamos el anterior ejemplo, obtendrá el mismo resultado.

public class EmpleadoApp {</pre>

     public static void main(String[] args) {
 
         //Creamos dos objetos distintos

          Empleado empleado1=new Empleado("Fernando", "Ureña", 23, 600);

           Empleado empleado2=new Empleado("Antonio", "Lopez", 28, 900);

           Empleado empleado3=new Empleado("Alvaro", "Perez", 19, 800);
 
          //Mostramos la informacion del objeto

                System.out.println(empleado1);

                System.out.println(empleado2);

                System.out.println(empleado3);

          }
 
    }

Sobreescribir el método toString() es sencillo. Solo tienes que tener en cuenta que este método es, en primer lugar, público; en segundo lugar, que devuelve un String y, por último, que no acepta ningún parámetro.

public class Robot {
	
	public static void main(String args[]) {
		Robot robot = new Robot();
    System.out.println(robot);
	}
  
  @Override
  public String toString() {
    return "Hola, soy un robot";
  }
}

Referencias: 

https://javautodidacta.es/metodo-tostring-java/

https://www.discoduroderoer.es/funcion-tostring-para-clases-en-java/

https://riptutorial.com/es/java/example/568/metodo-tostring---