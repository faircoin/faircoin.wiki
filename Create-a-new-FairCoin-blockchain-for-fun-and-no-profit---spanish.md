## Resumen

¿Quieres ser el califa en lugar del califa?
¿Estás harto de esa absurda tiranía de la asambleas?
¿Quieres probar ProofOfCooperation para un proyecto propio?

Bien, describiré los pasos para crear tu propia blockchain basada en PoC. La intención del documento no es crear How-To-Fork FairCoin, sino que crearemos una nueva cadena de bloques que puedas modificar a tu antojo y probar esa idea que tienes en la mente, o simplemente probar las herramientas dinámicas de adminstración de la cadena de bloques.

## Requerimientos

Dos ordenadores con Debian, lo he probado en Stretch y en Jessie, y conectados por red. Pueden ser máquinas virtuales o tu ordenador y un VPS, si quieres que tu cadena de bloques esté accesible públicamente, el VPS o una máquina accesible 24/7 es una necesidad. Necesitarás permiso para instalar algunos paquetes en los dos sistemas.

Conocimientos de administración de GNU/Linux y compilación de FairCoin.

## Genera certificados

FairCoin es una red permisionada en la que tenemos dos roles importantes:
* Los administradores de la red, que pueden modificar los parámetros dinámicos de la red
* Los CVN's, que son nodos autorizados para crear bloques. 

Para arrancar una cadena tenemos que crear como mínimo dos certificados, el del administrador y el del CVN que crea el primer bloque. Repite el siguiente proceso dos veces, la segunda cambia donde veas "cvn" por "admin", y guarda los archivos admin.pem, adminpubkey.hex, cvn.pem y cvnpubkey.hex. Destruye de forma segura el resto de archivos intermedios.

Genera  una clave:
    $openssl ecparam -name secp256k1 -genkey -out cvnkey.pem

Necesitamos extraer la clave pública en hexadecimal
    $openssl ec -in cvnkey.pem -text -noout | sed -n -e "7,11 p" | tr -d "\n" | tr -d " " | tr -d ":" > cvnpubkey.hex

El resultado debe ser un archivo de una línea con la clave pública en hexadecimal.
Generamos el certificado final, es importante que en el caampo FQDN introduzcamos un id en hexadecimal de 8 dígitos, tipo "0xbebebebe":

    $openssl req -new -x509 -key cvnkey.pem -out cvn.cert -days 730
    $cat cvnkey.pem cvn.cert > cvn.pem

## Modifica el código

Hay que modificar algunas partes del código para crear el bloque génesis. 
You can check the commits in https://github.com/Punto0/faircoin2/commits/testnet2. Puedes hacer un fork de esa rama y simplemente cambiar los hashes por los tuyos:

  * Cambiar el timestamp y la frase de genesis en chaimparasm.cpp
  * Reemplaza el creador del node genesis y admin por los identificadores introducidos en el certificado en poc.h
  * Reemplazar en líneas 192 y 195 de chainparams.cpp las claves públicas de admin y cvn contenidas en adminpubkey.hex y cvnpubkey.hex 

Otros cambios opcionales o ya cambiados en testnet2:

  * init.cpp linea 1145: #if SHOW_GENESIS_HASHES
  * chainparams.cpp linea 23 comentar #define SHOW_GENESIS_HASHES 0
  * ¿Qué es la clave pública en la lines 169? No parece tener ningún efecto
  * Comentar/cambiar seeds en linea 215 --> opcional, se puede definir por argumento
  * chainparamsseeds.h, cambiar las seeds, en hexadecimal --> No es necesario, podemos añadir con -addnode
  * consensous/consensous.h cambiar el máximo de admins en la cadena 

## Instala las dependencias y compila.

    $sudo apt install libssl-dev libboost-dev libevent-dev libminiuppc-dev libdb-dev
    $./autogen.sh 
    $./configure --disable-tests --disable-bench --with-incompatible-bdb --without-gui --with-cvn --with-fasito --disable-wallet CPPFLAGS='-DSHOW_GENESIS_HASHES'
    $make -j'nproc'
    
    Renombra el ejecutable en /src/faircoind a faircoind_genesis. Este ejecutable nos proporcionará los hashes correctos de la cadena.

4. Ejecuta 
       $./faircoind_genesis -testnet

Probablemente fallará, pero imprimirá en pantalla varios hashes correspondientes a las tres redes, copialos en chainparams.cpp l209 --> 211. Habrá generado el directorio ~/.faircoin2/testnet. Copia allí los archivos cvn.pem y admin.pem. Crea y edita el archivo ~/.faircoin2/faircoin.conf:

gen=1 
cvn=file 
rpcuser=user 
rpcpassword=pass 
dns=0 
dnseed=0
forcednsseed=0
addnode=193.70.37.124 
connect=193.70.37.124

La dirección ip de las últimas opciones será la de la otra máquina. 

6. Vuelve a ejecutar faircoind_genesis  y mira en el archivo ~/.faircoin2/testnet/debug.log. Busca estas líneas:

2018-02-26 14:43:21 Genesis chainMultiSig: 1a59b40f34f32d192c9bd21281cb759390a1e7c128e9fe7083f5bb1a812c3bd4eb1a2a0f0f8cc0c2a12e2bbc88c01bddb6afe105870b7dbe5c4dd61a6866a172
2018-02-26 14:43:21 Genesis adminMultiSig: 15079311d3c42034de04c092d12269ef44af6bd956317da830583d90b0ef333540be613074ee6a63b16d41f7d05748ec24efe0751f2706c97165b777eecce212
2018-02-26 14:43:21 Genesis creatorSignature : 7c8e27e7e4178d701a516c0ffd6e73edf27166ac2131e8f3296272782bee25253ad814d926b09468d9480a09112aad54d2581b1f9e71d53c0c820cc19a452a21
 
Copia los hashes en chaimparams.cpp líneas 197 a 200.

## Arranca la cadena

El primer nodo cvn, es especial para que no descargue la cadena, que empiece a generar bloques del tirón. Sólo es necesario para empezar la cartera, después se puede utilizar el nodo generado en el siguiente paso.

$make distclean && ./autogen.sh && ./configure --disable-tests --disable-bench --with-incompatible-bdb --without-gui --with-cvn --with-fasito CPPFLAGS="-DSTART_CHAIN" && make -j`nproc`

Genera el archivo de configuración ~/.faircoin2/faircoin.conf como el anterior y copia cvn.pem en ~./faircoin2/testnet. Arranca el cvn con ./src/faircoind -testnet.

En este momento el CVN debe estar esperando peers, cuando encuentre uno empezará a generar bloques

## Compila el nodo final

make distclean && ./autogen.sh && ./configure --disable-tests --disable-bench --with-incompatible-bdb --without-gui --with-cvn --with-fasito --disable-wallet && make -j8

Comenta las líneas
gen=1 
cvn=file 

en ~/.faircoin2/faircoin.conf

y arranca el nodo admin con ./src/faircoind -testnet.

Debería de conectar al CVN y éste debería crear su primer bloque.

Ahora puedes añadir más CVN's, admins, fijar el coin supply, cambiar el tamaño de bloques y espaciado,...

https://github.com/faircoin/faircoin/wiki/Chain-administrators-guide
