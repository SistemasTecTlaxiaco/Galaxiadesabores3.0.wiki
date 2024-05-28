

                                                         INTRODUCCION
La industria de la restauración ha experimentado una transformación significativa en los últimos años, con la tecnología emergente desempeñando un papel fundamental en la mejora de la eficiencia operativa y la experiencia del cliente. En este contexto, el presente proyecto se centra en el diseño e implementación de un sistema de gestión para una heladería, aprovechando las ventajas de los Smart Contracts en la plataforma blockchain.
La heladería, un lugar donde la creatividad se encuentra con la delicia, representa un espacio de encuentro social donde los clientes pueden disfrutar de una amplia variedad de sabores y experiencias. Sin embargo, la gestión eficaz de las operaciones, desde la recepción de pedidos hasta la entrega final, puede resultar un desafío para muchos establecimientos.
Nuestro proyecto busca abordar estos desafíos mediante la implementación de un sistema de gestión basado en Smart Contracts, aprovechando la descentralización y la transparencia inherentes a la tecnología blockchain. Este enfoque no solo simplificará los procesos internos de la heladería, sino que también mejorará la confianza y la seguridad de los clientes al garantizar la integridad de las transacciones.

                                                        CLIENTE
La primera tabla representa la clase Cliente en el diagrama de clases. Esta clase encapsula la información sobre los clientes de la heladería, incluyendo sus atributos como nombre, dirección y número de teléfono. Además, ofrece métodos que les permiten realizar acciones relacionadas con los pedidos, como realizar un pedido, cancelarlo o pagar por él.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/057ef632-13e6-42e5-998f-26b479d57f04)

                                                   EMPLEADO
la clase Empleado representa a los empleados de la heladería y tiene atributos para almacenar información sobre ellos, como su nombre, salario y posición. Además, ofrece métodos que les permiten realizar acciones relacionadas con la gestión de pedidos, como tomar pedidos, prepararlos y entregarlos.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/d84eb0f9-ed92-4fc6-9fab-9bd1d075413e)

                                                  PRODUCTO
la clase Producto encapsula la información sobre los helados disponibles en la heladería, incluyendo su nombre, descripción y precio. Cada objeto de esta clase representa un tipo específico de helado que los clientes pueden ordenar.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/211299d1-6b6c-4cb7-8269-804cf3ba256c)

                                                                    PEDIDO
la clase Pedido representa la información esencial de un pedido en la heladería. Almacena los productos solicitados, la información del cliente y del empleado, así como el estado actual del pedido. Además, ofrece métodos para calcular el total del pedido, agregar productos y eliminar productos, lo que permite la gestión dinámica de los pedidos a medida que se van realizando.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/706d4871-2ed3-4d38-baef-4153a532c459)

                                                                    INVENTARIO
la clase Inventario es responsable de mantener un registro de los productos disponibles en la heladería. Ofrece métodos para agregar, eliminar y actualizar el stock de productos, lo que garantiza que el inventario esté siempre actualizado y refleje con precisión los productos disponibles para su venta.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/05cbc13c-fff7-486a-ab2b-553a91db138c)

                                                                  RECOMPENSAS
la clase recompensas es responsable de mantener un registro de los pedidos disponibles en la heladería y con base a eso dar un premio por las compras acumuladas.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/27fe524c-759d-42cc-9fdd-82bb79ca3b9b)

                                                                DIAGRAMA DE CLASES
Finalmente, ya explicado las tablas se mostrará el diagrama ya realizado y estructurado. En resumen, el diagrama de clases muestra la estructura básica del sistema de gestión de una heladería, incluyendo las entidades principales y sus relaciones. Estas entidades y sus interacciones son fundamentales para el funcionamiento eficiente de la heladería, desde la recepción de pedidos hasta la entrega final de productos a los clientes.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/5def6543-4da9-4d5e-8a6a-920e8c4ed903)

Como ultimo de nuestro reporte agregamos el código assembly de nuestros diagramas de clases en este caso nuestro proyecto se centró en NEAR donde a continuación se muestra el código assembly en NEAR. Donde cada línea de código esta explicado

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/8b907710-14ae-4696-8eb9-ce1aa88069e4)

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/c74edba2-7261-476c-9f63-78e54cc58923)

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/63a60d88-31f3-4cb6-81c5-9e59dbc9e3db)

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/302e318a-f1a1-4e96-9542-f1636ec133e8)

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/8c9e42bd-2e34-4668-8257-1b0f5f426991)

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/7f3a5a4b-f0b4-47ef-abeb-4a21a78e80a8)

