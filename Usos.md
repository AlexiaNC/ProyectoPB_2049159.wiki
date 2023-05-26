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

printf ("Ingrese matricula \n");

scanf_s("%d", &FCFM[i].matricula);

}

**FUNCIONES**
- Es un bloque de código que realiza alguna operación y puede ser reutilizada.
- Puede devolver un valor como salida.
- Puede ser llamada desde cualquier lugar.
- Los tipos de los valores deben ser compatibles con los tipos usados para definir la función.

Ejemplo

int resta (int n1, int n2)

{
  int res;

  res=n1-n2;

  return res; //retorna el resultado

}


int main()

{

  int x, y;

  printf("Ingrese 2 numeros \n");

  scanf_s("%d %d", &x, &y);

  resta (x, y); \\no hace falta ponerlo

  printf("El resultado es: \n %d", resta(x, y)); \\llama a la función e imprime el resultado (res)

}


**Funciones tipo void**

Funciona con cualquier tipo de variable

Ejemplo

void suma();

using namespace std;

int main()

{

  suma();

}

void suma()

{

  int n1, n2, res;

  printf("Ingrese 2 números \n");

  scanf_s("%d %d", &n1, &n2);

  res=n1+n2;

  printf("El resultado es: \n %d", &res);

}


**PUNTEROS**
- Variable que almacena la dirección de memoria de un objeto.
- Es para uso dinámico de la memoria.

**Para declarar punteros se usa un asterisco (*):**

string *nombre;
