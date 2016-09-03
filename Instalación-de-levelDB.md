## **Guia de instalacion leveldb**

sudo apt-get install git-core libsnappy-dev

Clone <br>
git clone  https://github.com/google/leveldb.git <br>

Compile <br>
cd leveldb <br>
make <br>

Install
cd out-shared
sudo cp --preserve=links libleveldb.* /usr/local/lib <br>
cd ../include <br>
sudo cp -R leveldb /usr/local/include/ <br>
sudo ldconfig <br>

Compilar agregando la aplicacion agregando el flag -lleveldb <br>