// Definición de la estructura Cliente
struct Cliente {
    nombre: String,          // Atributo: nombre del cliente
    direccion: String,       // Atributo: dirección del cliente
    telefono: String         // Atributo: número de teléfono del cliente
}

// Métodos de la clase Cliente

// Método para realizar un pedido
pub fn realizar_pedido(cliente: &mut Cliente) {
    // Implementación del método aquí
    // Este método permitiría al cliente realizar un pedido
}

// Método para cancelar un pedido
pub fn cancelar_pedido(cliente: &mut Cliente) {
    // Implementación del método aquí
    // Este método permitiría al cliente cancelar un pedido
}

// Método para pagar un pedido
pub fn pagar_pedido(cliente: &mut Cliente) {
    // Implementación del método aquí
    // Este método permitiría al cliente pagar un pedido
}

// Definición de la estructura Empleado
struct Empleado {
    nombre: String,          // Atributo: nombre del empleado
    salario: u128,           // Atributo: salario del empleado
    posicion: String         // Atributo: posición o cargo del empleado
}

// Métodos de la clase Empleado

// Método para tomar un pedido
pub fn tomar_pedido(empleado: &mut Empleado) {
    // Implementación del método aquí
    // Este método permitiría al empleado tomar un pedido
}

// Método para preparar un pedido
pub fn preparar_pedido(empleado: &mut Empleado) {
    // Implementación del método aquí
    // Este método permitiría al empleado preparar un pedido
}

// Método para entregar un pedido
pub fn entregar_pedido(empleado: &mut Empleado) {
    // Implementación del método aquí
    // Este método permitiría al empleado entregar un pedido
}

// Definición de la estructura Producto
struct Producto {
    nombre: String,          // Atributo: nombre del producto
    descripcion: String,     // Atributo: descripción del producto
    precio: u128             // Atributo: precio del producto
}

// Definición de la estructura Pedido
struct Pedido {
    cliente: Cliente,        // Atributo: cliente asociado al pedido
    empleado: Empleado,      // Atributo: empleado asociado al pedido
    productos: Vec<Producto>,// Atributo: lista de productos en el pedido
    estado: String           // Atributo: estado del pedido (por ejemplo, pendiente, completado, cancelado, etc.)
}

// Métodos de la clase Pedido

// Método para calcular el total del pedido
pub fn calcular_total(pedido: &Pedido) -> u128 {
    // Implementación del método aquí
    // Este método calcularía el total del pedido en función de los productos y sus precios
}

// Método para agregar un producto al pedido
pub fn agregar_producto(pedido: &mut Pedido, producto: Producto) {
    // Implementación del método aquí
    // Este método permitiría agregar un producto al pedido
}

// Método para eliminar un producto del pedido
pub fn eliminar_producto(pedido: &mut Pedido, producto: &Producto) {
    // Implementación del método aquí
    // Este método permitiría eliminar un producto del pedido
}

// Definición de la estructura Inventario
struct Inventario {
    productos_disponibles: Vec<Producto> // Atributo: lista de productos disponibles en el inventario
}

// Métodos de la clase Inventario

// Método para agregar un producto al inventario
pub fn agregar_producto_inventario(inventario: &mut Inventario, producto: Producto) {
    // Implementación del método aquí
    // Este método permitiría agregar un producto al inventario
}

// Método para eliminar un producto del inventario
pub fn eliminar_producto_inventario(inventario: &mut Inventario, producto: &Producto) {
    // Implementación del método aquí
    // Este método permitiría eliminar un producto del inventario
}

// Método para actualizar el stock del inventario
pub fn actualizar_stock(inventario: &mut Inventario) {
    // Implementación del método aquí
    // Este método permitiría actualizar el stock del inventario, por ejemplo, después de agregar o eliminar productos

                                                               CONCLUCION
El proyecto de implementación de un sistema de gestión para una heladería mediante Smart Contracts en la plataforma blockchain busca abordar los desafíos comunes en la industria de la restauración, tales como la gestión eficaz de operaciones y la seguridad de las transacciones. Al utilizar la descentralización y la transparencia inherentes a la tecnología blockchain, se pretende simplificar los procesos internos de la heladería y mejorar la confianza y seguridad de los clientes. A través de la encapsulación de información y métodos en clases como Cliente, Empleado, Producto, Pedido, Inventario y Recompensas, se establece una estructura sólida para la gestión eficiente de pedidos, empleados, inventario y programas de recompensas.










































































































































































































































































































































































































































































































































































































































































































































































































































































































































