

    Hay que compilar el server como siempre y una vez finalizado, ejecutar el script ./coverage.sh en la carpeta server. Se genera la documentación y automaticamente se abre el firefox con un informe de coverage.
    Se probó con los 17 test que están implementados.

    Se modificó el archivo CMakeList.txt de la carpeta test
    donde se agregó una linea que inserta todos los archivos de la carpeta para medir el coverage
    FILE(GLOB SOURCES_PROGRAM ../src/*.cpp)

    Con la siguiente línea eliminamos los archivos que no nos interesaría medir el coverage
    list(REMOVE_ITEM SOURCES_PROGRAM ${CMAKE_CURRENT_SOURCE_DIR}/../src/main.cpp)
