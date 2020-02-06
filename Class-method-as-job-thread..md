_Q:Can I somehow have a member-method (non-static) be my executed function when submitting?_

**A:Yes, its actually pretty simple.**

> Let's say this is your class:

```
class ClassName
{
private:
  int one;
public:
  ClassName()
   : one(1)
  {}

  int AddOne(const int b)
  {
    return one + b;
  }
};
```

> Then, you have to do this:
```
  ClassName classInstance;

  // Creates a copy of classInstace, use std::ref(classInstance) to force pass by ref
  auto function = std::bind(&ClassName::AddOne, classInstance, 3); 
  auto future = pool.submit(function);

  // Get result, should be equals to 4 (3+1)
  int result = future.get();
  std::cout << "Last operation result is equals to " << result << std::endl;
```
> (...)
>
> If you dont like std::bind you can also use lambdas.
>
> Hope this helps
>
> mariano.