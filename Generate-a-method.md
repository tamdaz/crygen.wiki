To generate a method, you have to use the `CGT::Method` class.
```crystal
method_full_name = CGT::Method.new("full_name", "String")
method_full_name.add_body("John Doe".dump)
```

> [!TIP]
> If you want to add a string into body, don't forget to call the `dump` method.

Output : 

```crystal
def full_name : String
  "John Doe"
end
```