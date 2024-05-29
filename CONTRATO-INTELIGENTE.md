                                                                     INTRODUCCIÓN
Los contratos inteligentes representan una innovación disruptiva en el campo de la tecnología blockchain, prometiendo transformar fundamentalmente la forma en que llevamos a cabo transacciones y gestionamos acuerdos comerciales. En esencia, un contrato inteligente es un conjunto de reglas y condiciones predefinidas, codificadas en software y ejecutadas de manera automática cuando se cumplen ciertos criterios específicos. Esta ejecución automática elimina la necesidad de intermediarios o terceros de confianza, ya que el contrato se ejecuta de forma descentralizada en la red blockchain.
En un mundo cada vez más digitalizado, los contratos inteligentes ofrecen una serie de ventajas significativas. En primer lugar, garantizan un nivel de transparencia y seguridad sin precedentes. La información y las transacciones registradas en la blockchain son inmutables y verificables, lo que reduce el riesgo de fraude y manipulación. Además, al eliminar intermediarios, los contratos inteligentes pueden reducir costos y tiempos de procesamiento, agilizando los procesos comerciales y financieros.

¿QUE SON LOS CONTRATOS INTELIGENTES?  
Los contratos inteligentes son programas informáticos autoejecutables que se almacenan en una blockchain, una red descentralizada e inmutable. Estos contratos definen un conjunto de términos y condiciones que se cumplen automáticamente una vez que se satisfacen ciertos criterios, eliminando la necesidad de intermediarios y agilizando procesos.
 1.- Se le agrego la clase cliente en modelo.ts, con sus atributos como se muestra en la siguiente imagen. 

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/9fe6b6da-94d0-42c4-bde9-57b7981b69c0)

2.- Posterior mente se tuvo que modificó el contract.ts, una vez modificado se prosiguió a ejecutar el contrato con el npm run build para corroborar que no hubiera errores.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/4937e7bd-f713-48c2-aebf-63bf95a1e1c5)

este sería el comando para ejecutar el contrato

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/081d901f-9688-4f50-b1d7-a007b337069a)

3.- se creó también la clase proveedor en modelo.ts y en la imagen se muestra como se creo

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/68b65e97-943f-4eb9-9f9b-41531b207532)

4.- una vez creada la clase proveedor se tubo que volver a modificar el contract.ts y de igual manera se ejecutó el contrato con el npm run build para ver si el código está bien y el contrato.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/aae2dca0-e8a8-4af1-8591-7109e1b032e9)

5.- también se le agrego la clase producto en el model.ts como se muestra a continuación.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/b317031e-a3e6-4aa2-b748-4b81bf4daf4e)

6.- posteriormente a la creación de la clase producto tuvimos que volver a modificar el contract.ts, una ves modificado correremos el contrato para descartar errores como anteriormente se hiso.

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/3fc297c9-d50e-4705-8464-a14ad3231be0)

7.- por último, se volvió a crear una nueva clase llamada recompensa como se muestra en la imagen en model.ts. 

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/17df2496-f4aa-469b-8f5f-59690500b169)

8.- una vez creada la clase recompensa se procedió a modificar nuevamente contract.ts y correr el código como se hiso al principio para revisar que no tuviera errores el contrato  

