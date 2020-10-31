## Método readUp

Este método se encuentra en la clase `Reader.h` y se encarga de leer y parsear canciones en el csv desde abajo hacia arriba. Los métodos `readAll` y `readDown` siguen una lógica muy parecido pero más sencilla a la de este método.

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