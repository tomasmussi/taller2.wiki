Modo de uso:
Se debe instalar VTK:

git clone git://vtk.org/VTK.git
cd VTK
mkdir build
cd build
cmake ..

luego compilar el server con

cmake -DVTK_DIR=<ruta donde se compilo VTK> ../

Luego ejecutar
make package

Y listo ya se crea el .deb.