# Initializing
```
// Call it in the start of your code
IL2CPP::Initialize();
```

# Dumping
```
BNM::Utils::Dump();
```

# Basic things
```
IL2CPP::Assembly* mscorlib_Assembly = IL2CPP::Domain().Assembly("mscorlib");                        // Getting assembliy
IL2CPP::Image* mscorlib_Image = mscorlib_Assembly->Image();                                         // Getting image
IL2CPP::Class* System_Int32 = mscorlib_Image->Class("System_Int32");                                // Getting class
IL2CPP::Object* System_Int32_instance = System_Int32->New();                                        // Creating instance of class
IL2CPP::Field System_Int32_m_value = System_Int32_instance->Field("m_value");                       // Getting field
int m_value = System_Int32_m_value.GetValue<int>();                                                 // Getting value of field
System_Int32_m_value.SetValue(100);                                                                 // Setting value of field
IL2CPP::Method System_Int32_ToString = System_Int32_instance->Method("ToString");                   // Getting method
System_Int32_ToString.Invoke<IL2CPP::String>();                                                     // Invoking methods
IL2CPP::Array* System_Object_array = IL2CPP::Array::New(mscorlib_Image->Class("System.Object"), 5); // Creating arrays
IL2CPP::Object* System_Int32_from_array = System_Object_array->Get<IL2CPP::Object*>(0);             // Getting values of arrays
System_Object_array->Set(0, System_Int32_m_value);                                                  // Setting values of arrays
IL2CPP::String* String = IL2CPP::String::New("hi");                                                 // Creatng strings
std::string String_Content = String->Content();                                                     // Getting content of strings
```

# Advanced
Inflating methods, classes (later)