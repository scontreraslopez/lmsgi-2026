# Actividades formativas de la UP07

> [!IMPORTANT]
> Estas actividades **NO son evaluables** y **no hay que entregarlas**: no hay ninguna tarea en Aules para subirlas. Sirven para asimilar correctamente los contenidos de la unidad, y siguen el **formato de las preguntas prácticas del examen**, así que insisto en la importancia de realizarlas. Por supuesto quedo a vuestra disposición para cualquier duda que tengáis.

## Actividad formativa: Explorando XML, DTD y JSON con Pokémon

El profesor Oak quiere diseñar un sistema que permita a los entrenadores compartir información sobre sus Pokémon de manera estructurada utilizando mecanismos de la web. Para ello, te ha contratado como analista a fin de que modeles la información utilizando XML y DTD, y que después la pases a JSON.

El objetivo es que practiques la creación de documentos XML, DTD y JSON a partir de un conjunto de reglas, que es justo lo que te puedo preguntar en el examen.

## Parte 1: XML y DTD

### Las reglas

Para su sistema de intercambio de información, el profesor Oak ha definido las siguientes reglas.

**El sistema de intercambio**:

- El elemento raíz será `<sistema_pokemon>`, que contendrá información sobre la Pokédex y los Pokémon de los diferentes entrenadores.
- Este contendrá, en este orden, un elemento `<pokedex>` y uno o más elementos `<entrenador>`.

**La Pokédex**:

La Pokédex contiene la información genérica de cada una de las especies de Pokémon. Para no confundirla con los Pokémon concretos de cada entrenador, llamaremos a cada entrada de la Pokédex `<species>`.

> [!NOTE]
> Los datos de la Pokédex vienen de un conjunto de datos en inglés, por eso sus etiquetas están en inglés y las de los entrenadores en español. Es algo muy habitual en el mundo real: cuando juntas datos de varias fuentes, no siempre puedes elegir los nombres.

- El elemento `<pokedex>` contendrá uno o más elementos `<species>`.
- Cada `<species>` tendrá un atributo **obligatorio** `id` que la identifica de forma única dentro del documento. Su valor será una `p` seguida del número de la Pokédex con tres cifras: `p019` para Rattata, `p025` para Pikachu.
- Cada `<species>` tendrá los siguientes subelementos, **en este orden**:
  - `<name>`: el nombre de la especie (texto).
  - `<attack>`: el valor de ataque (número entero).
  - `<defense>`: el valor de defensa (número entero).
  - `<hp>`: los puntos de salud (número entero).
  - `<sp_attack>`: el valor de ataque especial (número entero).
  - `<sp_defense>`: el valor de defensa especial (número entero).
  - `<speed>`: la velocidad (número entero).
  - `<type1>`: el tipo de la especie (texto).
  - `<type2>`: el segundo tipo de la especie (texto). Opcional.
  - `<weight>`: el peso en kilogramos (número decimal). Opcional.
  - `<height>`: la altura en metros (número decimal). Opcional.

Ejemplo con Rattata (en su forma de Alola, que tiene dos tipos):

```xml
<species id="p019">
    <name>Rattata</name>
    <attack>56</attack>
    <defense>35</defense>
    <hp>30</hp>
    <sp_attack>25</sp_attack>
    <sp_defense>35</sp_defense>
    <speed>72</speed>
    <type1>normal</type1>
    <type2>dark</type2>
    <weight>3.8</weight>
    <height>0.3</height>
</species>
```

> [!TIP]
> ¿Por qué `p019` y no `19`? Porque un atributo de tipo `ID` tiene que ser un **nombre XML válido**, y los nombres XML no pueden empezar por un número. Es un error muy típico: si declaras el atributo como `ID` y le das el valor `19`, el validador te lo marcará.

**Los entrenadores**:

Cada entrenador tiene un nombre y una lista de los Pokémon que posee.

- El elemento `<entrenador>` tendrá:
  - `<nombre>`: el nombre del entrenador (texto). Se deja a criterio del diseñador si modelarlo como un atributo o como un elemento.
  - Uno o más elementos `<pokemon>`, uno por cada Pokémon que posee.
