**ESTRUCTURAS**
Son grupos de variables de _diferentes_ tipos.

struct Nombre
{
  int
  float
  char
}

- struct: Para definir la estructura.
- Al lado de struct va el nombre que se le dará.
- Las variables son los miembros de la estructura.
- Los miembros (variables) en una misma estructura deben de tener nombres distintos.
- Los miembros (variables) en estructuras diferentes pueden tener el mismo nombre.

* Declarar variables de tipo estructura
struct Nombre instancia[];

**Ejemplo**
struct Alumnos
{
  int matricula;
  float cal1, cal2, cal3;
  char alumno[15];
}
struct Alumnos FCFM[3];

for (int i=0; i<2; i++)
{
printf "Ingrese matricula \n";
scanf_s("%d", &FCFM[i].matricula);
}