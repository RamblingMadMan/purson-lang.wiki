# Basic Types

## `Type`
The type of types.

__E.g.__ `type(Integer) == Type`.

## `Unit`
Only one possible value.

__Note__ The only value is represented by the empty tuple `()`

## `Bool`
Only two possible values, `true` or `false`.

## `Number`
Any number (including complex, infinite and undefined values).

## `String`
An array of characters.

__Note__ ASCII and UTF-8 are first supported.

## `Variant`
Type that may contain a value of any type from a set of types.

__See__ `valueType(x: Variant) -> Type`

__E.g.__
```
fn process(x: Number| String | Unit) => IO.output(match(valueType(x)){
    Number => "The number " + x,
    String => "The string " + x,
    Unit => "Nothing"
} + "!\n");

process(42); // The number 42!
process("Yowza"); // The string Yowza!
process(()); // Nothing!
```

## `Natural`
A natural number

__E.g.__ `3` or `9001`

## `Integer`
A natural or negative number.

__E.g.__ `-69` or `5200`

## `Rational`
A canonical form fraction.

__E.g.__ `1/3` or `31/43`.

## `Real`
Any integer or number with a decimal place. Rationals ca

These types are abstract and will be replaced with machine types by the compiler.

# Composite Types

These types take parameters, like type-functions.

## `Array(elementType: Type)`

Used with `Natural` indices to get elements from storage.

__See__
```
len(array: Array) -> Natural;
elementType(array: Array) -> Type;
```

__E.g.__
```
fn printRandomName(names){
    let idx = Math.random(0, len(names) - 1);
    let name = names[idx];
    IO.outputf("a[{}] = {}\n", idx, name);
}

printRandomName(['John', 'Jessie', 'Jane', 'Julia']);
```

## `Vector(elementType: Type, numElements: Natural)`

__See__
```
len(vec: Vector) -> Natural;
elementType(vec: Vector) -> Type;
```

## `Map(keyType: Type, valueType: Type)`

__See__
```
len(map: Map) -> Natural;
keyType(map: Map) -> Type;
valueType(map: Map) -> Type;
```