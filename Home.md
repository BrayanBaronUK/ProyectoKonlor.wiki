**ENTITIES**

Una entidad es un objeto de dominio de persistencia ligero. Normalmente, una entidad representa una tabla en una base de datos relacional, y cada instancia de entidad corresponde a una fila en esa tabla. El artefacto de programación primario de una entidad es la clase de entidad, aunque las entidades pueden usar clases auxiliares.

El estado persistente de una entidad se representa a través de campos persistentes o propiedades persistentes. Estos campos o propiedades usan anotaciones de mapeo relacional / de objeto para mapear las entidades y las relaciones de entidad con los datos relacionales en el almacén de datos subyacente.


**Requisitos para las clases de entidad**
1. Una clase de entidad debe cumplir estos requisitos.

2. La clase debe estar anotada con la anotación javax.persistence.Entity.

3. La clase debe tener un constructor público o protegido, sin argumentos. La clase puede tener otros constructores.

4. La clase no debe ser declarada final. Ningún método o variable de instancia persistente debe declararse final.

5. Si una instancia de entidad se pasa por valor como un objeto separado, como a través de una interfaz de negocio remota de bean de sesión, la clase debe implementar la interfaz Serializable.

6. Las entidades pueden extender tanto las clases de entidad como las de no entidad, y las clases de no entidad pueden extender las clases de entidad.

7. Las variables de instancia persistentes se deben declarar privadas, protegidas o de paquete privado y se puede acceder directamente solo por los métodos de la clase de entidad. Los clientes deben acceder al estado de la entidad a través de métodos de acceso o de negocios.

**PERSISTENCIA**

Cuando abordamos el desarrollo de una aplicación en Java, uno de los primeros requerimientos que debemos resolver es la integración con una base de datos para guardar, actualizar y recuperar la información que utiliza nuestra aplicación.

Se llama “persistencia” de los objetos a su capacidad para guardarse y recuperarse desde un medio de almacenamiento. La persistencia en Base de Datos relacionales se suele implementar mediante el desarrollo de funcionalidad específica utilizando la tecnología JDBC o mediante frameworks que automatizan el proceso a partir de mapeos (conocidos como Object Relational Mapping, ORM) como es el caso de Hibernate.

Si bien existen más alternativas de persistencia, en este tutorial aboraremos estas dos alternativas ya que son las más frecuentemente utilizadas.

**JDBC**

Java DataBase Connectivity es el API de Java que define cómo una aplicación cliente accederá a una base de datos, independientemente del motor de base de datos al que accedamos.

**JAVA BEAN**

Un JavaBean o bean es un componente hecho en software que se puede reutilizar y que puede ser manipulado visualmente por una herramienta de programación en lenguaje Java.Se usan para encapsular varios objetos en un único objeto (la vaina o Bean en inglés), para hacer uso de un solo objeto en lugar de varios más simples.

**DTO**

Un objeto de transferencia de datos ​ es un objeto que transporta datos entre procesos. La motivación de su uso tiene relación con el hecho que la comunicación entre procesos se realiza generalmente mediante interfaces remotas (por ejemplo, servicios web), donde cada llamada es una operación costosa.2​ Como la mayor parte del costo de cada llamada está relacionado con la comunicación de ida y vuelta entre el cliente y servidor, una forma de reducir el número de llamadas es usando un objeto (el DTO) que agrega los datos que habrían sido transferidos por cada llamada, pero que son entregados en una sola llamada.

**Servicios Web SOAP**

Los servicios Web SOAP, o servicios Web "big", utilizan mensajes XML para intercomunicarse que siguen el estándar SOAP (Simple Object Access Protocol), un lenguaje XML que define la arquitectura y formato de los mensajes. Dichos sistemas normalmente contienen una descripción legible por la máquina de la descripción de las operaciones ofrecidas por el servicio, escrita en WSDL (Web Services Description Language), que es un lenguaje basado en XML para definir las interfaces sintácticamente.

**Los servicios Web RESTful **

(Representational State Transfer Web Services) son adecuados para escenarios de integración básicos ad-hoc. Dichos servicios Web se suelen integrar mejor con HTTP que los servicios basado en SOAP, ya que no requieren mensajes XML o definciones del servicio en forma de fichero WSDL