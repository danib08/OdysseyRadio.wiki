## Método readUp

Este método se encuentra en la clase `Reader.h` y se encarga de leer y parsear canciones en el csv desde abajo hacia arriba. Los métodos `readAll` y `readDown` siguen una lógica muy parecido pero más sencilla a la de este método.
  
Primero se borra todo el contenido de las listas enlazadas, ya que se van a obtener nuevos datos para la paginación. Luego se consigue la posición de la canción escogida como punto de partida con el método getPosition (ya que se van a obtener 60 canciones, 20 por página, de abajo hacia arriba desde este punto de partida). Se abre el archivo csv como un tipo ifstream, se crea un contador que indicará por cuál línea se encuentra la iteración y un boolean que indicará si ya se encuentra o no la iteración leyendo en el rango de 60 canciones deseadas.
```
void Reader::readUp(string first_id) {
    all_songs->clear();
    page_now->clear();
    page_before->clear();
    page_after->clear();

    int pos = getPosition(first_id);
    ifstream file;
    file.open("../Metadata/" + file_name);
    int line_counter = 1;
    bool range_found = false;
```

Ahora se buscan las 60 canciones. Si la posición de la cantidad solicitada como punto de partida es mayor a 60, hay que tener un poco más de lógica involucrada. Se empieza la iteración a través del csv, y se crea una variable `id` que representa el id de la canción en ese momento. 

El primer if detiene la iteración si ya se tienen 60 canciones (ya que el contador `line_counter` después de alcanzar el rango de canciones deseado, se convierte en un contador de las canciones de la paginación) y si ya se estaban obteniendo canciones del rango deseado. Aquí se da por terminado el algoritmo.

El segundo if se activa una vez se alcanza el rango deseado de canciones, es decir, cuando el contador de líneas se encuentra 60 líneas más arriba de la canción de partida (recordar que en este algoritmo se quieren las 60 canciones anteriores a la canción escogida), y si no se había entrado al rango de canciones. Entonces, `line_counter` se resetea a 1 y aquí es donde se vuelve un contador desde 1 hasta 60 de las canciones agregadas a la paginación, y por lo tanto el boolean `range_found` se cambia a `true`.

El tercer if se activa solo si ya la iteración se encuentra en el rango de canciones por agregar. Aquí cada línea del csv se parsea y se agrega a la lista enlazada correspondiente. Por ejemplo, si se encuentra la iteración en posiciones menores a `pagination + 1`, es decir, menor a `21` (ya que en el proyecto se escogió que el tamaño de cada página sea de 20 canciones), se agrega la línea a la lista `page_before` por medio del método `splitLine` con un parámetro de `2`. Y así sucesivamente para las demás canciones.
```
if (pos > 60) {
        while (file.good()) {
            string line;
            getline(file, line, '\n');
            string id;

            stringstream check1(line);
            getline(check1, id, ',');

            if (line_counter == 61 && range_found) {
                break;
            }
            if (line_counter == pos - (pagination * 3) && !range_found) {
                line_counter = 1;
                range_found = true;
            }
            if (range_found) {
                if (line_counter < pagination + 1) {
                    splitLine(line, 2);
                }
                if (line_counter >= pagination + 1 && line_counter <= 2 * pagination) {
                    splitLine(line, 0);
                }
                if (line_counter > pagination * 2) {
                    splitLine(line, 1);
                }
            }
            line_counter++;
        }
    }
```

Luego, si la posición de la canción es menor o igual a 60 se entra al siguiente else. Aquí no es necesaria una variable `range_found` ya que solo se deben agregar las primeras 60 canciones a la nueva paginación. Por lo que el `while` se deja correr hasta llegar a la posición de la canción -1.
```
else {
        while (file.good()) {
            string line;
            getline(file, line, '\n');
            string id;

            stringstream check1(line);
            getline(check1, id, ',');

            if (line_counter == pos - 1) {
                break;
            }
            if (line_counter < pagination + 1) {
                splitLine(line, 2);
            }
            if (line_counter >= pagination + 1 && line_counter <= 2 * pagination) {
                splitLine(line, 0);
            }
            if (line_counter > pagination * 2) {
                splitLine(line, 1);
            }
            line_counter++;
        }
    }
```

## Método splitLine

Este método parsea las líneas del csv. Se crean tres variables `one`, `two` y `three` que representan los tres datos separados por coma que vienen en la línea del csv. El parámetro `line` es la línea a parsear y el parámetro `flag` indicará a cuál lista agregar la nueva información.

El `while` se encarga de recorrer cada valor delimitado por una coma en la línea, por lo que se usa un contador en la iteración `counter` que empieza en 1. Entonces, si se encuentra con un valor de 1, la variable `one` se iguala al valor del `intermediate`, que es la parte del string separada por coma en ese momento de la iteración.

Por último en el switch se utiliza el valor del parámetro `flag`, y dependiendo del valor que se le haya dado, se agrega a una de las listas enlazadas que son atributos de la clase.
```
void Reader::splitLine(string line, int flag) {
    string one;
    string two;
    string three;
    int counter = 1;

    stringstream check1(line);
    string intermediate;

    while(getline(check1, intermediate, ',')) {
        switch (counter) {
            case 1:
                one = intermediate;
                break;
            case 2:
                two = intermediate;
                break;
            default:
                three = intermediate;
                break;
        }
        counter++;
    }

    switch (flag) {
        case 0:
            page_now->append(one, two, three);
            break;
        case 1:
            page_after->append(one, two, three);
            break;
        case 2:
            page_before->append(one, two, three);
            break;
        case 3:
            artist_songs->append(one, two, three);
            break;
        default:
            all_songs->append(one, two, three);
            break;
    }
}
```