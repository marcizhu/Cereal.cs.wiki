Fields are the simplest serialized data object. It has a name, and stores a single data type. The valid data types are: `bool`, `char`, `byte`, `short`, `int`, `long long`, `float`, `double` and `string`  
They are a good choice if you only need to store the contents of a single variable.

### Using fields
To use fields, you only have to add the following code:  
```cs
Cereal.Field myField = new Cereal.Field("Field name", 'A');
```
That will create a field with the name `"Field name"` and will store the character `A`. Now, you can use the function `Field.Write(ref Buffer buffer)` to serialize its contents to a [[buffer|Buffers]]:
```cs
myField.Write(ref buffer); // Write the contents of a field to the buffer
```

If the writing process fails, the function write will return `false`. Else, it will return `true`. Normally, if the writing process has failed, it means the buffer is too small to store this field.

Instead, if you need to deserialize the contents of a field, you will have to read a buffer containing a field, and then call a different function for each data type. Use the following table to find out the function you have to use:

Data Type   | Function     | Description
:--------   | :----------- | :-------- 
`bool`      | `getBool()`  | Returns the `bool` contained in the field
`char`      | `getChar()`  | Returns the `char` contained in the field
`byte`      | `getByte()`  | Returns the `byte` contained in the field
`short`     | `getShort()` | Returns the `short` contained in the field
`string`    | `getString()`| Returns the `string` contained in the field
`int`       | `getInt32()` | Returns the `int` contained in the field
`float`     | `getFloat()` | Returns the `float` contained in the field
`Int64`     | `getInt64()` | Returns the `Int64` contained in the field
`double`    | `getDouble()`| Returns the `double` contained in the field

The property `DataType` of fields might be used to determine the type of data inside and call the appropriate function.

This is how to deserialize a field stored in a buffer:

```cs
Cereal.Field myField = new Cereal.Field(); // We create an empty field because we will overwrite it anyway
myField.Read(ref buffer); // Now the field is full of data
char deserializedData = myField.GetChar(); // We store the contents of the field
```

## Properties
Because C# supports this cool feature, we took advantage of it. We removed some _getters_ and _setters_ and replaced them with properties:

Property  | Accessor   | C++ getter      | C++ setter | Return data
:-------  | :--------: | :---------      | :--------: | :---------
Name      | `get; set` | `getName()`     | -          | Name of the field (`string`)
Size      | `get`      | `getSize()`     | -          | Size (in bytes) of the serialized field (`uint`)
DataType  | `get`      | `getDataType()` | -          | Data type of the data (`Cereal.Global.DataType`)

## Sample code:
```cs
namespace MyProgram
{
    class Program
    {
        static void Main(string[] args)
        {
            Cereal.Buffer buffer = new Cereal.Buffer(1024); // Create a buffer with 1024 bytes
            Cereal.Field myField = new Cereal.Field("Field name", 'A');

            // Writing a field
            myField.Write(ref buffer); // Write the field to the buffer

            // Reading a field
            Cereal.Field otherField = new Cereal.Field(); // Create another field
            buffer.Position = 0; // Move the buffer back to the beginning
            otherField.Read(ref buffer); // Read the field from the buffer
            char data = otherField.GetChar(); // Now data should be equal to 'A'
        }
    }
}
```