- Cada `<pokemon>` tendrá un atributo **obligatorio** `especie` que **hace referencia** al `id` de una `<species>` de la Pokédex. El DTD debe garantizar que esa especie existe.
- Cada `<pokemon>` tendrá los siguientes subelementos, **en este orden**:
  - `<nickname>`: el apodo que le ha puesto el entrenador (texto). Opcional.
  - `<level>`: el nivel del Pokémon (número entero).
  - `<abilities>`: contendrá uno o más elementos `<ability>`, cada uno con una habilidad del Pokémon (texto). Opcional.

Ejemplo con Ash, que tiene un Pikachu y un Bulbasaur:

```xml
<entrenador>
    <nombre>Ash</nombre>
    <pokemon especie="p025">
        <nickname>Chispa</nickname>
        <level>15</level>
        <abilities>
            <ability>Static</ability>
            <ability>Lightning Rod</ability>
        </abilities>
    </pokemon>
    <pokemon especie="p001">
        <nickname>Bulbi</nickname>
        <level>12</level>
    </pokemon>
</entrenador>
```

### Tareas

1. Crea el archivo **DTD** externo (`pokemon.dtd`) que defina la estructura y las reglas del sistema de intercambio. Para el `id` de las especies y la referencia `especie` de cada Pokémon, repasa el apartado [4.6.2 del tutorial de DTD](https://www.eniun.com/tutorial-dtd/#462_Tipo_de_datos_del_atributo_CDATA_enumeracion_o_IDIDREF).
2. Crea un archivo **XML** de ejemplo (`pokemon.xml`) que use ese DTD y que contenga:
    - Al menos 5 especies en la Pokédex. Por ejemplo, Bulbasaur, Charmander, Squirtle, Pikachu y Rattata.
    - Al menos 2 entrenadores, cada uno con al menos 2 Pokémon. Puedes quedarte con Ash y Gary. Ya sabes que Gary siempre *counter-pickea* a Ash.
3. **Valida** el XML contra el DTD con la extensión XML de Red Hat en VS Code.
4. **Comprueba que el DTD funciona** rompiendo el XML a propósito, de uno en uno, y mira qué error te da cada vez:
    - Pon a un Pokémon `especie="p999"`, una especie que no existe en la Pokédex.
    - Repite el `id` de dos especies.
    - Cambia el orden de `<attack>` y `<defense>` en una especie.
    - Escribe `<level>muy alto</level>`. ¿Se queja el validador? ¿Por qué?

> [!NOTE]
> La última prueba de la tarea 4 muestra el gran límite del DTD: para él, todo el contenido de un elemento es texto (`#PCDATA`), así que no puede exigir que `<level>` o `<attack>` sean números enteros ni que `<weight>` sea un decimal. Tampoco puede limitar `<type1>` a una lista de tipos válidos (`fire`, `water`, `grass`...), porque las enumeraciones del DTD solo sirven para atributos. Todo eso sí lo puede hacer **XML Schema** (XSD), que tienes como [ampliación en la unidad](UP07.md#ampliación-xml-schema-xsd).

## Parte 2: JSON

El profesor Oak quiere ofrecer también los datos en JSON para una aplicación web.

1. Escribe en un archivo `ash.json` el entrenador Ash del ejemplo, con sus dos Pokémon.
2. Antes de escribirlo, piensa (JSON no admite comentarios, así que apúntalo aparte):
    - Qué va en un **objeto** (`{ }`) y qué en un **array** (`[ ]`). Pista: ¿cuántos Pokémon puede tener un entrenador? ¿Y cuántas habilidades un Pokémon?
    - Cómo representas el **atributo** `especie` del XML ([apartado 4.4 del tutorial de JSON](https://www.eniun.com/tutorial-json/#44_Representar_un_atributo_XML_en_un_JSON)).
    - Qué valores van **sin comillas** porque son números.
3. Valídalo: si VS Code no marca ningún error en rojo, es JSON válido.
4. Amplía el archivo para que represente el sistema completo (`sistema_pokemon.json`): la Pokédex con tus 5 especies y los 2 entrenadores.

**Reto opcional: YAML**

Escribe `ash.yaml` con los mismos datos que `ash.json`, siguiendo el ejemplo de la [ampliación de YAML](UP07.md#ampliación-yaml). Compara los dos archivos: ¿cuál se lee mejor? ¿En cuál es más fácil equivocarse?

<!-- TODO: solución de ejemplo en soluciones/UP07/ (pokemon.dtd, pokemon.xml, ash.json, sistema_pokemon.json, ash.yaml). -->
