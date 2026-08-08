

![Build](https://github.com/AndreiPashkin/compose-idents/actions/workflows/build.yml/badge.svg)
[![Crates.io Version](https://img.shields.io/crates/v/compose-idents)](https://crates.io/crates/compose-idents)
[![docs.rs](https://img.shields.io/docsrs/compose-idents)](https://docs.rs/compose-idents)
[![MSRV](https://img.shields.io/badge/MSRV-1.80.0-blue.svg)](https://github.com/rust-lang/rust/releases/tag/1.80.0)

# compose-idents

Un macro para generar nuevos identificadores (nombres de variables, funciones, rasgos, etc.) concatenando una o más partes arbitrarias, aplicando otras manipulaciones y generando iterativamente múltiples variaciones del código Rust proporcionado.

Fue creado como una alternativa a `macro_rules!`, que no permite crear nuevos identificadores a partir de los argumentos del macro, y al macro [`concat_idents!`][1] de Rust nightly, que tiene capacidades limitadas y no se ha estabilizado [desde 2015][2].

[1]: https://doc.rust-lang.org/std/macro.concat_idents.html
[2]: https://github.com/rust-lang/rust/issues/29599

## Características

- **Generación de identificadores**

  Los identificadores pueden generarse mediante la concatenación de múltiples partes. Se admiten argumentos de las definiciones de macros externas y literales para las definiciones de identificadores.
- **Repetición de código**

  La generación de múltiples variaciones del código proporcionado por el usuario es compatible de forma nativa mediante la sintaxis de bucle `for ... in ...`.
- **Formas alternativas de invocación**

  Tanto el macro estilo función como el macro estilo atributo están disponibles para diferentes casos de uso.
- **Funciones**

  Las funciones pueden aplicarse al definir nuevos identificadores para cambiar el caso y el estilo.
- **Formateo de cadenas**

  Las cadenas pueden formatearse con la sintaxis `% alias %`, lo cual es útil para generar atributos de documentación.
- **Generación de identificadores únicos**

  Los identificadores únicos pueden generarse de manera determinista utilizando la función `hash()`, que se inicializa de forma única para cada invocación del macro. Esto puede ser útil para generar variables globales únicas.

## Uso

Esta sección contiene varios ejemplos de uso. Para ejemplos adicionales, consulte el directorio tests/ del repositorio.

### Inicio rápido

`compose!` funciona aceptando definiciones de alias y un bloque de código donde los alias pueden usarse como identificadores normales. Cuando el macro se expande, los alias se reemplazan con sus definiciones (que pueden expandirse en identificadores, rutas, expresiones y código Rust arbitrario):
```rust
use compose_idents::compose;

/// Generate getters, setters with docstrings for given struct
struct User {
    name: String,
    age: u32,
    email: Option<String>,
}

impl User {
    compose!(
        // Iterating over fields and their types, generating a new variation of the code per iteration
        for (field, type_) in [(name, String), (age, u32), (email, Option<String>)]

        // Definitions of additional aliases
        getter = field,
        setter = concat(set_, field),
        getter_mut = concat(field, _mut),
        {
            #[doc = "Get the % field % field"]
            pub fn getter(&self) -> &type_ {
                &self.field
            }

            #[doc = "Get mutable reference to % field % field"]
            pub fn getter_mut(&mut self) -> &mut type_ {
                &mut self.field
            }

            #[doc = "Set the % field % field"]
            pub fn setter(&mut self, value: type_) {
                self.field = value;
            }
        }
    );
}

let mut user = User { name: "Alice".into(), age: 30, email: None };
user.set_name("Bob".into());
user.set_email(Some("bob@example.com".into()));
assert_eq!(user.name(), "Bob");
```

### Generación de pruebas para diferentes tipos

Un ejemplo práctico de cómo generar automáticamente nombres para pruebas creadas por macros para diferentes tipos de datos:
```rust
use compose_idents::compose_item;

pub trait Frobnicate {
  type Output;

  fn frobnicate(&self, value: Self) -> Self::Output;
}

impl Frobnicate for u32 {
  type Output = u32;

  fn frobnicate(&self, value: Self) -> Self::Output {
    self + value
  }
}

impl Frobnicate for &'static str {
  type Output = String;

  fn frobnicate(&self, value: Self) -> Self::Output {
    format!("{}_{}", self, value)
  }
}

// Generating tests for u32 and &'static str types
#[compose_item(
  for (type_, initial, input, expected_value) in [
    (u32, 0, 42_u32, 42_u32),
    (&'static str, "foo", "bar", "foo_bar".to_string()),
  ]

  // Notice - we are using normalize2() to make `&'static str` fit for
  // being part of the test function's identifier.
  test_fn = concat(test_frobnicate_, normalize2(type_)),
)]
fn test_fn() {
  let actual = (initial as type_).frobnicate(input);
  let expected = expected_value;

  assert_eq!(actual, expected);
}

test_frobnicate_u32();
// Notice - "&'static str" has been turned into just "static_str"
test_frobnicate_static_str();
```

## Referencia

Esta es una referencia completa sobre la funcionalidad de esta biblioteca, dividida en secciones temáticas.

### Definición básica de alias

Puede definir alias con la sintaxis `alias = concat(arg1, normalize(arg2), ...)`, `alias = lower(ARG)`, `alias = arg`, etc., donde los argumentos pueden ser identificadores, literales de cadena, enteros, guiones bajos o cualquier secuencia arbitraria de tokens (como `&'static str`, `My::Enum` y similares; estos valores se reconocerán simplemente como tokens):
```rust
use compose_idents::compose;

compose!(
    // Literal strings are accepted as arguments and their content is parsed.
    my_fn_1 = concat(foo, _, bar),
    // The same applies to literal integers, underscores or free-form token sequences.
    my_fn_2 = concat(spam, _, 1, _, eggs),
    {
        fn my_fn_1() -> u32 {
            42
        }

        fn my_fn_2() -> u32 {
            42
        }
    },
);

assert_eq!(foo_bar(), 42);
assert_eq!(spam_1_eggs(), 42);
```

### Reutilización de alias

Los alias también pueden reutilizarse en las definiciones de otros alias:
```rust
use compose_idents::compose;

compose!(
    base_alias = FOO,
    derived_alias = concat(BAR, _, base_alias),
    {
        static base_alias: u32 = 1;
        static derived_alias: u32 = base_alias;
    },
);

assert_eq!(FOO, 1);
assert_eq!(BAR_FOO, 1);
```

### Repetición de código

Se pueden generar múltiples variantes de código con la sintaxis `for ... in [...]`. La variable del bucle puede usarse directamente dentro del bloque:
```rust
use compose_idents::compose_idents;

compose_idents!(for name in [foo, bar] {
    fn name() -> u32 {
        1
    }
});

assert_eq!(foo(), 1);
assert_eq!(bar(), 1);
```

### Forma de macro de atributo

`#[compose_item(...)]` es un macro de atributo equivalente a `compose! { ... }`, excepto que trata el elemento anotado como el bloque de código. De lo contrario, funciona de la misma manera:
```rust
use compose_idents::compose_item;

#[compose_item(
    my_fn = concat(foo, _, bar),
)]
pub fn my_fn() -> u32 {
    42
}

fn main() {
    assert_eq!(foo_bar(), 42);
}
```

### Funciones

Las funciones pueden aplicarse a los argumentos utilizados para las definiciones de alias:
```rust
use compose_idents::compose;

compose!(
    my_const = concat(upper(foo), _, lower(BAR)),
    // Function calls can be arbitrarily nested and combined.
    my_static = upper(lower(BAZ)),
    {
        const my_const: u8 = 1;
        static my_static: &str = "hello";
    }
);

assert_eq!(FOO_bar, 1);
assert_eq!(BAZ, "hello");
```

Puede encontrar una descripción completa de todas las funciones a continuación en la sección "Funciones".

### Manipulación del caso (mayúsculas/minúsculas)

Existen varias funciones para alterar la convención de nomenclatura de los identificadores:
```rust
use compose_idents::compose;

compose!(
    MY_SNAKE_CASE_STATIC = snake_case(snakeCase),
    MY_CAMEL_CASE_STATIC = camel_case(camel_case),
    MY_PASCAL_CASE_STATIC = pascal_case(concat(pascal, _, case)),
    {
        static MY_SNAKE_CASE_STATIC: u32 = 1;
        static MY_CAMEL_CASE_STATIC: u32 = 2;
        static MY_PASCAL_CASE_STATIC: u32 = 3;
    },
);

assert_eq!(snake_case, 1);
assert_eq!(camelCase, 2);
assert_eq!(PascalCase, 3);
```

### Normalización de tokens

La función `normalize()` es útil para crear identificadores válidos a partir de tokens arbitrarios:
```rust
use compose_idents::compose;

compose!(
    MY_NORMALIZED_ALIAS = concat(my, _, normalize(&'static str)),
    {
        static MY_NORMALIZED_ALIAS: &str = "This alias is made from a normalized argument";
    }
);

assert_eq!(
    my_static_str,
    "This alias is made from a normalized argument"
);
```

`normalize2()` es similar a `normalize()`, pero primero evalúa su único valor de entrada y luego normaliza el resultado en un identificador válido. A diferencia de `normalize()`, que opera en tokens crudos, `normalize2()` acepta valores de diferentes tipos: `ident`, `str`, `int`, `path`, `type`, `expr` y `tokens`, y siempre produce un `ident`:
```rust
use compose_idents::compose;

compose!(
    // Path -> ident
    A = normalize2(Foo::Bar),
    // Type with lifetime -> ident
    B = normalize2(&'static str),
    // Tokens (via raw fencing) -> ident
    C = normalize2(raw(Result<u32, String>)),
    {
        fn A() -> u32 { 1 }
        fn B() -> u32 { 2 }
        fn C() -> u32 { 3 }
    }
);

assert_eq!(Foo_Bar(), 1);
assert_eq!(static_str(), 2);
assert_eq!(Result_u32_String(), 3);
```

### Formateo de cadenas

Los alias pueden usarse en el formateo de cadenas con la sintaxis `% alias %`. Esto es útil para generar atributos de documentación:
```rust
use compose_idents::compose;

compose!(
    my_fn = concat(foo, _, bar),
    MY_FORMATTED_STR = concat(FOO, _, BAR),
    {
        static MY_FORMATTED_STR: &str = "This is % MY_FORMATTED_STR %";

        // You can use % alias % syntax to replace aliases with their definitions
        // in string literals and doc-attributes.
        #[doc = "This is a docstring for % my_fn %"]
        fn my_fn() -> u32 {
            321
        }
    },
);

assert_eq!(FOO_BAR, "This is FOO_BAR");
```

### Generación de identificadores únicos

La función `hash()` realiza un hash determinista de la entrada _dentro de una sola invocación de macro_. Esto significa que dentro de la misma llamada a `compose!`, `hash(foobar)` siempre producirá el mismo resultado. Pero en otra llamada, el resultado será diferente (aunque también será el mismo para la misma entrada).

Puede usarse para evitar conflictos entre identificadores de variables globales, o cualquier otro elemento definido en el ámbito global.

```rust
use compose_idents::compose;

macro_rules! create_static {
    () => {
        compose!(
            MY_UNIQUE_STATIC = hash(1),
            MY_OTHER_UNIQUE_STATIC = hash(2),
            {
                static MY_UNIQUE_STATIC: u32 = 42;
                static MY_OTHER_UNIQUE_STATIC: u32 = 42;
            }
        );
    };
}

create_static!();
create_static!();
```

Este ejemplo se expande aproximadamente a esto:
```rust
use compose_idents::compose;
static __5360156246018494022: u32 = 42;
static __1421539829453635175: u32 = 42;
static __17818851730065003648: u32 = 42;
static __10611722954104835980: u32 = 42;
```

### Concatenación de múltiples argumentos

La función `concat()` acepta múltiples argumentos y los concatena. Proporciona una concatenación explícita que puede anidarse dentro de otras llamadas a funciones o para agregar los resultados de otras funciones:

```rust
use compose_idents::compose;

compose!(
    // Basic example
    basic_fn = concat(foo, _, bar, _, baz),
    // Mixed with other functions
    upper_fn = upper(concat(hello, _, world)),
    // Complex example
    complex_fn = concat(to_ident("prefix_"), normalize(&'static str), _, snake_case(CamelCase)),
    {
        fn basic_fn() -> u32 { 1 }
        fn upper_fn() -> u32 { 2 }
        fn complex_fn() -> u32 { 3 }
    }
);

assert_eq!(foo_bar_baz(), 1);
assert_eq!(HELLO_WORLD(), 2);
assert_eq!(prefix_static_str_camel_case(), 3);
```

### Sintaxis

#### Expresiones

Las expresiones consisten en valores (`foo`, `Foo::Bar`, `1 + 1`, `"bar"`, `123`, etc.) y llamadas a funciones (`concat(foo, _, bar)`, `camel_case(foo_bar)`, etc.).

##### Valores

Un valor puede representar cualquier secuencia de tokens: puede ser un identificador simple como `foo`, una ruta como `std::vec::Vec`, un literal como `"foo"` o `42`, o constructos más complejos.

Los valores tienen tipo, los tipos de valores se detectan automáticamente, y los valores se coaccionan silenciosamente entre _algunos_ de los tipos (consulte la sección "Tipos" a continuación). La mayor parte del tiempo, el usuario no necesita preocuparse por los tipos ni por las conversiones explícitas entre ellos. Para conversiones explícitas, consulte las funciones descritas en la sección "Funciones" → "Conversión de tipos" a continuación.

Los ejemplos de valores de diferentes tipos pueden encontrarse en la sección "Tipos".

###### Formateo de cadenas

Los literales de cadena pueden formatearse usando la sintaxis `% alias %`. Esto es especialmente útil para generar atributos de documentación.

##### Llamadas a funciones

Una llamada a función consiste en un nombre de función y una lista de argumentos encerrados entre paréntesis. Los argumentos están separados por comas. Los argumentos en sí son expresiones arbitrarias.

Una referencia de las funciones disponibles puede encontrarse en la sección "Funciones" a continuación.

###### Argumentos que contienen comas

Si un argumento contiene comas, el sistema se esforzará por analizarlo correctamente y determinar los límites del argumento, pero si no es posible, use la función `raw()` para delimitar el argumento complejo.

###### Sobrecarga de funciones

Las funciones pueden sobrecargarse y tener múltiples firmas. Por ejemplo, `concat(...)` puede funcionar con cadenas, enteros y también con tokens arbitrarios. Todas las sobrecargas están listadas en la sección "Funciones".

#### Alias

Un alias es un identificador al que se le asigna una expresión arbitraria: `alias = <expr>`. Las definiciones de alias están separadas por comas.

```plain,ignore
// Alias can be defined as any expression.

// It could be just a simple value.
alias1 = foo,
// Or a function call.
alias2 = concat(foo, _, bar),
// Function calls could be nested.
alias3 = upper(snake_case(fooBarBaz)),
// Complex (often - comma containing) expressions could be fenced using `raw()`.
alias4 = concat(Result<, raw(u32,), String>),
// Any value could be converted to valid identifiers using `normalize()` function.
alias5 = concat(my, _, fn, _, normalize(My::Enum)),
```

##### Reutilización de alias

Los alias pueden reutilizarse en definiciones posteriores (pero no anteriores) de otros alias:

```plain,ignore
alias1 = foo,
alias2 = concat(alias1, _, bar), // alias1 is re-used here
```

#### Tipos

| Tipo     | Ejemplo                              | Descripción                                                                                                                                                                                  |
|----------|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ident`  | `foo`                                | Tipo identificador.                                                                                                                                                                          |
| `type`   | `Result<u32, Error>`                 | Tipo tipo.                                                                                                                                                                                   |
| `path`   | `foo::bar`                           | Tipo ruta.                                                                                                                                                                                   |
| `expr`   | `2 + 2`, `if c { 1 } else { 0 }`     | Tipo expresión.                                                                                                                                                                              |
| `str`    | `"foo"`                              | Tipo cadena literal.                                                                                                                                                                         |
| `int`    | `123`                                | Tipo entero literal.                                                                                                                                                                         |
| `tokens` | `mod foo { fn bar() -> u32 { 0 } }`  | Secuencia de tokens evaluados arbitrariamente. Si se usa como argumento de función, termina con una coma, y si contiene expresiones, estas se evalúan.                                       |
| `raw`    | `mod foo { fn bar() -> u32 { 0 } }`  | Secuencia de tokens crudos no evaluados. Solo se usa como tipo de un único argumento de entrada; no respeta ningún delimitador, y si contiene expresiones, estas se tratan como tokens crudos y no se evalúan. |

##### Reglas de coerción

Los valores se coaccionan automáticamente entre tipos compatibles cuando sea necesario. La coerción está muy limitada por diseño, no abarca todas las posibles direcciones de conversión de tipo, solo las más útiles y las infalibles.

| Desde   | Hacia    | Descripción                                    |
|---------|----------|------------------------------------------------|
| `ident` | `path`   | Identificador a ruta (por ej., `foo` → `foo`)  |
| `ident` | `type`   | Identificador a tipo (por ej., `u32` → `u32`)  |
| `ident` | `expr`   | Identificador a expresión (por ej., `foo` → `foo`) |
| any     | `tokens` | Cualquier valor a tokens                       |

#### Funciones

##### Manipulación del caso

Funciones que cambian el caso o el estilo.

| Función                       | Descripción                                  | Ejemplo                  | Resultado del Ejemplo |
|-------------------------------|----------------------------------------------|--------------------------|-----------------------|
| `upper(str) -> str`           | Convierte el argumento de cadena a MAYÚSCULAS. | `upper("foo")`           | `"FOO"`               |
| `upper(ident) -> ident`       | Convierte el argumento identificador a MAYÚSCULAS. | `upper(foo)`             | `FOO`                 |
| `lower(str) -> str`           | Convierte el argumento de cadena a minúsculas. | `lower("FOO")`           | `"foo"`               |
| `lower(ident) -> ident`       | Convierte el argumento identificador a minúsculas. | `lower(FOO)`             | `foo`                 |
| `snake_case(str) -> str`      | Convierte el argumento de cadena a snake_case. | `snake_case("FooBar")`   | `"foo_bar"`           |
| `snake_case(ident) -> ident`  | Convierte el argumento identificador a snake_case. | `snake_case(FooBar)`     | `foo_bar`             |
| `camel_case(str) -> str`      | Convierte el argumento de cadena a camelCase. | `camel_case("foo_bar")`  | `"fooBar"`            |
| `camel_case(ident) -> ident`  | Convierte el argumento identificador a camelCase. | `camel_case(foo_bar)`    | `fooBar`              |
| `pascal_case(str) -> str`     | Convierte el argumento de cadena a PascalCase. | `pascal_case("foo_bar")` | `"FooBar"`            |
| `pascal_case(ident) -> ident` | Convierte el argumento identificador a PascalCase. | `pascal_case(foo_bar)`   | `FooBar`              |

##### Manipulación de tokens

Funciones de propósito general que realizan operaciones útiles sobre tokens.

| Función                                 | Descripción                                                                   | Ejemplo                                 | Resultado del Ejemplo    |
|-----------------------------------------|-------------------------------------------------------------------------------|-----------------------------------------|--------------------------|
| `normalize(raw) -> ident`               | Transforma la entrada cruda en un identificador Rust válido.                  | `normalize(&'static str)`               | `static_str`             |
| `normalize2(ident) -> ident`            | Evalúa el identificador y lo transforma en un identificador válido.           | `normalize2(FooBar)`                    | `FooBar`                 |
| `normalize2(str) -> ident`             | Evalúa el literal de cadena y lo transforma en un identificador válido.       | `normalize2("&'static str")`            | `static_str`             |
| `normalize2(int) -> ident`             | Evalúa el literal entero y lo transforma en un identificador válido.          | `normalize2(123)`                       | `_123`                   |
| `normalize2(path) -> ident`            | Evalúa la ruta y la transforma en un identificador válido.                    | `normalize2(Foo::Bar)`                  | `Foo_Bar`                |
| `normalize2(type) -> ident`            | Evalúa el tipo y lo transforma en un identificador válido.                    | `normalize2(&'static str)`              | `static_str`             |
| `normalize2(expr) -> ident`            | Evalúa la expresión y la transforma en un identificador válido.               | `normalize2(1 + 2)`                     | `_1_2`                   |
| `normalize2(tokens) -> ident`          | Evalúa los tokens y los transforma en un identificador válido.                | `normalize2(raw(Result<u32, String>))`  | `Result_u32_String`      |
| `concat(ident...) -> ident`            | Concatena múltiples identificadores en un solo identificador.                 | `concat(foo, _, bar)`                   | `foo_bar`                |
| `concat(ident, tokens...) -> ident`    | Concatena un identificador y argumentos de tokens siguientes en un solo identificador. | `concat(prefix, _, 123)`                | `prefix_123`             |
| `concat(str...) -> str`                | Concatena múltiples cadenas en una sola cadena.                               | `concat("foo", "_", "bar")`             | `"foo_bar"`              |
| `concat(int...) -> int`                | Concatena múltiples enteros en un solo entero.                                | `concat(1, 2, 3)`                       | `123`                    |
| `concat(tokens...) -> tokens`          | Concatena múltiples argumentos de tokens en un solo valor de tokens.          | `concat(Result<, raw(u32,), String, >)` | `Result<u32, String>`    |

##### Propósito especial

Funciones para casos de uso especiales.

| Función               | Descripción                                                                   | Ejemplo           | Resultado del Ejemplo |
|-----------------------|-------------------------------------------------------------------------------|-------------------|-----------------------|
| `hash(str) -> str`    | Realiza un hash determinista de la cadena dentro de una sola invocación de macro. | `hash("input")`   | `"12345678"`          |
| `hash(ident) -> ident`| Realiza un hash determinista del identificador dentro de una sola invocación de macro. | `hash(input)`     | `__12345678`          |
| `hash(tokens) -> ident`| Realiza un hash determinista del argumento de tokens dentro de una sola invocación de macro. | `hash(foo + bar)` | `__87654321`          |

##### Conversión de tipos

Estas funciones son útiles cada vez que necesite convertir explícitamente un valor arbitrario a un tipo particular.

| Función                       | Descripción                                                                                             | Ejemplo                           | Resultado del Ejemplo  |
|-------------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------------|------------------------|
| `raw(raw) -> tokens`          | Convierte la entrada cruda no evaluada en un valor de tokens. Útil para entradas con ruido que contienen separadores, etc. | `raw(Result<u32, Error>)`         | `Result<u32, Error>`    |
| `to_ident(tokens) -> ident`   | Convierte el argumento de tokens en un identificador.                                                   | `to_ident(lower("FOO"))`          | `foo`                  |
| `to_path(tokens) -> path`     | Convierte el argumento de tokens en una ruta.                                                           | `to_path(concat(std, ::, vec))`   | `std::vec`             |
| `to_type(tokens) -> type`     | Convierte el argumento de tokens en un tipo.                                                            | `to_type(concat(Vec, <, u32, >))` | `Vec<u32>`             |
| `to_expr(tokens) -> expr`     | Convierte el argumento de tokens en una expresión.                                                      | `to_expr(concat(1, +, 2))`        | `1 + 2`                |
| `to_str(tokens) -> str`       | Convierte el argumento de tokens en una cadena.                                                         | `to_str(foo)`                     | `"foo"`                |
| `to_int(tokens) -> int`       | Convierte el argumento de tokens en un entero.                                                          | `to_int(concat(4, 2))`            | `42`                   |
| `to_tokens(tokens) -> tokens` | Función identidad para tokens; útil para convertir cualquier valor en tokens.                           | `to_tokens(foo)`                  | `foo`                  |

## Compatibilidad con versiones anteriores y depreciación

### Política de depreciación

- Como regla general, la funcionalidad antigua no se elimina de repente, sino que primero se deprecia y luego se elimina tras algunas versiones. Esto también se aplica a las versiones anteriores a la 1.0.0.
- La depreciación funciona inyectando atributos `#[deprecated]` en los elementos sintácticos existentes del código generado. Esto activa advertencias de depreciación en tiempo de compilación con texto como este:
  ```text,ignore
  compose!: Feature XXX is deprecated, syntax `compose!(...)` is considered obsolete, please use...
  ```
- La eliminación de una función sin un proceso de depreciación solo es posible en versiones anteriores a la 1.0.0 y, en tal caso, se emite una advertencia explícita en el registro de cambios y las notas de la versión.
- Una función depreciada se mantiene durante un tiempo razonablemente largo, o hasta que no se pueda mantener la compatibilidad con versiones anteriores, o se vuelva demasiado costosa, momento en el cual se elimina por completo.

### Guías de migración

Esta sección describe qué hacer para migrar el código que utiliza funciones depreciadas a un estado actualizado.

#### [≤ 0.0.4 → 0.0.5+]: Separador de alias con punto y coma

##### ¿Qué cambió?

A partir de la `v0.0.5`, se introdujeron comas como separador de definiciones de alias. El antiguo separador con punto y coma está en desuso.

##### ¿Cómo migrar?

Antes (≤ 0.0.4):

```rust,ignore
compose_idents!(
    my_fn  = concat(foo, bar);  // ← Notice usage of semicolons
    MY_VAR = concat(FOO, BAZ);
    {
        /* … */
    };
);
```

Después (0.0.5+):

```rust,ignore
compose_idents!(
    my_fn  = concat(foo, bar),  // ← Notice usage of commas
    MY_VAR = concat(FOO, BAZ),
    {
        /* … */
    },
);
```

El usuario simplemente debe reemplazar cada separador con punto y coma en la invocación del macro con una coma.

#### [≤ 0.2.0 → 0.2.2]: Sintaxis de alias basada en corchetes

##### ¿Qué cambió?

La versión `v0.2.0` deprecó y la `v0.2.2` eliminó el soporte para la forma con corchetes: `alias = [arg1, func(arg2), …]`, de las definiciones de alias, a favor de expresiones sin delimitadores de bloque especiales: `alias = concat(arg1, func(arg2), …)`, o `alias = func(arg1)`, o simplemente `alias = arg`.

##### ¿Cómo migrar?

Antes (≤ 0.2.0):

```rust,ignore
compose_idents!(
    my_fn    = [foo, _, bar],  // Notice usage of brackets
    MY_CONST = [upper(baz)],
    {
        /* … */
    },
);
```

Después (≥ 0.2.0, ≤ v0.2.2):

```rust,ignore
compose_idents!(
    my_fn    = concat(foo, _, bar),  // Notice - brackets are replaced with `concat()` call
    MY_CONST = upper(baz),  // No need for `concat()` since only a single argument is present
    {
        /* … */
    },
);
```

1. Envuelva los argumentos separados por comas en `concat( … )`.
2. O use la función apropiada (`upper()`, `lower()`, etc.) directamente cuando solo haya un argumento.
3. O use el argumento en sí si no se necesita ninguna transformación.

#### [≤ 0.2.2 → 0.3.0]: Cambio de nombre de macro compose_idents! → compose!

##### ¿Qué cambió?

A partir de la `v0.3.0`, `compose_idents!` se renombró a `compose!`.

##### ¿Cómo migrar?

Antes (≤ 0.2.2):

```rust,ignore
use compose_idents::compose_idents;

compose_idents!(
    my_fn = concat(foo, _, bar),
    {
        fn my_fn() {}
    },
);
```

Después (≥ 0.3.0):

```rust,ignore
use compose_idents::compose;

compose!(
    my_fn = concat(foo, _, bar),
    {
        fn my_fn() {}
    },
);
```

Simplemente reemplace `use compose_idents::compose_idents;` por `use compose_idents::compose;` y cambie las invocaciones del macro de `compose_idents!(...)` a `compose!(...)`.

## Alternativas

Existen otras herramientas y proyectos dedicados a la manipulación de identificadores:

- Un macro de Rust nightly que permite concatenar identificadores. Tiene funcionalidad limitada y está lejos de estabilizarse:
  <https://doc.rust-lang.org/std/macro.concat_idents.html>
- Un macro muy similar que no admite múltiples alias y no está mantenido:
  <https://github.com/DzenanJupic/concat-idents>
- Un macro que permite definir y hacer referencia a variables temporales únicas:
  <https://crates.io/crates/templest>

## Desarrollo

Se siguen los siguientes estándares para mantener el proyecto:
- <https://www.conventionalcommits.org/en/v1.0.0/>
- <https://semver.org/>
- <https://keepachangelog.com/en/1.1.0/>
- <https://adr.github.io/madr/>
