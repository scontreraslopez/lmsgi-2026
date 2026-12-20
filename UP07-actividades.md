# Actividades de la UP07

## Actividad No Calificable: Explorando XML, DTD con Pokemon

En esta actividad exploraremos la estructura de XML y DTD utilizando un ejemplo basado en Pokémon. A continuación, se presentan dos archivos: uno en formato XML que contiene información sobre varios Pokémon y otro en formato DTD que define la estructura y las reglas para el archivo XML.

El profesor Oak quiere diseñar un sistema que permita a los entradores compartir información sobre sus Pokémon de manera estructurada utilizando mecanismos de la web. Para ello, te ha contratado como analista a fin de que modeles la información utilizando XML y DTD.

Se trata de una actividad práctica no calificable, cuyo objetivo es que practiques la creación de documentos XML y DTD basándote en un conjunto de reglas y requisitos específicos. Es similar a lo que puedo preguntar en un examen. No es necesario que envíes nada (es no calificable), pero te animo a que lo hagas para practicar y me preguntes si tienes cualquier duda.

### Las Reglas. El DTD

Para su sistema de intercambio de información, el profesor Oak ha definido las siguientes reglas para estructurar los datos de los Pokémon:

**El sistema de intercambio pokemon**:

- El elemento raíz será `<sistema_pokemon>`, que contendrá información sobre la pokedex y los pokemon de los diferentes entrenadores.
- Este contendrá un elemento `<pokedex>` que incluirá múltiples elementos `<species>`.
- También contendrá múltiples elementos `<entrenador>`, cada uno con su nombre y una lista de sus Pokémon.

**La pokedex**:

La pokedex contiene la información genérica de los Pokémon, de cada una de las diferentes especies. Para evitar colisiones con los Pokémon concretos de cada entrenador, llamaremos a cada entrada de la pokedex `<species>`.

- El elemento `<pokedex>` contendrá múltiples elementos `<species>`.
- Cada elemento `<species>` tendrá los siguientes subelementos:
  - `<id>`: Un identificador único para la especie (número entero) dentro de la pokedex.
  - `<name>`: El nombre de la especie (cadena de texto).
  - `<attack>`: El valor de ataque de la especie (número entero).
  - `<defense>`: El valor de defensa de la especie (número entero).
  - `<hp>`: Los puntos de salud de la especie (número entero).
  - `<sp_attack>`: El valor de ataque especial de la especie (número entero).
  - `<sp_defense>`: El valor de defensa especial de la especie (número entero).
  - `<speed>`: La velocidad de la especie (número entero).
  - `<type1>`: El tipo de la especie (cadena de texto).
  - `<type2>`: El segundo tipo de la especie (cadena de texto, opcional).
  - `<weight>`: El peso de la especie en kilogramos (número decimal). Opcional.
  - `<height>`: La altura de la especie en metros (número decimal). Opcional.

Ejemplo con `rattata`:

```xml
<species>
    <id>19</id>
    <name>Rattata</name>
    <attack>56</attack>
    <defense>35</defense>
    <hp>30</hp>
    <sp_attack>25</sp_attack>
    <sp_defense>35</sp_defense>
    <speed>72</speed>
    <type1>normal</type1>
    <type2>dark</type2>
    <weight>1</weight>
</species>
```

**Los entrenadores**:
Cada entrenador tiene un nombre y una lista de los Pokémon que posee.

- El elemento `<entrenador>` tendrá los siguientes subelementos:
  - `<nombre>`: El nombre del entrenador (cadena de texto). Se deja a criterio del diseñador si modelarlo como un atributo o como un elemento.
  - `<pokemon>`: Múltiples elementos `<pokemon>` que referencian a los Pokémon que posee el entrenador. Cada referencia se hará mediante un atributo `id` que coincida con el `<id>` definido en la pokedex.
  - Cada elemento `<pokemon>` tendrá un subelemento `<nickname>` que contendrá el apodo del Pokémon dado por el entrenador. Opcional.
  - Cada tendrá un elemento `<level>` que contendrá el nivel del Pokémon (número entero).
  - Opcionalmente, cada `<pokemon>` podrá tener un elemento `<abilities>` que contendrá múltiples elementos `<ability>`, cada uno representando una habilidad del Pokémon (cadena de texto).

Ejemplo con un entrenador llamado `Ash` que tiene un `Pikachu` y un `Bulbasaur`:

```xml
<entrenador>
    <nombre>Ash</nombre>
    <pokemon id="25">
        <nickname>Chispa</nickname>
        <level>15</level>
        <abilities>
            <ability>Static</ability>
            <ability>Lightning Rod</ability>    
        </abilities>
    </pokemon>
    <pokemon id="1">
        <nickname>Bulbi</nickname>
        <level>12</level>
    </pokemon>
</entrenador>
```

> [!NOTE]
> Fíjate que tipos podríamos haberlo hecho como un elemento con cardinalidad (1..2) pero eso con DTD no es posible. ¡Precisamente para esto tenemos XML Schema!

Con estas reglas, crea:

- El archivo DTD que defina la estructura y las reglas para el sistema de intercambio de información de Pokémon.
- Un archivo XML de ejemplo que utilice el DTD creado que contenga:
  - Al menos 5 especies de Pokémon en la pokedex. Por ejemplo Charmander, Squirtle, Bulbasaur, Pikachu, Rattata.
  - Al menos 2 entrenadores, cada uno con al menos 2 Pokémon. Puedes quedarte con Ash y Gary como entrenadores. Ya sabes que Gary siempre counter-pickea a Ash.

Procuraré subir una solución a un repositorio público de GitHub que crearé ad hoc para la asignatura.
