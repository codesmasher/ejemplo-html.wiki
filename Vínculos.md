# Vínculos

## Introducción
Los vínculos permiten al usuario interactuar con diferentes elementos del documento u otros archivos que pueden o no pertenecer al sitio web. la etiqueta utilizada para crear un vínculo es `<a>`.

## Atributos
Diferentes atributos pueden ser incluidos al momento de definir un vinculo, cada uno tiene diferente uso por lo que es necesario definir el uso correcto de acuerdo a la función especifica que atiende.

### Atributo `href`
Indica el recurso al que apunta el vínculo, este atributo es indispensable ya que sin él la etiqueta `<a>` no tiene ningún uso. Dependiendo el valor indicado en el atributo será el resultado obtenido al hacer clic sobre el vínculo. Los tipos de recursos son:

* URL absoluta, ejemplo: `http://www.google.com`
* URL relativa, por ejemplo: `noticias.html`
* ID de elemento dentro de la misma pagina, por ejemplo: `#seccion2`
* Al inicio del documento, por ejemplo `#top` o `#`
* Otros protocolos, por ejemplo: `mailto`, `file`, `https`, etc.
* A un script, por ejemplo: `javascript:alert('hola');`
