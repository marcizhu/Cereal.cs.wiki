Fields are the simplest serialized data object. It has a name, and stores a single data type. The valid data types are: `bool`, `char`, `byte`, `short`, `int`, `long long`, `float`, `double` and `std::string` (C++) / `string` (C#)  
They are a good choice if you only need to store the contents of a single variable.

### Using fields
To use fields, you only have to add the following code:  
```cs
Cereal.Field myField = new Cereal.Field("Field name", 'A');
```
That will create a field with the name `"Field name"` and will store the character `A`. Now, you can use the function `Field::write(Buffer& buffer)` to serialize its contents to a [[buffer|Buffers]]:
```cs
myField.write(ref buffer); // Write the contents of a field to the buffer
```
Instead, if you need to deserialize the contents of a field, you will have to read a buffer containing a field, and then call a different function for each data type. Use the following table to find out the function you have to use:

Data Type | Function     | Data Type | Function
:-------- | :----------- | :-------- | :-------
bool      | `getBool()`  | int       | `getInt32()`
char      | `getChar()`  | float     | `getFloat()`
byte      | `getByte()`  | long      | `getInt64()`
short     | `getShort()` | Int64     | `getInt64()`
string    | `getString()`| double    | `getDouble()`

```cs
Cereal.Field myField = new Cereal.Field(); // We create an empty field because we will overwrite it anyway
myField.read(ref buffer); // Now the field is full of data
char deserializedData = myField.getChar(); // We store the contents of the field
```

## Properties
Because C# supports this cool feature, we took advantage of it. We removed some _getters_ and _setters_ and replaced them with properties:

Property | Accessor | C++ getter | C++ setter
:------- | :------: | :--------- | :--------:
Name | `get; set` | `getName()` | -
Size | `get` | `getSize()` | -
DataType | `get` | `getDataType()` | -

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
            myField.write(ref buffer); // Write the field to the buffer

            // Reading a field
            Cereal.Field otherField = new Cereal.Field(); // Create another field
            buffer.Position = 0; // Move the buffer back to the beginning
            otherField.read(ref buffer); // Read the field from the buffer
            char data = otherField.getChar(); // Now data should be equal to 'A'
        }
    }
}
```