![image](https://github.com/SistemasTecTlaxiaco/Galaxiadesabores3.0/assets/125328277/16e02a12-246a-499c-ba76-e20a7b0bb00d)


9.- acontiniacion se muestran los codigos terminados de Model.ts y el codigo de Contract.ts.

CÓDIGO MODEL.TS.


export const POINT_ONE = '100000000000000000000000';

export class PostedMessage {
  premium: boolean;
  sender: string;
  text: string;

  constructor({ premium, sender, text }: { premium: boolean; sender: string; text: string }) {
    this.premium = premium;
    this.sender = sender;
    this.text = text;
  }
}

export class Cliente {
  nombre: string;
  direccion: string;
  telefono: string;

  constructor({ nombre, direccion, telefono }: { nombre: string; direccion: string; telefono: string }) {
    this.nombre = nombre;
    this.direccion = direccion;
    this.telefono = telefono;
  }
}

export class Proveedor {
  nombre: string;
  telefono: string;
  correo: string;
  direccion: string;

  constructor({ nombre, telefono, correo, direccion }: { nombre: string; telefono: string; correo: string; direccion: string }) {
    this.nombre = nombre;
    this.telefono = telefono;
    this.correo = correo;
    this.direccion = direccion;
  }
}

export class Producto {
  nombre: string;
  descripcion: string;
  precio: number;

  constructor({ nombre, descripcion, precio }: { nombre: string; descripcion: string; precio: number }) {
    this.nombre = nombre;
    this.descripcion = descripcion;
    this.precio = precio;
  }
}

export class Recompensa {
  idRecompensa: number;
  nombre: string;
  cantidad: number;

  constructor({ idRecompensa, nombre, cantidad }: { idRecompensa: number; nombre: string; cantidad: number }) {
    this.idRecompensa = idRecompensa;
    this.nombre = nombre;
    this.cantidad = cantidad;
  }
}


CÓDIGO CONTRACT.TS. 

import { NearBindgen, near, call, view, Vector } from 'near-sdk-js';
import { POINT_ONE, PostedMessage, Cliente, Proveedor, Producto, Recompensa } from './model';

@NearBindgen({})
class GuestBook {
  messages: Vector<PostedMessage> = new Vector<PostedMessage>("v-uid");
  clientes: Vector<Cliente> = new Vector<Cliente>("c-uid");
  proveedores: Vector<Proveedor> = new Vector<Proveedor>("p-uid");
  productos: Vector<Producto> = new Vector<Producto>("pd-uid");
  recompensas: Vector<Recompensa> = new Vector<Recompensa>("r-uid");

  @call({ payableFunction: true })
  // Public - Adds a new message.
  add_message({ text }: { text: string }) {
    // If the user attaches more than 0.1N the message is premium
    const premium = near.attachedDeposit() >= BigInt(POINT_ONE);
    const sender = near.predecessorAccountId();

    // Create instance of PostedMessage using the constructor
    const message = new PostedMessage({ premium, sender, text });
    this.messages.push(message);
  }

  @call({})
  // Public - Adds a new client.
  add_client({ nombre, direccion, telefono }: { nombre: string; direccion: string; telefono: string }) {
    const client = new Cliente({ nombre, direccion, telefono });
    this.clientes.push(client);
  }

  @call({})
  // Public - Adds a new provider.
  add_provider({ nombre, telefono, correo, direccion }: { nombre: string; telefono: string; correo: string; direccion: string }) {
    const provider = new Proveedor({ nombre, telefono, correo, direccion });
    this.proveedores.push(provider);
  }

  @call({})
  // Public - Adds a new product.
  add_product({ nombre, descripcion, precio }: { nombre: string; descripcion: string; precio: number }) {
    const product = new Producto({ nombre, descripcion, precio });
    this.productos.push(product);
  }

  @call({})
  // Public - Adds a new reward.
  add_reward({ idRecompensa, nombre, cantidad }: { idRecompensa: number; nombre: string; cantidad: number }) {
    const reward = new Recompensa({ idRecompensa, nombre, cantidad });
    this.recompensas.push(reward);
  }

  @view({})
  // Returns an array of messages.
  get_messages({ from_index = 0, limit = 10 }: { from_index: number, limit: number }): PostedMessage[] {
    return this.messages.toArray().slice(from_index, from_index + limit);
  }

  @view({})
  // Returns an array of clients.
  get_clients({ from_index = 0, limit = 10 }: { from_index: number, limit: number }): Cliente[] {
    return this.clientes.toArray().slice(from_index, from_index + limit);
  }

  @view({})
  // Returns an array of providers.
  get_providers({ from_index = 0, limit = 10 }: { from_index: number, limit: number }): Proveedor[] {
    return this.proveedores.toArray().slice(from_index, from_index + limit);
  }

  @view({})
  // Returns an array of products.
  get_products({ from_index = 0, limit = 10 }: { from_index: number, limit: number }): Producto[] {
    return this.productos.toArray().slice(from_index, from_index + limit);
  }

  @view({})
  // Returns an array of rewards.
  get_rewards({ from_index = 0, limit = 10 }: { from_index: number, limit: number }): Recompensa[] {
    return this.recompensas.toArray().slice(from_index, from_index + limit);
  }

  @view({})
  total_messages(): number { return this.messages.length }

  @view({})
  total_clients(): number { return this.clientes.length }

  @view({})
  total_providers(): number { return this.proveedores.length }

  @view({})
  total_products(): number { return this.productos.length }

  @view({})
  total_rewards(): number { return this.recompensas.length }
}

                                                               CONCLUSIÓN 

los contratos inteligentes emergen como una innovación tecnológica revolucionaria con el potencial de transformar la forma en que realizamos transacciones y gestionamos acuerdos comerciales en la era digital. Su capacidad para automatizar procesos, garantizar transparencia y seguridad, y eliminar intermediarios ofrece beneficios significativos en diversos sectores, desde las finanzas hasta la logística y más allá.
Sin embargo, a pesar de sus promesas, los contratos inteligentes aún enfrentan desafíos importantes, incluida la seguridad cibernética, la regulación y la interoperabilidad entre diferentes plataformas blockchain. Superar estos obstáculos requerirá una combinación de avances tecnológicos, colaboración entre industrias y marcos regulatorios adaptados.
A medida que la tecnología blockchain y los contratos inteligentes continúan evolucionando, es esencial abordar estos desafíos para realizar plenamente su potencial. Con un enfoque en la innovación responsable y la colaboración entre diferentes actores, los contratos inteligentes pueden desempeñar un papel fundamental en la creación de un futuro digital más eficiente, transparente y equitativo.

