Para instalar mongoose-cpp y jsoncpp y poder compilar el server, se deben seguir estos pasos

1. Hacer un checkout del proyecto [jsoncpp](https://github.com/open-source-parsers/jsoncpp) 
2. dentro de jsoncpp ejecutar comandos:
3. mkdir build
4. cd build
5. cmake ..
6. sudo make install

Con esto logramos instalar jsoncpp en linux, creo que lo que hace es copiar todo el codigo a /usr/local/include y cuando compilas, se buscan todos los includes en $PATH que contiene a /usr/local/include.
Y listo! Porque la carpeta de mongoose-cpp la tenemos dentro de nuestro proyecto, asi que los pasos son:

1. cd server
2. mkdir build && cd build
3. cmake ..
4. make
5. ./src/server

Y ya está el server andando escuchando en localhost, puerto 8080.